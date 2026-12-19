# Avalanche danger level prediction in the Swiss Alps

Machine Learning project, ESILV A4, course of Nédra Mellouli.
Group 8: Esteban Frappier, Mathias Goy, Loan Lu-chi-vang, Reyane Maki Omar.

GitHub repository: https://github.com/MathiasGoy/Group_08_DS_Project

Research question: do the stability indices of the snow cover model SNOWPACK improve the prediction of the avalanche danger level published by the SLF?

Data: RF1 data set of Pérez-Guillén et al. (2022), *Data-driven automated predictions of the avalanche danger level for dry-snow conditions in Switzerland*, Nat. Hazards Earth Syst. Sci., 22, 2031-2056. One row is one IMIS station on one day, 292,837 rows, winters 1997/98 to 2019/20. The data are not included in the archive (see `data/README.md`).

## Structure

```
requirements.txt
config.json                 seed, folders, file names, SHA-256 of the data file
notebooks/
  00_setup.ipynb            folders, check of the data file, requirements
  01_data_cleaning.ipynb    M1: cleaning, coded values, groups of variables
  02_protocol_baselines.ipynb  M2: grouped cross-validation, metrics, baselines
  03_models_ablation.ipynb  M3: tuning, ablation, importance, ensembles, test
  04_ordinal_uncertainty_errors.ipynb  M4: Frank and Hall, bootstrap, errors
outputs/                    tables and figures produced by the notebooks
report/Report_Group_08.pdf
ai_governance/
  CONTRIBUTIONS.md
  PROMPT_LOG.md
  AI_AUDIT.md
```

## How to run

1. Put the project folder in Google Drive at `MyDrive/ML_Project` (or run locally from the project folder).
2. Put `data_rf1_forecast.csv` and the two tables of the article in `data/`.
3. Run the notebooks in order. Notebook 00 checks the file with its SHA-256 and writes `config.json`.

Run times in Colab: 01 about 2 minutes, 02 about 3 minutes, 03 about 40 minutes, 04 about 10 minutes.

## Protocol in short

- The test set is the one of the authors (winters 2018/19 and 2019/20). It is used once, at the end of notebook 03.
- Cross-validation on the 21 training winters, folds grouped by winter season. Every learned step (imputation, scaling, model) is inside a scikit-learn `Pipeline`.
- `elevation_th` is removed (it comes from the bulletin, so it leaks the target). The level of the previous day is only used by the persistence baseline.
- Main criteria: F2 on the detection of high danger (level 4 or more) and mean absolute error on the levels.
