# Tree vs. Linear Disagreement Analysis

## Sample Details

- **Test-set index:** 777
- **True label:** 0
- **RF predicted P(churn=1):** 0.5998
- **LR predicted P(churn=1):** 0.1700
- **Probability difference:** 0.4299

## Feature Values

- **tenure:** 36.0
- **monthly_charges:** 20.0
- **total_charges:** 1077.33
- **num_support_calls:** 2.0
- **senior_citizen:** 0.0
- **has_partner:** 0.0
- **has_dependents:** 0.0
- **contract_months:** 1.0

## Structural Explanation

The disagreement between the Random Forest and Logistic Regression models occurs because the tree-based model can capture non-linear feature interactions and threshold effects, while the linear model assumes a constant linear relationship between features and churn probability. In this sample, the Random Forest likely identified a combination of feature conditions that strongly indicate churn, even if individual feature values are not extreme.

In contrast, Logistic Regression averages the effect of each feature independently, which leads to a much lower predicted probability for churn in this case.
