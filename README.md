# Swynex Technologies - Data Science Internship

## Task 01: Prepare Customer History

### Objective
To inspect, prepare and encode customer history data for future customer churn analysis.

### Tools Used
- Python
- Google Colab
- Pandas
- Scikit-learn

### Input Files
- data-dictionary.csv
- practice-data.csv
- validation-template.csv

All practice records are synthetic sample data.

### Steps Performed
1. Loaded the datasets.
2. Inspected columns and data types.
3. Checked missing values and duplicate rows.
4. Investigated repeated customer IDs.
5. Checked data values and categories.
6. Split data using GroupShuffleSplit.
7. Encoded contract using OneHotEncoder.
8. Verified encoded data.
9. Performed three validation tests.

### Output Files
- clean_customer_history.csv
- train_data.csv
- test_data.csv
- validation_results.csv
- split_plan.md
- Swynex_Task_01_Customer_History.ipynb

### Assumptions
- Churn is a binary target (0 or 1).
- Contract contains Monthly, Annual and Quarterly.
- Customer ID identifies the grouping unit and is not used as a predictive feature.

### Limitations
- Only eight unique customer IDs are present.
- Testing contains only two customer groups.
- No date column is available.
- The numerical range checks are provisional.

### Setup
Install the required libraries:

```bash
pip install pandas scikit-learn
```

Run the notebook in Google Colab.

### Reproducibility
The group split uses random_state=42. The encoder is fitted only on training data.

### Data Safety
The practice dataset contains synthetic data. No passwords or API keys are included.
