# Simulation And Control

## Model

Python/Tkinter simulator: `double_furuta.py`.

- 3 DOF dynamics: `alpha`, `theta1`, `theta2`.
- Corrected Furuta coupling: pendulums move in the tangent vertical plane of the rotating arm.
- Mass matrix includes arm-pendulum coupling.
- Coriolis calculation changed from finite differences to analytic derivatives for faster simulation.

## Control State Machine

```text
FREQ_SCAN -> SWING_UP -> CATCH -> BALANCE
```

- `FREQ_SCAN`: conservative arm excitation identifies nonlinear response peak.
- `SWING_UP`: periodic excitation and energy injection.
- `CATCH`: brakes and reduces velocity near upright.
- `BALANCE`: local LQR state feedback.
- Manual Stop pauses the GUI and zeros motor command.

## Near-Top Control

- LQR is used around the upright equilibrium.
- It is a local controller, not a recovery controller.
- Present balance entry condition: error below about 0.8 deg and angular speed below about 1.2 rad/s.
- Current Near top test pose: `theta1 = +0.5 deg`, `theta2 = -0.4 deg`.

## Motor Model

The motor is not modeled as an ideal fixed torque source:

```text
tau = tau_stall * (duty - omega / omega_no_load)
```

- Same-direction torque falls naturally near no-load speed.
- Back-driven motion produces braking torque.
- A 4 ms current-response approximation is included.
- No artificial arm-speed clamp is used.

## Frequency Identification

Small-signal passive modes from the current model:

| Mode | Frequency |
|---|---:|
| Low same-direction mode | about 1.128 Hz |
| High counter-phase mode | about 3.183 Hz |

One nonlinear scan showed its strongest response around 1.23-1.33 Hz. Treat it as a measured controller-dependent response, not a replacement for the small-signal result.

## Strategy Search

`train_swingup_cem.py` performs lightweight CEM policy search instead of deep RL.

Reward targets:

- high position near upright;
- low velocity at the high point;
- low required catch torque;
- short capture time;
- penalties for catch failure, excessive energy, and excessive speed.
