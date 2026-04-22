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

The Random Forest captures a feature interaction and non-monotonic threshold effect that the linear model cannot express. Although the customer has moderate tenure (36 months), the combination of a very short contract (1 month) and minimal monthly charges (20.0) creates a high-risk profile in the tree model—this customer has maximal flexibility to leave with no contractual commitment. Logistic Regression applies coefficients independently and weighs the longer tenure heavily as a stabilizing factor, but Random Forest can detect the non-linear decision boundary: a 1-month contract + low spend is qualitatively different from a 24-month contract + low spend, even though tenure alone might suggest stability.
