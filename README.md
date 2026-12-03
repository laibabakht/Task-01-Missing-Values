# Task 1: Missing Value Imputation Strategies

## 1. Project Overview
This project focuses on identifying and handling missing values in a dataset using Python and Pandas.

The main objective is to clean the dataset and compare different missing value imputation techniques.

## 2. Dataset Information
- Dataset Name: synthetic_dataset.csv
- Total Rows: 4,362
- Total Columns: 5
- Dataset Type: Synthetic Dataset

### Columns
- Category
- Price
- Rating
- Stock
- Discount

## 3. Technologies Used
- Python
- Pandas
- NumPy

## 4. Data Cleaning Techniques

The following techniques were implemented:

1. **Forward Fill:** Fills missing values using the previous available value.
2. **Mean Imputation:** Replaces missing numerical values with the average.
3. **Median Imputation:** Replaces missing numerical values with the middle value.
4. **Mode Imputation:** Replaces missing categorical values with the most frequent value.
5. **Combined Imputation:** Uses median for numerical columns and mode for categorical columns.
6. **Row Dropping:** Removes rows containing missing values.

## 5. Statistical Analysis
Mean, median, and skewness were calculated to understand the numerical data distribution.

The numerical columns were approximately symmetric based on their skewness values.

## 6. Results

- Forward Fill: 8 missing values remained.
- Mean Imputation: 4,100 missing values remained.
- Median Imputation: 4,100 missing values remained.
- Mode Imputation: 2,616 missing values remained.
- Combined Imputation: 0 missing values remained.
- Row Dropping: 3,822 rows were removed.

## 7. Key Learnings
- How to identify missing values using Pandas.
- How to apply different imputation strategies.
- Difference between mean, median, and mode.
- How to analyze skewness.
- How to compare data cleaning techniques.
- How to export cleaned datasets into CSV files.

## 8. Conclusion
This project provided practical experience in data cleaning and missing value handling using Python and Pandas.

Different imputation strategies were compared to understand their results and limitations. Although combined imputation filled all missing cells, the filled values may not always represent the original data accurately.

**Note:** The dataset used in this project is synthetic and contains pre-existing missing values.
