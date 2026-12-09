# E-Commerce Retail Transactions – Data Cleaning

## Project Overview
This project focuses on cleaning and preparing a deliberately messy e-commerce retail transactions dataset using Python and Pandas.

The objective was to identify and resolve data quality issues, standardise inconsistent values, validate records, and produce a clean dataset suitable for further analysis.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
- Original records: 12,180
- Columns: 13
- Domain: E-commerce retail transactions

## Data Cleaning Process

1. **Data Quality Assessment:** Examined missing values, duplicates, data types, and numerical ranges.
2. **Duplicate Removal:** Identified and removed 180 exact duplicate records.
3. **Missing Value Treatment:**
   - Filled missing discount percentages using the median.
   - Replaced missing shipping cities with `Unknown`.
   - Retained missing customer ratings because feedback is optional.
4. **Standardisation:** Standardised payment methods and country names.
5. **Date Formatting:** Converted order dates into a consistent datetime format.
6. **Invalid Quantity Handling:** Identified and isolated 186 records containing zero or negative quantities, then excluded them from the cleaned dataset.
7. **Outlier Detection:** Applied the IQR method. Identified 415 unit-price outliers, all belonging to Electronics, and retained them because they were not confirmed data errors.
8. **Data Type Correction:** Converted identifiers, dates, and numerical columns to appropriate data types.

## Final Results

| Metric | Before | After |
|---|---:|---:|
| Rows | 12,180 | 11,814 |
| Columns | 13 | 13 |
| Missing cells | 7,387 | 5,968 |
| Duplicate rows | 180 | 0 |
| Invalid quantities | 192 | 0 |

The remaining missing values belong to the optional `Customer_Rating` column.


## Output
The cleaned dataset is saved as:

`ecommerce_retail_transactions_cleaned.csv`

## Conclusion
The project demonstrates a structured data-cleaning workflow, including data quality assessment, missing value treatment, duplicate removal, standardisation, validation, outlier investigation, and data export.

The final dataset contains 11,814 records and 13 columns and is ready for further exploratory data analysis.
