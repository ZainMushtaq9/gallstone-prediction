# Gallstone Prediction — Report

## 1. Title

Gallstone Prediction — a corrected UCI tabular analysis (repo root) and an
NHANES external-validation manuscript study (the `nhanes/` folder), kept
separate. Supervisor for the NHANES study: Sana Iftikhar. Status: the NHANES
work is an unpublished manuscript (November 2026); the UCI analysis is a
corrected re-analysis of a 319-patient file.

## 2. Abstract

This repository holds two gallstone-prediction analyses. Part 1 corrects a
label error in the UCI gallstone file: the stored labels were backwards
(0 = gallstone present, 161 patients; 1 = absent, 158 patients). The
corrected notebook recodes the labels, splits first on the stored labels and
then recodes, so no information leaks from the test set. The calibrated
winner scores test accuracy 0.8594, AUROC 0.9072, Brier 0.1328 and ECE
0.1647 on 319 patients; a post-hoc TabICL re-run scores 0.875 / 0.915.
Part 2 is a separate, larger study: gallstone prediction from NHANES III
tabular data (modeling population 12,815) with external validation on
NHANES 2017–2018 (12,943 rows). A leakage-free stacking ensemble scores
test AUROC 0.7600 and Brier 0.0760 internally, and AUROC 0.7071 externally.
Accuracy looks high only because most patients do not have gallstones; the
honest measures are AUROC and sensitivity (0.374 at the headline threshold).
90%+ accuracy with real sensitivity is not reachable on this data.

## 3. Gap

Part 1 — the gap was a wrong label, not a weak model. The original analysis
had the UCI labels backwards, so every result it reported was trained and
evaluated against inverted ground truth. What was missing was a correction
that fixes the labels without leaking the fix into the evaluation: split
first on the stored labels, then recode. Part 2 — the gap was generalisation.
The UCI analysis is 319 patients from one file, so no result from it can
claim to travel. What was missing was a large-population model with a
genuinely external test: train on NHANES III (1988–1994, gallbladder
ultrasound outcome), validate on the later NHANES 2017–2018 cohort, with a
leakage-free protocol throughout.

## 4. Innovation

Part 1: the innovation is the correction protocol itself — split before
recode, so the test set is never touched by the label fix; model selection
on cross-validation only, with the test set touched once; and calibration
chosen by cross-fitted Brier score rather than by accuracy. The correction
package (old-vs-new table, `CORRECTION_NOTE.txt`, confusion and calibration
figures) makes the before/after auditable instead of asserted. Part 2: the
innovation is the validation design, not a new algorithm — a stacking
ensemble trained under a leakage-free pipeline (split before preprocessing;
imputation and scaling inside pipelines fitted on train folds only;
thresholds chosen from train out-of-fold predictions only), model selection
on train cross-validation, the test set evaluated once for the winner, and a
sensitivity-constrained operating point (near 40%) chosen because at a 0.5
threshold the model almost never predicts gallstones (sensitivity 0.009).

## 5. Methodology

Part 1 (UCI, `final_Gallstone.ipynb`, 24 cells): tabular models only (no
imaging model). Cell 1 sets up, loads and recodes (split first on the stored
labels, then recode). Cell 2 runs stratified 5-fold cross-validation, with
selection on CV only and the test set untouched. Cell 3 evaluates once on
the 64-patient test set, after CV winner selection. Cell 4 is a post-hoc
TabICL comparison only — it does not change the CV winner. The final cell
writes the correction package (old-vs-new table, `CORRECTION_NOTE.txt`,
confusion PNGs).

Part 2 (NHANES, `Gallstone_NHANES_Final.ipynb` plus the R2/R3/R4,
ensemble-validation and stretch notebooks): leakage-free pipeline — split
before preprocessing; imputation and scaling inside pipelines fitted on
train folds only; thresholds chosen from train out-of-fold predictions only.
Model selection on train cross-validation; the test set was evaluated once
for the winner. Winner: stacking ensemble. TabPFN v2 and RealMLP were
skipped for documented environment reasons (TabPFN needs a PriorLabs
license acceptance + API key; RealMLP needs Python >= 3.9, < 3.12, the
environment is Python 3.12.3); the CDC total-nutrient file was not found
after multiple URL attempts, so HAN food-frequency items were used as diet
proxies; no leisure-activity items exist in the local NHANES III files.

## 6. Dataset

Part 1 (UCI): de-identified tabular data, 319 rows, no names or identifiers
(`final_Gallstone.csv`). Stored labels: 0 = gallstone present (161
patients), 1 = absent (158 patients). No rows dropped in cleaning; total
missing values and duplicate rows are reported in the notebook.

Part 2 (NHANES): the NHANES III analysis-sample file holds 14,247 examined
adults (20–74 years) with a definitive gallbladder-ultrasound finding
(`GUPFDX1R`). The primary modeling population is a subset of these rows
(defined in Step 10 of the notebook): 12,815 patients — train 10,252 /
test 2,563, seed 42. External validation uses the NHANES 2017–2018
analysis sample: 12,943 rows. Features: 36 core features (78 in the R3 set,
114 wide), from labs, examination and questionnaire items; LDL cholesterol
was excluded from the core model (58% missing — fasting subsample only;
imputing a majority-missing variable would fabricate most of its values).

## 7. Results

Part 1 — verified results (UCI, 319 patients):

| Model | Test accuracy | Test AUROC | Test Brier | ECE |
| --- | --- | --- | --- | --- |
| Calibrated winner | 0.8594 | 0.9072 | 0.1328 | 0.1647 |
| TabICL (post-hoc re-run) | 0.875 | 0.915 | — | — |

Full cross-validation results, confusion matrices, and calibration curves are
in `supplementary/` (`gallstone_cv_results.json`, `gallstone_results.json`,
`CORRECTION_NOTE.txt`, `old_vs_new_table.txt`, confusion and curve figures).

Part 2 — verified results (NHANES):

| Measure | Value |
| --- | --- |
| Stacking test AUROC (NHANES III) | 0.7600 (95% CI 0.7295–0.7927) |
| Stacking test Brier | 0.0760 |
| Headline operating point (sensitivity constrained to 40%): accuracy | 0.8338 |
| Headline operating point: sensitivity | 0.3739 |
| Headline operating point: F1 | 0.2876 |
| External validation AUROC (NHANES 2017–2018) | 0.7071 (95% CI 0.6937–0.7209) |

## 8. Validation

Part 1: model selection on cross-validation only; the test set (64
patients) is touched once, after the CV winner is chosen; calibration is
chosen by cross-fitted Brier score. The train/test gap is not the story
here — the label correction is: the same protocol run on the inverted
labels gives different results, and the correction package
(`old_vs_new_table.txt`, `CORRECTION_NOTE.txt`) documents the change. No
over/underfit verdict is stated beyond the reported numbers, because the
analysis is a correction of a 319-patient file, not a model bake-off.

Part 2: repeated cross-validation on train only (e.g. ensemble wide CV
AUROC 0.7587 ± 0.0148; logistic regression tuned-C wide CV AUROC 0.7539 ±
0.0155), thresholds from train out-of-fold predictions only, test evaluated
once for the winner (AUROC 0.7600), then external validation on NHANES
2017–2018 (AUROC 0.7071). The internal-to-external drop (0.7600 → 0.7071)
is the honest generalisation gap and is reported, not hidden. The headline
accuracy (0.8338) is reported only at its stated operating point
(sensitivity constrained to 40%); at a 0.5 threshold the model almost never
predicts gallstones (sensitivity 0.009), which is why accuracy alone is
never quoted without sensitivity.

## 9. Final prediction demo

There is no standalone prediction-demo cell in either analysis, so none is
claimed. The prediction evidence is the test-once evaluation itself. Part 1:
Cell 3 of `final_Gallstone.ipynb` evaluates the CV winner once on the
64-patient test set (calibrated winner: accuracy 0.8594, AUROC 0.9072).
Part 2: the stacking ensemble is evaluated once on the NHANES III test set
(2,563 patients: AUROC 0.7600, Brier 0.0760) and then on the NHANES
2017–2018 external cohort (AUROC 0.7071). Those single-pass evaluations,
not a cherry-picked demo sample, are the prediction demonstration.

## 10. Future plan

The NHANES work is an unpublished manuscript (November 2026); completing
and submitting it is the stated next step for Part 2. The limitations in
Section 8 point to the work after that: sensitivity is the binding
constraint (0.374 at the headline threshold; 0.009 at 0.5), so improving
sensitivity at acceptable accuracy matters more than any further accuracy
gain; and the external gap (0.7600 → 0.7071) argues for validation on
additional cohorts before any clinical claim. For Part 1, the correction
stands as documented; no further modeling on the 319-patient file is
planned — it is a corrected baseline, and the NHANES study is the larger
follow-up. Nothing in this section is a promised result.

## 11. References

- Part 1: `final_Gallstone.ipynb` (24 cells), `final_Gallstone.csv` (319
  rows), `supplementary/` — `gallstone_cv_results.json`,
  `gallstone_results.json`, `CORRECTION_NOTE.txt`, `old_vs_new_table.txt`,
  confusion and calibration-curve figures. Data source: the UCI gallstone
  file, stored labels 0 = present / 1 = absent.
- Part 2: `Gallstone_NHANES_Final.ipynb` (main analysis notebook),
  `Gallstone_NHANES_R2_Parameters.ipynb`,
  `Gallstone_NHANES_R3_Accuracy.ipynb`, `Gallstone_NHANES_R4_Tuning.ipynb`,
  `Gallstone_NHANES_Step10_Ensemble_Validation.ipynb`,
  `Gallstone_NHANES_Stretch.ipynb`; `nhanes3_analysis_sample.csv`
  (14,247 rows), `nhanes17_analysis_sample.csv` (12,943 rows);
  `nhanes3_results.json`, `nhanes17_results.json`, `step12_results.json`,
  `step15_external_validation.json` — the verified result files behind the
  numbers in Section 7. Data source: NHANES III (1988–1994) and NHANES
  2017–2018, gallbladder-ultrasound outcome (`GUPFDX1R`, CDC exam codebook).

## 12. Reproducibility

Part 1: open `final_Gallstone.ipynb` in Google Colab. Cell 1 explains the
setup; the data file (`final_Gallstone.csv`) is loaded from the same folder.
The notebook is 24 cells (14 code); the correction package it writes
(`CORRECTION_NOTE.txt`, `old_vs_new_table.txt`, confusion PNGs) is in
`supplementary/`.

Part 2: the notebooks ship with saved outputs. `nhanes3_results.json`,
`nhanes17_results.json` and `step12_results.json` hold the verified numbers
behind Section 7. Note on re-running the NHANES notebooks: two intermediate
files they load (`nhanes3_bp.csv`, `nhanes3_extra.csv`) are not in this
repository, so a full from-scratch re-run needs those files first. The
protocol (split before preprocessing; imputation/scaling inside pipelines
fitted on train folds only; thresholds from train out-of-fold predictions
only; seed 42; test evaluated once) is stated in Section 5 and in
`step12_results.json`.
