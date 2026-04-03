# Customer Data Analysis Project

## Project Title
Customer Data Processing and Exploratory Data Analysis using Python

## Objective
This project focuses on loading, cleaning, analyzing, and visualizing customer transaction data using Python.  
The main goal is to understand customer behavior, churn patterns, income trends, and purchase frequency.

---

## Dataset Files Used
- `customer_data (PR-1).json`
- `customer_data-PR-1 (1).csv`
- `customer_data-PR-1.sql`

---

## Tools & Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQLite3
- Jupyter Notebook

---

## Project Workflow

### 1. Import Libraries
Used Python libraries for:
- data handling
- visualization
- database connection

### 2. Load Dataset
The dataset was loaded from CSV / JSON / SQL format into a Pandas DataFrame.

### 3. Data Cleaning
Performed:
- column name cleaning
- missing value checking
- datatype checking
- duplicate checking

### 4. Data Understanding
Checked:
- shape of data
- column names
- basic information
- summary statistics

### 5. Exploratory Data Analysis (EDA)
Created visualizations to understand:
- Age distribution
- Income distribution
- Gender comparison
- Churn behavior
- Purchase patterns

### 6. SQL Data Handling
Connected dataset with SQLite and tested SQL queries for basic data extraction.

---

## Main Columns in Dataset
- `customer_id`
- `age`
- `gender`
- `income`
- `purchase_frequency`
- `avg_order_value`
- `tenure_months`
- `churn`

---

## Key Analysis Performed
- Histogram of age
- Histogram of income
- Gender-based analysis
- Churn relationship with income
- Purchase behavior comparison

---

## Common Errors Solved During Project
Some common issues were fixed:
- `KeyError: 'Age'`
- `KeyError: 'Income'`
- `ValueError` in Seaborn plots
- SQL table loading issue
- `ModuleNotFoundError: ydata_profiling`

These errors happened because actual column names were in lowercase:
- `age` instead of `Age`
- `income` instead of `Income`
- `gender` instead of `Gender`

---

## Final Outcome
The project successfully:
- loaded the dataset
- cleaned the data
- created visualizations
- identified column naming issues
- generated analysis outputs

---

## Conclusion
This project helped in understanding how Python can be used for:
- real-world data cleaning
- customer analysis
- plotting graphs
- solving beginner-level data errors

It is a beginner-friendly data analysis project suitable for academic submission.

---

## Author
Prepared for academic/project submission.
