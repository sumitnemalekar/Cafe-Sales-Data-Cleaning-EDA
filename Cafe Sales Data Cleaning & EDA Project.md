# Cafe Sales Data Cleaning & EDA Project

This project is about cleaning messy cafe sales data and exploring it to find useful insights. The dataset had missing values, wrong data types, and incorrect entries. After cleaning, we performed EDA to understand sales patterns.

## **Steps Performed**

### 1. **Data Cleaning**
* Checked for missing values
* Checked duplicates
* Verified data ranges like Year, Engine Size, Mileage and Price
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

## **Tools Used**
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Files

* `.ipynb` notebook with the full analysis
* Dataset file (`.csv`)
* README file
---

---

## How to Run the Notebook

1. Install the required libraries:

```
pip install pandas numpy matplotlib seaborn
```

2. Open Jupyter Notebook
3. Run each cell one by one

---

## Author
Sumit Nemalekar 
MSc Physics | Beginner Data Analyst 
Python • SQL • Data Cleaning • Data Visualisation
