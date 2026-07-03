# 🛍️ Retail Customer Behavior Analysis

End-to-end analytics project on a retail customer transactions dataset, covering data cleaning and feature engineering in Python, business-question analysis in SQL, and an interactive Power BI dashboard.

## 📌 Project Overview

This project analyzes ~3,900 customer transaction records from a retail dataset to understand purchasing patterns, customer segmentation, subscription behavior, and product/category performance. The workflow moves from raw data through cleaning and feature engineering (Python/pandas), into structured business-question querying (SQL), and finally into a visual dashboard (Power BI) for stakeholder-facing exploration.

## 📊 Dataset

- **Records:** 3,900 customer transactions
- **Columns:** 18, including customer demographics (age, gender), purchase details (item, category, amount), product feedback (review rating), and behavioral attributes (subscription status, discount usage, previous purchases, purchase frequency)
- **File:** `retail_customer_behavior_dataset.csv`

## 🛠️ Tools & Tech Stack

| Stage | Tools |
|---|---|
| 🐍 Data Cleaning & Feature Engineering | Python, Pandas |
| 🗄️ Business Analysis | SQL (MySQL) |
| 📈 Dashboard & Visualization | Power BI |

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)

## 📁 Repository Structure

```
├── Retail_Customer_Behavior_Analysis.ipynb   # Data cleaning & feature engineering
├── retail_customer_behavior_dataset.csv      # Raw dataset
├── retail_customer_behavior_queries.sql      # Business-question SQL queries
├── retail_customer_behavior_dashboard.pbix   # Power BI dashboard
└── README.md
```

## ⚙️ Workflow

### 1️⃣ Data Cleaning & Feature Engineering (Python)
- Loaded and inspected the dataset (`.info()`, `.describe()`, null checks)
- Imputed missing `review_rating` values using the **median rating within each product category**, rather than a blanket global fill
- Standardized column names to snake_case for consistency
- Engineered `age_group` (Young Adult / Adult / Middle-aged / Senior) using quantile binning on `age`
- Engineered `purchase_frequency_days`, converting categorical purchase frequency labels (e.g., "Weekly", "Fortnightly") into a numeric day-based measure
- Identified that `discount_applied` and `promo_code_used` were fully correlated and dropped the redundant column
- Set up database connectivity (SQLAlchemy) for MySQL, PostgreSQL, and SQL Server to move cleaned data into a relational database for querying

### 2️⃣ Business Analysis (SQL)
Ten targeted business questions were answered using SQL, including:
- Revenue split by gender
- Customers who used a discount but still spent above the average purchase amount
- Top 5 products by average review rating
- Average purchase amount: Standard vs. Express shipping
- Spending comparison between subscribed vs. non-subscribed customers
- Products with the highest discount usage rate
- Customer segmentation (New / Returning / Loyal) based on purchase history
- Top 3 most purchased products within each category (using window functions)
- Relationship between repeat buying (5+ previous purchases) and subscription status
- Revenue contribution by age group

✅ Full queries are available in `retail_customer_behavior_queries.sql`.

### 3️⃣ Dashboard (Power BI)
An interactive single-page dashboard built on the cleaned dataset, featuring:
- KPI summary cards
- Category-wise breakdown (donut chart)
- Purchase and revenue comparisons (clustered column and bar charts)
- Filters for gender, category, subscription status, and other key dimensions (slicers)

## 🚀 How to Explore This Project

1. **Notebook:** Open `Retail_Customer_Behavior_Analysis.ipynb` to see the cleaning and feature engineering steps.
2. **SQL:** Run `retail_customer_behavior_queries.sql` against a MySQL instance loaded with the cleaned dataset to reproduce the business-question results.
3. **Dashboard:** Open `retail_customer_behavior_dashboard.pbix` in Power BI Desktop to interact with the visuals and filters.

## 🧠 Key Skills Demonstrated

- Data cleaning and handling missing values with context-aware imputation
- Feature engineering from categorical data
- SQL querying: aggregations, subqueries, CTEs, and window functions
- Dashboard design and data visualization in Power BI
- End-to-end analytics workflow across multiple tools

## 👤 Author

**G Prithivi Rajan**
BCA, Presidency College (Autonomous), Bengaluru

---

*Note: This project uses a sample retail dataset for educational and portfolio purposes.*
