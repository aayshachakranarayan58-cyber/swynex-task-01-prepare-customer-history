
# Customer History Data Split Plan

## Project
Swynex Technologies - Data Science Internship
Task 01: Prepare Customer History

## Dataset
- Total records: 160
- Total columns: 6
- Unique customer IDs: 8

## Splitting Method
GroupShuffleSplit was used.

- Training proportion: 75%
- Testing proportion: 25%
- Random state: 42

## Results
- Training records: 120
- Testing records: 40
- Training customers: 6
- Testing customers: 2

## Data Leakage Prevention
Customer ID was used as the grouping variable.
Records belonging to the same customer were kept
in only one dataset.

The customer overlap between training and testing
sets was empty.

## Preprocessing
OneHotEncoder was fitted only on training data.
The same fitted encoder was used to transform
the complete dataset.

## Limitations
Only eight unique customer groups are available.
The test set contains only two customers.
Therefore, evaluation results may not represent
the wider customer population.

No date column is available to establish
chronological ordering.
