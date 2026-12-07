# Predicting Resolution Times of Public-Space Reports in Amsterdam

The project examines to what extent tree-based models (Random Forest and XGBoost) can predict the resolution time of public-space reports in Amsterdam from information available at intake. Both models are compared with historical category-median baselines using expanding-window temporal cross-validation and an independent test set (reports filed between November 2025 and April 2026). The project also covers predictor importance (TreeSHAP, permutation importance and SOFI) and geographical variation in prediction errors.

This repository contains code only. Data, trained models, results and figures are not included; they are created when the notebooks are run.

## Data

The analyses use the (MORA) dataset of the Municipality of Amsterdam, which is published through the municipal API. Because the API was incomplete at the time of data collection (due to ongoing technical work), the municipal data team, responsible for populating the API, provided a bulk data extract as an alternative to API access (27 July 2026). The data are not included in this repository.

Place the extract at:

```
data/raw/New_Notebook_2026_07_27_16_03_51.csv
```

Planning-area (GGW) boundaries are downloaded from the municipal geographical API when notebooks 08, 09 and 12 are run.

## Repository structure

```
notebooks/      Jupyter notebooks (run in numerical order)
data/raw/       Raw data extract (not included)
data/processed/ Cleaned data and chronological splits (created by notebook 01)
results/        Models, predictions and result tables (created)
figures/        Figures (created)
outputs/        Figures from notebook 12 (created)
```

The notebooks can be run from the repository root or from the `notebooks/` folder; paths are resolved relative to the project root.

## Notebooks

| Notebook | Content |
|---|---|
| `01_data_preparation` | Data cleaning, resolution-time target, predictors, chronological splits, censoring diagnostics |
| `02_baseline_models` | Historical median baselines (B0, B1, B2), including temporal cross-validation |
| `03_model_experiments` | Exploratory experiments, temporal cross-validation, hyperparameter tuning, feature-set comparison and the matched-feature (F3a) comparison of Random Forest and XGBoost |
| `04_final_evaluation_XGBoost` | Final XGBoost training and independent test evaluation |
| `05_final_evaluation_RF` | Final Random Forest training, independent test evaluation, paired bootstrap and in-sample performance |
| `06_explainability_XGBoost` | TreeSHAP, permutation importance and SOFI for XGBoost (overall and per main category) |
| `07_explainability_RF` | TreeSHAP, permutation importance and SOFI for Random Forest; comparison of all rankings |
| `08_geographical_analysis_XGBoost` | Subcategory and geographical error analysis for XGBoost |
| `09_geographical_robustness_RF` | Geographical error analysis for Random Forest and comparison with XGBoost |
| `10_category_leakage_check` | Subcategory sensitivity analysis and RMSE/R² bootstrap comparisons |
| `11_robustness_checks` | 180-day follow-up, completed-only and monthly robustness checks |
| `12_thesis_figures` | Figures used in the thesis |

Later notebooks use files created by earlier notebooks, so run them in order.

## Computation time

Random Forest training with the absolute-error criterion is computationally expensive: each full cross-validation fold takes approximately 8–9 hours, and final training on 2,047,634 reports takes approximately 12 hours. XGBoost training takes a few minutes.

## Environment

Analyses were run with Python 3.11.13. Install the packages with:

```
pip install -r requirements.txt
```

The SHAP analyses were run in a separate environment with NumPy 2.3.5; all other analyses used NumPy 2.4.6.

Random procedures use seed 42 unless otherwise specified for sensitivity analyses.
