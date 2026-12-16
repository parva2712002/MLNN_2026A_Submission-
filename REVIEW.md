# Review of the four earlier notebooks (and what the final notebook changes)

Scope: `MLNN_cleaning_EDA`, `MLNN_models_validation`, `MLNN_tuning_leakage`, `MLNN_model_comparison`.
Method: claims were checked against the saved result files (`all_runs.csv`, OOF predictions, tuning caches), not just re-read.
Severity: **C** = conclusion not supported / wrong, **M** = methodological weakness, **R** = reproducibility, **OK** = verified fine.

## C. Conclusions that were not supported

| ID | Earlier statement | Evidence | Status |
|---|---|---|---|
| C1 | "Model ranking is the same under all three split ratios" (models_validation) | False. 60/40: RF > XGBoost > LR; 70/30 and 80/20: XGBoost > RF > LR. All gaps are within the standard error | Corrected: final Study A reports and tests the ranking per ratio |
| C2 | "80/20 chosen because the ensembles score best there" | 80/20 minus 60/40 = +0.006 (RF, p = 0.36), +0.009 (XGBoost, p = 0.24), -0.001 (LR): not significant | Corrected: ratio effect tested; choice justified on practical grounds |
| C3 | "Logistic regression is best; ensembles may be slightly worse" (comparison) | Based on one split (seed 42, which ranks 8th-9th of 10 among splits). The 10-split study had XGBoost best in 6/10 seeds at 80/20 (LR 1/10). The notebooks contradicted each other | Resolved by repeated nested CV on all 768 patients: LR 0.836, XGBoost 0.834, RF 0.832 ROC-AUC, no pairwise difference significant (smallest corrected p = 0.62) |
| C4 | "All models over-predict risk; logistic regression is best calibrated" | Caused by class weights: mean predicted risk 0.45 for every model vs prevalence 0.35. Unweighted: mean risk 0.347, Brier about 0.01 lower for all, AUC unchanged. The comparison was confounded | Corrected: no class weights in the final notebook; probabilities now centred on prevalence |
| C5 | "No evidence tuning over-fitted (nested optimism <= 0)" | Compared inner 3-fold (about 328 training rows) with outer 5-fold (about 491), so the sign is uninterpretable | Corrected: same-procedure comparison, worded as "no large optimism", plus repeated peeking experiment |
| C6 | "Averaging models would not help" (stated without a test) | Not tested | Tested fold by fold with the corrected t-test in the final notebook |
| C7 | Peeking inflates AUC by +0.027 (RF) / +0.010 (XGBoost) | Single mock split: noisy. Repeated over 8 splits the typical inflation is about +0.007 | Corrected |

## M. Methodological weaknesses

| ID | Weakness | Status |
|---|---|---|
| M1 | The locked test set was consulted several times (tuning notebook, post-hoc variant, comparison notebook) and the selection rule was changed afterwards | Not repeatable with these data (no virgin data exist). Final notebook relies on nested CV and 24 hold-out splits instead; stated as a limitation |
| M2 | Classic 1-SE rule on absolute scores collapsed to the grid corner (RF leaf 24 at the edge; XGBoost under-trained, log-loss 0.534 vs 0.473) | Paired-difference rule used; classic rule still reported |
| M3 | `scale_pos_weight` / class weights derived from all training labels (tiny leak in inner CV); different tuning budgets in each notebook | No class weights; one tuning procedure everywhere |
| M4 | Pooled OOF bootstrap treated 614 predictions as independent; thresholds chosen on the data they were scored on | Corrected resampled t-test on per-fold scores; thresholds chosen inside each outer fold |
| M5 | Final diagnostics on a single hard split | Diagnostics use OOF predictions for all 768 patients x 3 repeats |
| M6 | Skewed-column list hard-coded from EDA on all rows | A transformer learns it per training fold |
| M7 | EDA/tests use all rows (including later test rows) | Descriptive only; stated; no modelling decision depends on it |
| M8 | Cross-notebook comparisons mixed different tuning budgets | Single procedure |

## R. Reproducibility

| ID | Problem | Status |
|---|---|---|
| R1 | Four notebooks chained through files; notebook 1's 70/15/15 outputs unused | One notebook, raw file in, everything out |
| R2 | Caches keyed by parameters only (stale-result risk) | Cache folder named by hash of data + full config |
| R3 | Hard-coded `/mnt/...` paths | Relative paths with clear error |
| R4 | Versions not recorded | Printed in notebook; `requirements.txt` written |
| R5 | Interpretation numbers hard-coded | Generated from results |

## OK (verified)

* Refitting a model gives identical predictions; cached OOF predictions equal a fresh recomputation (re-checked in the final notebook's integrity table).
* Splits are stratified and train/test rows are disjoint; exact duplicates removed before splitting.
* All preprocessing is inside pipelines; no preprocessing is fitted on held-out rows.
* Cleaning decisions (parsing, placeholders, target mapping, impossible-value rules) are row-wise rules and cannot leak.

## Cannot be fixed with this dataset (stated in the notebook)

n = 768 means differences below about 0.01-0.02 AUC are not resolvable; no external validation set; the data's origin (Pima-type adult women) and the meaning of zero insulin / skin thickness are assumptions from outside the file; no neural network is included.
