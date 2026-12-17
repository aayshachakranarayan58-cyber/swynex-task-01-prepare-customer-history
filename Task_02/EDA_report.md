
# Exploratory Data Analysis Report
## Task 02: Explore Churn Drivers

### 1. Dataset Overview
The dataset contains 160 records and 6 fields:
customer_id, tenure_months, monthly_charge, tickets, contract and churn.

No missing values or exact duplicate rows were found.

### 2. Churn by Tenure

| Tenure Group | Records | Churned | Churn Rate |
|---|---:|---:|---:|
| 1-12 | 35 | 12 | 34.29% |
| 13-24 | 33 | 6 | 18.18% |
| 25-36 | 27 | 3 | 11.11% |
| 37-48 | 27 | 4 | 14.81% |
| 49-60 | 38 | 7 | 18.42% |

Observation: The 1-12 month group has the highest churn rate.
The 25-36 month group has the lowest churn rate.

### 3. Churn by Support Tickets

| Tickets | Records | Churned | Churn Rate |
|---|---:|---:|---:|
| 0 | 19 | 3 | 15.79% |
| 1 | 24 | 5 | 20.83% |
| 2 | 17 | 1 | 5.88% |
| 3 | 18 | 3 | 16.67% |
| 4 | 15 | 4 | 26.67% |
| 5 | 19 | 4 | 21.05% |
| 6 | 16 | 6 | 37.50% |
| 7 | 15 | 3 | 20.00% |
| 8 | 17 | 3 | 17.65% |

Observation: The 6-ticket group has the highest churn rate.
The 2-ticket group has the lowest churn rate.
The pattern is not consistently increasing.

### 4. Validation
Three validation cases were performed:
- T01: Normal input check - PASS.
- T02: Missing value detection - PASS.
- T03: Invalid churn value detection - PASS.

### 5. Conclusion
The analysis shows that churn rates vary across tenure groups
and support ticket counts.

Shorter-tenure records show higher churn in this dataset.
The 6-ticket group also shows the highest churn rate.

These patterns indicate associations only and do not prove
that tenure or support tickets cause churn.

### 6. Limitations
The dataset contains 160 records but only 8 unique customer IDs.
Customer IDs are repeated across records, and no date column
is available to establish chronology.

Therefore, results are record-level comparisons and should not
be interpreted as independent customer-level or time-based findings.
The data is synthetic and may not represent real customers.
