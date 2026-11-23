# Results And Current Status

## Validated

### Earlier idealized model

With unrealistic high torque, CEM produced a refined trajectory:

```text
SWING_UP -> CATCH: about 0.670 s
CATCH -> BALANCE: about 1.022 s
post-balance error: about 0.039 deg
```

This result validates the simulator/control pipeline only. It is not a hardware performance claim.

### Realistic 35:1 motor model

Near-top capture testing:

| Condition | Result |
|---|---|
| Same-phase, zero speed | held beyond 15 deg in tested range |
| Counter-phase, zero speed | held to about 4.5 deg; failed near 5 deg |
| 2 deg counter-phase + initial speed | held to about 2.0 rad/s; failed near 2.5 rad/s |
| Peak current in strong correction | about 1.2-1.3 A |

These are short capture limits, not continuous operating conditions.

## Not Yet Solved

### Double-pendulum swing-up

- Pure PWM sine sweep: best near 0.8 Hz, still about 91 deg from upright.
- Arm-position periodic controller: about 107 deg from upright.
- CEM search over 140 constrained periodic/energy strategies: best about 94 deg from upright; no CATCH/BALANCE.
- Earlier low-torque model with light rods also failed to swing up the double pendulum, while a single-link quick test could reach upright.

## Current Engineering Conclusion

Do not claim reliable double-swing-up with the current geometry and 35:1 motor yet. The main uncertainty is not only control tuning: horizontal-arm inertia, gearbox-reflected inertia, real friction, and double-pendulum modal energy transfer are still not grounded in hardware measurements.

Single-link Furuta is a valid first physical milestone before returning to the double-link target.
