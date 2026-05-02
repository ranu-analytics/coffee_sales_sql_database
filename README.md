# ☕ Ranu's Coffee — Retail Coffee Sales Analysis (SQL)

![SQL](https://img.shields.io/badge/Tool-SQL-blue) ![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📌 Project Overview

This project analyzes retail coffee sales data across multiple Indian cities to help **Ranu's Coffee** — a fictional coffee brand — understand its market performance and identify the best cities for business expansion.

The analysis was performed entirely using **SQL (PostgreSQL)**, focusing on revenue trends, customer behavior, product performance, and city-level market potential.

---

## 🎯 Objective

To analyze coffee sales data and answer key business questions such as:
- Which cities generate the most revenue?
- Which products sell the most?
- Where should the business expand next?

---

## 🗃️ Database Schema

The project uses 4 relational tables:

| Table | Description |
|---|---|
| `city_coffee` | City details — population, estimated rent, city rank |
| `customers_coffee` | Customer details — name and city |
| `products_coffee` | Product catalog — name and price |
| `sales_coffee` | Transaction records — date, product, customer, total, rating |

### Schema Setup

```sql
CREATE TABLE city_coffee
(
    city_id        INT PRIMARY KEY,
    city_name      VARCHAR(15),
    population     BIGINT,
    estimated_rent FLOAT,
    city_rank      INT
);

CREATE TABLE customers_coffee
(
    customer_id   INT PRIMARY KEY,
    customer_name VARCHAR(25),
    city_id       INT,
    CONSTRAINT fk_city FOREIGN KEY (city_id) REFERENCES city_coffee(city_id)
);

CREATE TABLE products_coffee
(
    product_id   INT PRIMARY KEY,
    product_name VARCHAR(35),
    Price        FLOAT
);

CREATE TABLE sales_coffee
(
    sale_id     INT PRIMARY KEY,
    sale_date   DATE,
    product_id  INT,
    customer_id INT,
    total       FLOAT,
    rating      INT,
    CONSTRAINT fk_products  FOREIGN KEY (product_id)  REFERENCES products_coffee(product_id),
    CONSTRAINT fk_customers FOREIGN KEY (customer_id) REFERENCES customers_coffee(customer_id)
);
```

---

## 📊 Business Questions & SQL Queries

---

### Q1. Coffee Consumers Count
**How many people in each city are estimated to consume coffee, given that 25% of the population does?**

```sql
SELECT
    city_name,
    ROUND((population * 0.25) / 1000000, 2) AS coffee_consumers_in_millions,
    city_rank
FROM city_coffee
ORDER BY 2 DESC;
```

---

### Q2. Total Revenue from Coffee Sales
**What is the total revenue generated from coffee sales across all cities in the last quarter of 2023?**

```sql
-- Overall Revenue
SELECT
    SUM(total) AS total_revenue
FROM sales_coffee
WHERE EXTRACT(YEAR FROM sale_date) = 2023
  AND EXTRACT(QUARTER FROM sale_date) = 4;

-- Revenue by City
SELECT
    ci.city_name,
    SUM(s.total) AS total_revenue
FROM sales_coffee AS s
JOIN customers_coffee AS c ON s.customer_id = c.customer_id
JOIN city_coffee AS ci ON ci.city_id = c.city_id
WHERE EXTRACT(YEAR FROM s.sale_date) = 2023
  AND EXTRACT(QUARTER FROM s.sale_date) = 4
GROUP BY 1
ORDER BY 2 DESC;
```

---

### Q3. Sales Count for Each Product
**How many units of each coffee product have been sold?**

```sql
SELECT
    p.product_name,
    COUNT(s.sale_id) AS total_orders
FROM products_coffee AS p
LEFT JOIN sales_coffee AS s ON s.product_id = p.product_id
GROUP BY 1
ORDER BY 2 DESC;
```

---

### Q4. Average Sales Amount per City
**What is the average sales amount per customer in each city?**

```sql
SELECT
    ci.city_name,
    SUM(s.total)                          AS total_revenue,
    COUNT(DISTINCT s.customer_id)         AS total_cx,
    ROUND(
        SUM(s.total)::NUMERIC /
        COUNT(DISTINCT s.customer_id)::NUMERIC
    , 2)                                  AS avg_sale_pr_cx
FROM sales_coffee AS s
JOIN customers_coffee AS c ON s.customer_id = c.customer_id
JOIN city_coffee AS ci ON ci.city_id = c.city_id
GROUP BY 1
ORDER BY 2 DESC;
```

---

### Q5. City Population and Coffee Consumers (25%)
**Provide a list of cities along with their populations and estimated coffee consumers vs current customers.**

```sql
WITH city_table AS (
    SELECT
        city_name,
        ROUND((population * 0.25) / 1000000, 2) AS coffee_consumers
    FROM city_coffee
),
customers_table AS (
    SELECT
        ci.city_name,
        COUNT(DISTINCT c.customer_id) AS unique_cx
    FROM sales_coffee AS s
    JOIN customers_coffee AS c ON c.customer_id = s.customer_id
    JOIN city_coffee AS ci ON ci.city_id = c.city_id
    GROUP BY 1
)
SELECT
    customers_table.city_name,
    city_table.coffee_consumers AS coffee_consumer_in_millions,
    customers_table.unique_cx
FROM city_table
JOIN customers_table ON city_table.city_name = customers_table.city_name;
```

---

### Q6. Top Selling Products by City
**What are the top 3 selling products in each city based on sales volume?**

```sql
SELECT *
FROM (
    SELECT
        ci.city_name,
        p.product_name,
        COUNT(s.sale_id) AS total_orders,
        DENSE_RANK() OVER (PARTITION BY ci.city_name ORDER BY COUNT(s.sale_id) DESC) AS rank
    FROM sales_coffee AS s
    JOIN products_coffee AS p ON s.product_id = p.product_id
    JOIN customers_coffee AS c ON c.customer_id = s.customer_id
    JOIN city_coffee AS ci ON ci.city_id = c.city_id
    GROUP BY 1, 2
) AS t1
WHERE rank <= 3;
```

---

### Q7. Customer Segmentation by City
**How many unique customers are there in each city who have purchased coffee products?**

```sql
SELECT
    ci.city_name,
    COUNT(DISTINCT c.customer_id) AS unique_cx
FROM city_coffee AS ci
LEFT JOIN customers_coffee AS c ON c.city_id = ci.city_id
JOIN sales_coffee AS s ON s.customer_id = c.customer_id
WHERE s.product_id IN (1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14)
GROUP BY 1;
```

---

### Q8. Average Sale vs Rent
**Find each city and their average sale per customer and average rent per customer.**

```sql
WITH city_table AS (
    SELECT
        ci.city_name,
        SUM(s.total)                          AS total_revenue,
        COUNT(DISTINCT s.customer_id)         AS total_cx,
        ROUND(
            SUM(s.total)::NUMERIC /
            COUNT(DISTINCT s.customer_id)::NUMERIC
        , 2)                                  AS avg_sale_pr_cx
    FROM sales_coffee AS s
    JOIN customers_coffee AS c ON s.customer_id = c.customer_id
    JOIN city_coffee AS ci ON ci.city_id = c.city_id
    GROUP BY 1
),
city_rent AS (
    SELECT city_name, estimated_rent
    FROM city_coffee
)
SELECT
    cr.city_name,
    cr.estimated_rent,
    ct.total_cx,
    ct.avg_sale_pr_cx,
    ROUND(cr.estimated_rent::NUMERIC / ct.total_cx::NUMERIC, 2) AS avg_rent_per_cx
FROM city_rent AS cr
JOIN city_table AS ct ON cr.city_name = ct.city_name
ORDER BY 4 DESC;
```

---

### Q9. Monthly Sales Growth
**Calculate the percentage growth (or decline) in sales over different months by each city.**

```sql
WITH monthly_sales AS (
    SELECT
        ci.city_name,
        EXTRACT(MONTH FROM sale_date) AS month,
        EXTRACT(YEAR FROM sale_date)  AS year,
        SUM(s.total)                  AS total_sale
    FROM sales_coffee AS s
    JOIN customers_coffee AS c ON c.customer_id = s.customer_id
    JOIN city_coffee AS ci ON ci.city_id = c.city_id
    GROUP BY 1, 2, 3
    ORDER BY 1, 3, 2
),
growth_ratio AS (
    SELECT
        city_name,
        month,
        year,
        total_sale AS cr_month_sale,
        LAG(total_sale, 1) OVER (PARTITION BY city_name ORDER BY year, month) AS last_month_sale
    FROM monthly_sales
)
SELECT
    city_name,
    month,
    year,
    cr_month_sale,
    last_month_sale,
    ROUND(
        (cr_month_sale - last_month_sale)::NUMERIC / last_month_sale::NUMERIC * 100
    , 2) AS growth_ratio
FROM growth_ratio
WHERE last_month_sale IS NOT NULL;
```

---

### Q10. Market Potential Analysis
**Identify the top 3 cities based on highest sales — return city name, total sale, total rent, total customers, estimated coffee consumers.**

```sql
WITH city_table AS (
    SELECT
        ci.city_name,
        SUM(s.total)                          AS total_revenue,
        COUNT(DISTINCT s.customer_id)         AS total_cx,
        ROUND(
            SUM(s.total)::NUMERIC /
            COUNT(DISTINCT s.customer_id)::NUMERIC
        , 2)                                  AS avg_sale_pr_cx
    FROM sales_coffee AS s
    JOIN customers_coffee AS c ON s.customer_id = c.customer_id
    JOIN city_coffee AS ci ON ci.city_id = c.city_id
    GROUP BY 1
    ORDER BY 2 DESC
),
city_rent AS (
    SELECT
        city_name,
        estimated_rent,
        ROUND((population * 0.25) / 1000000, 3) AS estimated_coffee_consumer_in_millions
    FROM city_coffee
)
SELECT
    cr.city_name,
    total_revenue,
    cr.estimated_rent                         AS total_rent,
    ct.total_cx,
    estimated_coffee_consumer_in_millions,
    ct.avg_sale_pr_cx,
    ROUND(cr.estimated_rent::NUMERIC / ct.total_cx::NUMERIC, 2) AS avg_rent_per_cx
FROM city_rent AS cr
JOIN city_table AS ct ON cr.city_name = ct.city_name
ORDER BY 2 DESC;
```

---

## 🔍 Key SQL Concepts Used

- `JOIN` (INNER, LEFT) across multiple tables
- Aggregate functions: `SUM()`, `COUNT()`, `ROUND()`
- `EXTRACT()` for date-based filtering (year, quarter, month)
- Window functions: `DENSE_RANK()`, `LAG()`
- Common Table Expressions (CTEs) — `WITH` clause
- Subqueries and derived tables

---

## 💡 Key Findings & Recommendations

### 🏆 Top 3 Cities for Expansion:

**1. Pune**
- Highest total revenue overall
- High average sales per customer
- Very low average rent per customer

**2. Delhi**
- Highest estimated coffee consumers (~7.7 million)
- Highest total customer count (68 customers)
- Average rent per customer is still under ₹500

**3. Jaipur**
- Highest number of active customers (69)
- Lowest average rent per customer (₹156)
- Strong average sales per customer (₹11.6k)

---

## 📁 Project Structure

```
monday-coffee-sql-analysis/
│
├── retial_coffee_sales_sql.sql   # All SQL queries
├── sales.csv                     # Sales transaction data
├── products.csv                  # Product catalog
├── customers.csv                 # Customer data
├── city.csv                      # City-level data
└── README.md                     # Project documentation
```

---

## 🛠️ Tools Used

- **PostgreSQL** — Database & query execution
- **SQL** — Data analysis and reporting

---

## 🚀 How to Run

1. Set up a PostgreSQL database
2. Run the `CREATE TABLE` statements from `retial_coffee_sales_sql.sql`
3. Import the CSV files into their respective tables
4. Execute the analysis queries one by one

---

## 👤 Author

**RANU CHOUDHARY**  
Data Analyst Trainee  
📧 [choudharyranu54@gmail.com] | 🔗 [[LinkedIn](https://www.linkedin.com/in/ranu-choudhary-36aa6a325?utm_source=share_via&utm_content=profile&utm_medium=member_android)] | 💻 [https://github.com/ranu-analytics/Data-Analyst-Portfolio]

---

> *This is a practice project built to strengthen SQL skills in a real-world business context.*
