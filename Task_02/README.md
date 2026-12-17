Swynex Technologies - Data Science Internship
Task 02: Explore Churn Drivers
Objective
To explore customer churn patterns based on tenure and support tickets.

Tools Used
Python
Google Colab
Pandas
NumPy
Matplotlib
Input Files
practice-data.csv
data-dictionary.csv
validation-template.csv
All practice records are synthetic.

Steps Performed
Loaded and inspected the dataset.
Checked missing values and duplicate records.
Calculated churn rates by tenure groups.
Calculated churn rates by support ticket count.
Created two EDA bar charts.
Performed three validation tests.
Saved analysis tables and graphs.
Key Findings
Highest tenure-group churn was 34.29% for 1-12 months.
Lowest tenure-group churn was 11.11% for 25-36 months.
Highest ticket-group churn was 37.50% for 6 tickets.
Lowest ticket-group churn was 5.88% for 2 tickets.
Churn did not increase consistently with ticket count.
Output Files
churn_by_tenure.csv
churn_by_tickets.csv
churn_by_tenure.png
churn_by_tickets.png
validation_results.csv
EDA_report.md
Assumptions
Churn values are binary: 0 and 1.
Each row represents one dataset observation.
Tenure groups are 1-12, 13-24, 25-36, 37-48 and 49-60 months.
Churn rate is calculated as the mean of the binary churn column.
Limitations
The dataset contains 160 records and only 8 unique customer IDs.
Customer IDs are repeated across records.
No date column is available.
Results are record-level associations and do not prove causation.
Findings are based on synthetic practice data.
Setup
Install libraries: pip install pandas numpy matplotlib

Run the notebook in Google Colab.

Data Safety
Only synthetic practice data is used. No passwords, API keys or confidential records are included.
