# Top 20 SQL Coding Interview Questions — PostgreSQL

**Purpose:** SQL Coding Interview Preparation  
**Database:** PostgreSQL  
**Difficulty:** Beginner to Intermediate  
**Approach:** Two solutions for each question

---

# Part 1: English

## Table of Contents

1. Retrieve All Records
2. Retrieve Specific Columns
3. Filter Data
4. Sort Data
5. Aggregate Data
6. Group Data
7. Join Tables
8. Subquery
9. Running Total Using Window Functions
10. Find Duplicate Records
11. Find the Second Highest Salary
12. Retrieve Last N Records
13. Find Missing Records
14. Calculate Percentage
15. Pivot Data
16. Delete Duplicate Records
17. Update Records
18. Generate a Series
19. Calculate Moving Average
20. Retrieve Random Records

---

## Question 1: Retrieve All Records

**Problem:** Retrieve all records from a table named `employees`.

**Approach 1: Using `SELECT *`**

This query retrieves every column and every row from the employees table.

```sql
SELECT *
FROM employees;
```

**Approach 2: Using the Table Alias**

This query retrieves all columns by referencing the table through an alias.

```sql
SELECT e.*
FROM employees AS e;
```

**Learning Point:**
- `SELECT *` retrieves all columns.
- `FROM` specifies the source table.
- In production queries, selecting only required columns is generally preferable.

---

## Question 2: Retrieve Specific Columns

**Problem:** Retrieve the `employee_name` and `salary` columns from the employees table.

**Approach 1: Direct Column Selection**

This query retrieves only the two requested columns.

```sql
SELECT employee_name, salary
FROM employees;
```

**Approach 2: Using a Table Alias**

This query selects the same columns using a table alias.

```sql
SELECT e.employee_name, e.salary
FROM employees AS e;
```

**Learning Point:**
- Select only the columns required by your application.
- Table aliases make queries easier to read, especially when joining multiple tables.

---

## Question 3: Filter Data

**Problem:** Retrieve all employees whose salary is greater than 50,000.

**Approach 1: Using `WHERE`**

This query filters employees based on their salary.

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

**Approach 2: Using a CTE**

This query applies the same salary condition inside a Common Table Expression.

```sql
WITH high_salary_employees AS (
    SELECT *
    FROM employees
    WHERE salary > 50000
)
SELECT *
FROM high_salary_employees;
```

**Learning Point:**
- `WHERE` filters rows before grouping.
- Comparison operators include `=`, `<>`, `>`, `<`, `>=`, and `<=`.
- A CTE can make complex queries easier to organize.

---

## Question 4: Sort Data

**Problem:** Retrieve employees and sort them by `employee_name` in ascending order.

**Approach 1: Using `ORDER BY`**

This query sorts employees alphabetically by their names.

```sql
SELECT *
FROM employees
ORDER BY employee_name ASC;
```

**Approach 2: Sorting by Multiple Columns**

This query sorts employees by name first and then by salary in descending order.

```sql
SELECT *
FROM employees
ORDER BY employee_name ASC, salary DESC;
```

**Learning Point:**
- `ASC` means ascending order.
- `DESC` means descending order.
- Multiple columns can be used for sorting.
- PostgreSQL uses ascending order by default.

---

## Question 5: Aggregate Data

**Problem:** Calculate the average salary of all employees.

**Approach 1: Using `AVG()`**

This query calculates the average salary of all employees.

```sql
SELECT AVG(salary) AS average_salary
FROM employees;
```

**Approach 2: Using `SUM()` and `COUNT()`**

This query calculates the average by dividing the total salary by the number of non-NULL salary values.

```sql
SELECT
    SUM(salary) / NULLIF(COUNT(salary), 0) AS average_salary
FROM employees;
```

**Learning Point:**
- `AVG()` calculates the average.
- `SUM()` calculates the total.
- `COUNT(column)` ignores NULL values.
- `NULLIF()` prevents division by zero.

---

## Question 6: Group Data

**Problem:** Calculate the total sales for each product category from the `sales` table.

**Approach 1: Using `GROUP BY`**

This query groups sales by product category and calculates the total sales for each category.

```sql
SELECT
    product_category,
    SUM(sales_amount) AS total_sales
FROM sales
GROUP BY product_category;
```

**Approach 2: Using a Window Function**

This query calculates the category-wise total sales while keeping individual sales records in the result.

```sql
SELECT
    product_category,
    sales_amount,
    SUM(sales_amount) OVER (
        PARTITION BY product_category
    ) AS total_category_sales
FROM sales;
```

**Learning Point:**
- `GROUP BY` combines rows into groups and returns one row per group.
- `PARTITION BY` calculates values within groups without collapsing individual rows.
- `SUM()` calculates the total sales.

---

## Question 7: Join Tables


## SQL JOIN Types

SQL JOIN is used to combine rows from two or more tables based on a related column between them.

For example, we have two tables: `employees` and `departments`. We can use JOIN to retrieve employee information along with their department names.

### Types of SQL JOIN

SQL has four commonly used types of JOIN:

#### 1. INNER JOIN

Returns only the matching records from both tables.

**Example:**

```sql
SELECT e.name, d.department_name
FROM employees AS e
INNER JOIN departments AS d
    ON e.department_id = d.id;
```

**Key Points:**
- Returns only matching records.
- Non-matching records from both tables are excluded.
- `JOIN` and `INNER JOIN` mean the same thing.

#### 2. LEFT JOIN (LEFT OUTER JOIN)

Returns all records from the left table and matching records from the right table.

If there is no matching record in the right table, it returns `NULL` for the right table's columns.

**Example:**

```sql
SELECT e.name, d.department_name
FROM employees AS e
LEFT JOIN departments AS d
    ON e.department_id = d.id;
```

**Key Points:**
- Returns all records from the left table.
- Returns matching records from the right table.
- Returns `NULL` when no matching record exists.

#### 3. RIGHT JOIN (RIGHT OUTER JOIN)

Returns all records from the right table and matching records from the left table.

If there is no matching record in the left table, it returns `NULL` for the left table's columns.

**Example:**

```sql
SELECT e.name, d.department_name
FROM employees AS e
RIGHT JOIN departments AS d
    ON e.department_id = d.id;
```

**Key Points:**
- Returns all records from the right table.
- Returns matching records from the left table.
- Returns `NULL` when no matching record exists.

#### 4. FULL OUTER JOIN

Returns all records from both tables.

- Matching records are combined.
- Non-matching records from either table are also included.
- Missing values are represented by `NULL`.

**Example:**

```sql
SELECT e.name, d.department_name
FROM employees AS e
FULL OUTER JOIN departments AS d
    ON e.department_id = d.id;
```

**Key Points:**
- Returns all records from both tables.
- Combines matching records.
- Includes non-matching records from both tables.
- Returns `NULL` for missing matching values.


**Problem:** Retrieve customer names and their associated order IDs from the `customers` and `orders` tables.

**Approach 1: Using `INNER JOIN`**

This query returns customers who have matching orders.

```sql
SELECT
    c.customer_name,
    o.order_id
FROM customers AS c
INNER JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

**Approach 2: Using `LEFT JOIN`**

This query returns all customers, including customers who have not placed any orders.

```sql
SELECT
    c.customer_name,
    o.order_id
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

**Learning Point:**
- `INNER JOIN` returns matching records from both tables.
- `LEFT JOIN` returns all records from the left table and matching records from the right table.
- A customer can have multiple orders, so one customer may appear in multiple result rows.

---

## Question 8: Subquery

**Problem:** Find the customer who made the highest purchase.

**Approach 1: Using a Subquery**

This query finds the maximum purchase amount and retrieves customers whose purchase amount matches it.

```sql
SELECT customer_name, purchase_amount
FROM customers
WHERE purchase_amount = (
    SELECT MAX(purchase_amount)
    FROM customers
);
```

**Approach 2: Using `ORDER BY` and `LIMIT`**

This query sorts customers by purchase amount and returns the highest one.

```sql
SELECT customer_name, purchase_amount
FROM customers
ORDER BY purchase_amount DESC
LIMIT 1;
```

**Learning Point:**
- A subquery is a query inside another query.
- `MAX()` returns the maximum value.
- `LIMIT 1` returns only one row.
- The first approach returns all customers tied for the highest purchase; the second returns only one row.

---

## Question 9: Running Total Using Window Functions

**Problem:** Calculate the running total of sales by order date.

**Approach 1: Using `SUM()` with a Window Function**

This query calculates cumulative sales ordered by order date.

```sql
SELECT
    order_date,
    sales_amount,
    SUM(sales_amount) OVER (
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM sales;
```

**Approach 2: Using a Correlated Subquery**

This query calculates the cumulative sales by summing records whose order dates are earlier than or equal to the current row's order date.

```sql
SELECT
    s1.order_date,
    s1.sales_amount,
    (
        SELECT SUM(s2.sales_amount)
        FROM sales AS s2
        WHERE s2.order_date <= s1.order_date
    ) AS running_total
FROM sales AS s1
ORDER BY s1.order_date;
```

**Learning Point:**
- A running total is a cumulative sum.
- `OVER()` defines the window for a window function.
- `UNBOUNDED PRECEDING` starts from the first row.
- The correlated subquery calculates the sum separately for each outer row.
- For identical dates, use a unique column such as `order_id` as an additional ordering key when a deterministic sequence is required.

---

## Question 10: Find Duplicate Records

**Problem:** Identify duplicate employee names in the employees table.

**Approach 1: Using `GROUP BY` and `HAVING`**

This query groups employees by name and returns names appearing more than once.

```sql
SELECT
    employee_name,
    COUNT(*) AS duplicate_count
FROM employees
GROUP BY employee_name
HAVING COUNT(*) > 1;
```

**Approach 2: Using a Window Function**

This query counts how many times each employee name appears while retaining the individual rows.

```sql
SELECT *
FROM (
    SELECT
        employee_id,
        employee_name,
        salary,
        COUNT(*) OVER (
            PARTITION BY employee_name
        ) AS name_count
    FROM employees
) AS duplicate_employees
WHERE name_count > 1;
```

**Learning Point:**
- `GROUP BY` groups matching values.
- `HAVING` filters grouped results.
- `PARTITION BY` counts matching values without collapsing rows.
- Duplicate names do not necessarily mean duplicate employee records.

---

## Question 11: Find the Second Highest Salary

**Problem:** Find the second-highest salary from the employees table.

**Approach 1: Using `MAX()` and a Subquery**

This query finds the highest salary, excludes it, and then finds the maximum salary among the remaining records.

```sql
SELECT MAX(salary) AS second_largest_salary
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

**Approach 2: Using `DENSE_RANK()`**

This query ranks salaries in descending order and returns the salary with rank 2.

```sql
SELECT salary
FROM (
    SELECT
        salary,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
) AS ranked_salaries
WHERE salary_rank = 2;
```

**Learning Point:**
- The first approach uses a subquery.
- `DENSE_RANK()` assigns the same rank to duplicate salaries.
- The highest salary receives rank 1.
- The second-highest distinct salary receives rank 2.
- Both approaches handle duplicate highest salaries correctly when looking for the second-highest distinct salary.

**Interview Tip:** For a basic interview question, the `MAX()` with subquery approach is simple and effective. If the interviewer asks about duplicate salaries or ranking, demonstrate the `DENSE_RANK()` approach.

---

## Question 12: Retrieve Last N Records

**Problem:** Retrieve the last 10 records from the sales table based on order date.

**Approach 1: Using `ORDER BY` and `LIMIT`**

This query returns the 10 most recent sales records.

```sql
SELECT *
FROM sales
ORDER BY order_date DESC
LIMIT 10;
```

**Approach 2: Using a Subquery**

This query selects the 10 most recent records first and then displays them in ascending date order.

```sql
SELECT *
FROM (
    SELECT *
    FROM sales
    ORDER BY order_date DESC
    LIMIT 10
) AS recent_sales
ORDER BY order_date ASC;
```

**Learning Point:**
- `DESC` sorts the newest dates first.
- `LIMIT 10` returns only 10 rows.
- The second approach displays those selected records in chronological order.
- Add a unique column such as `order_id` to the ordering when multiple records have the same date.

---

## Question 13: Find Missing Records

**Problem:** Find customers who have not placed any orders.

**Approach 1: Using `LEFT JOIN`**

This query returns customers without matching order records.

```sql
SELECT
    c.customer_id,
    c.customer_name
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

**Approach 2: Using `NOT EXISTS`**

This query returns customers for whom no matching order exists.

```sql
SELECT
    c.customer_id,
    c.customer_name
FROM customers AS c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
);
```

**Learning Point:**
- `LEFT JOIN` preserves all customers.
- `IS NULL` identifies customers without matching orders.
- `NOT EXISTS` checks whether a matching record does not exist.
- `NOT EXISTS` is often a clear and safe choice for anti-join queries.

---

## Question 14: Calculate Percentage

**Problem:** Calculate the percentage of each product category's sales out of total sales.

**Approach 1: Using a Window Function**

This query calculates each category's total sales and divides it by the total sales across all categories.

```sql
SELECT
    product_category,
    SUM(sales_amount) AS category_sales,
    SUM(sales_amount) * 100.0
        / NULLIF(SUM(SUM(sales_amount)) OVER (), 0)
        AS sales_percentage
FROM sales
GROUP BY product_category;
```

**Approach 2: Using a CTE**

This query calculates category-wise sales and overall sales separately, then calculates the percentage.

```sql
WITH category_sales AS (
    SELECT
        product_category,
        SUM(sales_amount) AS total_sales
    FROM sales
    GROUP BY product_category
),
overall_sales AS (
    SELECT SUM(total_sales) AS grand_total
    FROM category_sales
)
SELECT
    cs.product_category,
    cs.total_sales,
    cs.total_sales * 100.0
        / NULLIF(os.grand_total, 0) AS sales_percentage
FROM category_sales AS cs
CROSS JOIN overall_sales AS os;
```

**Learning Point:**
- The formula is `(Category Sales / Total Sales) * 100`.
- `SUM() OVER()` calculates the overall total across grouped results.
- A CTE separates complex calculations into readable steps.
- `NULLIF()` prevents division by zero.

---

## Question 15: Pivot Data

**Problem:** Pivot the sales table to display product categories as columns and total sales for each month.

**Important PostgreSQL Note:** PostgreSQL does not support the `PIVOT` syntax used by some other SQL databases. Conditional aggregation is a common way to achieve the same result.

**Approach 1: Using `FILTER`**

This query creates one column per product category and calculates monthly sales for each category.

```sql
SELECT
    DATE_TRUNC('month', order_date)::DATE AS sales_month,
    SUM(sales_amount) FILTER (
        WHERE product_category = 'Electronics'
    ) AS electronics,
    SUM(sales_amount) FILTER (
        WHERE product_category = 'Clothing'
    ) AS clothing,
    SUM(sales_amount) FILTER (
        WHERE product_category = 'Books'
    ) AS books
FROM sales
GROUP BY DATE_TRUNC('month', order_date)
ORDER BY sales_month;
```

**Approach 2: Using `CASE WHEN`**

This query uses conditional aggregation to produce the same monthly category-wise sales columns.

```sql
SELECT
    DATE_TRUNC('month', order_date)::DATE AS sales_month,
    SUM(
        CASE
            WHEN product_category = 'Electronics'
            THEN sales_amount
            ELSE 0
        END
    ) AS electronics,
    SUM(
        CASE
            WHEN product_category = 'Clothing'
            THEN sales_amount
            ELSE 0
        END
    ) AS clothing,
    SUM(
        CASE
            WHEN product_category = 'Books'
            THEN sales_amount
            ELSE 0
        END
    ) AS books
FROM sales
GROUP BY DATE_TRUNC('month', order_date)
ORDER BY sales_month;
```

**Learning Point:**
- Pivoting converts row values into columns.
- `FILTER` applies a condition to an aggregate function.
- `CASE WHEN` performs conditional calculations.
- Both approaches use conditional aggregation.
- The categories are explicitly defined in these examples. New categories require additional expressions or a dynamic pivot solution.

---

## Question 16: Delete Duplicate Records

**Problem:** Delete duplicate employee records based on `employee_name`, keeping the record with the highest salary.

**Assumption:** The employees table has a unique `employee_id` primary key.

**Approach 1: Using `ROW_NUMBER()`**

This query ranks employees within each name group and deletes every record except the highest-salary record.

```sql
WITH ranked_employees AS (
    SELECT
        employee_id,
        ROW_NUMBER() OVER (
            PARTITION BY employee_name
            ORDER BY salary DESC, employee_id ASC
        ) AS row_num
    FROM employees
)
DELETE FROM employees AS e
USING ranked_employees AS r
WHERE e.employee_id = r.employee_id
  AND r.row_num > 1;
```

**Approach 2: Using `DELETE ... USING`**

This query deletes an employee record when another record with the same name has a higher salary, or the same salary and a smaller employee ID.

```sql
DELETE FROM employees AS e1
USING employees AS e2
WHERE e1.employee_name = e2.employee_name
  AND (
      e1.salary < e2.salary
      OR (
          e1.salary = e2.salary
          AND e1.employee_id > e2.employee_id
      )
  );
```

**Learning Point:**
- `ROW_NUMBER()` assigns a unique row number within each group.
- `PARTITION BY` creates groups based on employee names.
- `DELETE ... USING` allows PostgreSQL to delete rows using another table reference.
- The employee with the highest salary is retained.
- The `employee_id` tie-breaker ensures only one record is kept when salaries are equal.
- Always verify the rows that will be deleted before running a DELETE query in production.

---

## Question 17: Update Records

**Problem:** Increase the salary of all employees by 10%.

**Approach 1: Using `UPDATE`**

This query increases every employee's salary by 10%.

```sql
UPDATE employees
SET salary = salary * 1.10;
```

**Approach 2: Using `UPDATE ... RETURNING`**

This query updates salaries and immediately returns the updated employee records.

```sql
UPDATE employees
SET salary = salary * 1.10
RETURNING employee_id, employee_name, salary;
```

**Learning Point:**
- `UPDATE` modifies existing records.
- `SET` specifies the new column value.
- `RETURNING` returns the affected rows in PostgreSQL.
- Without a `WHERE` condition, every row is updated.

---

## Question 18: Generate a Series

**Problem:** Generate a series of numbers from 1 to 10.

**Approach 1: Using `generate_series()`**

This query uses PostgreSQL's built-in set-returning function to generate numbers from 1 through 10.

```sql
SELECT generate_series(1, 10) AS num;
```

**Approach 2: Using a Recursive CTE**

This query starts at 1 and repeatedly adds 1 until it reaches 10.

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS num

    UNION ALL

    SELECT num + 1
    FROM numbers
    WHERE num < 10
)
SELECT num
FROM numbers;
```

**Learning Point:**
- `generate_series()` is a convenient PostgreSQL function.
- `WITH RECURSIVE` supports recursive queries.
- `UNION ALL` combines the initial result with subsequent results.
- The recursive condition controls when the process stops.

---

## Question 19: Calculate Moving Average

**Problem:** Calculate the 3-day moving average of stock prices.

**Approach 1: Using a Window Function**

This query calculates the average price over the current row and the previous two rows.

```sql
SELECT
    date,
    price,
    AVG(price) OVER (
        ORDER BY date
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_average
FROM stock_prices;
```

**Approach 2: Using a Correlated Subquery**

This query calculates the average price for the current date and the two preceding calendar days.

```sql
SELECT
    s1.date,
    s1.price,
    (
        SELECT AVG(s2.price)
        FROM stock_prices AS s2
        WHERE s2.date BETWEEN s1.date - 2 AND s1.date
    ) AS moving_average
FROM stock_prices AS s1
ORDER BY s1.date;
```

**Learning Point:**
- A moving average smooths fluctuations in time-series data.
- `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` uses the current row and two previous rows.
- The correlated subquery uses a three-calendar-day date range.
- These approaches are not identical if dates are missing or multiple records exist per date.
- If the requirement is exactly three trading records, the window-function approach is generally more appropriate.

---

## Question 20: Retrieve Random Records

**Problem:** Retrieve 5 random records from the products table.

**Approach 1: Using `RANDOM()`**

This query randomly orders product records and returns five of them.

```sql
SELECT *
FROM products
ORDER BY RANDOM()
LIMIT 5;
```

**Approach 2: Using `GEN_RANDOM_UUID()`**

This query assigns a randomly generated UUID for ordering and returns five products.

```sql
SELECT *
FROM products
ORDER BY GEN_RANDOM_UUID()
LIMIT 5;
```

**Learning Point:**
- `RANDOM()` generates a random numeric value.
- `GEN_RANDOM_UUID()` generates a random UUID in PostgreSQL.
- `ORDER BY` randomizes the ordering.
- `LIMIT 5` returns five records.
- Both approaches can be expensive on large tables because they require random ordering.

---

# Part 2: বাংলা

## SQL Coding Interview Preparation

এই অংশে ২০টি SQL interview question-এর প্রতিটির দুটি করে solution approach দেওয়া হয়েছে। লক্ষ্য শুধু query মুখস্থ করা নয়; বরং কোন problem-এর জন্য কোন SQL concept ব্যবহার করতে হবে, সেটি বোঝা।

### Question 1: সব Record বের করা

**সমস্যা:** `employees` টেবিলের সব record বের করতে হবে।

- **Approach 1:** `SELECT *` দিয়ে সব column এবং row পাওয়া যায়।
- **Approach 2:** Table alias ব্যবহার করে `e.*` দিয়ে একই result পাওয়া যায়।

```sql
SELECT *
FROM employees;
```

```sql
SELECT e.*
FROM employees AS e;
```

**যা শিখবে:** `SELECT`, `FROM`, Table Alias।

### Question 2: নির্দিষ্ট Column বের করা

**সমস্যা:** শুধু `employee_name` এবং `salary` বের করতে হবে।

- **Approach 1:** সরাসরি column name উল্লেখ করা।
- **Approach 2:** Table alias ব্যবহার করে column নির্বাচন করা।

```sql
SELECT employee_name, salary
FROM employees;
```

```sql
SELECT e.employee_name, e.salary
FROM employees AS e;
```

**যা শিখবে:** Column Selection, Table Alias।

### Question 3: Condition দিয়ে Data Filter করা

**সমস্যা:** যেসব employee-এর salary 50,000-এর বেশি, তাদের বের করতে হবে।

- **Approach 1:** `WHERE` দিয়ে সরাসরি filter করা।
- **Approach 2:** CTE-এর মধ্যে filter করে result বের করা।

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

```sql
WITH high_salary_employees AS (
    SELECT *
    FROM employees
    WHERE salary > 50000
)
SELECT *
FROM high_salary_employees;
```

**যা শিখবে:** `WHERE`, Comparison Operators, CTE।

### Question 4: Data Sort করা

**সমস্যা:** Employee-এর নাম অনুযায়ী ascending order-এ সাজাতে হবে।

- **Approach 1:** `ORDER BY` দিয়ে নাম অনুযায়ী সাজানো।
- **Approach 2:** প্রথমে নাম এবং পরে salary অনুযায়ী সাজানো।

```sql
SELECT *
FROM employees
ORDER BY employee_name ASC;
```

```sql
SELECT *
FROM employees
ORDER BY employee_name ASC, salary DESC;
```

**যা শিখবে:** `ORDER BY`, `ASC`, `DESC`, Multiple Column Sorting।

### Question 5: Average Salary বের করা

**সমস্যা:** সব employee-এর গড় salary বের করতে হবে।

- **Approach 1:** `AVG()` ব্যবহার করা।
- **Approach 2:** `SUM()`-কে `COUNT()` দিয়ে ভাগ করা।

```sql
SELECT AVG(salary) AS average_salary
FROM employees;
```

```sql
SELECT
    SUM(salary) / NULLIF(COUNT(salary), 0) AS average_salary
FROM employees;
```

**যা শিখবে:** Aggregate Functions, `AVG()`, `SUM()`, `COUNT()`।

### Question 6: Category অনুযায়ী Total Sales বের করা

**সমস্যা:** প্রতিটি product category-এর মোট sales বের করতে হবে।

- **Approach 1:** `GROUP BY` ব্যবহার করে প্রতিটি category-এর total বের করা।
- **Approach 2:** `PARTITION BY` ব্যবহার করে প্রতিটি row-এর পাশে category-wise total দেখানো।

```sql
SELECT
    product_category,
    SUM(sales_amount) AS total_sales
FROM sales
GROUP BY product_category;
```

```sql
SELECT
    product_category,
    sales_amount,
    SUM(sales_amount) OVER (
        PARTITION BY product_category
    ) AS total_category_sales
FROM sales;
```

**যা শিখবে:** `GROUP BY`, `SUM()`, Window Function, `PARTITION BY`।

### Question 7: একাধিক Table Join করা

**সমস্যা:** Customer-এর নাম এবং তাদের order ID বের করতে হবে।

- **Approach 1:** `INNER JOIN` দিয়ে matching customer এবং order বের করা।
- **Approach 2:** `LEFT JOIN` দিয়ে সব customer এবং থাকলে তাদের order বের করা।

```sql
SELECT
    c.customer_name,
    o.order_id
FROM customers AS c
INNER JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

```sql
SELECT
    c.customer_name,
    o.order_id
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

**যা শিখবে:** `INNER JOIN`, `LEFT JOIN`, Primary Key, Foreign Key।

### Question 8: সর্বোচ্চ Purchase করা Customer বের করা

**সমস্যা:** যে customer সবচেয়ে বেশি purchase করেছে তাকে বের করতে হবে।

- **Approach 1:** Subquery দিয়ে সর্বোচ্চ purchase amount বের করে customer খুঁজে বের করা।
- **Approach 2:** `ORDER BY` এবং `LIMIT` দিয়ে সর্বোচ্চ purchase করা customer বের করা।

```sql
SELECT customer_name, purchase_amount
FROM customers
WHERE purchase_amount = (
    SELECT MAX(purchase_amount)
    FROM customers
);
```

```sql
SELECT customer_name, purchase_amount
FROM customers
ORDER BY purchase_amount DESC
LIMIT 1;
```

**যা শিখবে:** Subquery, `MAX()`, `ORDER BY`, `LIMIT`।

### Question 9: Running Total বের করা

**সমস্যা:** Order date অনুযায়ী cumulative sales বের করতে হবে।

- **Approach 1:** Window Function দিয়ে running total বের করা।
- **Approach 2:** Correlated Subquery দিয়ে আগের এবং বর্তমান তারিখ পর্যন্ত sales যোগ করা।

```sql
SELECT
    order_date,
    sales_amount,
    SUM(sales_amount) OVER (
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM sales;
```

```sql
SELECT
    s1.order_date,
    s1.sales_amount,
    (
        SELECT SUM(s2.sales_amount)
        FROM sales AS s2
        WHERE s2.order_date <= s1.order_date
    ) AS running_total
FROM sales AS s1
ORDER BY s1.order_date;
```

**যা শিখবে:** Window Function, `SUM() OVER()`, Correlated Subquery।

### Question 10: Duplicate Record খুঁজে বের করা

**সমস্যা:** যেসব employee-এর নাম একাধিকবার রয়েছে, তাদের বের করতে হবে।

- **Approach 1:** `GROUP BY` এবং `HAVING` দিয়ে duplicate name বের করা।
- **Approach 2:** Window Function দিয়ে প্রতিটি নাম কতবার এসেছে তা বের করা।

```sql
SELECT
    employee_name,
    COUNT(*) AS duplicate_count
FROM employees
GROUP BY employee_name
HAVING COUNT(*) > 1;
```

```sql
SELECT *
FROM (
    SELECT
        employee_id,
        employee_name,
        salary,
        COUNT(*) OVER (
            PARTITION BY employee_name
        ) AS name_count
    FROM employees
) AS duplicate_employees
WHERE name_count > 1;
```

**যা শিখবে:** `GROUP BY`, `HAVING`, `COUNT()`, `PARTITION BY`।

### Question 11: দ্বিতীয় সর্বোচ্চ Salary বের করা

**সমস্যা:** Employees table থেকে দ্বিতীয় সর্বোচ্চ salary বের করতে হবে।

- **Approach 1:** `MAX()` এবং Subquery দিয়ে প্রথমে সর্বোচ্চ salary বাদ দিয়ে পরের সর্বোচ্চ salary বের করা।
- **Approach 2:** `DENSE_RANK()` দিয়ে salary rank করে দ্বিতীয় rank-এর salary বের করা।

```sql
SELECT MAX(salary) AS second_largest_salary
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

```sql
SELECT salary
FROM (
    SELECT
        salary,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees
) AS ranked_salaries
WHERE salary_rank = 2;
```

**যা শিখবে:** Subquery, `MAX()`, `DENSE_RANK()`, Window Function।

**Interview Tip:** সাধারণ প্রশ্নের জন্য `MAX()` এবং Subquery সহজ approach। Duplicate salary এবং ranking নিয়ে প্রশ্ন হলে `DENSE_RANK()` ব্যবহার করতে পারো।

### Question 12: শেষ N টি Record বের করা

**সমস্যা:** Sales table থেকে সর্বশেষ ১০টি record বের করতে হবে।

- **Approach 1:** `ORDER BY DESC` এবং `LIMIT` ব্যবহার করা।
- **Approach 2:** Subquery দিয়ে সর্বশেষ ১০টি record বের করে পরে ascending order-এ সাজানো।

```sql
SELECT *
FROM sales
ORDER BY order_date DESC
LIMIT 10;
```

```sql
SELECT *
FROM (
    SELECT *
    FROM sales
    ORDER BY order_date DESC
    LIMIT 10
) AS recent_sales
ORDER BY order_date ASC;
```

**যা শিখবে:** `ORDER BY`, `DESC`, `LIMIT`, Subquery।

### Question 13: Missing Record বের করা

**সমস্যা:** যেসব customer কোনো order করেনি, তাদের বের করতে হবে।

- **Approach 1:** `LEFT JOIN` করে যাদের matching order নেই তাদের বের করা।
- **Approach 2:** `NOT EXISTS` দিয়ে matching order না থাকা customer খুঁজে বের করা।

```sql
SELECT
    c.customer_id,
    c.customer_name
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

```sql
SELECT
    c.customer_id,
    c.customer_name
FROM customers AS c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
);
```

**যা শিখবে:** `LEFT JOIN`, `IS NULL`, `NOT EXISTS`, Subquery।

### Question 14: Percentage Calculate করা

**সমস্যা:** Total sales-এর মধ্যে প্রতিটি category-এর sales percentage বের করতে হবে।

- **Approach 1:** Window Function দিয়ে category-wise total এবং overall total বের করা।
- **Approach 2:** CTE দিয়ে category-wise total এবং overall total আলাদাভাবে বের করা।

```sql
SELECT
    product_category,
    SUM(sales_amount) AS category_sales,
    SUM(sales_amount) * 100.0
        / NULLIF(SUM(SUM(sales_amount)) OVER (), 0)
        AS sales_percentage
FROM sales
GROUP BY product_category;
```

```sql
WITH category_sales AS (
    SELECT
        product_category,
        SUM(sales_amount) AS total_sales
    FROM sales
    GROUP BY product_category
),
overall_sales AS (
    SELECT SUM(total_sales) AS grand_total
    FROM category_sales
)
SELECT
    cs.product_category,
    cs.total_sales,
    cs.total_sales * 100.0
        / NULLIF(os.grand_total, 0) AS sales_percentage
FROM category_sales AS cs
CROSS JOIN overall_sales AS os;
```

**যা শিখবে:** Percentage Calculation, CTE, Window Function, `CROSS JOIN`।

### Question 15: Pivot Data

**সমস্যা:** Product category-গুলোকে column হিসেবে দেখিয়ে প্রতি মাসের total sales বের করতে হবে।

- **Approach 1:** PostgreSQL-এর `FILTER` ব্যবহার করে category অনুযায়ী আলাদা column তৈরি করা।
- **Approach 2:** `CASE WHEN` ব্যবহার করে conditional aggregation করা।

```sql
SELECT
    DATE_TRUNC('month', order_date)::DATE AS sales_month,
    SUM(sales_amount) FILTER (
        WHERE product_category = 'Electronics'
    ) AS electronics,
    SUM(sales_amount) FILTER (
        WHERE product_category = 'Clothing'
    ) AS clothing,
    SUM(sales_amount) FILTER (
        WHERE product_category = 'Books'
    ) AS books
FROM sales
GROUP BY DATE_TRUNC('month', order_date)
ORDER BY sales_month;
```

```sql
SELECT
    DATE_TRUNC('month', order_date)::DATE AS sales_month,
    SUM(
        CASE
            WHEN product_category = 'Electronics'
            THEN sales_amount
            ELSE 0
        END
    ) AS electronics,
    SUM(
        CASE
            WHEN product_category = 'Clothing'
            THEN sales_amount
            ELSE 0
        END
    ) AS clothing,
    SUM(
        CASE
            WHEN product_category = 'Books'
            THEN sales_amount
            ELSE 0
        END
    ) AS books
FROM sales
GROUP BY DATE_TRUNC('month', order_date)
ORDER BY sales_month;
```

**যা শিখবে:** Pivoting, Conditional Aggregation, `FILTER`, `CASE WHEN`।

**মনে রাখবে:** PostgreSQL-এ সরাসরি `PIVOT` syntax নেই। তাই সাধারণত `FILTER` অথবা `CASE WHEN` ব্যবহার করা হয়।

### Question 16: Duplicate Record Delete করা

**সমস্যা:** একই নামের employee-এর duplicate record delete করতে হবে এবং সর্বোচ্চ salary-এর record রাখতে হবে।

**Assumption:** `employees` table-এ unique `employee_id` রয়েছে।

- **Approach 1:** `ROW_NUMBER()` দিয়ে প্রতিটি নামের employee rank করে প্রথম record বাদে বাকিগুলো delete করা।
- **Approach 2:** `DELETE ... USING` দিয়ে একই নামের বেশি salary বা tie-breaker অনুযায়ী record delete করা।

```sql
WITH ranked_employees AS (
    SELECT
        employee_id,
        ROW_NUMBER() OVER (
            PARTITION BY employee_name
            ORDER BY salary DESC, employee_id ASC
        ) AS row_num
    FROM employees
)
DELETE FROM employees AS e
USING ranked_employees AS r
WHERE e.employee_id = r.employee_id
  AND r.row_num > 1;
```

```sql
DELETE FROM employees AS e1
USING employees AS e2
WHERE e1.employee_name = e2.employee_name
  AND (
      e1.salary < e2.salary
      OR (
          e1.salary = e2.salary
          AND e1.employee_id > e2.employee_id
      )
  );
```

**যা শিখবে:** `ROW_NUMBER()`, `PARTITION BY`, `DELETE`, `DELETE ... USING`।

**সতর্কতা:** Production database-এ delete করার আগে কোন record delete হবে তা যাচাই করবে। একই salary থাকলে `employee_id` দিয়ে একটি record রাখার নিয়ম নির্ধারণ করা হয়েছে।

### Question 17: Record Update করা

**সমস্যা:** সব employee-এর salary ১০% বৃদ্ধি করতে হবে।

- **Approach 1:** `UPDATE` দিয়ে salary পরিবর্তন করা।
- **Approach 2:** `UPDATE ... RETURNING` দিয়ে update-এর পর পরিবর্তিত record দেখা।

```sql
UPDATE employees
SET salary = salary * 1.10;
```

```sql
UPDATE employees
SET salary = salary * 1.10
RETURNING employee_id, employee_name, salary;
```

**যা শিখবে:** `UPDATE`, `SET`, `RETURNING`।

**সতর্কতা:** `WHERE` condition না থাকলে সব employee-এর salary update হবে।

### Question 18: Number Series Generate করা

**সমস্যা:** ১ থেকে ১০ পর্যন্ত number generate করতে হবে।

- **Approach 1:** PostgreSQL-এর built-in `generate_series()` ব্যবহার করা।
- **Approach 2:** Recursive CTE দিয়ে number তৈরি করা।

```sql
SELECT generate_series(1, 10) AS num;
```

```sql
WITH RECURSIVE numbers AS (
    SELECT 1 AS num

    UNION ALL

    SELECT num + 1
    FROM numbers
    WHERE num < 10
)
SELECT num
FROM numbers;
```

**যা শিখবে:** `generate_series()`, Recursive CTE, `UNION ALL`।

### Question 19: Moving Average Calculate করা

**সমস্যা:** Stock price-এর ৩ দিনের moving average বের করতে হবে।

- **Approach 1:** Window Function দিয়ে বর্তমান row এবং আগের দুই row-এর average বের করা।
- **Approach 2:** Correlated Subquery দিয়ে বর্তমান date এবং আগের দুই calendar day-এর average বের করা।

```sql
SELECT
    date,
    price,
    AVG(price) OVER (
        ORDER BY date
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_average
FROM stock_prices;
```

```sql
SELECT
    s1.date,
    s1.price,
    (
        SELECT AVG(s2.price)
        FROM stock_prices AS s2
        WHERE s2.date BETWEEN s1.date - 2 AND s1.date
    ) AS moving_average
FROM stock_prices AS s1
ORDER BY s1.date;
```

**যা শিখবে:** Moving Average, `AVG()`, Window Function, `ROWS BETWEEN`, Correlated Subquery।

**মনে রাখবে:** প্রথম query আগের দুইটি row ব্যবহার করে। দ্বিতীয় query আগের দুই calendar day ব্যবহার করে। তাই missing date থাকলে result আলাদা হতে পারে।

### Question 20: Random Record বের করা

**সমস্যা:** Products table থেকে random ৫টি record বের করতে হবে।

- **Approach 1:** `RANDOM()` দিয়ে record random order-এ সাজানো।
- **Approach 2:** `GEN_RANDOM_UUID()` দিয়ে random UUID অনুযায়ী record সাজানো।

```sql
SELECT *
FROM products
ORDER BY RANDOM()
LIMIT 5;
```

```sql
SELECT *
FROM products
ORDER BY GEN_RANDOM_UUID()
LIMIT 5;
```

**যা শিখবে:** `RANDOM()`, `GEN_RANDOM_UUID()`, `ORDER BY`, `LIMIT`।

---