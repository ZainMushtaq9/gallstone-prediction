# Gallstone Prediction — Corrected Tabular Models

Gallstone prediction from de-identified tabular clinical data (UCI gallstone
dataset: 319 patients).

## The correction

The original analysis had the labels backwards. The UCI file stores
**0 = gallstone present (161 patients), 1 = absent (158 patients)**. This
notebook recodes the labels correctly, splits first on the stored labels,
then recodes — so no information leaks from the test set.

## Method

- Tabular models only (no imaging model).
- Model selection on cross-validation only; the test set is touched once.
- Calibration chosen by cross-fitted Brier score.

## Verified results (corrected)

- Calibrated winner: test accuracy **0.8594**, test AUROC **0.9072**,
  test Brier 0.1328, ECE 0.1647.
- TabICL (post-hoc re-run): test accuracy 0.875, test AUROC 0.915.
- Full cross-validation results, confusion matrices and calibration curves
  are in `supplementary/`.

## Files

- `final_Gallstone.ipynb` — the full corrected notebook (24 cells).
- `final_Gallstone.csv` — de-identified tabular data (319 rows, no names or
  identifiers).
- `supplementary/` — result JSONs, correction note, figures.

## How to run

Open the notebook in Google Colab. Cell 1 explains the setup; the data file
is loaded from the same folder.

## Note

The accompanying manuscript is listed on the author's Google Scholar profile
as an unpublished manuscript (November 2026). This repository shares the code
and data only.
