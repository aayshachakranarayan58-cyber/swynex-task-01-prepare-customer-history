
# RETENTION MEMO
## Swynex Task 04 - Customer Churn

### 1. Objective
Suggest targeted experiments to understand and reduce customer churn
in the fictional practice dataset.

### 2. Key Findings

Overall churn rate: 20%

- New customers (1-12 months): 34.29% churn.
- Customers with 6 support tickets: 37.50% churn.
- Quarterly contracts: 21.82% churn.
- Annual contracts: 18.52% churn.

### 3. Recommended Retention Experiments

#### Experiment 1: New Customer Onboarding
Target: Customers with 1-12 months tenure.

Action:
Provide onboarding assistance and a 30-day follow-up.

Measurement:
Compare 90-day churn rates between test and control groups.

#### Experiment 2: Proactive Support
Target: Customers with 6 support tickets.

Action:
Contact customers, review unresolved issues and offer support.

Measurement:
Compare repeat complaints and churn rates.

#### Experiment 3: Quarterly Contract Renewal
Target: Quarterly contract customers.

Action:
Test flexible renewal options and collect customer feedback.

Measurement:
Compare renewal rates between test and control groups.

### 4. Model Limitations
Both baseline models achieved 77.5% accuracy.
However, both had 0% recall for churn customers.
Therefore, model predictions should not be used to select
customers for retention campaigns.

### 5. Recommendations
- Test the retention experiments on a small group first.
- Use a control group for fair comparison.
- Measure churn and renewal outcomes.
- Avoid assuming that observed patterns prove causation.
- Collect more representative customer data.

### 6. Conclusion
The analysis identifies potential customer groups for further
retention experiments. These recommendations are proposals
and have not yet been proven to reduce churn.
