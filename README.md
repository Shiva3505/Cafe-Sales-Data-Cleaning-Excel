# ☕ Cafe Sales Data Cleaning using Microsoft Excel

## 📌 Project Overview

This project demonstrates a complete **data cleaning workflow** using Microsoft Excel on a real-world messy café sales dataset. The dataset contained missing values, invalid entries, inconsistent records, and calculation errors. The objective was to improve the overall data quality and prepare the dataset for reliable business analysis and reporting.

---

## 🎯 Objectives

* Identify data quality issues.
* Clean and standardize the dataset.
* Recover missing values wherever possible.
* Validate calculations.
* Prepare an analysis-ready dataset.
* Document the complete cleaning process.

---

## 📂 Dataset Information

The dataset contains sales transaction records with the following columns:

* Transaction ID
* Item
* Quantity
* Price Per Unit
* Total Spent
* Payment Method
* Location
* Transaction Date

---

## ⚠️ Data Quality Issues Identified

The dataset contained multiple data quality problems, including:

* Missing values
* Blank cells
* `ERROR` values
* `UNKNOWN` values
* Incorrect Total Spent values
* Invalid dates
* Inconsistent data formats
* Missing payment methods
* Missing locations
* Missing product names

---

## 🛠️ Data Cleaning Process

The following cleaning steps were performed:

### ✅ Data Profiling

* Examined each column for quality issues.
* Counted missing values.
* Identified invalid entries.
* Checked for duplicate Transaction IDs.

### ✅ Standardization

* Replaced `ERROR` and `UNKNOWN` with `NA`.
* Standardized missing value representation across the dataset.

### ✅ Data Validation

Verified the relationship:

> **Total Spent = Quantity × Price Per Unit**

Whenever two of the three values were available:

* Calculated missing Quantity
* Calculated missing Price Per Unit
* Calculated missing Total Spent

If there was insufficient information to recover a value, it was intentionally left as `NA`.

### ✅ Data Type Validation

* Converted numeric fields into proper numeric format.
* Converted Transaction Date into valid Excel date format.
* Validated calculated values.

---

## 📊 Excel Functions Used

* IF()
* IFERROR()
* COUNTIF()
* COUNTBLANK()
* VALUE()
* ISNUMBER()
* TRIM()
* CLEAN()
* PROPER()
* SUBSTITUTE()
* DATEVALUE()
* MONTH()
* YEAR()
* TEXT()

---

## 📋 Data Quality Check

A dedicated **Data Quality Check** sheet was created containing:

* Total records
* Duplicate Transaction IDs
* Missing values by column
* Summary of cleaned data
* Dataset quality statistics

---

## 📄 Data Quality Assessment Report

A separate assessment report was prepared covering:

* Problems identified
* Cleaning methodology
* Final dataset quality
* Remaining limitations
* Business recommendations

---

## 📈 Key Learning Outcomes

Through this project, I learned how to:

* Perform data profiling
* Handle missing values
* Clean inconsistent datasets
* Validate business rules
* Maintain data integrity
* Document data cleaning workflows
* Prepare datasets for business analysis

---

## 🧰 Tools Used

* Microsoft Excel 2021
* Excel Tables
* Formulas and Functions
* Sorting & Filtering
* Conditional Formatting
* Data Validation

---

## 📁 Repository Contents

```text
Cafe-Sales-Data-Cleaning-Excel/
│
├── Cafe_Sales_Cleaned.xlsx
├── README.md

```

---

## 📌 Project Outcome

The final dataset is **analysis-ready** and suitable for creating dashboards, performing exploratory data analysis (EDA), and generating business insights. All recoverable errors were corrected, while unrecoverable missing values were preserved as `NA` to maintain data integrity and avoid introducing inaccurate information.

---

## 👨‍💻 Author

**G. Shiva Ram Reddy**

GitHub: https://github.com/Shiva3505

LinkedIn: https://www.linkedin.com/in/shiva-ram-reddy-gunnala-1861b42a9/
