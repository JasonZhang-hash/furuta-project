# Furuta Project

Furuta (rotary inverted pendulum) simulation, STM32 experiments, CAD sources, and engineering notes. The longer-term target is a double pendulum driven by one horizontal arm. A single-link Furuta is the first hardware validation milestone.

## Contents

- `simulations/`: single- and double-link models, swing-up experiments, and measured-parameter models.
- `firmware/`: STM32 diagnostic and swing-up experiments. The top-level C files are integration examples for an STM32 HAL project; `stm32_diag_project/` contains a separate bare-metal diagnostic program.
- `cad/`: OpenSCAD source models for arm and mounting parts. Render these to STL with OpenSCAD as needed.
- `docs/`: design, hardware, simulation, results, and next-step notes.

## Run a simulation

Use Python 3 with Tkinter. From the repository root:

```sh
python simulations/furuta_sim.py
python simulations/double_furuta.py
```

The double model uses NumPy and SciPy when available for its LQR calculation; fallback behavior is implemented when they are absent. Install them with `python -m pip install -r requirements.txt` for the full path. Other simulation scripts are experiments with their own CLI options; run a script with `--help` where available.

## Status

The models and near-upright capture experiments are research prototypes. Reliable double-pendulum swing-up and capture with the modeled 35:1 motor have **not** been demonstrated. See [results and current status](docs/05%20-%20Results%20And%20Current%20Status.md) before interpreting simulation results as hardware performance.

STM32 pin assignments, sensor zero offsets, motor direction, current limits, and travel cutoffs must be checked against the actual build before running motor code.

## Source

This repository collects existing Furuta work from local simulation, firmware, CAD, and project-note folders. Generated binaries, Python caches, IDE metadata, and the earlier direct-drive simulation are omitted.

