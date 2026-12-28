# Task 1: Data Cleaning (Titanic Dataset)

## What this project does
Cleans the Titanic train.csv dataset using pandas.

## Steps
1. Loaded the dataset and checked shape, dtypes and nulls.
2. Filled missing Age values with the median.
3. Filled missing Embarked values with the mode.
4. Dropped Cabin (about 77% missing).
5. Checked duplicates (none found) and outliers in Fare (IQR method, 116 values kept).
6. Saved the result as train_cleaned.csv.

## Tools
Python, pandas, Jupyter Notebook
