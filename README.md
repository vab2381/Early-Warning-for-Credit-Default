# Early Warning for Credit Default

[Русская версия](README_RU.md) · [**Full analysis in Russian**](credit_default_early_warning_RU.ipynb) · [English notebook overview](credit_default_early_warning_EN.ipynb)

## Business objective

The project develops a **12-month behavioral credit score** to identify borrowers at elevated risk of serious delinquency while maintaining an acceptable approval rate. Threshold selection considers three business constraints and weighs missed defaults against declines for borrowers who would have repaid.

Each observation represents a customer at a monthly scoring date. A positive label means the customer first became **90 days or more past due** within the next 12 calendar months. For the study, approval means a risk score below the chosen threshold.

- **Approval rate of at least 65%.** The share of all observations with a risk score below the threshold.
- **Default rate among approved observations of at most 2%.** The share of approved observations that subsequently defaulted.
- **Missed-default rate of at most 4%.** The share of all observed defaults that the rule approved.

## 2018 out-of-time results

A class-weighted random forest with a **0.05** threshold on its raw scores met all three business constraints across 94,295 customer–month observations.

| Metric | Study target | Result |
| --- | ---: | ---: |
| Approval rate | ≥ 65% | **67.87%** |
| Default rate among approved observations | ≤ 2% | **0.34%** |
| Share of observed defaults missed by the rule | ≤ 4% | **2.11%** |
| ROC-AUC | — | **0.9086** |

The notebooks include original saved results. Selected outputs that expose individual records or private environment details are omitted.

![Confusion matrix on the held-out time period](results.png)

## Data and evaluation design

The customer–month dataset joined the scoring cohort with delinquency history, customer and loan profiles, transaction categories, mortgage records, credit ratings, and macroeconomic indicators. Engineered features captured customer tenure, three-month median spending, six-month spending variability, and the spending trend across shorter and longer windows. Missing history had its own indicators.

Features reflect information available at the scoring date. Scoring dates without a complete future label window were excluded. The study used **2013–2016** scoring dates for training, **2017** for calibration and threshold development, and **2018** for out-of-time evaluation. Observations from 2019 supplied follow-up for outcome labeling.

## Experiments

The original brief called for comparing logistic regression and random forests with and without class balancing, tuning a random forest, calibrating probabilities, and evaluating a business decision threshold. The completed study took four steps.

1. **Baselines and class imbalance.** The study compared the unweighted models, class weighting, undersampling, and oversampling across three temporal folds using `GroupTimeSeriesSplit`. At the initial 0.20 threshold, unweighted logistic regression approved 71.60% of observations and missed 26.04% of defaults. Class weighting reduced missed defaults to 1.77% while lowering approvals to 43.81%. This made the trade-off between model choice and decision threshold visible.
2. **Random forest tuning.** A separate Optuna experiment minimized the missed-default rate. The tuned configuration missed no defaults at the tested operating point, while approving only 20.78% of observations. Optimizing a single metric produced an overly restrictive decision rule.
3. **Probability calibration.** An isotonic calibrator was fitted on January–September 2017 for the Optuna forest trained with 1:2 undersampling. On October–December, the Brier score fell from **0.090179 to 0.071934**.
4. **Business threshold selection.** Using October–December 2017 data, the study evaluated thresholds from 0.01 to 0.50 in 0.01 increments on the raw scores of a class-weighted random forest. It calculated all three metrics at each threshold. The thresholds of 0.05, 0.06, and 0.07 met all three requirements. The study selected **0.05** because it had the lowest missed-default rate among those candidates. At that threshold the approval rate was **65.30%**, the default rate among approvals was **0.27%**, and the missed-default rate was **1.68%**. The fixed threshold was then applied to the 2018 data.

## Interpretation

On the full 2017 calibration period, the selected rule approved **63.30%** of observations, below the target. Its suitability depends on the evaluation window. A production-style evaluation would require additional time periods and verification that each 12-month outcome window had closed by the relevant training or threshold decision date.

The notebook retains the original saved outputs. Source datasets are excluded from the repository.

**Tools.** Python, pandas, NumPy, scikit-learn, imbalanced-learn, mlxtend, Optuna, Matplotlib, and seaborn.
