
# Swynex Task 03 - Train and Evaluate Baseline Models

## Objective
Train and compare Logistic Regression with a Majority Classifier
for a simulated customer churn dataset.

## Tools Used
- Python
- Google Colab
- Pandas and NumPy
- Scikit-learn

## Input Files
- practice-data (2).csv
- data-dictionary (2).csv
- validation-template (3).csv

## Steps Performed
1. Loaded and inspected the original dataset.
2. Checked missing values and duplicate records.
3. Split data into training and testing sets before preprocessing.
4. Used GroupShuffleSplit to prevent customer overlap.
5. Scaled numerical features and encoded contract.
6. Trained Majority Baseline and Logistic Regression.
7. Evaluated both models using accuracy, precision, recall and F1.
8. Recorded validation results and predictions.

## Model Results

| Model | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Majority Baseline | 0.775 | 0 | 0 | 0 |
| Logistic Regression | 0.775 | 0 | 0 | 0 |

Both models predicted every test record as non-churn.
Neither model detected a churn record in this test.

## Output Files
- model_metrics.csv
- test_predictions.csv
- confusion_matrices.csv
- validation_results.csv
- Model notebook
- README.md
- model_report.md

## Assumptions and Limitations
- The dataset is synthetic practice data.
- Churn is represented by 0 (no churn) and 1 (churn).
- The dataset has 160 records but only 8 unique customer IDs.
- Training contains 6 customer groups and testing contains 2.
- Results are limited and should not be generalized.
- Both models achieved 77.5% accuracy but failed to identify churn.
- The evaluation is not evidence of real-world predictive performance.

## Setup
Install the required libraries:

pip install pandas numpy scikit-learn

Open the notebook in Google Colab and run the cells in order.

## Data Safety
Only fictional practice data was used.
No real customer records or credentials are included.
