# Synthetic E-Commerce Data Analysis | SQL Project

##  Project Overview

This project focuses on analysing a synthetic e-commerce dataset using MySQL to understand business performance, customer purchasing behaviour, product sales, payment methods, shipping operations and product returns.

The objective is to extract meaningful business insights from multiple related datasets using SQL queries and identify opportunities to improve business performance, customer retention and operational efficiency.

The project follows a complete SQL workflow, including database creation, table creation, data import, data verification, data cleaning and business analysis.

##  Project Objectives

- Analyse overall revenue generated from delivered orders.
- Identify the highest revenue-generating product categories.
- Analyse customer spending behaviour.
- Compare revenue generated through different sales channels.
- Identify monthly revenue trends.
- Understand customer payment preferences.
- Analyse order status distribution.
- Identify the best-selling products.
- Evaluate shipping carrier performance.
- Identify the most common product return reasons.

##  Tools & Technologies

- MySQL
- MySQL Workbench
- SQL
- CSV Files

##  Database Structure

The project contains seven relational tables:

| Table Name | Description |
|---|---|
| Customers | Customer personal and registration details |
| Products | Product information, categories and pricing |
| Orders | Order details, dates, status and amounts |
| Order_Items | Products and quantities associated with orders |
| Payments | Payment methods, amounts and payment status |
| Shipments | Shipping carrier and delivery information |
| Returns | Product return reasons and refund details |

### Database Relationships

- Customers → Orders
- Orders → Order_Items
- Products → Order_Items
- Orders → Payments
- Orders → Shipments
- Order_Items → Returns

Primary Keys (PK) and Foreign Keys (FK) were used to establish relationships and maintain referential integrity between the tables.

##  Project Workflow

**1. Database Creation**
- Created the `synthetic_ecommerce` database.
- Selected the database for further operations.

**2. Table Creation**
- Created seven relational tables.
- Defined appropriate data types.
- Established Primary Keys and Foreign Keys.
- Used InnoDB storage engine.

**3. Data Import**
- Imported CSV files into their respective tables using `LOAD DATA LOCAL INFILE`.
- Imported customer, product, order, order item, payment, shipment and return records.

**4. Data Verification**
- Checked the total number of records in each table.
- Verified imported data using SELECT statements.

**5. Data Cleaning**
- Checked missing values across all seven tables.
- Identified missing product weight and delivery date values.
- Handled empty values during import using `NULLIF()`.
- Reviewed data completeness before performing business analysis.

**6. Business Analysis**
- Developed SQL queries to answer 10 business-related questions.
- Used aggregate functions, JOINs, GROUP BY, HAVING, CTEs and window functions to analyse the data.

##  SQL Concepts Used

- CREATE DATABASE and CREATE TABLE
- Primary Key and Foreign Key
- LOAD DATA LOCAL INFILE
- SELECT and WHERE
- Aggregate Functions (SUM, COUNT, AVG)
- INNER JOIN
- GROUP BY and ORDER BY
- HAVING
- Common Table Expressions (CTE)
- Window Functions
- DENSE_RANK()
- Date Functions (YEAR and MONTH)
- NULLIF()

##  Business Analysis

The project addresses the following 10 business questions:

1. What is the total revenue generated from delivered orders?
2. Which product categories generate the highest revenue?
3. Who are the top customers based on their total spending?
4. Which sales channel generates the highest revenue?
5. How does revenue change month by month?
6. Which payment method is used most frequently by customers?
7. How are orders distributed across different order statuses?
8. Which 10 products have the highest sales quantity?
9. Which shipping carriers handle the highest number of shipments?
10. What are the most common reasons for product returns?

##  Key Findings & Insights

- **Total Revenue:** The business generated approximately **42.82 million** in revenue from successfully delivered orders.
- **Product Category Performance:** Tents was the highest revenue-generating category, contributing approximately **9.16 million**, while Lighting generated the lowest revenue at approximately **1.07 million**.
- **Sales Channel Performance:** The Web channel generated the highest revenue of approximately **23.67 million**, followed by the App channel with approximately **17.41 million**.
- **Monthly Revenue Trend:** November 2025 recorded the highest monthly revenue of approximately **2.82 million**, followed by December 2025 with approximately **2.78 million**.
- **Product Performance:** Tundra Hydration Pack (Moss) was the best-selling product, with **19,271 units sold**.
- **Payment Analysis:** Card payments were the most frequently used payment method, with 46,693 transactions.
- **Order Status:** Delivered orders represented the largest order status category.
- **Shipping Analysis:** UPS handled the highest number of shipments among the shipping carriers.
- **Return Analysis:** Wrong size was the most common product return reason, accounting for 2,364 returns.

##  Business Recommendations

1. **Strengthen Online Sales:** Focus on improving the website shopping experience and online promotions, as the Web channel generates the highest revenue.

2. **Improve Customer Retention:** Introduce loyalty rewards and personalised offers to encourage repeat purchases, especially among high-value customers.

3. **Reduce Product Returns:** Provide accurate size charts, detailed product descriptions and clear product images to reduce size-related returns.

