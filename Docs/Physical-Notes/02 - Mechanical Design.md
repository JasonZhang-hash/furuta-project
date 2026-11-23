# Mechanical Design

## Prototype Scale

| Item | Current value / range |
|---|---|
| Horizontal arm | 12-18 cm, pending measurement |
| Pendulum 1 | 12 cm hollow aluminum tube, about 6 g |
| Pendulum 2 | 20 cm hollow aluminum tube, provisional 10 g |
| Tube estimate | 6 mm OD, 0.3 mm wall |
| Pendulum shaft | 6 mm |

## Priorities

1. Low-friction, low-wobble pendulum joints.
2. Stiff horizontal arm.
3. Rigid base.
4. Coaxial sensor and mechanical axes.
5. Wiring kept clear of moving parts.

## CAD Assets

- 70 mm x 70 mm double-plate base-mount concept with standoffs.
- Upper plate concept: 6 mm bearing seat, 35 mm mounting-hole spacing, 12 mm center pass-through.
- Lower plate: provisional 25 mm motor pattern; verify against physical motor.
- `arm_mount.stl`: enclosed volume about 31.69 cm3; bounding size about 32 x 54 x 132 mm.

## Open Measurements

- Horizontal-arm, coupler, fixture, and reflected gearbox inertia.
- Actual rod, joint, bearing, and sensor masses.
- Pivot friction and backlash.

`J_ARM = 0.002 kg*m^2` remains a simulation assumption until measured.
