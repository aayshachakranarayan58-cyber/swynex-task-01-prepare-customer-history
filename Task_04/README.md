Swynex Task 04: Model Limitations and Retention Recommendations
Objective
Document baseline model performance, identify limitations, and suggest customer retention experiments.

Dataset
160 records
6 columns
8 unique customer IDs
Synthetic practice data
No missing values or duplicate rows in the original dataset
Models Evaluated
Majority Baseline
Logistic Regression
Key Results
Both models achieved:

Accuracy: 77.5%
Precision: 0%
Recall: 0%
F1 Score: 0%
Both models failed to identify churn customers.

Retention Findings
New customers (1-12 months): 34.29% churn.
Customers with 6 support tickets: 37.50% churn.
Quarterly contracts: 21.82% churn.
These findings are observations, not proof of causation.

Recommended Experiments
Improve onboarding for new customers.
Provide proactive support to customers with repeated tickets.
Test flexible renewal options for quarterly customers.
Validation
Three validation cases were documented:

T01: Normal dataset.
T02: Missing value detection.
T03: Invalid churn value detection.
Workflow
Load the original practice dataset.
Inspect data quality and customer groups.
Review baseline model evaluation results.
Analyse churn by tenure, tickets and contract.
Prepare retention recommendations.
Document limitations and validation evidence.
Save reports and output files.
Files
model_card.md
retention_memo.md
retention_recommendations.csv
churn_by_contract.csv
churn_by_tenure.csv
churn_by_tickets.csv
validation_results.csv
Limitations
Only 8 unique customer IDs.
Small test set with 2 customer groups.
Both models had zero churn recall.
Synthetic data only.
No real-world validation.
Setup
Python 3 with pandas, NumPy and scikit-learn. Run the notebook in Google Colab or Jupyter Notebook.

Data Safety
Only synthetic practice data is used. No real customer personal information or credentials are included.
