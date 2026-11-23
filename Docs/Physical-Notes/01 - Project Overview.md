# Project Overview

## Goal

Build a double Furuta pendulum:

```text
base motor -> horizontal arm (alpha)
arm tip -> passive pendulum 1 (theta1)
pendulum 1 -> passive pendulum 2 (theta2)
```

Control objective: swing up from the hanging state, brake near upright, capture, and balance.

## State And Input

```text
x = [alpha, alpha_dot, theta1_error, theta1_dot, theta2_error, theta2_dot]
u = base motor voltage / duty command
```

The system is underactuated: one motor input and three mechanical degrees of freedom.

## Scope

- Direct-drive single rod is paused.
- Double Furuta is the main target.
- Single-link Furuta is an acceptable first hardware validation milestone.

## Milestones

1. Build rigid mechanics and low-friction joints.
2. Read all angles with STM32 and log data.
3. Validate open-loop arm motion.
4. Balance from a manually placed near-upright state.
5. Demonstrate single-link swing-up.
6. Demonstrate double-link modal swing-up, capture, and balance.
