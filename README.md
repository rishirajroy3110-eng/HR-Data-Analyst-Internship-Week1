# HR Data Analyst Internship — Week 1: Data Collection & Preparation

**Intern:** Rishiraj Roy  
**Dataset:** IBM HR Analytics Employee Attrition & Performance (`1,470 rows × 35 raw columns`)  
**Tools Used:** Python (Pandas, NumPy), Jupyter Notebook, Microsoft Excel, Microsoft Word

## Project Overview
This repository contains the Week 1 deliverables for the HR Data Analyst Internship. The objective is to audit, clean, standardize, engineer features, and validate an HR dataset so it is structured and ready for statistical analysis and trend identification in Week 2.

## Repository Structure
* **`Raw Data Set/`** — Original, untouched `Dataset.csv` (1,470 rows × 35 columns).
* **`Python File/`** — Documented, reproducible Jupyter Notebook (`HR_Data_Cleaning_Week1.ipynb`) covering profiling, cleaning, feature engineering, and validation.
* **`Excel Cleaned Data/`** — Final `cleaned_hr_dataset.csv` (1,470 rows × 42 columns) and formula-driven `HR_Data_Preparation_Week1.xlsx` workbook with KPIs, department breakdown, and chart.
* **`Report File/`** — Formal methodology report (`Week1_HR_Data_Preparation_Report.docx`).

## Key Data Preparation Steps
1. **Data Quality Audit:** Confirmed 0 missing values, 0 duplicate rows, and 0 duplicate `EmployeeNumber` IDs.
2. **Noise Reduction:** Dropped 3 zero-variance columns (`EmployeeCount`, `Over18`, `StandardHours`).
3. **Standardization:** Converted all headers to `snake_case` and cleaned text formatting (`Travel_Rarely` → `Travel Rarely`).
4. **Feature Engineering:** Decoded 5 ordinal survey scales into readable labels, added binary flags (`attrition_flag`, `overtime_flag`), and created HR segments (`age_group`, `tenure_group`, `income_bracket`).
5. **Validation & Outlier Profiling:** Verified 0 logical tenure violations and profiled 114 high-income executive records via IQR (retained as valid compensation).

## Quick Validation Summary
| Department | Headcount | Attrition Count | Attrition Rate | Avg Monthly Income |
| :--- | :---: | :---: | :---: | :---: |
| Human Resources | 63 | 12 | 19.05% | $6,654.51 |
| Research & Development | 961 | 133 | 13.84% | $6,281.25 |
| Sales | 446 | 92 | 20.63% | $6,959.17 |
