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

The disagreement occurs because the Random Forest captures non-linear patterns and feature interactions that the Logistic Regression cannot represent. In this sample, the tree-based model assigns a high churn probability, likely due to a combination of feature thresholds that resemble risky behavior segments seen during training. 

However, the linear model applies a global linear relationship between features and churn probability, resulting in a much lower and more conservative prediction. This shows that the Random Forest is more sensitive to localized patterns, while Logistic Regression smooths predictions across the feature space.
