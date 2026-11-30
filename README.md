# MPC Heater Lab

<p align="center">
  <img src="assets/mpc-infographic.png" width="920" alt="Model Predictive Control infographic: optimiser, simulation model, and plant feedback loop">
</p>

<p align="center">
  <strong>Offset-free MPC vs hand-tuned PID vs optimised PID on a heat-balance heater model.</strong>
</p>

<p align="center">
  <a href="#quick-start"><b>Quick start</b></a> ·
  <a href="#interactive-app"><b>Interactive app</b></a> ·
  <a href="#showcase-video"><b>Video</b></a> ·
  <a href="docs/STUDY.md"><b>Study guide</b></a> ·
  <a href="docs/explainer.md"><b>Explainer</b></a> ·
  <a href="docs/THEORY.md"><b>Theory</b></a> ·
  <a href="HOW-IT-WORKS.md"><b>How it works</b></a> ·
  <a href="report/report.md"><b>Report</b></a>
</p>

Three scripted scenarios, a multipage Streamlit lab (precomputed UI data for fast opens), batch plots under `results/`, and an 82 s showcase video driven by the same simulation JSON as the app.

## Quick start

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install -e ".[dev]"
python3 -m pytest -q
python3 examples/run_simulations.py
python3 scripts/precompute_ui_data.py
streamlit run app.py
```

### Deploy

- **Streamlit Community Cloud** — full interactive lab. Align with
  [file organization](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/file-organization)
  and [app dependencies](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/app-dependencies):
  - **Main file:** `app.py` (repo root; multipage via `st.navigation` + `ui_pages/`).
  - **Dependencies:** root `requirements.txt` only (no `packages.txt`; no `-e .` —
    Cloud installs PyPI packages from that file; `app.py` adds `src/` to `sys.path`
    so `mpc_core` imports resolve).
  - **Python:** Advanced settings → **3.12** (matches `.python-version`). On 3.13/3.14,
    Cloud may build numpy/scipy/pandas from source and hang. To change Python after
    deploy: delete the app and redeploy with 3.12 selected.
  - After a push that fixes imports, use **Reboot app** (or redeploy) so the new
    entrypoint and requirements are picked up.
- **Vercel** — static mirror under `web/` (same charts/presets from precomputed `data/ui`). Streamlit itself does not run on Vercel, so deploy from the `web/` folder (a separate Vercel project that is **not** set to Python):

```bash
python scripts/sync_web_data.py
cd web
vercel --prod
```

Live static deploy: [web-six-gamma-97x4joejhv.vercel.app](https://web-six-gamma-97x4joejhv.vercel.app/). Do not run `vercel` from the repo root against the Python-linked `model-predictive-control` project — that path still expects an ASGI/`app` export.

## Interactive app

Theme: `.streamlit/config.toml` (cobalt accent `#2F6FEB`). Regen shots with the app running: `python scripts/capture_streamlit_screenshots.py`.

### Overview

Landing page with the same MPC loop diagram and short paths into the lab.

<p align="center">
  <img src="docs/streamlit-overview.png" width="920" alt="Streamlit Overview: MPC Heater Lab landing page with MPC block diagram">
</p>

### Playground

Compare MPC, PID, and optimised PID on one chart. Presets load from disk. Cold open is the tight-power case.

<p align="center">
  <img src="docs/streamlit-playground.png" width="920" alt="Streamlit Playground default: tight power limits">
</p>

#### Playground presets

| Setpoint jump | Cold-door disturbance |
| :---: | :---: |
| <img src="docs/streamlit-playground-setpoint.png" width="440" alt="Playground setpoint jump"> | <img src="docs/streamlit-playground-cold-door.png" width="440" alt="Playground cold-door ambient step"> |

| Heat-loss bump + sensor noise | Tight power / rate limits |
| :---: | :---: |
| <img src="docs/streamlit-playground-heat-loss-noise.png" width="440" alt="Playground heat-loss bump with sensor noise"> | <img src="docs/streamlit-playground-tight-power.png" width="440" alt="Playground tight power and rate limits"> |

| Soft limits + different knobs | Model mismatch |
| :---: | :---: |
| <img src="docs/streamlit-playground-soft-limits.png" width="440" alt="Playground soft limits and different controller knobs"> | <img src="docs/streamlit-playground-mismatch.png" width="440" alt="Playground plant/model mismatch"> |

### Step-through

Walk one MPC horizon at a time.

<p align="center">
  <img src="docs/streamlit-step-through.png" width="920" alt="Streamlit Step-through: MPC predicted temperature over the horizon">
</p>

### Scorecard

Same scenarios as the batch runs: limit hits, settling, overshoot (including model mismatch).

<p align="center">
  <img src="docs/streamlit-scorecard.png" width="920" alt="Streamlit Scorecard: metrics table and bar charts">
</p>

## Showcase video

The cut focuses on power limits: plain PID breaks the slew; MPC stays inside the limits by planning ahead; optimised PID keeps the gains from the mild setpoint jump and is not retuned on the tight-limit case.

<p align="center">
  <a href="https://raw.githubusercontent.com/Vinayak-RZ/model-predictive-control/main/video/out/mpc-vs-pid.mp4">
    <img src="docs/video-poster.png" width="720" alt="Play showcase video (poster)">
  </a>
</p>

<p align="center">
  <video src="https://raw.githubusercontent.com/Vinayak-RZ/model-predictive-control/main/video/out/mpc-vs-pid.mp4" controls width="720" poster="docs/video-poster.png">
    Your browser does not support inline video. <a href="https://raw.githubusercontent.com/Vinayak-RZ/model-predictive-control/main/video/out/mpc-vs-pid.mp4">Download the MP4</a>.
  </video>
</p>

<p align="center">
  <img src="docs/demo-preview.gif" width="720" alt="Preview of power-limit batch figure (MPC vs PID traces)">
</p>

**Repo copy:** [`video/out/mpc-vs-pid.mp4`](video/out/mpc-vs-pid.mp4) · **Duration:** 82 s · **Size:** ~1.8 MB · **Source:** [`video/index.html`](video/index.html) + [`video/data/`](video/data/) from `python3 scripts/export_video_data.py`.

## Proof (batch metrics)

Figures below use the **same batch simulation traces** as the report (`scripts/rebuild_report_metrics.py`). MPC is drawn in cobalt on top; PID baselines in grey. Each trace plot labels MPC IAE and percent improvement vs optimised PID.

| Scenario | MPC IAE | PID IAE | Opt. PID | Opt. PID+FF |
| --- | ---: | ---: | ---: | ---: |
| Setpoint tracking | **869** | 2477 | 1466 | 1466 |
| Disturbance rejection | **466** | 1090 | 586 | 582 |
| Ambient step | **416** | 1092 | 578 | 585 |
| Power limits | **8735** | 9153 | 9033 | 9033 |
| Model mismatch | **1088** | 2541 | 1667 | 1612 |

| Scenario | Metric | MPC | PID | Optimised PID |
| --- | --- | --- | --- | --- |
| Setpoint tracking | Settling [s] | **75** | 179 | 99 |
| Disturbance rejection | Settling [s] | **47** | 103 | 60 |
| Power limits | Limit hits | **0** | 6 | 0 |
| Model mismatch | Settling [s] | **86** | 167 | 109 |

Held-out validation: `python3 scripts/run_held_out_validation.py` → `results/held_out_validation.json` (20 noise seeds × 5 scenarios, unseen step timings, ±20% plant scales).

Simulation plots:

| Setpoint | Disturbance | Power limits |
| :---: | :---: | :---: |
| <img src="results/setpoint_tracking.png" width="280" alt="Setpoint tracking plot"> | <img src="results/disturbance_rejection.png" width="280" alt="Disturbance rejection plot"> | <img src="results/power_constraints.png" width="280" alt="Power limits plot"> |

**Fair comparison (UI):** optimised PID gains are tuned once on the mild setpoint jump (`baseline_optimized_pid` in `playground.py`), then frozen across presets and scorecard scenarios. You do not get a free retune for every operating condition. MPC uses the same planner throughout. Batch scripts may still retune per scenario for report tables. Heater power is clipped to `[u_min, u_max]` every step.

## How it works

```text
  y_meas ──► offset-free MPC (SciPy on ARX + d_hat + measured-load feedforward)
                    │
                    ▼ u [kW]
              CasADi heater plant ──► temperature [°C]
                    ▲
         PID + optimised PID (same plant, same metrics)
```

Every second the predictive controller rolls a one-step linear map forty seconds ahead (forty-five on the power-limit batch), under a power window and a slew limit, applies only the first power, and repeats from the new measurement. A PID never rolls that map. It moves power from the temperature error, the accumulated error, and the slope of the error.

The long version, written so you can defend it out loud, is [`docs/STUDY.md`](docs/STUDY.md). It walks the same picture from everyday language up to the gain formula, then lists every core file, every Streamlit control, and why the IAE on the power-limit row is ~8700 while the setpoint row is ~869. Read that before a viva. Quote numbers from the table above and from `report/metrics_summary.json`.

Two comparisons share this repository and they are not the same experiment:

- **The PDF** retunes optimised PID on each scenario, includes an optimised PID that sees the same measured room temperature and heat loss as the MPC, and uses a 150 kW / 8 kW/s cap on the way to 165 °C.
- **The website** freezes optimised-PID gains from the mild 80→120 °C jump and opens the playground on a different tight-power case (155 °C, 140 kW, 6 kW/s). The scorecard has no feedforward column and no ambient row.

### Where the code lives

| Piece | File | What you would say it does |
| --- | --- | --- |
| The solve | `src/mpc_core/mpc.py` | Update the bias, roll the map, minimise the forecast error, return the first legal power |
| Measured-load correction and Kalman gain | `src/mpc_core/measured_disturbance.py` | Extra kilowatts from a change in \(T_{\mathrm{amb}}\) or \(U\); observer gain ≈ 2.03 |
| The map | `src/mpc_core/identified.py` | Stored \(a\), \(b\). Demo fit \(a=0.978\), \(b=0.042\) |
| The truck | `src/mpc_core/twin/ibh.py` | One heat-balance step, CasADi, no numbers baked in |
| One closed-loop second | `src/mpc_core/sim/simulate.py` | Same plant for MPC and both PIDs |
| Named tests | `src/mpc_core/sim/scenarios.py` | Setpoint, heat-loss, power limits. Ambient and mismatch are built in the metrics script |
| PID step / PID search | `src/mpc_core/sim/pid.py`, `pid_tune.py` | Incremental law with anti-windup; offline IAE search |
| Scores | `src/mpc_core/sim/metrics.py` | IAE, ISE, overshoot, ±3% settling, violation steps, energy |
| Website policy | `src/mpc_core/sim/playground.py` | Presets, and optimised PID frozen after one mild-jump search |
| Pages | `app.py`, `ui_pages/` | Overview, Playground, Step-through, Scorecard |

### What the metrics are

All six are computed on the true temperature, not on the noisy measurement.

- **IAE** is the area between temperature and target (°C·s). It is the number the report ranks on. A big IAE on the power-limit row means the 165 °C target cannot be held at 150 kW, for every controller. Compare inside the row.
- **ISE** squares the error first, so a brief large miss counts more than a long small one.
- **Overshoot** is how far the temperature goes past the target it is heading for. A controller that never arrives can score zero. That is lateness, not a clean landing.
- **Settling** is the last time the temperature was outside ±3% of the late target. If it never enters that band, the metric is the end of the run. On the power-limit test that happens to all three.
- **Limit hits** count samples outside the power window or steps larger than the slew. MPC records zero because the optimiser’s box is the limit. The hand-tuned PID records six on the report’s power-limit test because that scenario turns its rate limit off.
- **Energy** is kilowatt-hours of coil power. Lower is not “won the control problem.” The hand PID can spend less by breaking the slew limit.

Plain story: [`docs/explainer.md`](docs/explainer.md) · Full study guide: [`docs/STUDY.md`](docs/STUDY.md) · Maths: [`docs/THEORY.md`](docs/THEORY.md) · MPC references: [`docs/mpc_literature.md`](docs/mpc_literature.md) · Knob list: [`HOW-IT-WORKS.md`](HOW-IT-WORKS.md) · Course write-up: [`report/report.pdf`](report/report.pdf) · source [`report/main.tex`](report/main.tex) · notes [`report/README.md`](report/README.md)

Educational use. Licences: [`CREDITS.md`](CREDITS.md).
