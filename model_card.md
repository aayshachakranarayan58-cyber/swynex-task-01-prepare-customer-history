
# MODEL CARD
## Swynex Task 04 - Customer Churn Baseline Models

### 1. Model Purpose
These models were developed for a fictional customer churn practice project.
Their purpose is to compare a Majority Baseline with Logistic Regression.

### 2. Dataset
- Total records: 160
- Fields: 6
- Unique customer IDs: 8
- Churn = 0: 128 records
- Churn = 1: 32 records
- Missing values: 0
- Duplicate rows: 0

### 3. Models Used
1. Majority Baseline
2. Logistic Regression

### 4. Evaluation Results

| Metric | Majority Baseline | Logistic Regression |
|---|---:|---:|
| Accuracy | 77.5% | 77.5% |
| Precision | 0% | 0% |
| Recall | 0% | 0% |
| F1 Score | 0% | 0% |

### 5. Confusion Matrix

For both models:

| | Predicted No Churn | Predicted Churn |
|---|---:|---:|
| Actual No Churn | 31 | 0 |
| Actual Churn | 9 | 0 |

### 6. Model Limitations
- Dataset contains only 8 unique customer IDs.
- Test set contains only 2 customer groups.
- Both models failed to identify churn cases.
- Accuracy alone gives a misleading impression of performance.
- Dataset is synthetic and has no real-world validation.
- Results cannot establish causal relationships.

### 7. Intended Use
These models are suitable only for educational baseline comparison.
They must not be used to make real customer decisions.

### 8. Recommendations
Improve the dataset size and customer diversity.
Collect more representative data and test improved models.
Evaluate recall, precision and F1 score before considering deployment.

### 9. Data Safety
Only fictional practice data was used.
