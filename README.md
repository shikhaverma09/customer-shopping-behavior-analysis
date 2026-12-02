# Customer Shopping Behavior Analysis

## Project Overview

This project analyzes customer shopping behavior to identify purchasing patterns, customer preferences, revenue distribution, and opportunities to improve customer engagement and retention.

## Business Objective

To understand how consumer shopping data can be leveraged to identify trends, improve customer engagement, and optimize marketing and product strategies.

## Dataset Overview

- Total customer records: 3,900
- Original columns: 18
- Columns after transformation: 19
- Data includes customer demographics, purchase amounts, product categories, review ratings, discounts, subscription status, and purchase frequency.

## Tools and Technologies

- Python
- Pandas
- Google Colab
- MySQL
- MySQL Workbench

## Project Workflow

### 1. Data Cleaning and Preparation — Python

- Performed initial data exploration.
- Handled missing review ratings using category-wise median imputation.
- Standardized column names.
- Created age groups and purchase frequency features.
- Removed redundant columns.
- Exported the cleaned dataset.

### 2. Database Management — MySQL

- Created a dedicated database.
- Imported 3,900 cleaned customer records.
- Validated record counts, data types, customer ID uniqueness, and essential missing values.

### 3. Business Analysis — SQL

Analyzed 10 business questions covering:

1. Revenue by gender.
2. Above-average spending among discount users.
3. Top five products by average review rating.
4. Spending by shipping type.
5. Subscriber vs. non-subscriber spending.
6. Products with the highest discount usage.
7. Customer segmentation and loyalty.
8. Top three products within each category.
9. Subscription behavior among repeat buyers.
10. Revenue contribution by age group.

## SQL Skills Demonstrated

- Aggregate functions
- GROUP BY and ORDER BY
- Subqueries
- CASE WHEN statements
- Common Table Expressions (CTEs)
- Window functions
- Customer segmentation
- Percentage calculations

## Project Files

| File | Description |
|---|---|
| Customer_Shopping_Behaviour_Analysis.ipynb | Python data cleaning and transformation |
| customer_shopping_cleaned.csv | Cleaned dataset |
| customer_shopping_analysis.sql | SQL business analysis |

## Learning Outcomes

- Data cleaning and feature engineering using Python.
- Database management and data validation using MySQL.
- Translating business questions into SQL queries.
- Analyzing customer behavior to support business decisions.

## Acknowledgements

This project was inspired by Amlan Mohanty's Data Analytics Portfolio Project tutorial. The implementation was adapted using Google Colab and MySQL for data preparation, database management, and business analysis.

[Reference Tutorial](https://www.youtube.com/watch?v=5PrZvPeUw60)


