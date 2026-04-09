 Task 1: Data Cleaning and Preprocessing

Objective
The objective of this task is to clean and prepare a raw dataset by handling missing values, duplicates, and inconsistent data formats.

Dataset
Netflix Movies and TV Shows Dataset

Tools Used
- Python (Pandas)
- Jupyter Notebook

Steps Performed

1. Data Loading
- Loaded dataset using pandas

2. Handling Missing Values
- Filled missing values in:
  - director, cast, country → "Unknown"
  - date_added, rating, duration → mode values

3. Removed Duplicates
- Checked and removed duplicate records

4. Standardization
- Cleaned column names
- Standardized text values using strip and title

5. Date Conversion
- Converted date_added to datetime format
- Extracted year and month from date

6. Data Type Fixing
- Ensured correct data types for each column

Conclusion
The dataset was successfully cleaned and prepared for analysis. All missing values, duplicates, and inconsistencies were handled, making the dataset ready for further data analysis or visualization.
