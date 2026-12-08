# Humidity Data Analysis

Modular Jupyter Notebook pipeline for processing and analyzing cyclic relative humidity (RH) characterization measurements of moisture-enabled energy generators and transition metal dichalcogenide (TMD) resistive humidity sensors.

## Pipeline Overview
The notebook is organized into three sequential stages:

- **Stage 1 — Core Preprocessing (All Devices):** Loads raw time-series measurement logs, filters valid data points, converts timestamps to minutes, auto-scales electrical outputs to SI units, applies two-stage cycle-by-cycle smoothing (rolling median filter followed by a Savitzky-Golay polynomial filter), and extracts per-cycle steady-state outputs at low- and high-RH setpoints.
- **Stage 2 — Stability and Deformation Analysis (Moisture-Enabled Generators):** Evaluates long-term cycling stability using fixed-reference response normalization, robust control charts (median ± 3 robust SD estimated from MAD), linear baseline drift regression, and time-aligned comparisons across mechanical deformation states (no bending, bending, and anti-bending).
- **Stage 3 — Response and Hysteresis Loop Analysis (TMD Humidity Sensors):** Normalizes smoothed resistance signals and per-cycle shifts against each cycle's low-RH baseline (`|R - R_low| / |R_low|`) and interpolates adsorption and desorption branches onto a uniform RH grid to quantify maximum relative hysteresis (%).

## Requirements
- Python 3.9 or newer
- `numpy`
- `pandas`
- `matplotlib`
- `scipy`

## Usage
1. Open the Jupyter Notebook (`.ipynb`) in VS Code or JupyterLab.
2. In **Stage 1**, set `file_path` to your raw CSV measurement log and adjust `MIN_CYCLE`, `MAX_CYCLE`, or filter window parameters if needed.
3. Run **Stage 1** sequentially for all devices, then run **Stage 2** (for moisture-enabled generators) or **Stage 3** (for resistive humidity sensors).

> **Note:** Many scripts across all three stages contain user-defined parameters at the top of each cell—including smoothing window lengths (`median_window`, `sg_window_length`), steady-state equilibration delays and tolerances (`IGNORE_HIGH_MINUTES`, `IGNORE_LOW_MINUTES`, `RH_TOLERANCE`), reference cycle selections (`reference_cycle`, `REFERENCE_CYCLES`), and control-limit thresholds (`MIN_CONSECUTIVE_OUTSIDE`). Because noise levels, response kinetics, and cycling stability vary across samples, these parameters are not strictly plug-and-play and may require optimization or modification depending on the specific characteristics of each device.
