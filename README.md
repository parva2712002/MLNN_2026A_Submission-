# MLNN Assignment 2026A: final deliverable

* `MLNN_final.ipynb` (executed, with figures) and `MLNN_final.html` (same, for reading without Jupyter).
* `REVIEW.md`: the review of the earlier notebooks and what was changed.
* `final_output/`: cleaned data, tables (CSV), figures, final models (`final_models.joblib`), selected hyper-parameters and thresholds (`final_model_card.json`).
* `requirements.txt`: library versions used.

The earlier notebooks (`MLNN_cleaning_EDA`, `MLNN_models_validation`, `MLNN_tuning_leakage`, `MLNN_model_comparison`) are superseded by the final notebook and can be ignored.

## How to run
1. Put `MLNN_assignment_data_2026A.xlsx` next to the notebook (or in `./data`).
2. `pip install -r requirements.txt` (plus `jupyter`).
3. Run all cells. First run: about 30-40 minutes on one core (set `N_JOBS` to use more cores); results are cached in `final_output/cache/<signature>/`
   (signature = hash of data + configuration), so re-runs take about one minute and interrupted runs resume. Changing the data or `CONFIG` creates a new cache automatically.
