# Lifestyle factors and gut microbiome diversity in the American Gut Project: a demographic moderation analysis

This repository contains the code, processed data, and results for a bachelor's thesis in Data Science and Society. The central question is which lifestyle factors predict Shannon alpha diversity in the American Gut Project (AGP), and whether those predictive relationships differ across demographic subgroups defined by age, BMI, sex, and country of residence. The novel contribution is the demographic moderation analysis, not global prediction in isolation.

## Data

The raw data comes from the American Gut Project (McDonald et al., 2018). The processed cohort included here covers 5,637 adult samples from the United States and United Kingdom, excluding participants with self-reported IBD or diabetes. Outliers with Shannon diversity below 1.0 were removed during QC. The `subset_healthy` flag was deliberately not applied because doing so collapses BMI and antibiotic history variation that the analysis depends on.

Three modelling-ready artefacts live in `data/processed/`:

- `feature_matrix.csv` holds the 19 predictors (13 ordinal frequency variables, 4 diet one-hot dummies, age, BMI).
- `target.csv` holds Shannon alpha diversity per sample.
- `stratification.csv` holds the demographic labels (age group, BMI group, sex, country) used to define subgroups. These are kept out of the feature matrix to avoid leakage when the demographic subgroup is itself the moderator being tested.

The raw AGP files are not included in this repo. They are publicly available from the AGP project website.

## Methods

A `RandomForestRegressor` (500 trees, `max_features='sqrt'`, `min_samples_leaf=5`) is fit to the global cohort and then refit on nine demographic subgroups. A single 80/20 train/test split stratified by age group is applied consistently across all ten models so that performance and importance values are comparable. Feature importance uses permutation importance on the test set rather than mean decrease in impurity, since MDI is biased toward high-cardinality continuous features like BMI and age.

Global test R² is 0.044, which is consistent with the ceiling reported in the literature for survey-based microbiome prediction. The interesting signal is in the subgroup contrasts, not the absolute R².

## Repository structure

```
thesis-agp-shannon/
├── notebooks/
│   ├── 01_data_loading_final.ipynb     cleaning and TSS normalization
│   ├── 03_cohort_and_features.ipynb    cohort filtering and feature engineering
│   └── 04_random_forest.ipynb          modelling, permutation importance, subgroup comparison
├── data/
│   ├── processed/                      cohort-ready CSVs used directly by notebook 04
│   └── interim/                        intermediate outputs from earlier pipeline stages
├── results/                            final model performance and importance tables
├── reports/figures/                    plots produced during analysis
├── requirements.txt
└── README.md
```

The exploratory data analysis notebook is not included. It informed feature selection but is not part of the reproducible pipeline.

The contents of `data/interim/` and `reports/figures/` are tracked for transparency, not as part of the strict reproducibility path. Some figures explore directions (such as SHAP and clustering analyses) that did not make it into the final thesis. Running notebooks 01, 03, and 04 against fresh AGP data will regenerate the files in `data/processed/` and `results/`.

## Reproducing the analysis

```bash
git clone https://github.com/<your-username>/thesis-agp-shannon.git
cd thesis-agp-shannon
python -m venv .venv
source .venv/bin/activate          # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

To reproduce from raw data, download the AGP files separately, then run notebooks 01 and 03 to regenerate the processed CSVs. To reproduce only the modelling, run notebook 04 directly against the CSVs already in `data/processed/`.

## Reference

McDonald, D., Hyde, E., Debelius, J. W., et al. (2018). American Gut: an open platform for citizen science microbiome research. *mSystems*, 3(3).
