# 🛒 Blinkit Grocery Sales & Marketing Analytics

## 📌 Project Overview

This project focuses on analyzing Blinkit grocery sales, product performance, customer feedback, delivery operations, and marketing campaign effectiveness using data analytics tools.

The objective is to transform raw grocery sales data into meaningful business insights through data cleaning, SQL analysis, Python preprocessing, and interactive Power BI dashboards.

The analysis covers ₹4.97M in total revenue across 5,000 orders, providing insights into sales trends, product performance, delivery efficiency, customer satisfaction, and marketing ROI.

## 🎯 Business Objectives

- Analyze overall grocery sales and revenue performance.
- Identify top-performing product categories and brands.
- Evaluate outlet and product profitability.
- Understand customer purchasing patterns and feedback.
- Monitor delivery performance and reasons for delays.
- Analyze marketing expenditure and campaign effectiveness.
- Identify opportunities to improve business performance.

## 🛠️ Tools & Technologies

- **Power BI:** Interactive dashboards, data modeling, KPI visualization, and business reporting.
- **Python (Pandas):** Data preprocessing, data cleaning, date standardization, and exploratory data analysis.
- **SQL:** Database management, analytical queries, KPI validation, and business analysis.
- **Excel:** Dataset inspection, data organization, and preliminary analysis.
- **DAX:** Calculated measures and business performance indicators.

## 📂 Dataset

**Source:** [Blinkit Sales Dataset – Kaggle](https://www.kaggle.com/datasets/akxiit/blinkit-sales-dataset)

The project uses 8 relational CSV files containing more than 98,000 records across multiple business entities.

### Dataset Tables

1. Orders
2. Products
3. Customers
4. Delivery
5. Feedback
6. Marketing
7. OrderItems
8. Inventory

## 🧹 Data Cleaning & Preparation

Python (Pandas) was used to prepare the raw datasets for analysis.

Key preprocessing steps:

- Loaded and inspected all 8 CSV files.
- Standardized date columns with inconsistent date formats.
- Handled missing values in delivery-related columns.
- Removed unwanted whitespace and newline characters from text columns.
- Cleaned and standardized column names.
- Generated cleaned output files for Power BI integration.

## 📊 Key Performance Indicators (KPIs)

| KPI | Value |
|---|---:|
| Total Revenue | ₹4.97M |
| Total Orders | 5,000 |
| Total Customers | 2,500 |
| Average Order Value | ₹994.48 |
| On-time Delivery | 69.40% |
| Items Sold | 10,034 |
| Average Margin | 27.78% |
| Average Customer Rating | 3.34 ⭐ |
| Marketing Spend | ₹16.32M |
| Campaign ROAS | 1.97x |

## 📈 Power BI Dashboard

The interactive dashboard consists of four analytical pages.

### 1. Business Overview
- Total revenue and order KPIs.
- Monthly revenue trends.
- Product category distribution.
- Delivery status analysis.

### 2. Product Analysis
- Revenue by product category.
- Top-performing brands.
- Product profitability analysis.
- Product performance comparison.

### 3. Delivery & Customer Feedback
- On-time delivery percentage.
- Delivery delay reasons.
- Customer satisfaction by segment.
- Customer feedback analysis.

### 4. Revenue & Marketing Analysis
- Marketing expenditure versus revenue.
- Campaign Return on Ad Spend (ROAS).
- Clicks versus conversions.
- Marketing channel performance.

## 💡 Key Business Insights

The analysis focuses on answering the following business questions:

1. Which product categories generate the highest revenue?
2. Which brands contribute most to overall sales?
3. How efficiently are customer orders being delivered?
4. What are the major reasons for delivery delays?
5. How satisfied are customers with the shopping experience?
6. Which marketing channels generate better returns?
7. How effectively is marketing expenditure converted into revenue?

## 📁 Project Structure

```text
Blinkit-Grocery-Analytics/
│
├── Dataset/
│   ├── Orders.csv
│   ├── Products.csv
│   ├── Customers.csv
│   ├── Delivery.csv
│   ├── Feedback.csv
│   ├── Marketing.csv
│   ├── OrderItems.csv
│   └── Inventory.csv
│
├── Python/
│   └── Data_Cleaning.ipynb
│
├── SQL/
│   └── Blinkit_Analysis.sql
│
├── PowerBI/
│   └── Blinkit_Dashboard.pbix
│
├── Screenshots/
│   ├── Business_Overview.png
│   ├── Product_Analysis.png
│   ├── Delivery_Feedback.png
│   └── Marketing_Analysis.png
│
└── README.md
```

*Note: Adjust file and folder names to match the actual files in your repository.*

## ⚙️ How to Run the Project

1. Download the dataset from Kaggle.
2. Extract the CSV files into the Dataset folder.
3. Open the Python notebook using Jupyter Notebook and execute the preprocessing steps.
4. Import the cleaned datasets into your SQL database.
5. Execute the SQL queries to perform business analysis.
6. Open the Power BI dashboard file.
7. Connect the cleaned datasets and refresh the dashboard.
8. Explore the four dashboard pages to understand the business insights.

## 📚 Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- SQL Querying
- Data Modeling
- DAX Measures
- Data Visualization
- Business Intelligence
- KPI Analysis
- Marketing Performance Analysis
- Business Problem Solving

## 👩‍💻 Author

**D.Anusha**  
Aspiring Data Analyst

**Technical Skills:** Python | Pandas | SQL | Power BI | Excel | PostgreSQL | MySQL | SQL Server

**GitHub:** [anusha231208](https://github.com/anusha231208)

## 🙏 Acknowledgements

- Dataset source: [Kaggle – Blinkit Sales Dataset](https://www.kaggle.com/datasets/akxiit/blinkit-sales-dataset)
- Project reference and inspiration: Parag Varshney's Blinkit Grocery Sales & Marketing Analytics project.

