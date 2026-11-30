# Industrial control theory for this lab

> **Start here if you want equations.** Plain story with almost no maths → [explainer.md](explainer.md)  
> Knob list → [HOW-IT-WORKS.md](../HOW-IT-WORKS.md) · Scenario tables → [report/report.md](../report/report.md)

British spelling. Symbols match what the code implements. Numeric examples are **illustrative coursework values**, not plant data.

---

## Part 0 — Why this document exists

### The control problem in one paragraph

An induction heater puts electrical power into a workpiece; temperature rises; heat also leaks to the surroundings. The industrial job is to **track a temperature setpoint** while respecting **actuator limits** (coil power window and how fast power may slew). This coursework compares three ways to choose that power each sample: offset-free **MPC**, hand-tuned **PID**, and **optimised PID** (same PID law, gains found offline).

### Why go into the maths

Industrial control design is not “pick a controller name.” You need:

1. A **plant model** you can write and simulate — otherwise you cannot predict or tune safely.
2. A **decision problem** with an explicit cost and hard constraints — otherwise “optimal” is a slogan.
3. **Metrics** that match the engineering goal — tracking error, settling, energy, constraint violations.

Without those, you cannot explain *what* was optimised, *why* MPC and PID differ on the same heater, or defend the plots in the report. The sections below climb from the heat balance into the discrete controllers this repository actually runs.

If you only need the kitchen-table story, stop at [explainer.md](explainer.md).

### Symbol ↔ code map

| Idea | Symbol (this doc) | Code |
| --- | --- | --- |
| Temperature (controlled variable) | \(T\) or \(y\) | Plant state / measured \(y\) |
| Coil power (manipulated variable) | \(P\) or \(u\) | Setpoint id `power_setpoint` |
| Setpoint | \(r\) or \(y_{\mathrm{ref}}\) | Scenario reference trace |
| Sample time | \(\Delta t\) | `dt_s` |
| Linear prediction model | \(a, b\) | `IdentifiedLinearModel` |
| Integrating disturbance | \(\hat{d}\) | `MpcState.d_hat` |
| Observer gain | \(g\) | `observer_gain` (Kalman, about 2.03 on the demo ARX) |
| Measured-load feedforward | \(u_{\mathrm{ff}}\) | `steady_state_loss_offset_kw` |
| Horizon length | \(N\) | `horizon_steps` (40; 45 on the power-limit batch) |
| Free moves | \(N_u\) | `control_horizon` (1 in the shipped controller) |
| Terminal weight | \(Q_t\) | `terminal_weight` (50) |
| PID gains | \(K_p, K_i, K_d\) | `PIDGains` |

```mermaid
flowchart LR
  continuous[Heat_balance_ODE]
  twin[CasADi_Euler_step]
  closedLoop[simulate.py]
  linear[Identified_ARX]
  mpcSolve[mpc.solve]
  pidStep[pid_step]
  continuous --> twin
  twin --> closedLoop
  linear --> mpcSolve
  mpcSolve --> closedLoop
  pidStep --> closedLoop
```

---

## Part 1 — Plant (thermal / EE framing)

### Why a heat balance

Electrical power delivered by the coil does not all appear as workpiece temperature rise. A first engineering model lumps the workpiece as one thermal mass and writes energy conservation: power that stays in the metal minus power that leaves to ambient equals the rate of change of stored thermal energy.

### Continuous model

\[
m\, c_p\, \frac{\mathrm{d}T}{\mathrm{d}t}
=
\eta\, P
-
U\,(T - T_{\mathrm{amb}})
\]

| Symbol | Meaning |
| --- | --- |
| \(m\) | Effective thermal mass (kg) |
| \(c_p\) | Specific heat (J/(kg·K)) |
| \(T\) | Lumped workpiece temperature (°C) |
| \(\eta\) | Fraction of coil power that becomes useful heat (dimensionless) |
| \(P\) | Coil electrical power (W in the twin; demos also speak in kW) |
| \(U\) | Effective heat-loss coefficient (W/K) |
| \(T_{\mathrm{amb}}\) | Ambient temperature (°C) |

This is a **first-order nonlinear** plant in \(T\) (the loss term depends on \(T\)). Geometry (coil turns, frequency, diameter) is *not* invented in this module; those belong to a fuller EM model. Here the twin is the pack-bound heat balance in [`src/mpc_core/twin/ibh.py`](../src/mpc_core/twin/ibh.py).

### Discrete twin (explicit Euler)

Controllers run at a fixed sample time \(\Delta t\). The CasADi step is explicit Euler:

\[
T_{k+1}
=
T_k
+
\Delta t\cdot
\frac{\eta\, P_k - U\,(T_k - T_{\mathrm{amb}})}{m\, c_p}
\]

That is the “plant” inside closed-loop simulations. Disturbances in the lab (cold door, \(U\) bump, sensor noise, parameter mismatch) change what the twin experiences relative to the controller’s beliefs.

---

## Part 2 — Prediction model inside the MPC

### Why not optimise on the nonlinear twin every tick?

You *could* embed the nonlinear ODE in a heavy NLP. This coursework uses a **fast identified linear discrete model** so each second’s solve stays small (SciPy `L-BFGS-B`, soft time limit). The twin remains the truth for evaluation; the linear model is the optimiser’s imagination.

### SISO ARX form

\[
u_{\mathrm{ff}}
=
\frac{
  U_{\mathrm{m}}(y - T_{\mathrm{amb,m}})
  -
  U_{\mathrm{n}}(y - T_{\mathrm{amb,n}})
}{\eta \cdot 1000}
\qquad\text{(kW)}
\]

\[
y_{k+1} = a\, y_k + b\, (u_k + u_{\mathrm{ff}}) + \hat{d}
\]

- \(y\): temperature used by the MPC (°C)
- \(u\): coil power the optimiser is choosing (kW in the demo)
- \(u_{\mathrm{ff}}\): extra power implied by a *measured* change in ambient temperature or heat-loss coefficient, recomputed every sample from the current \(y\). It is zero while the plant still matches the fit.
- \(a, b\): fit coefficients (`IdentifiedLinearModel`). Demo card: \(a = 0.978\), \(b = 0.042\), residual RMS \(0.35\,^\circ\mathrm{C}\) on a 120 s step.
- \(\hat{d}\): integrating disturbance (next section) — not part of the raw fit record

The module **never invents** \(a, b\); it refuses \(b = 0\) and bad sample metadata.

**Steady-state gain** (how much \(\Delta y\) for a held \(\Delta u\) when \(\hat{d}\) is fixed):

\[
K_{\mathrm{ss}} = \frac{b}{1 - a}
\quad (a \neq 1)
\]

Illustrative unit-test ARX only: \(a = 0.9\), \(b = 0.05\) ⇒ \(K_{\mathrm{ss}} = 0.5\). Demo configs use their own identified card — see the report for scenario setup.

### Rolling a plan (state prediction)

Given \(y_0 = y_{\mathrm{meas}}\), \(\hat{d}\), and a candidate sequence \(u_0,\ldots,u_{N-1}\):

\[
y_{i+1} = a\, y_i + b\, (u_i + u_{\mathrm{ff}}) + \hat{d},
\quad i = 0,\ldots,N-1
\]

That sequence \(\{y_i\}\) is the **state prediction**. The sequence \(\{u_i\}\) is the **input prediction**.

---

## Part 3 — The optimisation problem (MPC)

### Receding-horizon idea, formally

At each sample:

1. Form a finite-horizon decision problem.
2. Solve for a planned input sequence.
3. Apply **only the first** input.
4. Shift time, remeasure, resolve.

### Decision variables (move blocking)

The shipped controller does **not** free a new power at every future second. It frees \(N_u\) powers (`control_horizon`, default **1**) and **holds the last free value** for the rest of the horizon (`_expand_control_sequence` in [`mpc.py`](../src/mpc_core/mpc.py)). It does not optimise a chain of increments, and it does not ramp a per-step weight up to 2.5 near the end of the horizon. The decision is a held power. The terminal weight is one extra term on the last predicted error.

With \(N_u = 1\) the only decision is one power \(u\), and the one-step rate limit is a box:

\[
u \in
\bigl[\max(u_{\min},\, u_0 - \Delta u_{\max}),\;
\min(u_{\max},\, u_0 + \Delta u_{\max})\bigr].
\]

If \(N_u > 1\), later free moves are kept inside the power window and successive moves are kept within \(\Delta u_{\max}\) by inequality constraints. The lab defaults never take that branch: a sweep found that extra free moves plus a move penalty raised IAE on this slow heater. The solver then switches from L-BFGS-B to SLSQP, because L-BFGS-B only accepts bounds, not those inequalities.

### Cost (what “best” means here)

With predicted temperatures \(y_i\) and the previewed reference \(r_i\):

\[
J
=
Q \sum_{i=1}^{N} (y_i - r_i)^2
+
Q_t (y_N - r_N)^2
+
R \sum (\Delta u)^2
\]

- \(Q\): `tracking_weight`, default 1
- \(Q_t\): `terminal_weight`, default **50**. It is added *on top of* the sum, so the last error is counted once in the sum and again, fifty times heavier, at the end.
- \(R\): `move_weight`, default **0**. The knob exists. The retune left it at zero.
- \(r_i\): the future setpoint, including a step that has not happened yet (`mpc_preview=True`). Without preview every \(r_i\) is today’s setpoint, and the controller cannot start the move early.

Constraints stay outside \(J\). They are bounds (and inequalities if \(N_u > 1\)), not a penalty you can pay to break them.

### Solver

- Library: SciPy `minimize`
- Method: **`L-BFGS-B`** when \(N_u = 1\) (the lab). **`SLSQP`** when \(N_u > 1\).
- Soft wall clock: the objective raises `MpcTimedOut` if `time_limit_s` (2 s) is exceeded
- After the solve, the first move is clipped again into the one-step feasible box
- Return: first-move proposal, predicted \(y\) sequence, planned \(u\) sequence, active constraint tags (`window` or `max_step`), updated `MpcState`

### Offset-free disturbance (why \(\hat{d}\))

A constant model bias or slow load change would leave a steady tracking offset if the predictor never corrected. This lab uses an **integrating disturbance** in the spirit of Pannocchia & Rawlings (2003). Each solve refreshes \(\hat{d}\) from the one-step innovation (`refresh_disturbance`):

- **First run** (no history): initialise as if at steady state  
  \(\hat{d}_0 = (1-a)\, y_{\mathrm{meas}} - b\, u_{\mathrm{current}}\)
- **Later runs:**  
  \(y_{\mathrm{pred}} = a\, y_{\mathrm{last}} + b\, u_{\mathrm{last}} + \hat{d}\),  
  then \(\hat{d} \leftarrow \hat{d} + g\,(y_{\mathrm{meas}} - y_{\mathrm{pred}})\)  
  with \(g \approx 2.03\). That gain is the steady-state Kalman gain for a random-walk bias (process variance 0.35, measurement variance 0.12) on a plant pole \(a = 0.978\), then clamped to \([1, 4]\). A unit gain left disturbance IAE worse than a scenario-tuned PID; this gain is what closed that gap.

That is the “offset-free” label in the README: the controller absorbs persistent prediction error into \(\hat{d}\) so the plan can cancel it.

```mermaid
flowchart TB
  yMeas[y_meas]
  refresh[refresh_disturbance]
  buildPlan[Hold_last_free_move]
  predict[Roll_linear_model]
  cost[Evaluate_J]
  solver[L-BFGS-B]
  apply[Apply_first_u]
  yMeas --> refresh
  refresh --> buildPlan
  buildPlan --> predict
  predict --> cost
  cost --> solver
  solver --> buildPlan
  solver --> apply
```

---

## Part 4 — PID and optimised PID

### Discrete PID as implemented

Error at sample \(k\):

\[
e_k = y_{\mathrm{ref}} - y_k
\]

[`pid_step`](../src/mpc_core/sim/pid.py) builds an incremental-style command from proportional, integral, and derivative pieces (with previous command \(u_{\mathrm{prev}}\)):

\[
I_k = I_{k-1} + e_k\,\Delta t,
\quad
D_k = \frac{e_k - e_{k-1}}{\Delta t}\ (\Delta t > 0),
\]

\[
u_{\mathrm{raw}}
=
u_{\mathrm{prev}}
+ K_p\, e_k
+ K_i\, I_k
+ K_d\, D_k
\]

Then:

1. Clip to \([u_{\min}, u_{\max}]\).
2. If clipping happened and \(K_i \neq 0\), **back-calculate** \(I_k\) so the integral does not keep winding (**anti-windup**).
3. Optionally enforce a rate limit \(|u - u_{\mathrm{prev}}| \le \Delta u_{\max}\).

No prediction model appears. Constraints are handled by clamping (and optional rate limiting), not by an inner optimiser at runtime.

### Optimised PID (offline)

[`tune_pid_gains`](../src/mpc_core/sim/pid_tune.py) searches \(x = (K_p, K_i, K_d)\) with the same SciPy **`L-BFGS-B`** family, but the objective is **not** the MPC horizon cost. For each candidate gain vector it runs a full closed-loop scenario and scores:

\[
J_{\mathrm{tune}}
=
\mathrm{IAE}
+
\lambda\cdot(\text{constraint violation steps})
\]

Default \(\lambda = 250\). Gain bounds in code: \(K_p \in [0.05, 12]\), \(K_i \in [0, 0.35]\), \(K_d \in [0, 8]\`.

**Two different “optimised PID” stories.** Do not mix them in a viva.

1. **Report / batch** (`scripts/rebuild_report_metrics.py`): the search is repeated *on each scenario*, with \(\lambda = 250\). A fourth column, optimised PID+FF, adds the same \(u_{\mathrm{ff}}\) after the PID law, then clips to the window and the slew, and the gains are searched again with that term present. On those tables MPC still has the lowest IAE in every row.
2. **Streamlit** (`playground.run_triple`): the search runs *once* on the mild \(80\to 120\,^\circ\mathrm{C}\) jump, with the rate limit off and \(\lambda = 0\), and those three gains are then frozen on every preset and on the scorecard. That is the harsher, more realistic comparison: nobody retunes the PID because the door opened.

Both share the plant, the sample time, and the limit objects inside one call to `run_closed_loop`. They do not share the gain vector.

---

## Part 5 — Metrics and what the scenarios test

### Definitions (as coded in `metrics.py`)

Let \(e(t) = y_{\mathrm{ref}}(t) - y(t)\), discrete with steps \(\Delta t_k\).

| Metric | Definition (lab) | What it rewards |
| --- | --- | --- |
| **IAE** | \(\sum \|e_k\|\,\Delta t_k\) | Less absolute area off target |
| **ISE** | \(\sum e_k^2\,\Delta t_k\) | Penalises large errors harder |
| **Overshoot %** | Peak excursion vs late reference segment | Less ringing past the target |
| **Settling time** | Time after which \(y\) stays in a ±3% band of the late reference (lab heuristic) | Faster “close enough” |
| **Violation steps** | Samples outside power window or exceeding \(\Delta u_{\max}\) | Feasible actuation |
| **Energy** | \(\sum u_k\,\Delta t_k / 3600\) (kWh with \(u\) in kW) | Less energy for the same job |

### Coursework scenarios (intent)

| Scenario | Engineering question |
| --- | --- |
| Setpoint tracking | \(80\to 120\,^\circ\mathrm{C}\) at 30 s, 180 s. Who reaches the new band with less area of error? |
| Disturbance rejection | \(90\to 115\,^\circ\mathrm{C}\) at 20 s, then \(U\) × 1.45 at 70 s, 200 s. Not a pure hold at 115 °C. |
| Ambient step | Same reference as the disturbance run; \(T_{\mathrm{amb}}\) rises 8 K at 70 s. |
| Power / rate limits | \(85\to 165\,^\circ\mathrm{C}\) at 15 s, cap 150 kW, slew 8 kW/s, 200 s. Hand-tuned PID has the rate limit switched off, on purpose. |
| Model mismatch | Same setpoint test; plant mass +8%, efficiency −6%, heat loss +18%. The ARX stays nominal. |

Numbers and figures live in [report/report.md](../report/report.md) — this document does not duplicate the tables.

### EE takeaways you should be able to defend

1. **MPC** encodes preview + constraints as an explicit optimisation; compute cost is a small NLP each sample.
2. **PID** encodes present/past/trend of error; compute cost is negligible; constraint handling is outer clamping unless you add structure.
3. **Optimised PID** shows that a plain hand tune is not the strongest feedback baseline. On *these* batch numbers the search still does not overtake MPC on IAE, including when it is given the same measured-load feedforward. That is a result, not a law of control.
4. **Offset-free** linear MPC still depends on a usable model. Mismatch raises MPC’s IAE (869 → 1088 on the setpoint test) and raises the PID’s by more. The bias absorbs a constant error; it does not turn the ARX into the nonlinear twin.

---

## Where the picture breaks (theory level)

- Linear ARX + \(\hat{d}\) ≠ nonlinear heat balance; local validity only.
- Default \(N_u = 1\) is move-blocked simplicity, not full multi-move industrial MPC. The decision variable is a held power, not a string of increments.
- No state (temperature) inequality constraints — only input window/rate.
- Identification, model cards, and thresholds exist for gating; production would add move weights, MIMO, and harder validation.
- Illustrative parameters: do not cite coursework numbers as site data.

---

## Words and symbols introduced

| Symbol / term | Meaning |
| --- | --- |
| \(m, c_p, \eta, U, T_{\mathrm{amb}}\) | Heat-balance parameters |
| \(a, b\) | Discrete linear prediction coefficients |
| \(\hat{d}\) | Integrating disturbance for offset-free control |
| \(N\), horizon | Prediction length in samples |
| \(J\) | MPC tracking cost (weighted SSE) |
| \(\Delta u_{\max}\) | Maximum power step per sample |
| \(K_p, K_i, K_d\) | PID gains |
| IAE / ISE | Integrated absolute / squared error |
| Receding horizon | Replan every sample; apply first move only |
| Move blocking | Few free moves, then hold |

---

## References (verified in-repo)

1. Pannocchia, G. and Rawlings, J. B. (2003). Disturbance models for offset-free model-predictive control. *AIChE Journal*. (Cited for the offset-free idea; implementation is the innovation update in `mpc.py`.)
2. Implementation notes: [HOW-IT-WORKS.md](../HOW-IT-WORKS.md)
3. Experimental narrative: [report/report.md](../report/report.md)
4. Plain explainer: [explainer.md](explainer.md)
