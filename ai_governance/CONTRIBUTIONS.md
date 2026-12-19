# CONTRIBUTIONS.md

Group: Esteban Frappier, Mathias Goy, Loan Lu-chi-vang, Reyane Maki Omar

Each member presents his module at the oral (3 minutes) and must be able to explain every function and hyperparameter of its notebook.

| Module | Notebook | Owner | Main design choices made by the owner |
|---|---|---|---|
| M1 - Data cleaning | `01_data_cleaning.ipynb` | Mathias Goy | Removal of `elevation_th`, which is published with the danger level, and of `sector_id` as a feature. Definition of the season used as group of the cross-validation. Two treatments of the value 6, absence of weak layer or censored value, each with an indicator. No learned step in the notebook, the median is learned in the folds. |
| M2 - Protocol and baselines | `02_protocol_baselines.ipynb` | Esteban Frappier | 5-fold winter GroupKFold with a consecutive-block check, Pipeline preprocessing fit only on training folds, persistence fallback on `y[tr]`, previous-day level kept out of features, and a single test evaluation. |
| M3 - Models, ablation, ensembles | `03_models_ablation.ipynb` | Loan Lu-chi-vang | Checked the one-standard-error rule against `tuning_results.csv` and `models_cv.csv`, and that the inner folds of the stacking are grouped by winter. Compared the importance by mechanism with the hypothesis written before. Added the test-set F2 of the ablation to the report. (Criteria, grouping by mechanism and stacking folds: Mathias.) |
| M4 - Ordinal model, uncertainty, errors | `04_ordinal_uncertainty_errors.ipynb` | Reyane Maki Omar | Frank and Hall ordinal model, compared with multiclass boosting on the same rows, settings and folds. Bootstrap on whole days, paired differences, no interval for the macro F1. Error analysis by month, elevation and region, and robustness winter by winter. |
| Report | `report/Report_Group_08.pdf` | All | Sections 1 and 3 and section 8 by Mathias Goy, sections 2 and 5 and the first part of section 6 by Loan Lu-chi-vang, section 4 by Esteban Frappier, the end of section 6 and section 7 by Reyane Maki Omar. Final assembly by Mathias Goy. |

## Choices made by the group (human design)

- Topic and research question (stability indices of SNOWPACK), link with the major in modelling and numerical mechanics.
- Season as group of the cross-validation, with the months from January to August given the year minus one (Mathias).
- Removal of `elevation_th` (leakage) and of `sector_id` as a feature (encoding out of fold by winter needed) (Mathias).
- Two treatments of the coded values: absence of weak layer (missing value with indicator, median learned in the fold) and censored value (kept, with indicator) (Mathias).
- Levels 4 and 5 kept separate as classes.
- Persistence only as a baseline, with the majority class of the training fold when the previous day is missing.
- Criteria for the final model: F2 on level 4 or more and mean absolute error (Mathias).
- Grouping of the variables by mechanism of release and permutation by group (Mathias).
- Out-of-fold predictions with inner folds grouped by season for the stacking (Mathias).
- Frank and Hall as model outside the course.

## Role of the AI

The AI (Claude) produced the code of the notebooks and a first draft of the report from these choices. Every use is declared in `PROMPT_LOG.md`, and the errors we caught are in `AI_AUDIT.md`.
