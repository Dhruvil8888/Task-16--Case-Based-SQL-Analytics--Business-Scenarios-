# Task 16: Case-Based SQL Analytics (Business Scenarios)

## 📌 Project Overview
This project demonstrates how SQL is used to solve **real-world business problems** through analytical queries.  
A simulated sales system is analyzed to extract insights for decision-making.

---

## 🛠 Tools & Technologies
- **Primary:** MySQL 8+ / PostgreSQL  
- **Alternatives:** Google BigQuery Sandbox, SQLite (limited support)

---

## 📂 Repository Structure
- `task16_case_based_sql_analytics.sql` → SQL analytics queries  
- `README.md` → Documentation & business report

---

## 🎯 Business Objectives
- Analyze product sales performance
- Track monthly revenue trends
- Identify inactive customers
- Detect high-value customers
- Support management-level decision making

---

## 🗄 Database Schema
**Tables Used**
- customers
- products
- orders

---

## 🧪 Key SQL Analytics Queries

### Top-Selling Products
```sql
SELECT p.product_name, SUM(o.quantity) AS total_sold
FROM orders o
JOIN products p ON o.product_id = p.product_id
GROUP BY p.product_name
ORDER BY total_sold DESC;
Monthly Revenue Trend
SELECT DATE_FORMAT(o.order_date, '%Y-%m') AS month,
SUM(o.quantity * p.price) AS revenue
FROM orders o
JOIN products p ON o.product_id = p.product_id
GROUP BY month;
Inactive Customers
SELECT c.customer_name
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
High-Value Customers
SELECT c.customer_name,
SUM(o.quantity * p.price) AS total_spent
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN products p ON o.product_id = p.product_id
GROUP BY c.customer_name
HAVING total_spent > 40000;
📊 Business Insights Summary
Electronics drive the majority of revenue

Revenue shows a positive monthly growth trend

Some customers are inactive and need engagement

High-value customers can be retained through loyalty programs

▶ How to Run
Open MySQL Workbench (8+)

Select database intern_training_db

Execute task16_case_based_sql_analytics.sql

Review query outputs for insights

🚀 Skills Demonstrated
Business analytics using SQL

Joins, aggregates, grouping

Revenue and customer analysis

Data-driven decision support

✅ Final Outcome
By completing this task, the intern:

Solves real business problems using SQL

Translates data into insights

Thinks like a data analyst / business analyst

Is ready for analytics-driven roles
