# Next Steps

## Highest Priority

1. Measure `J_ARM`: arm, coupler, fixtures, and reflected gearbox inertia.
2. Finalize real geometry, masses, pivot friction, and backlash.
3. Build or validate a single-link Furuta hardware prototype.
4. Implement STM32 angle acquisition, motor PWM, current/voltage limits, and logging.
5. Validate near-top local balance on hardware before swing-up.

## Double-Pendulum Control Work

1. Identify real low/high modal frequencies experimentally.
2. Design explicit modal energy injection instead of generic periodic PWM.
3. Characterize CATCH region with angle and velocity maps.
4. Search trajectories subject to 12 V, current, speed, and thermal limits.
5. Reassess actuator class if measured `J_ARM` leaves insufficient energy-transfer margin.

## Hardware Bring-Up Order

1. Read every angle sensor by hand.
2. Verify signs, zero references, and wrapping.
3. Drive the arm slowly open-loop.
4. Log `alpha`, `theta1`, `theta2`, derivatives, command, voltage/current.
5. Test local balance from a manually placed near-upright state.
6. Test swing-up without automatic balance.
7. Enable CATCH and BALANCE switching with conservative limits.
