# PostgreSQL SQL Coding Interview Preparation (Questions 1–54)

A practical SQL coding interview guide for Junior / Entry-Level Backend Developers. It covers beginner-to-intermediate PostgreSQL problems, explanations, alternative query approaches, and learning points.

**Purpose:** SQL Coding Interview Preparation  
**Database:** PostgreSQL  
**Difficulty:** Beginner to Intermediate  
**Coverage:** 54 practical SQL questions

---

# Table of Contents

## Part 1: English — Questions 1–20

1. [Retrieve All Records](#1-retrieve-all-records)
2. [Retrieve Specific Columns](#2-retrieve-specific-columns)
3. [Filter Data](#3-filter-data)
4. [Sort Data](#4-sort-data)
5. [Aggregate Data](#5-aggregate-data)
6. [Group Data](#6-group-data)
7. [Join Tables](#7-join-tables)
8. [Subquery](#8-subquery)
9. [Running Total Using Window Functions](#9-running-total-using-window-functions)
10. [Find Duplicate Records](#10-find-duplicate-records)
11. [Find the Second Highest Salary](#11-find-the-second-highest-salary)
12. [Retrieve Last N Records](#12-retrieve-last-n-records)
13. [Find Missing Records](#13-find-missing-records)
14. [Calculate Percentage](#14-calculate-percentage)
15. [Pivot Data](#15-pivot-data)
16. [Delete Duplicate Records](#16-delete-duplicate-records)
17. [Update Records](#17-update-records)
18. [Generate a Series](#18-generate-a-series)
19. [Calculate Moving Average](#19-calculate-moving-average)
20. [Retrieve Random Records](#20-retrieve-random-records)

## Part 2: English — Additional Questions 21–54

21. [Convert FIRST_NAME to Uppercase](#21-convert-first_name-to-uppercase)
22. [Find Unique MAJOR Values](#22-find-unique-major-values)
23. [Get the First 3 Characters of FIRST_NAME](#23-get-the-first-3-characters-of-first_name)
24. [Find the Position of a Character](#24-find-the-position-of-a-character)
25. [Find Unique MAJOR Values and Their Length](#25-find-unique-major-values-and-their-length)
26. [Replace a Character in FIRST_NAME](#26-replace-a-character-in-first_name)
27. [Combine FIRST_NAME and LAST_NAME](#27-combine-first_name-and-last_name)
28. [Find Students Matching Any Value in a List](#28-find-students-matching-any-value-in-a-list)
29. [Exclude Students Matching Values in a List](#29-exclude-students-matching-values-in-a-list)
30. [Find Names Ending with a Specific Character](#30-find-names-ending-with-a-specific-character)
31. [Find Names with an Exact Length and Ending](#31-find-names-with-an-exact-length-and-ending)
32. [Filter GPA Within a Range](#32-filter-gpa-within-a-range)
33. [Count Students in a Specific Major](#33-count-students-in-a-specific-major)
34. [Find Full Names Within a GPA Range](#34-find-full-names-within-a-gpa-range)
35. [Find Students with Odd IDs](#35-find-students-with-odd-ids)
36. [Find Students with Even IDs](#36-find-students-with-even-ids)
37. [Find the 5th Row by GPA](#37-find-the-5th-row-by-gpa)
38. [Find the 5th Highest Distinct GPA Without LIMIT](#38-find-the-5th-highest-distinct-gpa-without-limit)
39. [Find Students Who Share the Same GPA](#39-find-students-who-share-the-same-gpa)
40. [Display Every Student Row Twice](#40-display-every-student-row-twice)
41. [Find Students Without Scholarships](#41-find-students-without-scholarships)
42. [Fetch the First 50 Percent of Records](#42-fetch-the-first-50-percent-of-records)
43. [Find Majors with Fewer Than 4 Students](#43-find-majors-with-fewer-than-4-students)
44. [Fetch the Last Record by STUDENT_ID](#44-fetch-the-last-record-by-student_id)
45. [Fetch the First Record by STUDENT_ID](#45-fetch-the-first-record-by-student_id)
46. [Find the Top 3 Distinct GPAs](#46-find-the-top-3-distinct-gpas)
47. [Find the Bottom 3 Distinct GPAs](#47-find-the-bottom-3-distinct-gpas)
48. [Find the Maximum GPA for Each Major](#48-find-the-maximum-gpa-for-each-major)
49. [Show the Current Date and Time](#49-show-the-current-date-and-time)
50. [Clone a Table](#50-clone-a-table)
51. [Update GPA for Computer Science Students](#51-update-gpa-for-computer-science-students)
52. [Find the Average GPA for Each Major](#52-find-the-average-gpa-for-each-major)
53. [Count Students Above a GPA Threshold in Each Major](#53-count-students-above-a-gpa-threshold-in-each-major)
54. [Find Students with the Same GPA as a Specific Student](#54-find-students-with-the-same-gpa-as-a-specific-student)

## Part 3: বাংলা Explanation

- [প্রথম ২০টি SQL প্রশ্নের বাংলা ব্যাখ্যা](#part-3-bangla-explanation)

---

# Part 1: English — Questions 1–20

## 1. Retrieve All Records

**Problem:** Retrieve all records from a table named `employees`.

### Approach 1: Using SELECT *

This query retrieves every column and every row from the employees table.

```sql
SELECT *
FROM employees;
```

### Approach 2: Using a Table Alias

```sql
SELECT e.*
FROM employees AS e;
```

**Learning Points:**

- `SELECT *` retrieves all columns.
- `FROM` specifies the source table.
- Table aliases make queries easier to read.
- In production queries, selecting only required columns is generally preferable.

---

## 2. Retrieve Specific Columns

**Problem:** Retrieve the `employee_name` and `salary` columns from the employees table.

### Approach 1: Direct Column Selection

```sql
SELECT employee_name, salary
FROM employees;
```

### Approach 2: Using a Table Alias

```sql
SELECT e.employee_name, e.salary
FROM employees AS e;
```

**Learning Points:**

- Select only the columns required by your application.
- Table aliases are useful, especially when joining multiple tables.

---

## 3. Filter Data

**Problem:** Retrieve all employees whose salary is greater than 50,000.

### Approach 1: Using WHERE

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

### Approach 2: Using a CTE

```sql
WITH high_salary_employees AS (
    SELECT *
    FROM employees
    WHERE salary > 50000
)
SELECT *
FROM high_salary_employees;
```

**Learning Points:**

- `WHERE` filters rows before grouping.
- Comparison operators include `=`, `<>`, `>`, `<`, `>=`, and `<=`.
- A CTE can make complex queries easier to organize.

---

## 4. Sort Data

**Problem:** Retrieve employees and sort them by `employee_name` in ascending order.

### Approach 1: Using ORDER BY

```sql
SELECT *
FROM employees
ORDER BY employee_name ASC;
```

### Approach 2: Sorting by Multiple Columns

```sql
SELECT *
FROM employees
ORDER BY employee_name ASC, salary DESC;
```

**Learning Points:**

- `ASC` means ascending order.
- `DESC` means descending order.
- Multiple columns can be used for sorting.
- PostgreSQL uses ascending order by default.

---

## 5. Aggregate Data

**Problem:** Calculate the average salary of all employees.

### Approach 1: Using AVG()

```sql
SELECT AVG(salary) AS average_salary
FROM employees;
```

### Approach 2: Using SUM() and COUNT()

```sql
SELECT
    SUM(salary) / NULLIF(COUNT(salary), 0) AS average_salary
FROM employees;
```

**Learning Points:**

- `AVG()` calculates the average.
- `SUM()` calculates the total.
- `COUNT(column)` ignores NULL values.
- `NULLIF()` prevents division by zero.

---

## 6. Group Data

**Problem:** Calculate the total sales for each product category from the `sales` table.

### Approach 1: Using GROUP BY

```sql
SELECT
    product_category,
    SUM(sales_amount) AS total_sales
FROM sales
GROUP BY product_category;
```

### Approach 2: Using a Window Function

```sql
SELECT
    product_category,
    sales_amount,
    SUM(sales_amount) OVER (
        PARTITION BY product_category
    ) AS total_category_sales
FROM sales;
```

**Learning Points:**

- `GROUP BY` combines rows into groups and returns one row per group.
- `PARTITION BY` calculates values within groups without collapsing individual rows.
- `SUM()` calculates the total sales.

---

## 7. Join Tables

**Problem:** Retrieve customer names and their associated order IDs from the `customers` and `orders` tables.

SQL JOIN combines rows from two or more tables based on a related column.

### Types of SQL JOIN

#### 1. INNER JOIN

Returns only the matching records from both tables.

```sql
SELECT c.customer_name, o.order_id
FROM customers AS c
INNER JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

**Key Points:**

- Returns only matching records.
- Non-matching records from both tables are excluded.
- `JOIN` and `INNER JOIN` mean the same thing.

#### 2. LEFT JOIN (LEFT OUTER JOIN)

Returns all records from the left table and matching records from the right table.

```sql
SELECT c.customer_name, o.order_id
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

**Key Points:**

- Returns all records from the left table.
- Returns matching records from the right table.
- Returns `NULL` when no matching record exists.

#### 3. RIGHT JOIN (RIGHT OUTER JOIN)

Returns all records from the right table and matching records from the left table.

```sql
SELECT c.customer_name, o.order_id
FROM customers AS c
RIGHT JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

**Key Points:**

- Returns all records from the right table.
- Returns matching records from the left table.
- Returns `NULL` when no matching record exists.

#### 4. FULL OUTER JOIN

Returns all records from both tables.

```sql
SELECT c.customer_name, o.order_id
FROM customers AS c
FULL OUTER JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

**Key Points:**

- Returns matching records.
- Includes non-matching records from both tables.
- Returns `NULL` for missing matching values.

### Example 1: Using INNER JOIN

This query returns customers who have matching orders.

```sql
SELECT
    c.customer_name,
    o.order_id
FROM customers AS c
INNER JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

### Example 2: Using LEFT JOIN

This query returns all customers, including customers who have not placed any orders.

```sql
SELECT
    c.customer_name,
    o.order_id
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id;
```

**Learning Points:**

- `INNER JOIN` returns matching records from both tables.
- `LEFT JOIN` returns all records from the left table and matching records from the right table.
- A customer can have multiple orders, so one customer may appear in multiple result rows.

---

## 8. Subquery

**Problem:** Find the customer who made the highest purchase.

### Approach 1: Using a Subquery

```sql
SELECT customer_name, purchase_amount
FROM customers
WHERE purchase_amount = (
    SELECT MAX(purchase_amount)
    FROM customers
);
```

### Approach 2: Using ORDER BY and LIMIT

```sql
SELECT customer_name, purchase_amount
FROM customers
ORDER BY purchase_amount DESC
LIMIT 1;
```

**Learning Points:**

- A subquery is a query inside another query.
- `MAX()` returns the maximum value.
- `LIMIT 1` returns only one row.
- The first approach returns all customers tied for the highest purchase; the second returns only one row.

---

## 9. Running Total Using Window Functions

**Problem:** Calculate the running total of sales by order date.

### Approach 1: Using SUM() with a Window Function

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

### Approach 2: Using a Correlated Subquery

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

**Learning Points:**

- A running total is a cumulative sum.
- `OVER()` defines the window for a window function.
- `UNBOUNDED PRECEDING` starts from the first row.
- The correlated subquery calculates the sum separately for each outer row.
- For identical dates, use a unique column such as `order_id` as an additional ordering key when a deterministic sequence is required.

---

## 10. Find Duplicate Records

**Problem:** Identify duplicate employee names in the employees table.

### Approach 1: Using GROUP BY and HAVING

```sql
SELECT
    employee_name,
    COUNT(*) AS duplicate_count
FROM employees
GROUP BY employee_name
HAVING COUNT(*) > 1;
```

### Approach 2: Using a Window Function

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

**Learning Points:**

- `GROUP BY` groups matching values.
- `HAVING` filters grouped results.
- `PARTITION BY` counts matching values without collapsing rows.
- Duplicate names do not necessarily mean duplicate employee records.

---

## 11. Find the Second Highest Salary

**Problem:** Find the second-highest salary from the employees table.

### Approach 1: Using MAX() and a Subquery

```sql
SELECT MAX(salary) AS second_largest_salary
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

### Approach 2: Using DENSE_RANK()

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
### Approach 3: Using DISTINCT, ORDER BY, LIMIT and OFFSET

This query finds the second-highest distinct salary using `DISTINCT`, `ORDER BY`, `LIMIT`, and `OFFSET`.

```sql
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

**Understanding Step by Step:**

1. `DISTINCT salary` removes duplicate salary values.
2. `ORDER BY salary DESC` sorts salaries from highest to lowest.
3. `OFFSET 1` skips the highest salary.
4. `LIMIT 1` returns the next salary.

**Example:**

Suppose the employee salaries are:

| Employee | Salary |
|---|---:|
| Rahim | 60000 |
| Karim | 50000 |
| Sakib | 50000 |
| Hasan | 40000 |
| Nabil | 30000 |

After applying `DISTINCT` and descending order:

| Salary |
|---:|
| 60000 |
| 50000 |
| 40000 |
| 30000 |

**Expected Result:**

```text
50000
```

**Key Learning:**

- `DISTINCT` removes duplicate values.
- `ORDER BY DESC` sorts values from highest to lowest.
- `OFFSET 1` skips the first row.
- `LIMIT 1` returns one row.

**Important:** Without `DISTINCT`, this query may return the second employee's salary rather than the second-highest distinct salary.

**Interview Tip:** This is a simple approach for finding the Nth highest distinct salary using `LIMIT` and `OFFSET`.


**Learning Points:**

- The first approach uses a subquery.
- `DENSE_RANK()` assigns the same rank to duplicate salaries.
- The highest salary receives rank 1.
- The second-highest distinct salary receives rank 2.
- Both approaches handle duplicate highest salaries correctly when looking for the second-highest distinct salary.

**Interview Tip:** For a basic interview question, the `MAX()` with subquery approach is simple and effective. If the interviewer asks about duplicate salaries or ranking, demonstrate the `DENSE_RANK()` approach.

---

## 12. Retrieve Last N Records

**Problem:** Retrieve the last 10 records from the sales table based on order date.

### Approach 1: Using ORDER BY and LIMIT

```sql
SELECT *
FROM sales
ORDER BY order_date DESC
LIMIT 10;
```

### Approach 2: Using a Subquery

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

**Learning Points:**

- `DESC` sorts the newest dates first.
- `LIMIT 10` returns only 10 rows.
- The second approach displays those selected records in chronological order.
- Add a unique column such as `order_id` to the ordering when multiple records have the same date.

---

## 13. Find Missing Records

**Problem:** Find customers who have not placed any orders.

### Approach 1: Using LEFT JOIN

```sql
SELECT
    c.customer_id,
    c.customer_name
FROM customers AS c
LEFT JOIN orders AS o
    ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

### Approach 2: Using NOT EXISTS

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

**Learning Points:**

- `LEFT JOIN` preserves all customers.
- `IS NULL` identifies customers without matching orders.
- `NOT EXISTS` checks whether a matching record does not exist.
- `NOT EXISTS` is often a clear and safe choice for anti-join queries.

---

## 14. Calculate Percentage

**Problem:** Calculate the percentage of each product category's sales out of total sales.

### Approach 1: Using a Window Function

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

### Approach 2: Using a CTE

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

**Learning Points:**

- Formula: `(Category Sales / Total Sales) * 100`.
- `SUM() OVER()` calculates the overall total across grouped results.
- A CTE separates complex calculations into readable steps.
- `NULLIF()` prevents division by zero.

---

## 15. Pivot Data

**Problem:** Pivot the sales table to display product categories as columns and total sales for each month.

**Important PostgreSQL Note:** PostgreSQL does not support the `PIVOT` syntax used by some other database systems. Conditional aggregation is a common way to achieve the same result.

### Approach 1: Using FILTER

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

### Approach 2: Using CASE WHEN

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

**Learning Points:**

- Pivoting converts row values into columns.
- `FILTER` applies a condition to an aggregate function.
- `CASE WHEN` performs conditional calculations.
- The categories are explicitly defined in these examples. New categories require additional expressions or a dynamic pivot solution.

---

## 16. Delete Duplicate Records

**Problem:** Delete duplicate employee records based on `employee_name`, keeping the record with the highest salary.

**Assumption:** The employees table has a unique `employee_id` primary key.

### Approach 1: Using ROW_NUMBER()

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

### Approach 2: Using DELETE ... USING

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

**Learning Points:**

- `ROW_NUMBER()` assigns a unique row number within each group.
- `PARTITION BY` creates groups based on employee names.
- `DELETE ... USING` allows PostgreSQL to delete rows using another table reference.
- The employee with the highest salary is retained.
- The `employee_id` tie-breaker ensures only one record is kept when salaries are equal.
- Always verify the rows that will be deleted before running a DELETE query in production.

---

## 17. Update Records

**Problem:** Increase the salary of all employees by 10%.

### Approach 1: Using UPDATE

```sql
UPDATE employees
SET salary = salary * 1.10;
```

### Approach 2: Using UPDATE ... RETURNING

```sql
UPDATE employees
SET salary = salary * 1.10
RETURNING employee_id, employee_name, salary;
```

**Learning Points:**

- `UPDATE` modifies existing records.
- `SET` specifies the new column value.
- `RETURNING` returns the affected rows in PostgreSQL.
- Without a `WHERE` condition, every row is updated.

---

## 18. Generate a Series

**Problem:** Generate a series of numbers from 1 to 10.

### Approach 1: Using generate_series()

```sql
SELECT generate_series(1, 10) AS num;
```

### Approach 2: Using a Recursive CTE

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

**Learning Points:**

- `generate_series()` is a convenient PostgreSQL function.
- `WITH RECURSIVE` supports recursive queries.
- `UNION ALL` combines the initial result with subsequent results.
- The recursive condition controls when the process stops.

---

## 19. Calculate Moving Average

**Problem:** Calculate the 3-day moving average of stock prices.

### Approach 1: Using a Window Function

```sql
SELECT
    date,
    price,
    AVG(price) OVER (
        ORDER BY date
        RANGE BETWEEN INTERVAL '2 days' PRECEDING AND CURRENT ROW
    ) AS moving_average
FROM stock_prices;
```

### Approach 2: Using a Correlated Subquery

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

**Learning Points:**

- A moving average smooths fluctuations in time-series data.
- `RANGE BETWEEN INTERVAL '2 days' PRECEDING AND CURRENT ROW` includes prices from the current date and the previous two calendar days.
- The correlated subquery uses the same three-calendar-day date range.
- If the requirement is exactly three trading records rather than three calendar days, use `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` instead.

---

## 20. Retrieve Random Records

**Problem:** Retrieve 5 random records from the products table.

### Approach 1: Using RANDOM()

```sql
SELECT *
FROM products
ORDER BY RANDOM()
LIMIT 5;
```

### Approach 2: Using GEN_RANDOM_UUID()

```sql
SELECT *
FROM products
ORDER BY GEN_RANDOM_UUID()
LIMIT 5;
```

**Learning Points:**

- `RANDOM()` generates a random numeric value.
- `GEN_RANDOM_UUID()` generates a random UUID in PostgreSQL.
- `ORDER BY` randomizes the ordering.
- `LIMIT 5` returns five records.
- Both approaches can be expensive on large tables because they require random ordering.

---

# Part 2: English — Additional Questions 21–54

## Sample Tables

The following questions use the `Student` and `Scholarship` tables.

### Student

| Column | Purpose |
|---|---|
| `STUDENT_ID` | Unique student identifier |
| `FIRST_NAME` | Student first name |
| `LAST_NAME` | Student last name |
| `MAJOR` | Student's major |
| `GPA` | Student GPA |

### Scholarship

| Column | Purpose |
|---|---|
| `STUDENT_REF_ID` | Student reference |
| `SCHOLARSHIP_AMOUNT` | Scholarship amount |
| `SCHOLARSHIP_DATE` | Scholarship date |

---

## 21. Convert FIRST_NAME to Uppercase

**Problem:** Retrieve each student's first name in uppercase and use `STUDENT_NAME` as the alias.

**Understanding:** `UPPER()` converts lowercase letters to uppercase. `AS` gives the output column an alias.

```sql
SELECT
    UPPER(FIRST_NAME) AS STUDENT_NAME
FROM Student;
```

**Key Learning:**

- `UPPER()` converts text to uppercase.
- `AS` gives an alias to the output column.

---

## 22. Find Unique MAJOR Values

**Problem:** Retrieve unique values of `MAJOR` from the Student table.

**Understanding:** `DISTINCT` removes duplicate values from the result.

```sql
SELECT DISTINCT
    MAJOR
FROM Student;
```

**Alternative:**

```sql
SELECT MAJOR
FROM Student
GROUP BY MAJOR;
```

**Key Learning:** For simply removing duplicates, `DISTINCT` is generally clearer.

---

## 23. Get the First 3 Characters of FIRST_NAME

**Problem:** Retrieve the first three characters of `FIRST_NAME`.

**Understanding:** `SUBSTRING()` extracts a portion of a string. In PostgreSQL, the starting position is 1.

```sql
SELECT
    SUBSTRING(FIRST_NAME, 1, 3) AS FIRST_THREE_CHARACTERS
FROM Student;
```

**Example:**

```text
Michael
   ↓
Mic
```

**Key Learning:**

`SUBSTRING(text, start_position, length)`

---

## 24. Find the Position of a Character

**Problem:** Find the position of the letter `a` in the first name `Grace`.

**Understanding:** PostgreSQL provides `POSITION()` to find the location of a substring.

```sql
SELECT
    POSITION('a' IN LOWER(FIRST_NAME)) AS position_of_a
FROM Student
WHERE FIRST_NAME = 'Grace';
```

**Expected Result:** `3`

```text
G r a c e
1 2 3 4 5
```

**Key Learning:** PostgreSQL uses `POSITION()` instead of MySQL's `INSTR()`.

---

## 25. Find Unique MAJOR Values and Their Length

**Problem:** Fetch unique `MAJOR` values and print the length of each major.

**Understanding:** `DISTINCT` ensures each major appears once, while `LENGTH()` calculates the number of characters.

```sql
SELECT DISTINCT
    MAJOR,
    LENGTH(MAJOR) AS major_length
FROM Student;
```

**Key Learning:**

- `DISTINCT` removes duplicate majors.
- `LENGTH()` counts characters.

---

## 26. Replace a Character in FIRST_NAME

**Problem:** Replace lowercase `a` with uppercase `A` in `FIRST_NAME`.

**Understanding:** `REPLACE()` searches for a specific substring and replaces it with another value.

```sql
SELECT
    REPLACE(FIRST_NAME, 'a', 'A') AS updated_name
FROM Student;
```

**Example:**

```text
Grace
  ↓
GrAce
```

**Key Learning:** Only lowercase `a` is replaced.

---

## 27. Combine FIRST_NAME and LAST_NAME

**Problem:** Print `FIRST_NAME` and `LAST_NAME` as one column named `COMPLETE_NAME`.

**Understanding:** `CONCAT()` combines two text columns with a space between them.

```sql
SELECT
    CONCAT(FIRST_NAME, ' ', LAST_NAME) AS COMPLETE_NAME
FROM Student;
```

**Example:**

```text
Jack + Smith
     ↓
Jack Smith
```

**Key Learning:** `CONCAT()` combines multiple text values.

---

## 28. Find Students Matching Any Value in a List

**Problem:** Display students whose `FIRST_NAME` is either `Noah` or `Ava`.

**Understanding:** `IN` allows us to compare a column against multiple possible values.

```sql
SELECT *
FROM Student
WHERE FIRST_NAME IN ('Noah', 'Ava');
```

**Equivalent Logic:**

```sql
FIRST_NAME = 'Noah'
OR FIRST_NAME = 'Ava'
```

**Key Learning:** `IN` is a shorter alternative to multiple `OR` conditions.

---

## 29. Exclude Students Matching Values in a List

**Problem:** Display students whose `FIRST_NAME` is not `Jack` or `Liam`.

**Understanding:** `NOT IN` excludes rows whose values match any value in the provided list.

```sql
SELECT *
FROM Student
WHERE FIRST_NAME NOT IN ('Jack', 'Liam');
```

**Key Learning:** `NOT IN` is useful for excluding specified values. Be careful when a subquery can return `NULL`.

---

## 30. Find Names Ending with a Specific Character

**Problem:** Find students whose `FIRST_NAME` ends with `a`.

**Understanding:** In a `LIKE` pattern, `%` represents any sequence of characters. Therefore, `%a` means any string ending with `a`.

```sql
SELECT *
FROM Student
WHERE FIRST_NAME LIKE '%a';
```

**Pattern:**

```text
%a
│└── Must end with 'a'
└── Any characters before it
```

---

## 31. Find Names with an Exact Length and Ending

**Problem:** Find students whose `FIRST_NAME` contains exactly five characters and ends with `a`.

**Understanding:** The `_` wildcard represents exactly one character. Four `_` characters followed by `a` represent exactly five characters.

```sql
SELECT *
FROM Student
WHERE FIRST_NAME LIKE '____a';
```

**Pattern:**

```text
_ _ _ _ a
│ │ │ │ └── a
└────────── Four arbitrary characters
```

**Key Learning:**

- `_` matches exactly one character.
- `%` matches zero or more characters.

---

## 32. Filter GPA Within a Range

**Problem:** Find students whose GPA is between 9.00 and 9.99.

**Understanding:** `BETWEEN` checks whether a value falls within an inclusive range.

```sql
SELECT *
FROM Student
WHERE GPA BETWEEN 9.00 AND 9.99;
```

**Important:**

```text
9.00 <= GPA <= 9.99
```

Both boundaries are included.

---

## 33. Count Students in a Specific Major

**Problem:** Find the number of students whose major is `Computer Science`.

**Understanding:** First filter the rows using `WHERE`, then count the remaining rows using `COUNT(*)`.

```sql
SELECT
    COUNT(*) AS total_count
FROM Student
WHERE MAJOR = 'Computer Science';
```

**Learning Flow:**

```text
Student
   ↓
WHERE MAJOR = 'Computer Science'
   ↓
COUNT(*)
```

---

## 34. Find Full Names Within a GPA Range

**Problem:** Fetch the full names of students whose GPA is between 8.5 and 9.5.

**Understanding:** Two operations are required:

1. Combine first and last names.
2. Filter students by GPA.

```sql
SELECT
    CONCAT(FIRST_NAME, ' ', LAST_NAME) AS FULL_NAME
FROM Student
WHERE GPA BETWEEN 8.5 AND 9.5;
```

**Key Learning:** Combine string functions with filtering conditions.

---

## 35. Find Students with Odd IDs

**Problem:** Display students whose `STUDENT_ID` is odd.

**Understanding:** The modulo operator `%` returns the remainder after division. An odd number leaves a remainder of 1 when divided by 2.

```sql
SELECT *
FROM Student
WHERE STUDENT_ID % 2 <> 0;
```

**Logic:**

```text
Odd number % 2  → 1
Even number % 2 → 0
```

---

## 36. Find Students with Even IDs

**Problem:** Display students whose `STUDENT_ID` is even.

**Understanding:** An even number is perfectly divisible by 2, so the remainder is 0.

```sql
SELECT *
FROM Student
WHERE STUDENT_ID % 2 = 0;
```

**Key Learning:** `% 2 = 0` identifies even integer values.

---

## 37. Find the 5th Row by GPA

**Problem:** Find the student record at position 5 when students are ordered by GPA descending.

**Understanding:** In PostgreSQL, `OFFSET 4` skips the first four rows and `LIMIT 1` returns the next row.

```sql
SELECT *
FROM Student
ORDER BY GPA DESC, STUDENT_ID ASC
OFFSET 4
LIMIT 1;
```

**Important:**

- `OFFSET 4` skips the first 4 rows.
- `LIMIT 1` takes the next row.
- `STUDENT_ID` provides a tie-breaker when students have the same GPA.

This finds the fifth row, not necessarily the fifth distinct GPA.

---

## 38. Find the 5th Highest Distinct GPA Without LIMIT

**Problem:** Find the 5th highest distinct GPA without using `LIMIT`.

**Understanding:** The correlated subquery counts how many distinct GPA values are greater than or equal to the current GPA. When that count is 5, the current GPA is the fifth-highest distinct GPA.

```sql
SELECT DISTINCT
    s1.GPA
FROM Student AS s1
WHERE s1.GPA IS NOT NULL
  AND 5 = (
      SELECT COUNT(DISTINCT s2.GPA)
      FROM Student AS s2
      WHERE s2.GPA >= s1.GPA
  );
```

**Key Learning:** This is a correlated subquery because the inner query references `s1.GPA` from the outer query.

---

## 39. Find Students Who Share the Same GPA

**Problem:** Find students who have the same GPA as another student.

**Understanding:** We compare the Student table with itself. This is a self join. The condition `s1.STUDENT_ID <> s2.STUDENT_ID` prevents a student from being matched with their own row.

```sql
SELECT DISTINCT
    s1.*
FROM Student AS s1
INNER JOIN Student AS s2
    ON s1.GPA = s2.GPA
   AND s1.STUDENT_ID <> s2.STUDENT_ID;
```

**Learning Flow:**

```text
Student s1
    ↕
Student s2
    ↓
Same GPA
    +
Different Student ID
```

---

## 40. Display Every Student Row Twice

**Problem:** Write a query that displays every row from `Student` twice.

**Understanding:** `UNION ALL` combines the result sets of two queries and keeps duplicate rows.

```sql
SELECT *
FROM Student

UNION ALL

SELECT *
FROM Student
ORDER BY STUDENT_ID;
```

**Important Difference:**

- `UNION` removes duplicate rows.
- `UNION ALL` keeps duplicate rows.

---

## 41. Find Students Without Scholarships

**Problem:** Find `STUDENT_ID` values for students who have not received scholarships.

### Approach 1: Using NOT IN

```sql
SELECT STUDENT_ID
FROM Student
WHERE STUDENT_ID NOT IN (
    SELECT STUDENT_REF_ID
    FROM Scholarship
);
```

### Approach 2: Using NOT EXISTS

```sql
SELECT s.STUDENT_ID
FROM Student AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM Scholarship AS sc
    WHERE sc.STUDENT_REF_ID = s.STUDENT_ID
);
```

**Important PostgreSQL Note:** If the subquery used by `NOT IN` returns a `NULL`, the result can be unexpected. `NOT EXISTS` is often a safer choice for this pattern.

---

## 42. Fetch the First 50 Percent of Records

**Problem:** Fetch approximately the first 50% of records from the table.

**Understanding:** We can calculate half of the row count and use it as the `LIMIT`.

```sql
SELECT *
FROM Student
ORDER BY STUDENT_ID
LIMIT (
    SELECT FLOOR(COUNT(*) / 2)
    FROM Student
);
```

**Important:** The exact meaning of "first" depends on ordering. `ORDER BY STUDENT_ID` makes the result deterministic.

---

## 43. Find Majors with Fewer Than 4 Students

**Problem:** Find majors that have fewer than 4 students.

**Understanding:** We first group students by major, count the students in each group, and then use `HAVING` to keep only groups with fewer than 4 students.

```sql
SELECT
    MAJOR,
    COUNT(*) AS MAJOR_COUNT
FROM Student
GROUP BY MAJOR
HAVING COUNT(*) < 4;
```

**Important:** `HAVING` is used because we are filtering an aggregate result.

---

## 44. Fetch the Last Record by STUDENT_ID

**Problem:** Show the record with the highest `STUDENT_ID` from the Student table.

**Understanding:** If `STUDENT_ID` represents increasing record order, `MAX(STUDENT_ID)` can identify the row with the highest ID.

```sql
SELECT *
FROM Student
WHERE STUDENT_ID = (
    SELECT MAX(STUDENT_ID)
    FROM Student
);
```

**Important:** This means the record with the highest `STUDENT_ID`, not necessarily the physically last row stored by PostgreSQL.

---

## 45. Fetch the First Record by STUDENT_ID

**Problem:** Show the record with the lowest `STUDENT_ID` from the Student table.

**Understanding:** Assuming the smallest `STUDENT_ID` represents the first record, `MIN(STUDENT_ID)` identifies it.

```sql
SELECT *
FROM Student
WHERE STUDENT_ID = (
    SELECT MIN(STUDENT_ID)
    FROM Student
);
```

---

## 46. Find the Top 3 Distinct GPAs

**Problem:** Find the three highest distinct GPA values using a correlated subquery.

**Understanding:** For each GPA, the correlated subquery counts how many distinct GPA values are greater than or equal to it. GPAs ranked 1, 2, and 3 are returned.

```sql
SELECT DISTINCT
    s1.GPA
FROM Student AS s1
WHERE s1.GPA IS NOT NULL
  AND 3 >= (
      SELECT COUNT(DISTINCT s2.GPA)
      FROM Student AS s2
      WHERE s1.GPA <= s2.GPA
  )
ORDER BY s1.GPA DESC;
```

**Key Learning:** The inner query uses `s1.GPA` from the outer query, so this is a correlated subquery.

---

## 47. Find the Bottom 3 Distinct GPAs

**Problem:** Find the three lowest distinct GPA values using a correlated subquery.

**Understanding:** For each GPA, the inner query counts how many distinct GPA values are less than or equal to it. The first three ranks are returned.

```sql
SELECT DISTINCT
    s1.GPA
FROM Student AS s1
WHERE s1.GPA IS NOT NULL
  AND 3 >= (
      SELECT COUNT(DISTINCT s2.GPA)
      FROM Student AS s2
      WHERE s1.GPA >= s2.GPA
  )
ORDER BY s1.GPA ASC;
```

---

## 48. Find the Maximum GPA for Each Major

**Problem:** Find each major and the highest GPA within that major.

**Understanding:** `GROUP BY MAJOR` creates one group per major, and `MAX(GPA)` finds the highest GPA inside each group.

```sql
SELECT
    MAJOR,
    MAX(GPA) AS MAX_GPA
FROM Student
GROUP BY MAJOR;
```

**Learning Flow:**

```text
GROUP BY MAJOR
       ↓
Create major groups
       ↓
MAX(GPA)
       ↓
Highest GPA per group
```

---

## 49. Show the Current Date and Time

**Problem:** Show the current date and current date/time.

**Understanding:** PostgreSQL provides `CURRENT_DATE` for the current date and `CURRENT_TIMESTAMP` for the current date and time.

```sql
SELECT
    CURRENT_DATE AS current_date,
    CURRENT_TIMESTAMP AS current_timestamp;
```

**Key Learning:** These are PostgreSQL-style equivalents of commonly seen MySQL expressions such as `CURDATE()` and `NOW()`.

---

## 50. Clone a Table

**Problem:** Create a new table containing the data and column structure of the `Student` table.

**Understanding:** `CREATE TABLE AS SELECT` creates a new table from the result of a query.

```sql
CREATE TABLE StudentClone AS
SELECT *
FROM Student;
```

**Important:** This copies the selected columns and data. It should not be assumed to copy every aspect of the original table definition, such as all indexes, triggers, or constraints.

---

## 51. Update GPA for Computer Science Students

**Problem:** Update the GPA of all students whose major is `Computer Science` to `7.5`.

**Understanding:** `UPDATE` modifies existing rows. The `WHERE` condition determines which students will be changed.

```sql
UPDATE Student
SET GPA = 7.5
WHERE MAJOR = 'Computer Science';
```

**Important:** Without a `WHERE` condition, every student would be updated.

**PostgreSQL Alternative:**

```sql
UPDATE Student
SET GPA = 7.5
WHERE MAJOR = 'Computer Science'
RETURNING STUDENT_ID, FIRST_NAME, LAST_NAME, GPA;
```

---

## 52. Find the Average GPA for Each Major

**Problem:** Find the average GPA for each major.

**Understanding:** `GROUP BY MAJOR` creates one group for each major, and `AVG(GPA)` calculates the average GPA within each group.

```sql
SELECT
    MAJOR,
    AVG(GPA) AS AVERAGE_GPA
FROM Student
GROUP BY MAJOR;
```

---

## 53. Count Students Above a GPA Threshold in Each Major

**Problem:** Find the number of students in each major whose GPA is greater than `7.5`.

**Understanding:** First, `WHERE` removes students whose GPA is 7.5 or lower. Then `GROUP BY` creates major groups and `COUNT()` counts the remaining students.

```sql
SELECT
    MAJOR,
    COUNT(*) AS HIGH_GPA_COUNT
FROM Student
WHERE GPA > 7.5
GROUP BY MAJOR;
```

**Learning Flow:**

```text
Student
   ↓
WHERE GPA > 7.5
   ↓
GROUP BY MAJOR
   ↓
COUNT(*)
```

---

## 54. Find Students with the Same GPA as a Specific Student

**Problem:** Find students who have the same GPA as `Jack Smith`.

**Assumption:** Jack Smith's `STUDENT_ID` is `201`. Replace `201` with the actual ID in your database.

**Understanding:** The subquery first finds Jack Smith's GPA. The outer query then finds students whose GPA matches that value.

```sql
SELECT *
FROM Student
WHERE GPA = (
    SELECT GPA
    FROM Student
    WHERE STUDENT_ID = 201
);
```

**Key Learning:** A scalar subquery can provide a value used by the outer query. A unique identifier such as `STUDENT_ID` should be used to identify the student.

---

# Part 3: বাংলা Explanation

এই অংশে প্রথম ২০টি SQL প্রশ্নের সহজ বাংলা ব্যাখ্যা দেওয়া হয়েছে। বিস্তারিত English query ও solution উপরের Part 1-এ রয়েছে।

### Question 1: সব Record বের করা

`SELECT *` ব্যবহার করে একটি table-এর সব column এবং সব row বের করা যায়। `FROM` দিয়ে table নির্ধারণ করা হয়।

### Question 2: নির্দিষ্ট Column বের করা

সব column না এনে শুধু প্রয়োজনীয় column যেমন `employee_name` এবং `salary` নির্বাচন করা যায়।

### Question 3: Condition দিয়ে Data Filter করা

`WHERE` ব্যবহার করে নির্দিষ্ট condition অনুযায়ী record filter করা হয়। যেমন salary 50,000-এর বেশি এমন employee বের করা।

### Question 4: Data Sort করা

`ORDER BY` দিয়ে data সাজানো হয়। `ASC` মানে ছোট থেকে বড় বা alphabetical order এবং `DESC` মানে বড় থেকে ছোট।

### Question 5: Average Salary বের করা

`AVG()` দিয়ে salary-এর গড় বের করা যায়। `SUM()` মোট যোগফল এবং `COUNT()` record-এর সংখ্যা বের করে।

### Question 6: Category অনুযায়ী Total Sales বের করা

`GROUP BY` দিয়ে একই category-এর record একসঙ্গে group করা হয়। `SUM()` দিয়ে প্রতিটি group-এর total sales বের করা যায়। `PARTITION BY` ব্যবহার করলে individual row-ও result-এ রাখা যায়।

### Question 7: একাধিক Table Join করা

একাধিক related table থেকে data একসঙ্গে আনার জন্য JOIN ব্যবহার করা হয়।

- `INNER JOIN`: শুধু matching record।
- `LEFT JOIN`: বাম table-এর সব record এবং ডান table-এর matching record।
- `RIGHT JOIN`: ডান table-এর সব record এবং বাম table-এর matching record।
- `FULL OUTER JOIN`: দুই table-এর সব record।

### Question 8: সর্বোচ্চ Purchase করা Customer বের করা

Subquery-এর ভিতরে `MAX()` দিয়ে সর্বোচ্চ purchase amount বের করা যায়। এরপর outer query দিয়ে সেই amount-এর customer খুঁজে পাওয়া যায়।

### Question 9: Running Total বের করা

Running Total হলো cumulative sum। `SUM() OVER()` ব্যবহার করে বর্তমান row পর্যন্ত মোট sales বের করা যায়।

### Question 10: Duplicate Record খুঁজে বের করা

`GROUP BY` এবং `HAVING COUNT(*) > 1` দিয়ে যেসব value একাধিকবার আছে সেগুলো খুঁজে পাওয়া যায়। `PARTITION BY` ব্যবহার করলে individual row-সহ duplicate record দেখা যায়।

### Question 11: দ্বিতীয় সর্বোচ্চ Salary বের করা

প্রথমে `MAX()` দিয়ে সর্বোচ্চ salary বের করতে হয়। এরপর সেই salary বাদ দিয়ে বাকি salary-এর মধ্যে সর্বোচ্চটি বের করলে second-highest salary পাওয়া যায়।

`DENSE_RANK()` দিয়েও duplicate salary handle করে second-highest distinct salary বের করা যায়।

### Question 12: শেষ N টি Record বের করা

`ORDER BY order_date DESC` দিয়ে সবচেয়ে recent record আগে আনা হয়। `LIMIT 10` দিয়ে সর্বশেষ ১০টি record পাওয়া যায়।

### Question 13: Missing Record বের করা

যেসব customer কোনো order করেনি তাদের খুঁজতে `LEFT JOIN` এবং `IS NULL` অথবা `NOT EXISTS` ব্যবহার করা যায়।

### Question 14: Percentage Calculate করা

Formula:

```text
(Category Sales / Total Sales) * 100
```

Window Function অথবা CTE দিয়ে category-wise এবং overall sales বের করে percentage calculate করা যায়।

### Question 15: Pivot Data

Pivot করার মাধ্যমে row-এর value-গুলোকে column হিসেবে দেখানো হয়। PostgreSQL-এ সাধারণত `FILTER` অথবা `CASE WHEN` দিয়ে conditional aggregation করা হয়।

### Question 16: Duplicate Record Delete করা

`ROW_NUMBER()` দিয়ে duplicate group-এর record rank করা যায়। এরপর প্রথম record রেখে অন্যগুলো delete করা যায়। Production database-এ delete করার আগে কোন record delete হবে তা যাচাই করতে হবে।

### Question 17: Record Update করা

`UPDATE` দিয়ে existing record পরিবর্তন করা হয়। `SET` দিয়ে নতুন value দেওয়া হয়। `WHERE` না থাকলে সব record update হয়ে যেতে পারে।

### Question 18: Number Series Generate করা

PostgreSQL-এর `generate_series()` দিয়ে সহজে number series তৈরি করা যায়। Recursive CTE দিয়েও একই কাজ করা সম্ভব।

### Question 19: Moving Average Calculate করা

Moving Average হলো নির্দিষ্ট সংখ্যক আগের এবং বর্তমান row-এর average। `AVG() OVER()` এবং `ROWS BETWEEN` দিয়ে এটি calculate করা যায়।

### Question 20: Random Record বের করা

`ORDER BY RANDOM()` দিয়ে random order তৈরি করা হয় এবং `LIMIT 5` দিয়ে পাঁচটি record নেওয়া হয়। বড় table-এ এই পদ্ধতি ব্যয়বহুল হতে পারে।

---

# SQL Interview Problem-Solving Patterns

The most useful skill is not memorizing SQL queries. It is recognizing the pattern behind the question.

## Pattern 1 — Filtering

Typical words:

```text
find
where
whose
only
excluding
between
```

Think:

```sql
WHERE
```

Example:

```sql
SELECT *
FROM Student
WHERE GPA BETWEEN 8.5 AND 9.5;
```

## Pattern 2 — Unique Values

Typical question:

> Find unique majors.

Think:

```sql
DISTINCT
```

Example:

```sql
SELECT DISTINCT MAJOR
FROM Student;
```

## Pattern 3 — Counting

Typical question:

> How many students?

Think:

```sql
COUNT()
```

Example:

```sql
SELECT COUNT(*)
FROM Student;
```

## Pattern 4 — Group-Level Calculation

Typical question:

> Find the average GPA for each major.

Think:

```text
GROUP BY
+
AVG()
```

Example:

```sql
SELECT
    MAJOR,
    AVG(GPA)
FROM Student
GROUP BY MAJOR;
```

## Pattern 5 — Filtering Groups

Typical question:

> Find majors having more than 3 students.

Think:

```text
GROUP BY
+
HAVING
```

Example:

```sql
SELECT
    MAJOR,
    COUNT(*)
FROM Student
GROUP BY MAJOR
HAVING COUNT(*) > 3;
```

## Pattern 6 — Combining Tables

Typical question:

> Show students and their scholarships.

Think:

```text
JOIN
```

Example:

```sql
SELECT
    s.FIRST_NAME,
    sc.SCHOLARSHIP_AMOUNT
FROM Student AS s
INNER JOIN Scholarship AS sc
    ON s.STUDENT_ID = sc.STUDENT_REF_ID;
```

## Pattern 7 — Keep All Records from One Table

Typical question:

> Show all students, even those without scholarships.

Think:

```text
LEFT JOIN
```

Example:

```sql
SELECT
    s.FIRST_NAME,
    sc.SCHOLARSHIP_AMOUNT
FROM Student AS s
LEFT JOIN Scholarship AS sc
    ON s.STUDENT_ID = sc.STUDENT_REF_ID;
```

## Pattern 8 — Highest / Lowest

Typical words:

```text
highest
maximum
lowest
minimum
```

Think:

```sql
MAX()
MIN()
```

Example:

```sql
SELECT MAX(GPA)
FROM Student;
```

## Pattern 9 — Top N

Typical question:

> Find the top 5 students.

Think:

```text
ORDER BY DESC
+
LIMIT
```

Example:

```sql
SELECT *
FROM Student
ORDER BY GPA DESC
LIMIT 5;
```

## Pattern 10 — Nth Highest

Typical question:

> Find the second-highest GPA.

### Using OFFSET

```sql
SELECT GPA
FROM Student
ORDER BY GPA DESC
OFFSET 1
LIMIT 1;
```

This finds the second row.

### Using DISTINCT

```sql
SELECT DISTINCT GPA
FROM Student
ORDER BY GPA DESC
OFFSET 1
LIMIT 1;
```

This finds the second distinct GPA.

### Using a Subquery

```sql
SELECT MAX(GPA)
FROM Student
WHERE GPA < (
    SELECT MAX(GPA)
    FROM Student
);
```

This is useful for understanding subqueries and the second-highest-value pattern.

## Pattern 11 — Same Value

Typical question:

> Find students with the same GPA.

Think:

```text
SELF JOIN
```

Example:

```sql
SELECT DISTINCT
    s1.*
FROM Student AS s1
JOIN Student AS s2
    ON s1.GPA = s2.GPA
   AND s1.STUDENT_ID <> s2.STUDENT_ID;
```

## Pattern 12 — Missing Related Records

Typical question:

> Find students who did not receive scholarships.

Think:

```text
NOT EXISTS
```

Example:

```sql
SELECT
    s.STUDENT_ID
FROM Student AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM Scholarship AS sc
    WHERE sc.STUDENT_REF_ID = s.STUDENT_ID
);
```

## Pattern 13 — Odd / Even

Typical question:

> Find odd student IDs.

Think:

```text
% 2
```

Odd:

```sql
SELECT *
FROM Student
WHERE STUDENT_ID % 2 <> 0;
```

Even:

```sql
SELECT *
FROM Student
WHERE STUDENT_ID % 2 = 0;
```

## Pattern 14 — String Questions

Typical words:

```text
uppercase
lowercase
first characters
replace
length
combine
position
```

Think:

```sql
UPPER()
LOWER()
SUBSTRING()
REPLACE()
LENGTH()
CONCAT()
POSITION()
```

## Pattern 15 — Update Questions

Typical question:

> Update GPA for Computer Science students.

Think:

```text
UPDATE
+
SET
+
WHERE
```

Example:

```sql
UPDATE Student
SET GPA = 7.5
WHERE MAJOR = 'Computer Science';
```

---

# Final SQL Interview Problem-Solving Framework

When an interviewer gives you a SQL problem, don't immediately start typing.

First identify the requirement.

```text
1. What data do I need?
        ↓
2. Which table(s) contain that data?
        ↓
3. Which columns should I retrieve?
        ↓
4. Do I need to filter rows?
        ↓
5. Do I need DISTINCT?
        ↓
6. Do I need JOIN?
        ↓
7. Do I need GROUP BY?
        ↓
8. Do I need an aggregate function?
        ↓
9. Do I need HAVING?
        ↓
10. Do I need sorting?
        ↓
11. Do I need LIMIT / OFFSET?
        ↓
12. Do I need a subquery or window function?
```

### Example

**Question:** Find majors having more than 3 students with GPA greater than 7.5.

**Think step by step:**

```text
Need students
      ↓
Filter GPA > 7.5
      ↓
Group by MAJOR
      ↓
Count students
      ↓
Keep groups with count > 3
```

**SQL:**

```sql
SELECT
    MAJOR,
    COUNT(*) AS student_count
FROM Student
WHERE GPA > 7.5
GROUP BY MAJOR
HAVING COUNT(*) > 3;
```

The important skill for SQL interviews is:

> **Understand the requirement → Identify the SQL operation → Build the query step by step.**

---

# Additional DBMS Interview Topics

Along with SQL query solving, prepare these database fundamentals for Junior / Entry-Level Backend Developer interviews.

| No. | Topic | What to Understand |
|---:|---|---|
| 1 | Primary Key | Uniquely identifies a row |
| 2 | Foreign Key | Creates a relationship between tables |
| 3 | Unique Key | Prevents duplicate values |
| 4 | Composite Key | Uses multiple columns as a key |
| 5 | DELETE vs TRUNCATE vs DROP | Differences between deletion commands |
| 6 | WHERE vs HAVING | Row filtering vs group filtering |
| 7 | INNER JOIN vs LEFT JOIN | Matching vs all-left records |
| 8 | UNION vs UNION ALL | Duplicate handling |
| 9 | Normalization | 1NF, 2NF, 3NF |
| 10 | Indexing | Improving data retrieval performance |
| 11 | ACID Properties | Atomicity, Consistency, Isolation, Durability |
| 12 | Transactions | COMMIT and ROLLBACK |
| 13 | Constraints | NOT NULL, UNIQUE, CHECK, DEFAULT |
| 14 | NULL Values | IS NULL, IS NOT NULL, COALESCE |
| 15 | SQL Execution Order | Understanding how SQL processes a query |

---

# Final Interview Preparation Tips

1. Understand the problem before writing the query.
2. Identify which table contains the required information.
3. Identify relationships between tables.
4. Decide whether you need JOIN, GROUP BY, or a subquery.
5. Write the query step by step.
6. Test the query with sample data.
7. Explain why you used a particular SQL keyword or function.

**Important:** Don't memorize queries blindly. Practice understanding the problem and choosing the correct SQL concept.

**Goal:** Build a strong SQL foundation for Junior / Entry-Level Backend Developer interviews.