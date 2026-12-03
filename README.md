# Customer History Preparation and Validation

## 📌 Project Overview

This project was completed as part of a Data Science Internship task at **SWYNEX Technologies**.

The objective of this project is to prepare a customer history dataset by inspecting missing values, analyzing data quality, encoding categorical variables, and performing data validation using Python.

The project focuses on essential data preprocessing techniques used in Data Science and Data Analytics.

## 🎯 Project Objectives

- Load and explore customer history data.
- Inspect missing values in the dataset.
- Identify duplicate records.
- Understand dataset structure and data types.
- Encode categorical contract values into numerical representations.
- Perform data validation tests.
- Prepare clean and structured output datasets.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📂 Project Structure

```text
SWYNEX-Customer-History-Preparation/
│
├── input/
│   ├── practice-data.csv
│   ├── data-dictionary.csv
│   └── validation-template.csv
│
├── output/
│   ├── customer_history_working.csv
│   ├── customer_history_encoded.csv
│   ├── customer_history_final.csv
│   └── validation_results.csv
│
├── notebooks/
│   └── Customer_History_Preparation.ipynb
│
├── documentation/
│   └── Project_Summary.txt
│
└── README.md
```

## 📊 Dataset Description

The customer dataset contains the following six fields:

| Column | Description |
|---|---|
| customer_id | Unique synthetic customer identifier |
| tenure_months | Customer tenure in months |
| monthly_charge | Monthly customer charge |
| tickets | Number of customer tickets |
| contract | Customer contract category |
| churn | Customer churn indicator |

## 🔍 Project Workflow

### 1. Data Loading
Loaded the customer dataset, data dictionary, and validation template using Pandas.

### 2. Data Exploration
- Examined dataset dimensions.
- Checked column names and data types.
- Generated descriptive statistics.
- Inspected unique values.

### 3. Missing Value Analysis
Identified missing values and calculated missing-value percentages for each column.

### 4. Data Quality Inspection
Checked duplicate records and inspected numerical values and categorical variables.

### 5. Contract Encoding

Converted contract categories into numerical representations:

| Contract | Encoded Value |
|---|---:|
| Monthly | 0 |
| Annual | 1 |
| Quarterly | 2 |

### 6. Data Validation

Implemented validation tests for three scenarios:

- **Normal Input:** Checks whether valid customer records are accepted.
- **Missing Input:** Checks whether missing information is detected.
- **Invalid Input:** Checks whether invalid values are identified.

### 7. Final Data Preparation

Saved the working dataset, encoded dataset, final dataset, and validation results as separate CSV files.

## 📁 Output Files

- `customer_history_working.csv`
- `customer_history_encoded.csv`
- `customer_history_final.csv`
- `validation_results.csv`

## 💡 Learning Outcomes

Through this project, I gained practical experience in:

- Data preprocessing using Python.
- Data exploration and quality inspection.
- Handling categorical variables.
- Data validation techniques.
- Working with CSV datasets using Pandas.
- Organizing and documenting a Data Science project.

## 👩‍💻 Internship

**Organization:** SWYNEX Technologies

**Project:** Customer History Preparation

**Domain:** Data Science

## 🏁 Conclusion

This project provided practical exposure to customer data preparation and validation. It helped strengthen my understanding of Python-based data preprocessing and data quality techniques, which are important foundations for Data Science and Machine Learning.
