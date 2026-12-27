# Nonlinear Tank PID Control in Simulink

A reproduced and verified Simulink implementation of PID liquid-level control for a tank with nonlinear outflow and pump saturation.

## Attribution
The baseline model, block-diagram structure, and saturation walkthrough are based on Aleksandar Haber's tutorial:
- [PID Control and Modeling of Nonlinear Liquid Tank in MATLAB and Simulink](https://www.youtube.com/watch?v=NdjsVxPNFJY)

I built the folder layout, parameter scripts, and run notes here to keep the simulation reproducible and easy to compare across setpoint and gain changes.

## What's Being Modeled
We want to hold the liquid height $h(t)$ in a tank (cross-sectional area $A$) at a target level $h_{\text{des}}$ by adjusting the pump flow rate $Q_{\text{in}}$.

- **Tank dynamics:** $\dfrac{dh}{dt} = \dfrac{1}{A} Q_{\text{in}} - \dfrac{C}{A}\sqrt{h}$
- **Error signal:** $e = h_{\text{des}} - h$ (baseline assumes an ideal unit-gain level sensor)
- **PID controller:** $U(s) = \left(K_p + K_d s + \dfrac{K_i}{s}\right) E(s)$
- **Pump saturation:** Clamped at $0$ on the low end (no reverse pumping) and $Q_{\max}$ on the high end (e.g., $5\text{ m}^3/\text{s}$ in the tutorial).

> Practical note from the video: A raw `Derivative` block amplifies high-frequency noise. For hardware or noisy measurements, swap it for a filtered derivative $K_d \dfrac{s}{T s + 1}$.

## Repo Layout
- `matlab/params_tank.m` — Tank geometry ($A$, $C$), pump limits, and PID gains
- `matlab/run_simulation.m` — Loads parameters, runs the model, and saves plots/metrics
- `simulink/tank_pid_nonlinear.slx` — Closed-loop model with the tank subsystem and saturation block
- `docs/derivation.md` — Notes on the mass-balance ODE and assumptions
- `results/` — Exported scope captures and step-response comparisons

## How to Run
1. Open MATLAB and run `matlab/params_tank.m` so the workspace variables exist.
2. Open `simulink/tank_pid_nonlinear.slx` (or run `matlab/run_simulation.m`).
3. Inspect `h` vs. `h_des` and the saturated control effort in the Scope/plots.

## Experiments I Checked
- Open-loop fill test with constant $Q_{\text{in}}$ to confirm the subsystem behaves before closing the loop.
- Step tracking at $h_{\text{des}} = 1\text{ m}$ and $2\text{ m}$, plus bump-ups in $K_p$ and $K_i$ for faster response.
- Saturation check at a higher setpoint (e.g., $4\text{ m}$) to see how a capped $Q_{\max}$ bottlenecks recovery until raised.

## Limitations & Next Ideas
- Exact orifice-area factors inside $C$ aren't re-derived here; check the companion derivation notes before using real hardware units.
- Add anti-windup (clamping/tracking) and test a filtered derivative plus a step disturbance on outflow.
