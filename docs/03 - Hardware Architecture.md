# Hardware Architecture

## Minimum System

```text
STM32
base motor + driver
horizontal arm
pendulum pivots
alpha sensor
theta1 / theta2 sensors
12 V power supply
rigid base
```

## Sensor Plan

- `alpha`: prefer motor output encoder; add arm-shaft encoder if gearbox backlash makes it inadequate.
- Pendulum angle: WDD35D4 / similar 6 mm single-turn absolute angle sensor is under consideration.
- Backup option: AS5600 magnetic sensor.

Sensor requirement: low mechanical friction, reliable angle range, adequate bandwidth, known electrical output type.

## Motor Decision Under Test

Current leading candidate: 12 V JGA25-370 encoder motor, 35:1 gearbox.

| Parameter | Value |
|---|---:|
| No-load speed | 170 rpm |
| Rated point | 130 rpm, 0.8 kg*cm, 0.45 A |
| Stall point | 2.8 kg*cm, 1.3 A |
| Suggested driver peak capability | at least 3 A |

Interpretation:

- Rated torque is the continuous-duty reference.
- Stall torque is a short-duration curve endpoint, not a continuous command.
- Low-rpm high-torque motors such as 60 rpm / 2.4 kg*cm are poor swing-up candidates because mechanical power and speed headroom are insufficient.

## Before Purchase

1. Measure or obtain arm inertia and gearbox backlash.
2. Confirm motor encoder output resolution and output-shaft location.
3. Verify pendulum sensor friction, output range, and coupling method.
4. Select a 12 V supply and driver with current margin.
5. Confirm the mechanical stack fits the real motor and bearing dimensions.
