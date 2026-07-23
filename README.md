# Task1-data-cleaning
Data Cleaning and Preprocessing using Python (Pandas)

📊 Task 1: Data Cleaning and Preprocessing

📌 Project Overview

This project was completed as part of a Data Analyst Internship. The objective was to clean and preprocess a raw dataset by handling missing values, removing duplicates, standardizing data formats, and preparing the dataset for analysis.

---

🎯 Objective

- Clean and prepare a raw dataset.
- Handle missing values.
- Remove duplicate records.
- Standardize text values.
- Convert date columns into a consistent format.
- Rename column headers.
- Verify and correct data types.
- Export a clean dataset ready for analysis.

🛠 Tools Used

- Python
- Pandas
- Google Colab
- GitHub

📂 Dataset

Dataset Name: Customer Personality Analysis

The dataset contains customer demographic information, purchasing behavior, and marketing campaign responses.


🔍 Data Cleaning Steps

1. Loaded the Dataset

- Imported the dataset using Pandas.

2. Explored the Dataset

- Checked dataset shape.
- Displayed column names.
- Examined data types using "info()".
- Previewed records using "head()".

3. Handled Missing Values

- Identified missing values using "isnull().sum()".
- Found 24 missing values in the Income column.
- Replaced missing values with the median income.

4. Removed Duplicate Records

- Checked duplicate rows using "duplicated().sum()".
- Removed duplicates using "drop_duplicates()".

5. Renamed Column Headers

- Converted all column names to lowercase for consistency.

6. Standardized Text Data

- Converted text values in the Education and Marital_Status columns to uppercase.

7. Converted Date Format

- Converted the Dt_Customer column from object type to datetime format.

8. Verified Data Types

- Confirmed all columns have appropriate data types.

9. Exported Clean Dataset

- Saved the cleaned dataset as cleaned_dataset.csv.


📈 Results

- ✅ Missing values handled successfully.
- ✅ Duplicate records removed.
- ✅ Text values standardized.
- ✅ Date column converted to datetime format.
- ✅ Column names standardized.
- ✅ Dataset prepared for further analysis and visualization.


📁 Project Structure

Task-1-Data-Cleaning/
│── marketing_campaign.csv
│── cleaned_dataset.csv
└── README.md


🚀 Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Pandas
- Missing Value Treatment
- Duplicate Removal
- Data Standardization
- Date Conversion
- Data Type Validation
- GitHub Project Management


👩‍💻 Author

Mounika Ummadisetti


