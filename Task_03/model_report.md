
# Task 03 - Model Evaluation Report

## 1. Dataset
The dataset contains 160 records and 6 fields.
There are no missing values or duplicate rows.
There are 8 unique customer IDs, each repeated across records.

## 2. Train-Test Split
GroupShuffleSplit was used before preprocessing.

- Training records: 120
- Testing records: 40
- Training customer groups: 6
- Testing customer groups: 2
- Customer overlap: None

## 3. Preprocessing
Numerical fields were scaled using StandardScaler.
The contract field was encoded using OneHotEncoder.
The preprocessor was fitted only on training data.

## 4. Models
Two models were trained:
- Majority Baseline
- Logistic Regression

## 5. Evaluation Results

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Majority Baseline | 0.775 | 0.000 | 0.000 | 0.000 |
| Logistic Regression | 0.775 | 0.000 | 0.000 | 0.000 |

Both models predicted all 40 test records as non-churn.

## 6. Confusion Matrix

For both models:

| | Predicted 0 | Predicted 1 |
|---|---:|---:|
| Actual 0 | 31 | 0 |
| Actual 1 | 9 | 0 |

Neither model identified any churn cases.

## 7. Validation
- T01: Normal input - PASS
- T02: Missing value detection - PASS
- T03: Invalid churn value detection - PASS

These tests verify input checks, not a complete automatic rejection or cleaning pipeline.

## 8. Conclusion
Both models achieved 77.5% accuracy.
However, neither detected churn in the test set.
This shows why accuracy alone is not sufficient for evaluating
a churn prediction model.

## 9. Limitations
The dataset contains only 8 unique customer groups.
The test set contains only 2 customer groups.
The results are based on synthetic practice data and are not
suitable for real-world conclusions.
