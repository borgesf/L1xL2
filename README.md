# L1_vs_L2_depth_correction

A minimal, reproducible MATLAB demo that illustrates the difference between an **L2 (least-squares / mean)** global shift and an **L1 (least-absolute / median)** global shift when correcting seismic-predicted horizon depths with well measurements.

---

## What this repo contains

- `L1xL2.m` — single, self-contained MATLAB script (copy/paste ready).  
  The script creates a synthetic true depth surface, generates a seismic-derived estimate, samples wells, injects measurement noise + a small fraction of large outliers, computes residuals, computes/apply L2 and L1 global shifts, and produces comparison figures and metrics.

---

## Requirements

- MATLAB R2022a or later (uses `clim`).  
- No special toolboxes required (the script uses base MATLAB functions).  
- Optional: change `rng(...)` seed for different realizations.

---

## How to run

1. Download or copy `L1xL2.m` into a folder.  
2. Open MATLAB and set the folder as the current folder.  
3. Run the script:
```matlab
>> L1xL2
```
4. Outputs:
   - Console printout with summary statistics (mean, median, std, MAE, RMSE).  
   - A PNG figure `L1_vs_L2_plot.png` saved in the current folder (maps + histogram + metrics).

---

## Main script parameters (easy to edit)

Open the script and modify these variables near the top:

- `Nwells` — number of well samples (default: `20`).  
- `measurement_noise_std` — standard deviation of typical well noise (meters, default: `5`).  
- `outlier_fraction` — fraction of wells that receive large errors, from `0` to `1` (default: `0.1`). The count is rounded to the nearest whole well; `0` injects no outliers.  
- `noise_amplitude` — amplitude of small perturbation added to seismic estimate (meters, default: `0.8`).  
- `rng(0)` — random seed for reproducibility (change or remove to get other random draws).

---

## What the script shows / Interpretation guidance

- The script computes two single-number corrections:
  - **L2 shift** = mean(residuals) — minimizes sum of squares (RMSE).  
  - **L1 shift** = median(residuals) — minimizes sum of absolute residuals (MAE).
- Use the printed metrics and the histogram to see that:
  - When you have a few large outliers, **L2** will move toward those outliers (smaller RMSE but larger sensitivity).
  - **L1** remains closer to the central cluster (smaller MAE, more robust).
- The demonstration is intentionally simple (global single-number shifts) so the effect is isolated and easy to explain. The metrics are measured at the same wells used to estimate the shifts. They do not demonstrate accuracy at unseen locations. The synthetic seismic estimate has no imposed global bias, and the injected outlier offsets have a positive mean.

---

## Validation and AI-assisted correction (26 December 2026)

The zero-outlier control and numerical calculations were checked in an isolated copy using MATLAB Online R2026b Update 2. The original and corrected default 10% runs returned identical numerical arrays and metrics. The test also checked zero and full contamination, rounding and invalid fractions, and the analytic L1/L2 loss example.

For the default synthetic realization, the truth-grid RMSE (10,201 cells) was 0.793 m before correction, 1.448 m after the L1 shift, and 5.136 m after the L2 shift. There is no imposed global seismic bias in this example. Optimizing the fit at noisy wells does not necessarily improve agreement with the synthetic true surface. The sampled wells lie on that surface, so this is not a strictly held-out validation and does not establish out-of-sample accuracy.

The numerical checks passed; the graphical/export test did not complete and is not validated. The correction and automated checks were AI-assisted using OpenAI ChatGPT (exact model version unavailable). Filipe Borges has not manually validated this correction.

---

## License
MIT — feel free to adapt and reuse the script in your tutorials or blog.

---

## Contact / reproducibility note
If you want the notebook version (Python + Jupyter) or an extended demo with cross-validation or spatial kriging, open an issue or message me — I can provide a converted notebook that reproduces the same figures.

