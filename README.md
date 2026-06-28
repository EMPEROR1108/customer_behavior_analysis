# customer_behavior_analysis
Data Analytics project showcasing customer behavior analysis  using python, sql , power Bi.

# Customer Shopping Data Analytics Project

## Overview

This project demonstrates an end-to-end Data Analytics workflow using Python, SQL, MySQL, and Power BI. The objective is to analyze customer shopping behavior, identify purchasing patterns, generate business insights, and present the findings through an interactive dashboard and a detailed analytical report.

The project covers the complete analytics pipeline, from data loading and cleaning to visualization and reporting.

---

## Dataset

The dataset contains customer shopping transactions with information such as:

* Customer ID
* Age and Gender
* Product Category
* Item Purchased
* Purchase Amount
* Payment Method
* Shipping Type
* Discount Applied
* Subscription Status
* Previous Purchases
* Review Rating
* Season

The data is used to analyze customer behavior, revenue trends, product performance, and purchasing patterns.

---

## Tools & Technologies

* **Python**

  * Pandas
  * NumPy
  * Matplotlib
  * Seaborn

* **MySQL**

  * SQL Queries
  * Data Analysis

* **Power BI**

  * Interactive Dashboard
  * Business Visualizations

* **Jupyter Notebook**

  * Data Exploration
  * Analysis

---

## Project Workflow

### 1. Data Loading

* Imported the dataset into Python using Pandas.
* Performed an initial inspection of the data structure.

### 2. Exploratory Data Analysis (EDA)

* Checked data types and missing values.
* Generated descriptive statistics.
* Explored customer demographics and purchasing behavior.
* Visualized distributions and relationships between variables.

### 3. Data Cleaning

* Removed duplicate records.
* Handled missing values.
* Corrected data types.
* Prepared the dataset for analysis.

### 4. SQL Analysis (MySQL)

Imported the cleaned dataset into MySQL and executed SQL queries to answer business questions, including:

* Revenue by category
* Customer segmentation
* Subscription analysis
* Discount analysis
* Product performance
* Seasonal sales trends
* Top-selling products
* Customer purchase behavior

### 5. Power BI Dashboard

Developed an interactive dashboard to visualize key business metrics and insights.

Dashboard includes:

* Total Revenue
* Total Customers
* Average Purchase Amount
* Revenue by Category
* Sales by Age Group
* Gender Distribution
* Subscription Analysis
* Top Products
* Seasonal Sales
* Discount Analysis
* Interactive Filters (Slicers)

### 6. Report Generation

Prepared a comprehensive report summarizing:

* Business insights
* Key findings
* Customer behavior trends
* Recommendations based on the analysis

---

## Key Results

* Identified the highest revenue-generating product categories.
* Analyzed customer spending across different age groups and genders.
* Evaluated the impact of discounts on purchasing behavior.
* Examined subscription trends among customers.
* Identified top-performing products and seasonal sales patterns.
* Developed actionable insights to support business decision-making.

---

## Project Structure

```
Customer-Shopping-Analytics/
│
├── Dataset/
│   └── customer_shopping.csv
│
├── Jupyter_Notebooks/
│   └── Customer_Shopping_Analysis.ipynb
│
├── SQL/
│   └── SQL_Queries.sql
│
├── PowerBI/
│   └── Customer_Shopping_Dashboard.pbix
│
├── Report/
│   └── Project_Report.pdf
│
└── README.md
```

---

## How to Run

1. Clone this repository.
2. Install the required Python libraries.

```bash
pip install pandas numpy matplotlib seaborn mysql-connector-python sqlalchemy pymysql
```

3. Open the Jupyter Notebook.
4. Load the dataset.
5. Run all notebook cells to perform EDA and data cleaning.
6. Import the cleaned dataset into MySQL.
7. Execute the SQL queries provided in the SQL folder.
8. Open the Power BI (.pbix) file to explore the interactive dashboard.

---

## Future Improvements

* Predict customer purchase behavior using Machine Learning.
* Build a sales forecasting model.
* Deploy an interactive dashboard using Power BI Service.
* Automate data refresh and reporting.

---

## Author

**Vaibhav Bhalerao**

Aspiring Data Analyst | Python | SQL | Power BI | Data Visualization

---

## License

This project is created for educational and portfolio purposes.
