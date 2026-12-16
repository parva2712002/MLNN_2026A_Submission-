MLNN DIABETES PROJECT — FINAL NOTEBOOK

Main file: MLNN_diabetes_complete_analysis.ipynb
Original input required: MLNN_assignment_data_2026A.xlsx

The notebook preserves the original 15-cell cleaning/EDA work and adds:
- reproducible modelling setup and environment reporting
- Random Forest and XGBoost pipelines with median imputation inside CV
- randomized hyperparameter search (5 candidates, 3-fold stratified CV)
- 80/20 and 70/30 stratified holdout evaluations
- accuracy, balanced accuracy, precision, recall, specificity, F1, ROC-AUC,
  average precision (PR-AUC), MCC, Brier score and confusion matrices
- ROC and precision-recall curves; confusion-matrix visualisations
- permutation importance for both models and split ratios
- Excel export of metrics, parameters, confusion matrices, importance and environment
- limitations and critical interpretation, including overlapping test sets

HOW TO RUN
1. Put MLNN_diabetes_complete_analysis.ipynb and MLNN_assignment_data_2026A.xlsx
   in the same directory.
2. Install packages from requirements.txt.
3. Open the notebook and choose Kernel > Restart & Run All.
4. Modelling/tuning may take several minutes because randomized CV fits multiple
   models. The notebook saves its results workbook under diabetes_eda_outputs/.

AUDIT STATUS
All code cells passed a Python syntax parse. A full automated execution attempt
was started but exceeded the available execution time, so this package does not
claim that a complete clean-kernel run has been verified. Please run all cells
in your local Jupyter environment. The earlier saved comparison workbook/report
are retained as reference outputs, not as proof that this expanded notebook has
been fully executed.

METHODOLOGY NOTES
- The two holdout test sets overlap (80/20 is contained in 70/30 for seed 42).
  They are not independent replications.
- Five randomized candidates per model is a modest exploratory search.
- Threshold 0.50 is fixed for comparison, not clinically optimised.
- Brier score alone does not prove calibration.
- Permutation importance is predictive/model-dependent, not causal.
- This is coursework analysis, not a diagnostic tool.
