# pd_datacleaning_online_retail_II.xlsx.py
Data Cleaning Project using Python and Pandas on Online Retail Dataset

Online Retail Data Cleaning Using Python

Project Overview

This project focuses on cleaning and preparing an Online Retail dataset using Python and Pandas.

The objective is to identify and handle missing values, incorrect data, duplicate records, and inconsistencies to improve data quality.

Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy

Dataset Description

The Online Retail dataset contains transaction-level information with the following columns:

- Invoice
- StockCode
- Description
- Quantity
- InvoiceDate
- Price
- Customer ID
- Country

Data Cleaning Steps

1. Loaded the Excel dataset using Pandas.
2. Inspected the dataset using "info()", "head()", and "shape".
3. Identified missing values in each column.
4. Handled missing Customer ID values.
5. Converted Customer ID to string format before filling missing values.
6. Checked and handled missing values in Description.
7. Identified negative Quantity values for further investigation.
8. Checked duplicate records.
9. Checked and handled missing InvoiceDate values.
10. Validated the cleaned dataset.

Python Libraries Used

- "pandas"
- "numpy"
- "os"

Project Outcome

- Improved data quality.
- Handled missing values.
- Checked duplicate records.
- Identified data inconsistencies.
- Prepared the dataset for further analysis.

Project Files

- "datacleaning.ipynb" – Jupyter Notebook containing the data cleaning process.
- "cleaned_data.xlsx" – Cleaned dataset (if included).

Learning Outcome

Through this project, I gained practical experience in Python data cleaning, data inspection, missing value handling, data validation, and working with large datasets using Pandas.
