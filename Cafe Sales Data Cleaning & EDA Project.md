# Cafe Sales Data Cleaning & EDA Project

This project is about cleaning messy cafe sales data and exploring it to find useful insights. The dataset had missing values, wrong data types, and incorrect entries. After cleaning, we performed EDA to understand sales patterns.

## **Steps Performed**

### 1. **Data Cleaning**
- Removed rows with missing values in key columns
- Filled missing values in `Payment Method` and `Location` with "Unknown"
- Converted `Quantity`, `Price`, `Total Spent` to numeric type
- Fixed `ERROR` and `UNKNOWN` entries
- Converted `Transaction Date` to proper datetime format

### 2. **Data Validation**
- Checked for duplicates
- Removed invalid transaction dates and items
- Ensured all IDs are unique

### 3. **Exploratory Data Analysis (EDA)**
- Visualized missing values before & after cleaning
- Checked item distribution
- Analysed payment methods and locations
- Studied sales trends month-wise
- Categorized transactions by size (Small, Medium, Large)
- Analysed sales by day, month, and year

---

## **Key Insights**
- **Most sold item:** Coffee
- **Popular payment:** Credit Card
- **Top location:** In-store sales
- **Busiest month:** October
- **Transaction sizes:** Mostly Medium ($5-$10)
- **Sales trend:** Highest in mid-year

---

## **Tools Used**
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## **How to Run**
-Install the required libraries:
-pip install pandas numpy matplotlib seaborn
-Open Jupyter Notebook
-Run each cell one by one

---

## Author
Sumit Nemalekar 
MSc Physics | Beginner Data Analyst 
Python • SQL • Data Cleaning • Data Visualisation