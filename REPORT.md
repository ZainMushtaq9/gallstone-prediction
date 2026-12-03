# Gallstone Prediction — Report

This repository holds two gallstone-prediction analyses, kept separate: the
corrected UCI tabular analysis (repo root) and the NHANES external-validation
manuscript work (the `nhanes/` folder).

## Part 1 — Corrected UCI tabular analysis (repo root)

### The correction

The original analysis had the labels backwards. The UCI file stores
**0 = gallstone present (161 patients), 1 = absent (158 patients)**. This
notebook recodes the labels correctly, splits first on the stored labels, then
recodes — so no information leaks from the test set.

### Method

- Tabular models only (no imaging model).
- Model selection on cross-validation only; the test set is touched once.
- Calibration chosen by cross-fitted Brier score.

### Verified results (UCI, 319 patients)

| Model | Test accuracy | Test AUROC | Test Brier | ECE |
| --- | --- | --- | --- | --- |
| Calibrated winner | 0.8594 | 0.9072 | 0.1328 | 0.1647 |
| TabICL (post-hoc re-run) | 0.875 | 0.915 | — | — |

Full cross-validation results, confusion matrices, and calibration curves are
in `supplementary/` (`gallstone_cv_results.json`, `gallstone_results.json`,
`CORRECTION_NOTE.txt`, `old_vs_new_table.txt`, confusion and curve figures).

### Files (Part 1)

- `final_Gallstone.ipynb` — the full corrected notebook (24 cells).
- `final_Gallstone.csv` — de-identified tabular data (319 rows, no names or
  identifiers).

### How to run (Part 1)

Open `final_Gallstone.ipynb` in Google Colab. Cell 1 explains the setup; the
data file is loaded from the same folder.

## Part 2 — NHANES external-validation manuscript (`nhanes/` folder)

### What it is

A separate, larger study: gallstone prediction from NHANES III tabular data
with external validation on NHANES 2017–2018. Supervisor: Sana Iftikhar.
Status: unpublished manuscript (November 2026).

### Data and method

- NHANES III analysis sample: **14,247** rows (train 10,252 / test 2,563,
  seed 42). NHANES 2017–2018: 12,943 rows (external validation).
- Leakage-free pipeline: split before preprocessing; imputation and scaling
  inside pipelines fitted on train folds only; thresholds chosen from train
  out-of-fold predictions only. Model selection on train cross-validation;
  the test set was evaluated once for the winner.
- Winner: stacking ensemble.

### Verified results (NHANES)

| Measure | Value |
| --- | --- |
| Stacking test AUROC (NHANES III) | 0.7600 (95% CI 0.7295–0.7927) |
| Stacking test Brier | 0.0760 |
| Headline operating point (sensitivity constrained to 40%): accuracy | 0.8338 |
| Headline operating point: sensitivity | 0.3739 |
| Headline operating point: F1 | 0.2876 |
| External validation AUROC (NHANES 2017–2018) | 0.7071 (95% CI 0.6937–0.7209) |

### Honest limitations

- Accuracy looks high only because most patients do not have gallstones; the
  honest measures are AUROC (0.7600 internal, 0.7071 external) and sensitivity
  (0.374 at the headline threshold). 90%+ accuracy with real sensitivity is
  not reachable on this data.
- At a 0.5 threshold the model almost never predicts gallstones (sensitivity
  0.009); the headline threshold is chosen to hold sensitivity near 40%.

### Files (Part 2, `nhanes/` folder)

- `Gallstone_NHANES_Final.ipynb` — main analysis notebook.
- `Gallstone_NHANES_R2_Parameters.ipynb`, `Gallstone_NHANES_R3_Accuracy.ipynb`,
  `Gallstone_NHANES_R4_Tuning.ipynb`,
  `Gallstone_NHANES_Step10_Ensemble_Validation.ipynb`,
  `Gallstone_NHANES_Stretch.ipynb` — parameter, accuracy, tuning, ensemble,
  and stretch-analysis notebooks.
- `nhanes3_analysis_sample.csv` (14,247 rows) and
  `nhanes17_analysis_sample.csv` (12,943 rows) — the analysis samples.
- `nhanes3_results.json`, `nhanes17_results.json`, `step12_results.json` —
  the verified result files behind the numbers above.

Note on re-running the NHANES notebooks: they ship with saved outputs. Two
intermediate files they load (`nhanes3_bp.csv`, `nhanes3_extra.csv`) are not
in this repository, so a full from-scratch re-run needs those files first.
