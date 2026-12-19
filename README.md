
# Swynex Task 04: Model Limitations and Retention Recommendations

## Objective
Document baseline model performance, identify limitations,
and suggest customer retention experiments.

## Dataset
- 160 records
- 6 columns
- 8 unique customer IDs
- Synthetic practice data
- No missing values or duplicate rows in the original dataset

## Models Evaluated
- Majority Baseline
- Logistic Regression

## Key Results
Both models achieved:
- Accuracy: 77.5%
- Precision: 0%
- Recall: 0%
- F1 Score: 0%

Both models failed to identify churn customers.

## Retention Findings
- New customers (1-12 months): 34.29% churn.
- Customers with 6 support tickets: 37.50% churn.
- Quarterly contracts: 21.82% churn.

These findings are observations, not proof of causation.

## Recommended Experiments
1. Improve onboarding for new customers.
2. Provide proactive support to customers with repeated tickets.
3. Test flexible renewal options for quarterly customers.

## Validation
Three validation cases were documented:
- T01: Normal dataset.
- T02: Missing value detection.
- T03: Invalid churn value detection.

## Workflow
1. Load the original practice dataset.
2. Inspect data quality and customer groups.
3. Review baseline model evaluation results.
4. Analyse churn by tenure, tickets and contract.
5. Prepare retention recommendations.
6. Document limitations and validation evidence.
7. Save reports and output files.

## Files
- model_card.md
- retention_memo.md
- retention_recommendations.csv
- churn_by_contract.csv
- churn_by_tenure.csv
- churn_by_tickets.csv
- validation_results.csv

## Limitations
- Only 8 unique customer IDs.
- Small test set with 2 customer groups.
- Both models had zero churn recall.
- Synthetic data only.
- No real-world validation.

## Setup
Python 3 with pandas, NumPy and scikit-learn.
Run the notebook in Google Colab or Jupyter Notebook.

## Data Safety
Only synthetic practice data is used.
No real customer personal information or credentials are included.
