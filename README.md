# Early warning of credit default

[Русская версия](README_RU.md) · [Full Russian notebook](credit_default_early_warning_RU.ipynb) · [English overview](credit_default_early_warning_EN.ipynb)

## Business problem

Identify customers likely to enter serious delinquency while maintaining a usable approval rate. The decision rule must control credit losses without rejecting too much of the eligible population.

## Machine learning formulation

Binary classification for a customer-month. The positive event is the first delinquency of at least 90 days within the next 12 months. ROC-AUC evaluates ranking quality. An operating threshold must deliver at least 65% approvals, at most 2% defaults among approvals, and at most 4% missed defaults.

## Data and preparation

The scoring grid joins delinquency, transactions, credit ratings, mortgage records, customer and loan profiles, and macroeconomic data. The analytical table has 438,379 observations and 22 features. Transaction features include three-month median spending, six-month volatility, and a short-to-long spending trend. The joins account for the scoring date. Records from 2019 lack a complete outcome window and are excluded from evaluation.

## Experiments

1. Compared logistic regression and random forest with class weights and resampling on three temporal folds. Training used 2013–2016, tuning used 2017, and testing used 2018.
2. Optuna optimized missed defaults for a forest. The evaluated cutoff missed zero defaults but approved only 20.78%.
3. Isotonic calibration of the undersampled model moved the Brier score from 0.090179 to 0.071934 on October–December 2017.
4. For the class-weighted forest, tested thresholds on raw probabilities. Of the three feasible candidates (0.05, 0.06, 0.07), 0.05 missed the fewest defaults and was fixed before testing.

## Results

On 94,295 customer-months in 2018, the class-weighted forest at threshold 0.05 met all three constraints.

| Metric | Target | Result |
| --- | ---: | ---: |
| Approval rate | ≥ 65% | 67.87% |
| Defaults among approvals | ≤ 2% | 0.34% |
| Missed defaults | ≤ 4% | 2.11% |
| ROC-AUC | — | 0.9086 |

![Test-period confusion matrix](results.png)

## Practical conclusions and reproduction

The same rule approved 63.30% across the full 2017 calibration period. For new data, recreate the input schemas and time-aware features, verify that 12-month labels have matured by every training and threshold-selection date, and repeat the backtest before transferring the cutoff. The notebook uses pandas, scikit-learn, imbalanced-learn, mlxtend, and Optuna. Public outputs contain aggregate results.
