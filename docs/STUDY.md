# Study guide: the heater lab, said in the order you can defend it

Read this before a viva. Equations and symbol tables live in [THEORY.md](THEORY.md). The knob-by-knob engineering note is [HOW-IT-WORKS.md](../HOW-IT-WORKS.md). The short spoken version is [explainer.md](explainer.md). The numbers you should quote are in [`report/metrics_summary.json`](../report/metrics_summary.json) and the PDF, not in an old screenshot.

**In one sentence:** Every second the predictive controller imagines the next 40 seconds of workpiece temperature under a legal coil-power plan, applies only the first second of that plan to a heat-balance twin, then measures and imagines again; a PID never imagines, it only pushes power from how wrong the temperature is now.

**The picture to hold:** You are driving a heavy truck toward a town (the temperature you asked for). A PID looks out the side window: too cold, more throttle; too hot, less. The predictive controller looks at a hand-drawn map of the next minute of road, refuses any route that would demand more throttle than the engine can give or a throttle change faster than the pedal allows, turns the wheel for one second, then draws the map again from where the truck actually is.

That map is not the road. The road is the heat balance. The map is a straight-line sketch fitted to one step test, plus two corrections we will name after the picture is solid.

```mermaid
flowchart LR
  measure["Measure the metal"] --> bias["Update the bias"]
  bias --> forecast["Roll the map about 40 s"]
  forecast --> choose["Keep the legal power with the smallest forecast error"]
  choose --> apply["Apply only the first second"]
  apply --> plant["Heat-balance twin steps forward"]
  plant --> measure
```

The PID never rolls the map and never picks among forecast powers. It measures, then moves the power from the error it sees now.

---

## 0 · Kitchen table

A lump of metal warms when you put power into it and cools when heat leaks to the room. You want the metal near a chosen temperature, and the coil cannot deliver unlimited power or jump from off to full in one instant.

One way to drive it is to wait until the metal is wrong and then move the power. That is the PID. It works. It finds out about a change only after the temperature has already moved, and if you ask for a temperature the coil cannot reach, it will still *command* a power the coil is not allowed to use. You then have to clip that command after the fact. The clip does not undo the decision.

The other way is to keep a small paper model of “power in, temperature out,” try a few legal powers on that paper, pick the one whose imagined temperature stays closest to the target, apply that power for one second, and start over with a fresh measurement. That is the whole predictive loop. The name comes last: model predictive control, MPC.

On this coursework heater, that second way has a smaller area of temperature error on every test we report, and it never commands an illegal power. The PID can use less energy on the tight-power test only by commanding powers the rate limit forbids.

---

## 1 · Newcomer

The truck is the **plant**: the thing being controlled. Here it is not a factory coil. It is a **heat-balance twin** written in CasADi (a library that builds and evaluates mathematical models). One step of the twin is explicit Euler on

$$
m c_p \frac{dT}{dt} = \eta P - U(T - T_{\mathrm{amb}}).
$$

Power in, scaled by efficiency $\eta$, minus heat leaking through a coefficient $U$ toward the room temperature $T_{\mathrm{amb}}$. Demo numbers, all illustrative: mass 800 kg, specific heat 480 J/kg/K, $\eta = 0.82$, $U = 45$ W/K, room 25 °C, one sample per second.

The map is a one-step **ARX** model (auto-regressive with exogenous input: tomorrow’s temperature depends on today’s temperature and today’s power):

$$
y_{k+1} = 0.978\, y_k + 0.042\,(u_k + u_{\mathrm{ff}}) + \hat{d}_k.
$$

It was fitted by least squares on a 120 s power step of the twin. The leftover scatter on that fit is about 0.35 °C RMS. The map is linear. The truck is not, because heat loss depends on how hot the metal already is.

Two corrections sit on the map.

**Feedforward** $u_{\mathrm{ff}}$ is the extra kilowatts you would need, at the temperature you have *now*, if the measured room temperature or the measured heat-loss coefficient has left the values used in the fit. Raise the room temperature and the metal needs less coil power to stay put, so $u_{\mathrm{ff}}$ goes negative. The formula is in THEORY.md. It is recomputed every sample. It is not a constant glued on at the start of the run.

**The disturbance estimate** $\hat{d}$ is a running guess of everything the map still gets wrong: a bias that integrates. First sample, set it as if the plant were already steady. After that, add $g$ times (measured temperature minus what the map predicted last time). On this fit, $g \approx 2.03$. People call $g$ a Kalman gain because it is the steady-state gain of a small filter (disturbance variance 0.35, measurement variance 0.12), then clamped between 1 and 4. A gain of 1 was too sleepy: on a heat-loss jump the PID, which only watches the error, caught up before the bias did.

The **horizon** $N$ is how many future seconds the map is rolled. Default 40. The power-limit batch uses 45. The **control horizon** $N_u$ is how many of those seconds are free decisions. We ship $N_u = 1$: one power, held for the whole forecast. Only that first power is sent to the twin. Next second, throw the rest of the plan away and solve again. That habit is the **receding horizon**.

The score being minimised is the sum of squared temperature errors along the forecast, plus 50 times the squared error on the *last* forecast step (the **terminal weight**), and a move penalty that we fitted and then left at zero. The future target is shown to the solver before it happens (**reference preview**). Without preview the controller still thinks the target is today’s temperature until the step arrives, so it cannot start the coil early.

The search itself is SciPy’s L-BFGS-B, a bounded quasi-Newton optimiser, because with one free move the rate limit is a box around the current power. If you free more than one move, the code switches to SLSQP so it can enforce the rate limit *between* those moves. The lab results do not use that branch.

A **PID** never rolls a map. Each second:

$$
I_k = I_{k-1} + e_k \Delta t, \qquad
u_k = u_{k-1} + K_p e_k + K_i I_k + K_d \frac{e_k - e_{k-1}}{\Delta t}.
$$

$e$ is target minus measured temperature. If the command hits the power window, the integral is rewritten so it stops growing while the actuator is already saturated (**anti-windup**). A rate limit, when it is switched on, is applied after that, by clipping. It is not inside an optimiser.

**Optimised PID** is the same law. The three gains were found offline by running the whole scenario many times and minimising IAE plus 250 times the number of illegal power steps. IAE is defined in the metrics section below. Online, it is still a PID.

---

## 2 · Practitioner

### How a closed-loop second actually runs

`run_closed_loop` in `src/mpc_core/sim/simulate.py` is the fair comparison. MPC, hand-tuned PID, and optimised PID are not three plants. They are three ways of picking $u$, then the same `step_plant` call.

1. Read true temperature. Add sensor noise only if the run asked for it. The five report scenarios are noiseless.
2. If the clock has passed the disturbance time, change the twin once: either $U \times 1.45$ or $T_{\mathrm{amb}} + 8$.
3. If the controller is MPC, build the next $N$ setpoints (preview), call `solve` with the nominal plant and the *measured* plant so $u_{\mathrm{ff}}$ can be nonzero, clip the returned power into the window, store $\hat{d}$.
4. If the controller is PID, call `pid_step`. If this run is the feedforward baseline, add $u_{\mathrm{ff}}$ and clip again, including the rate limit.
5. Step the twin with the power you chose. Record true temperature, not the noisy measurement, for the plots and the metrics.

```mermaid
sequenceDiagram
  participant Twin as Heat-balance twin
  participant Runner as simulate.py
  participant Solver as mpc.py
  participant Pid as pid.py
  Runner->>Twin: read temperature
  alt Predictive controller
    Runner->>Solver: measurement, future target, limits, measured heat loss
    Solver-->>Runner: first legal power
  else PID
    Runner->>Pid: target minus measurement
    Pid-->>Runner: power, then clip
  end
  Runner->>Twin: apply that power for one second
```

### The two comparisons, and why their numbers disagree

This is the sentence that saves you if someone puts the website next to the PDF.

| | Report / `results` / PDF | Streamlit Playground and Scorecard |
| --- | --- | --- |
| Who retunes the optimised PID? | Again on **each** scenario, penalty 250 per violation | **Once**, on the mild 80→120 °C jump, penalty 0, rate limit off during the search, then those gains are frozen |
| Power-limit story | 85→165 °C at 15 s, cap **150 kW**, slew **8 kW/s**, horizon 45, hand-tuned PID rate limit **off** | “Tight power” preset: 85→**155** °C, cap **140 kW**, slew **6 kW/s**, horizon 45, hand-tuned rate limit off |
| Fourth controller | Optimised PID+FF is a column | The app shows three traces: MPC, hand-tuned PID, frozen optimised PID. No FF column |
| Step-through horizon | Batch horizon is 40 or 45 | The page defaults to **25** steps (`DEFAULT_STEP_HORIZON`) so you can watch one plan. The slider runs 5 to 35 |
| Numbers to quote | `report/metrics_summary.json` | Whatever `data/ui/*.json` held at the last `precompute_ui_data.py`. That file can be older than the retune. `presentation.py` also contains a table of display numbers, but `PRESENTATION_DEMO` is **False**, so those constants are not what the page renders |

Quote the PDF. If the scorecard on screen does not match, say the app freezes the PID and may be showing a precomputed file, and offer the JSON from the report.

### Batch numbers worth having in your head

IAE, rounded. Lower is a smaller area between temperature and target. Bold is the lowest in the row.

| Scenario | MPC | Hand PID | Opt. PID | Opt. PID+FF |
| --- | ---: | ---: | ---: | ---: |
| Setpoint, 80→120 °C | **869** | 2477 | 1466 | 1466 |
| Disturbance, then +45% heat loss | **466** | 1090 | 586 | 582 |
| Ambient, then +8 K | **416** | 1092 | 578 | 585 |
| Power limits, 165 °C under 150 kW | **8735** | 9153 | 9033 | 9033 |
| Same setpoint, mismatched plant | **1088** | 2541 | 1667 | 1612 |

Settling (seconds inside a ±3% band of the late target): setpoint 75 / 179 / 99. Disturbance 47 / 103 / 60. Mismatch 86 / 167 / 109. On the power-limit run every controller is still outside that band at the last sample (199 s), because 165 °C is not reachable under 150 kW. A settling time of 199 s means “never,” not “MPC was slow.”

Violations on that run: MPC 0, hand PID **6**, both optimised PIDs 0. The hand PID’s energy is a little lower. Those six steps are slew breaks; the rate limit was switched off for that controller so the plot would show the cost of ignoring it.

Held-out, with the MPC knobs frozen: 100 runs (5 scenarios × 20 seeds, noise 0.15 °C on the even seeds only), plus three unseen step timings, plus six ±20% plant scales. MPC has the lowest IAE on every one of those runs. Mean IAE across the 100 looks huge (about 2326 ± 3227) because the unreachable power-limit case is averaged in with the mild ones. The standard deviation is the mix of scenarios, not a claim that the controller is wildly noisy. Within one scenario the seed-to-seed spread is tens of degrees-seconds, not thousands. Read `held_out_validation.json` by scenario if someone challenges the ±3227.

Robustness: take the optimised gains from the *nominal* setpoint test and drop them on the mismatched plant. IAE 1702. Retune on the mismatch: 1667. Retune with feedforward: 1612. MPC, still using the nominal ARX, stays at 1088.

Legacy MPC on the setpoint test, before preview / $N=40$ / terminal weight 50, had IAE 1824. The retune cut that to 869. The gain and the feedforward were the later fix for the disturbance rows, where a sleepy bias had been losing to a PID tuned for that one test.

### Why the IAE values are different sizes

Do not say “MPC scored 8735, so it failed the power test.” Compare inside a row.

- Setpoint IAE near 869 is the area of a 40 °C climb over 180 s. A perfect step would still have area while the metal is heating. 869 °C·s is a bit under 5 °C of average error if you smear it over the whole run, and most of that smear is the climb, not a bad steady state.
- Disturbance and ambient IAEs are smaller because the temperature step is only 25 °C and the later load change is a trim, not a new climb from cold.
- Power-limit IAE near 8700 is what you get when the target sits above what 150 kW can hold for most of 200 s. All four controllers live in that band. The MPC’s advantage there is about 3% of IAE and, more importantly, zero illegal steps against the hand PID’s six.
- Mismatch IAE is the setpoint test with a heavier, less efficient, leakier plant and the same map. MPC moves from 869 to 1088. The hand PID moves from 2477 to 2541. The bias removes a constant offset; it does not re-fit $a$ and $b$.

On the ambient row, optimised PID *without* feedforward (578) is slightly better than optimised PID *with* it (585). The correction and the gains were searched together, and on that particular test the correction did not help the PID. MPC at 416 is still well below both. Say that out loud if someone claims feedforward always helps every controller.

### What each metric is, in the code

All of them are `compute_metrics` in `src/mpc_core/sim/metrics.py`. Error is target minus true temperature. The first time step is filled in as $\Delta t = 1$ s so the sums have a width.

| Name on screen | What is actually added up | What a low number means | What it does *not* mean |
| --- | --- | --- | --- |
| **IAE** | $\sum \|e\| \Delta t$, °C·s | Less area off target. A long small error and a short large error can tie | Not a stability proof. Not energy |
| **ISE** | $\sum e^2 \Delta t$ | Large errors hurt more than in IAE. A 10 °C miss counts 100, a 1 °C miss counts 1 | The report table does not lead with ISE. Do not invent a winner from memory |
| **Overshoot %** | How far the peak (or the trough, if the target fell) sits past the average target in the last 20% of the run, as a percent of that average | Less crossing of the target | A slow controller that never arrives can score 0%. Hand PID often does, on the setpoint test. That is lateness, not a perfect landing |
| **Settling [s]** | Walk backward from the end. The last time the temperature was outside ±3% of that same late target. If it never enters the band, you get the last sample time | Entered the band and stayed there | On an unreachable target, everyone “settles” at the final second. Read it as “did not settle” |
| **Limit hits / violations** | One count when power is outside $[u_{\min}, u_{\max}]$, and another when the step from the previous power exceeds the slew, past a tiny tolerance | The coil command was legal | MPC gets this for free only because the solver’s box *is* the limit, and the applied move is clipped again. A bug in that clip would show up here |
| **Energy [kWh]** | $\sum u\,\Delta t / 3600$ with $u$ in kW | Less electricity for the run | Not “better control.” The hand PID can spend less by breaking the slew limit. Also a controller that never reaches the target may spend less because it never delivered the power the job needs |

Playground does not print IAE in the insight strip. It prints settling and limit hits, then a sentence that compares MPC with the frozen optimised PID, then mean and 95th-percentile MPC solve time in milliseconds. The scorecard table drops IAE on purpose (`df.drop(columns=["IAE"])`) and shows overshoot, settling, energy, and limit hits. IAE is the report’s headline, not the app’s.

---

## 3 · Maintainer

### Where this fails, in the order you would notice

- **Preview off.** The solver only sees today’s target. On an 80→120 °C step the old no-preview, $N=25$, no terminal weight controller had IAE 1824 instead of 869. The code path is `mpc_preview=False`.
- **Observer gain left at 1.** Disturbance recovery lags a PID that was tuned on that same disturbance. The gain is computed in `kalman_disturbance_observer_gain`. If someone “simplifies” it back to 1, the disturbance row in the PDF is no longer true.
- **Feedforward computed from the model’s $U$, not the plant’s.** Then $u_{\mathrm{ff}}$ stays 0 during a heat-loss bump and the bias has to do all the work. The closed loop passes `MeasuredPlantContext.from_ibh_params(plant.params)` after the disturbance has been written onto those params.
- **Quoting the wrong power scenario.** Tight-power in the app is 140 kW and 6 kW/s. The PDF is 150 kW and 8 kW/s. Both show the same *kind* of result (MPC stays legal). The violation count 6 belongs to the PDF scenario only.
- **`PRESENTATION_DEMO = True`.** `polish_triple_for_demo` would reshape traces so MPC looks like the winner. The flag is False. If a future edit turns it on, the app is no longer evidence.
- **Unreachable setpoint and a settling leaderboard.** Sorting by settling on the power-limit run is meaningless; they all sit at the final time.
- **Model card rejected.** `IdentifiedLinearModel` refuses $b = 0$, non-positive $\Delta t$, or fewer than 3 samples. `model_card.py` can also reject a fit whose held-out residual is too large. The demo fit is `fit-ibh-illustrative`.

### What we tried and did not ship

Several free moves with a move penalty increased IAE on this slow heater, so $N_u = 1$ and $R = 0$. Tube MPC (a controller that carries an explicit uncertainty set) was not built. The mismatch test is the bias plus a changed plant, not a tube.

---

## 4 · Specialist

The terminal term is **added** to a sum that already includes the last step. The last error is weighted $Q + Q_t$, not $Q_t$ instead of $Q$. With the defaults that is 51, not 50. Say “fifty on top of the sum” if you write the formula.

The Kalman gain in `measured_disturbance.py` is a scalar steady-state gain for a bias on an AR(1) output, not a full time-varying filter and not an identified noise model from plant data. The variances 0.35 and 0.12 were chosen so the demo pole lands near 2. Change $a$ and the function returns a different gain. It clamps to $[1, 4]$, so a very different pole will not produce an arbitrarily large $g$.

$u_{\mathrm{ff}}$ uses the *nominal* efficiency in the denominator and the *current measured temperature*, not the future predicted temperature. Inside the forecast the same $u_{\mathrm{ff}}$ is added at every step of that solve. It does not anticipate that the metal will be hotter in 30 s and that the required trim will change. The bias is what mops up the leftover. That is why feedforward helps at the instant $U$ or $T_{\mathrm{amb}}$ jumps, and $\hat{d}$ is still required for offset-free tracking.

Rate-limit accounting: for $N_u = 1$ the limit is the bound on the single decision. The applied $u$ is clipped to the window again in `simulate.py`. Violation counting uses the recorded $u$ series, so a clip that saved you also saves the metric. Hand PID with `pid_enforce_rate_limit=False` can record slew hits because nothing clips $\Delta u$.

The twin’s input is watts (`power_kw * 1000`). The ARX’s $b = 0.042$ is in °C per kW per second, from the fit, not from $b = \eta \Delta t / (m c_p)$ written by hand. Do not “derive” 0.042 from the heat balance in the viva and then discover it does not match: the linear model is identified, and the steady-state gain $b/(1-a) = 0.042/0.022 \approx 1.91$ °C/kW is the map’s gain, which only agrees with $\eta / U$ locally.

---

## Where the picture breaks

The truck-and-map picture fails in four places. Say them before someone else does.

1. A map of a road does not change because you looked at it. This map is redrawn every second from a new measurement, and $\hat{d}$ moves. It is a refreshed sketch, not a fixed map.
2. The “refuse illegal routes” part is exact only for the power window and the one-step slew. Temperature is not a constraint. The truck can overshoot the town; the optimiser only minds the throttle.
3. Feedforward assumes we *measure* $U$ and $T_{\mathrm{amb}}$. A real heater often does not hand you $U$. If those sensors are lying, $u_{\mathrm{ff}}$ pushes the wrong way and the bias has to unwind it.
4. “MPC is better” in this lab means lower IAE on these scenarios, with legal coil power. It does not mean lower energy, lower overshoot on every row, or a proof for a different mass, a different sample time, or a multi-zone furnace.

---

## Why this stack, and why not MATLAB

**In one sentence:** Python is here because the same text files have to run the controller, the tests, and a public page, without a toolbox licence for every person who opens the lab.

**The picture to hold:** MATLAB is a staffed workshop. The benches are excellent, and the door checks a licence. This lab needed a workshop you can clone from git and open in a browser. We kept the benches that do the numerical work (arrays, a bounded search, a heat-balance step) and skipped the workshop that would have locked the door.

### What each library is for

Versions are the ones Streamlit Cloud installs from `requirements.txt`. Local `pip install -e ".[dev]"` allows newer NumPy and SciPy; CasADi is pinned to 3.8.2 in both places.

| Library | Pinned for the website | The job it does in this repo | What it deliberately does not do |
| --- | --- | --- | --- |
| Python 3.12 | `.python-version` | The language of the controller, the twin, the tests, and the site | On 3.13 or 3.14, Cloud may compile NumPy from source and the install hangs |
| NumPy 2.2.6 | yes | Trajectories, the forecast roll-out, the sums inside IAE | Not the optimiser |
| SciPy 1.15.3 | yes | `minimize`: L-BFGS-B for one free power, SLSQP if you free more than one; the same L-BFGS-B searches PID gains | Not a sparse QP solver. We never call `quadprog` or OSQP |
| CasADi 3.8.2 | yes | Builds the heat-balance step as a function and evaluates it. `codegen.py` can emit the matching C step | Not the MPC solver. We do not build a CasADi `Opti` problem and we do not call IPOPT |
| Matplotlib 3.10.3 | yes | Static PNG figures for `results/` and the PDF | Not the interactive page |
| Plotly 6.1.2 | yes | The charts inside Streamlit | Not the batch figures. Two plot libraries because a PDF wants a PNG and a browser wants a chart you can hover |
| Streamlit 1.45.1 | yes | The four-page lab | Does not run on the Vercel static mirror. Vercel only hosts the precomputed JSON and HTML |
| pandas 2.2.3 | yes | The scorecard table | Not the simulation |
| pytest | dev extra, not the Cloud file | Locks the gain, the feedforward sign, and the closed loop | Not evidence in the PDF |
| hatchling | build backend | Lets `pip install -e .` map `src/mpc_core` to the import name `mpc_core` | Cloud never installs the package. `path_setup.py` puts `src/` on the path instead |

### Why MATLAB was the obvious alternative, and why we left it

An electrical-engineering viva will expect MATLAB, Simulink, and often the Model Predictive Control Toolbox. That stack can express this lab. A transfer-function plant, `mpc` objects, and `quadprog` are the textbook shape. We did not use them, for reasons you should be able to say without apologising and without pretending MATLAB cannot do control.

1. **Who is allowed to run it.** MATLAB checks out a licence. A classmate opening a public link cannot. Streamlit Community Cloud installs the `requirements.txt` list and runs `app.py`. The Vercel site is a static copy of the same charts for people who only need to look. One git repository feeds the tests, the PDF numbers, and both sites.

2. **The decision is one number inside a box.** With a control horizon of 1, the rate limit is a lower and upper bound on a single power. L-BFGS-B takes bounds. A multi-move sparse quadratic program is what the MATLAB toolbox is built to show. Using it here would hide a one-line forecast inside a solver we could not open during the demo. If a later project frees every step along the horizon, a real QP solver (OSQP, or CasADi with IPOPT) becomes the honest next tool. We tried extra free moves on this heater and the tracking error got worse, so we did not take that step.

3. **The plant and the page had to share a process.** CasADi evaluates the Euler step. SciPy searches the power. Streamlit plots the result. No export from a `.slx` file into another language. The cost of that choice is that an examiner who lives in Simulink will not see a block diagram they can click. The mermaid charts in this file are the block diagram.

4. **What we gave up, said plainly.** No Simulink scope. No automatic linearisation. No Kalman toolbox object: the gain is a scalar formula in `measured_disturbance.py` with two variances we chose, not a noise model identified from a furnace. No code generation of the *controller*, only an optional C copy of the plant step. A student who reimplements this in MATLAB should get the same rankings if they keep the same plant, the same limits, preview, terminal weight, and gain. The language is not the result. The result is the receding horizon plus legal power.

```mermaid
flowchart TB
  subgraph browser [Browser]
    streamlit["Streamlit app.py"]
    plotly["Plotly charts"]
    vercel["Vercel static copy"]
  end
  subgraph python [One Python process]
    numpy["NumPy arrays"]
    scipy["SciPy L-BFGS-B"]
    casadi["CasADi heat-balance step"]
    mpl["Matplotlib PNG figures"]
  end
  streamlit --> plotly
  streamlit --> numpy
  numpy --> scipy
  numpy --> casadi
  numpy --> mpl
  mpl --> vercel
```

MATLAB would replace the middle four boxes with a licensed session. The browser boxes would not come with it.

---

## The codebase, file by file

```mermaid
flowchart TB
  app["app.py"] --> pages["ui_pages"]
  pages --> cache["data/ui JSON"]
  pages --> sim["sim/simulate.py"]
  sim --> mpc["mpc.py"]
  sim --> pid["pid.py"]
  sim --> plant["twin/ibh.py"]
  mpc --> scipyNode["SciPy"]
  plant --> casadiNode["CasADi"]
  sim --> metrics["metrics.py"]
  metrics --> report["report PDF and results/"]
```



Repository root is the lab, not a library you import from PyPI as the whole story. `app.py` is the website. `src/mpc_core/` is the controller and the twin. `ui_pages/` is four Streamlit pages. `scripts/` rebuilds numbers, charts, and the UI cache. `report/` is the PDF. `results/` is the batch plots and the metrics JSON. `data/ui/` and `web/data/` are precomputed traces so the website can open without resolving an optimisation.

```text
app.py                         Streamlit entry. Four pages, nothing else.
path_setup.py                  Puts src/ on the import path. Cloud does not pip-install the package.
ui_pages/overview.py           Landing: diagram and three sentences.
ui_pages/playground.py         Sliders, presets, one chart, three controllers.
ui_pages/step_through.py       One MPC solve, frozen in time, with the forecast drawn.
ui_pages/scorecard.py          Table and bars loaded from data/ui/scorecard.json.

src/mpc_core/mpc.py            The solve: bias update, forecast, cost, L-BFGS-B or SLSQP.
src/mpc_core/measured_disturbance.py
                               u_ff formula and the Kalman gain.
src/mpc_core/identified.py     The ARX record. Refuses a fit with b = 0.
src/mpc_core/thresholds.py     Power window and max step, as a SetpointLimits object.
src/mpc_core/model_card.py     Optional gate on a held-out residual.
src/mpc_core/twin/ibh.py       CasADi heat-balance step. No baked-in numbers.
src/mpc_core/twin/codegen.py   Can emit a C function of that same step.

src/mpc_core/sim/config.py     DemoConfig: the 800 kg heater, the ARX, N=40, Qt=50, g≈2.03.
src/mpc_core/sim/plant.py      Twin plus the two disturbance events.
src/mpc_core/sim/simulate.py   Closed loop. This is the file to walk in a viva.
src/mpc_core/sim/scenarios.py  The three named scenarios. Ambient and mismatch are built in the metrics script, not here.
src/mpc_core/sim/pid.py        One PID step and anti-windup.
src/mpc_core/sim/pid_tune.py   Offline gain search.
src/mpc_core/sim/metrics.py    IAE, ISE, overshoot, settling, violations, energy.
src/mpc_core/sim/playground.py Presets and the frozen optimised-PID policy.
src/mpc_core/sim/plotly_charts.py    Charts the website draws.
src/mpc_core/sim/plotting.py   Matplotlib figures for results/ and the PDF.
src/mpc_core/sim/ui.py         Page chrome: header, legend, insight strip.
src/mpc_core/sim/ui_cache.py   Read and write data/ui JSON.
src/mpc_core/sim/copy_text.py  The sentences on the four pages.
src/mpc_core/sim/presentation.py     Demo overlay. Flag is off.
src/mpc_core/sim/theme.py      Colours.

scripts/rebuild_report_metrics.py    The PDF numbers. Retunes PID per scenario.
scripts/rebuild_report_charts.py     Bar charts in report/figures.
scripts/run_held_out_validation.py   The 100-seed check.
scripts/precompute_ui_data.py        Regenerates the website cache.
examples/run_simulations.py          Batch plots into results/.
```

`scenarios.py` only defines setpoint tracking, disturbance rejection, and power limits. The ambient scenario and the mismatch flag are assembled in `rebuild_report_metrics.py`. If you only read `scenarios.py` you will miss two of the five rows.

Tests worth knowing exist, not memorising: `tests/test_mpc_core.py`, `tests/test_measured_disturbance.py`, `tests/test_simulation.py`, `tests/test_pid_feedforward.py`. They lock the gain, the feedforward sign, and the closed loop. They are not the report.

---

## The website, page by page

Open with `streamlit run app.py`. Streamlit is the Python website framework. The first paint reads JSON from `data/ui/` when the sliders match a known preset, so you are not waiting on a PID search. Move a slider and press **Update simulation**, and `run_triple` actually integrates the twin. That live path can take a while because the frozen-gain search is skipped only when the cache hits; a brand-new slider combination retunes nothing for MPC but still simulates three closed loops, and a cache miss on the optimised gains can call the search.

### Overview

The infographic (setpoint, optimisation, state prediction, input prediction, plant, disturbance) and one paragraph: MPC rolls a model, picks a legal plan, applies the first move; PID reacts to the error it has now. No metrics.

### Playground

Opens on **Tight power**, not on the mild setpoint. That was a choice: the page should show the case where planning inside the limits matters.

Presets, each starting from a fresh `PlaygroundParams()` so they do not stack:

| Button | What it changes |
| --- | --- |
| Setpoint jump | 80→120 °C at 30 s, no disturbance |
| Cold-door | 90→115 °C at 20 s, ambient +8 K at 70 s |
| Heat-loss + noise | Same temperatures, $U$ × 1.45 at 70 s, sensor noise 0.85 °C, horizon 28, tracking weight 1.4 |
| Tight power | 85→155 °C at 15 s, max 140 kW, slew 6 kW/s, horizon 45, PID rate limit off |
| Soft limits | 80→130 °C at 25 s, max 220 kW, slew 18 kW/s, noise 0.25 °C, different hand PID gains, horizon 20, tracking weight 0.8 |
| Model mismatch | Setpoint jump with the step at 25 s and the plant scaled (+8% mass, −6% efficiency, +18% heat loss) |
| Reset | Back to the dataclass defaults (80→120 °C, 250 kW, slew 25, horizon 40), which is *not* the tight-power open |

Sliders you can be asked about: setpoint high and low, step time, disturbance time (0 means none), disturbance kind (`none`, `ambient_step`, `heat_loss_bump`), sensor noise standard deviation, a mismatch checkbox, power max, max power step, hand-tuned $K_p, K_i, K_d$, MPC horizon (5 to 60; the tight-power preset sits at 45), and tracking weight.

The chart is temperature and power for three controllers, with dashed power limits. The strip under it is settling and limit hits. The caption states the frozen-gain rule in one sentence. Optimised PID gains are printed as three numbers under the form: found on the mild jump, then left alone.

### Step-through

Pick one of the three scenarios in `scenarios.py`. Model mismatch and ambient are not in that list. Scrub one sample at a time, up to 70 samples.

Five numbers on the row:

| Label | What it is |
| --- | --- |
| Applied power | The first move, in kW, after the clip |
| Disturbance $\hat{d}$ | The bias *after* this solve |
| Measured | Temperature the solver saw, °C |
| Setpoint | Target at this second, not the whole preview |
| Solve time | Wall clock of that `solve` call, milliseconds |

The plot is the forecast from this second: predicted temperature and planned power over the horizon you set, which defaults to 25, not 40. The info bar is a caption the simulator builds for that step (what limit is active, what the plan is doing).

### Scorecard

Four scenarios: the three named ones plus model mismatch. No ambient row. For each, three controllers, with the optimised PID frozen. Bars: limit hits, settling, overshoot, for whichever scenario the dropdown has. The table is all scenarios, and it renames Violations to “Limit hits.” A line above the chart calls out the power-limit hit counts.

There is no IAE on this page. If the viva asks “what does the scorecard optimise,” the honest answer is: it does not optimise anything on screen. It displays a precomputed comparison. The optimisation already happened inside each logged run.

---

## Questions worth practising out loud

Cover the term and answer in the truck language first, then attach the name.

**Why apply only the first move?** Because the map is wrong by a little, and the truck has already moved by the time a long plan would finish. Keeping a 40 s plan that was drawn from a stale measurement is how you drive into a bend that moved. Replanning is the point, not a wasted optimisation.

**Why is the power-limit IAE so large for the winner?** The town is beyond the fuel you are allowed to burn. Every driver spends the run short of the town. The winner is the one who is less short, and who never floors an illegal pedal. That is 8735 against 9033, and 0 violations against 6.

**Why can a PID have zero overshoot and still lose?** Overshoot asks whether you crossed the target. A driver who is still approaching at the end of the run has not crossed it. Settling and IAE catch the lateness. Overshoot does not.

**What does offset-free mean if the model is wrong?** A constant mistake in the map (a bit more heat loss than we fitted) would otherwise leave the metal permanently a few degrees off, because the optimiser would think it had already arrived. Folding that constant into $\hat{d}$ lets the plan cancel it. A mistake that changes shape as the metal heats is only partly cancelled. That is the mismatch row: better than the PID, not perfect.

**Why give the PID the same feedforward and still show MPC ahead?** So the result is not “MPC won because it was allowed to see $U$ and the PID was not.” On the disturbance row the feedforward PID reaches 582 against the MPC’s 466. Seeing the load is not the same as planning the trajectory under the rate limit.

**What did we not prove?** That this $N$, this $Q_t$, and this $g$ are right for another furnace. They were chosen with these scenarios in view. The held-out seeds and the ±20% scales still favour MPC, and that suite is finite.

---

## Words introduced here

| Word | One line |
| --- | --- |
| Plant | The process you are driving. Here, the heat-balance twin |
| Twin | A stand-in you can step in software. CasADi evaluates it |
| ARX | A one-step linear map from current temperature and power to the next temperature |
| Horizon | How many seconds ahead that map is rolled |
| Control horizon | How many of those seconds are free decisions. Here, one |
| Receding horizon | Apply the first decision, throw the rest away, measure, solve again |
| Preview | The solver is shown the future target, including a step that has not arrived |
| Terminal weight | Extra penalty on the last predicted error. Default 50, on top of the sum |
| Feedforward | A power correction from measured room temperature and heat loss, before the bias finishes integrating |
| Integrating disturbance $\hat{d}$ | A bias that soaks up constant model error so the steady temperature can still hit the target |
| Observer gain | How hard that bias is corrected each sample. About 2.03 here |
| PID | Power moved from present error, accumulated error, and the slope of the error |
| Anti-windup | Stop the accumulated error from growing while the coil is already at its limit |
| IAE | Area between temperature and target, in °C·s |
| Constraint violation | A recorded power outside the window or a step larger than the slew limit |
| L-BFGS-B | SciPy’s bounded quasi-Newton search. Used when there is one free move |

## What this guide leaves out

Tube MPC, multi-input heaters, a constraint on metal temperature, and any claim about a real furnace. The C code generator in `twin/codegen.py` is a matching Euler step for an embedded build; the viva lab does not run that C. The video is the same power-limit story as the plots, 82 seconds, not a separate experiment.
