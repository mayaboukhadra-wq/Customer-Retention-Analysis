# Project summary: Telecom customer retention

## Business question
How can a telecom provider prioritize customers who may be at risk of churn so retention teams can investigate and test relevant interventions?

## Analytical approach
- Combine customer/account information with usage and churn records using `Customer_ID`.
- Explore churn prevalence, missing values, monthly revenue, tenure, equipment age and usage changes.
- Train a baseline XGBoost binary classifier using a stratified hold-out split.
- Fit imputation and categorical encoding only on training data in a scikit-learn pipeline.
- Evaluate using ROC-AUC, precision, recall and a confusion matrix.
- Examine feature importance as a diagnostic, not causal evidence.

## Business interpretation
Model scores can rank accounts for further review when contact capacity is limited. The notebook includes a transparent, illustrative high-risk-segment analysis. It must not be interpreted as realized profit or proven campaign ROI. A randomized control-group pilot is needed to estimate incremental retention.

## Current status
The notebook has not been executed against source data in this public repository. Therefore, no verified performance score is claimed. Add results only after running the workflow on data you are authorized to use, and document the dataset, split strategy and assumptions.
