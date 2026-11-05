# PostgreSQL Aggregate Functions — Learning Guide

## English

Aggregate functions perform a calculation on multiple rows and return a single result or one result for each group.

Common PostgreSQL aggregate functions:

- `AVG()` → Calculates the average value
- `COUNT()` → Counts rows or non-NULL values
- `MAX()` → Finds the highest value
- `MIN()` → Finds the lowest value
- `SUM()` → Calculates the total

These functions are commonly used with:

- `WHERE`
- `GROUP BY`
- `HAVING`

---

# 1. Create the Learning Table

We will use one `employees` table to understand `AVG()`, `COUNT()`, `MAX()`, `MIN()`, and `SUM()`.

## 1.1 Create `employees` Table

**Description:**  
This table stores employee information. The `salary` column will be used for most aggregate-function examples, while `department` will help us understand `GROUP BY` and `HAVING`.

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50),
    department VARCHAR(50),
    salary NUMERIC(10, 2)
);
```

---

## 1.2 Insert Employee Data

**Description:**  
These sample records contain employees from different departments. The salary values allow us to calculate averages, totals, minimums, and maximums for the entire table and for individual departments.

```sql
INSERT INTO employees (
    employee_id,
    employee_name,
    department,
    salary
)
VALUES
(1, 'James Carter', 'IT', 60000),
(2, 'Emily Johnson', 'IT', 70000),
(3, 'Michael Brown', 'HR', 50000),
(4, 'Sophia Davis', 'HR', 55000),
(5, 'Daniel Wilson', 'Sales', 45000),
(6, 'Olivia Taylor', 'Sales', 65000),
(7, 'William Anderson', 'IT', 80000),
(8, 'Ava Thomas', 'Sales', NULL);
```

### Sample Data

| employee_id | employee_name | department | salary |
|---:|---|---|---:|
| 1 | James Carter | IT | 60000 |
| 2 | Emily Johnson | IT | 70000 |
| 3 | Michael Brown | HR | 50000 |
| 4 | Sophia Davis | HR | 55000 |
| 5 | Daniel Wilson | Sales | 45000 |
| 6 | Olivia Taylor | Sales | 65000 |
| 7 | William Anderson | IT | 80000 |
| 8 | Ava Thomas | Sales | NULL |

**Important:**  
`Ava Thomas` has `NULL` salary. This is intentional so we can understand how aggregate functions handle `NULL` values.

---

# 2. AVG() Function

`AVG()` calculates the arithmetic average of non-NULL numeric values.

## Syntax

```sql
AVG(expression)
```

Where:

- `expression` → The numeric column or expression whose average will be calculated.

---

## 2.1 Calculate the Average Salary

**Description:**  
This query calculates the average salary of all employees. `AVG(salary)` ignores the `NULL` salary of Ava Thomas.

```sql
SELECT
    AVG(salary) AS average_salary
FROM employees;
```

### How it works

The calculation is conceptually:

```text
(60000 + 70000 + 50000 + 55000 + 45000 + 65000 + 80000)
÷ 7
```

The `NULL` salary is not included.

### Important Learning Point

`AVG()` ignores `NULL` values.

It does **not** treat `NULL` as `0`.

---

# 3. AVG() with GROUP BY

**Description:**  
This query groups employees by department and calculates the average salary separately for each department.

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

### How it works

First:

```text
IT
HR
Sales
```

employees are separated into groups.

Then `AVG(salary)` is calculated independently inside each group.

### Example Result

| department | average_salary |
|---|---:|
| HR | 52500 |
| IT | 70000 |
| Sales | 55000 |

### Key Idea

```text
GROUP BY
→ Creates groups

AVG()
→ Calculates the average inside each group
```

---

# 4. AVG() with WHERE

**Description:**  
This query first filters the employees to only the `Sales` department and then calculates the average salary of those employees.

```sql
SELECT
    AVG(salary) AS average_salary
FROM employees
WHERE department = 'Sales';
```

### How it works

The `WHERE` clause first selects:

```text
Daniel Wilson → 45000
Olivia Taylor → 65000
Ava Thomas    → NULL
```

Then:

```text
AVG(45000, 65000)
```

is calculated.

`NULL` is ignored.

### Important Order to Understand

Conceptually:

```text
FROM
 ↓
WHERE
 ↓
AVG()
```

So `AVG()` works only on the rows that remain after the `WHERE` filter.

---

# 5. AVG() with HAVING

**Description:**  
This query calculates the average salary for each department and returns only departments whose average salary is greater than `55,000`.

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 55000;
```

### How it works

First:

```text
GROUP BY department
```

creates department groups.

Then:

```text
AVG(salary)
```

calculates the average for each group.

Finally:

```text
HAVING AVG(salary) > 55000
```

filters the groups.

### Important Difference

```text
WHERE
→ Filters rows before grouping.

HAVING
→ Filters groups after aggregation.
```

---

# 6. COUNT() Function

`COUNT()` counts rows or non-NULL values.

## Syntax

```sql
COUNT(expression)
```

or:

```sql
COUNT(*)
```

### Difference

```text
COUNT(*)
→ Counts every row.

COUNT(column)
→ Counts only non-NULL values in that column.
```

---

# 7. COUNT(*) — Count Total Employees

**Description:**  
This query counts every row in the `employees` table. Because it uses `COUNT(*)`, rows are counted even if some columns contain `NULL`.

```sql
SELECT
    COUNT(*) AS total_employees
FROM employees;
```

### Result

```text
8
```

There are 8 employee rows.

### Important

`COUNT(*)` counts rows, not values of a particular column.

---

# 8. COUNT(column) — Count Non-NULL Salaries

**Description:**  
This query counts employees whose `salary` is not `NULL`. Ava Thomas is excluded because her salary is `NULL`.

```sql
SELECT
    COUNT(salary) AS employees_with_salary
FROM employees;
```

### Result

```text
7
```

There are 8 employees, but only 7 have a salary value.

### Key Difference

```text
COUNT(*)
→ 8 rows

COUNT(salary)
→ 7 non-NULL salary values
```

---

# 9. COUNT() with GROUP BY

**Description:**  
This query groups employees by department and counts how many employees belong to each department.

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employees
GROUP BY department;
```

### Example Result

| department | total_employees |
|---|---:|
| HR | 2 |
| IT | 3 |
| Sales | 3 |

### Learning Point

`GROUP BY department` creates one group for each department, and `COUNT(*)` counts the rows inside each group.

---

# 10. COUNT() with HAVING

**Description:**  
This query finds departments that have more than two employees. `HAVING` filters the grouped result based on `COUNT(*)`.

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```

### Result

| department | total_employees |
|---|---:|
| IT | 3 |
| Sales | 3 |

### Why is HR missing?

HR has only 2 employees:

```text
HR → 2
```

The condition is:

```text
COUNT(*) > 2
```

So HR does not satisfy the condition.

---

# 11. MAX() Function

`MAX()` returns the highest value from a column.

It can be used with numeric, date, and text values.

`MAX()` ignores `NULL` values.

---

# 12. Find the Highest Salary

**Description:**  
This query finds the highest salary among all employees.

```sql
SELECT
    MAX(salary) AS highest_salary
FROM employees;
```

### Result

```text
80000
```

William Anderson has the highest salary.

### Learning Point

`MAX()` compares the available non-NULL salary values and returns the largest one.

---

# 13. MAX() with GROUP BY

**Description:**  
This query groups employees by department and finds the highest salary within each department.

```sql
SELECT
    department,
    MAX(salary) AS highest_salary
FROM employees
GROUP BY department;
```

### Example Result

| department | highest_salary |
|---|---:|
| HR | 55000 |
| IT | 80000 |
| Sales | 65000 |

### Key Idea

```text
GROUP BY department
        ↓
Create department groups
        ↓
MAX(salary)
        ↓
Find highest salary inside each group
```

---

# 14. MIN() Function

`MIN()` returns the smallest value from a set of values.

It can be used with numeric, date, and text data types.

`MIN()` ignores `NULL` values.

---

# 15. Find the Lowest Salary

**Description:**  
This query finds the lowest non-NULL salary in the employees table.

```sql
SELECT
    MIN(salary) AS lowest_salary
FROM employees;
```

### Result

```text
45000
```

Daniel Wilson has the lowest salary.

---

# 16. MIN() with GROUP BY

**Description:**  
This query groups employees by department and finds the lowest salary within each department.

```sql
SELECT
    department,
    MIN(salary) AS lowest_salary
FROM employees
GROUP BY department;
```

### Example Result

| department | lowest_salary |
|---|---:|
| HR | 50000 |
| IT | 60000 |
| Sales | 45000 |

### Learning Point

`MIN()` works independently inside each group created by `GROUP BY`.

---

# 17. MIN() with Text

**Description:**  
`MIN()` can also be used with text values. With text, PostgreSQL returns the minimum value according to its text ordering rules.

```sql
SELECT
    MIN(employee_name) AS first_employee
FROM employees;
```

### Important

For text values, do not think of `MIN()` as finding the shortest name.

It finds the minimum according to the applicable text ordering.

---

# 18. SUM() Function

`SUM()` calculates the total of non-NULL numeric values.

## Syntax

```sql
SUM(column_name)
```

---

# 19. Find Total Salary

**Description:**  
This query adds all non-NULL salary values and returns the total salary of the employees.

```sql
SELECT
    SUM(salary) AS total_salary
FROM employees;
```

### Important

The `NULL` salary is ignored.

Conceptually:

```text
60000
+ 70000
+ 50000
+ 55000
+ 45000
+ 65000
+ 80000
----------------
= 425000
```

---

# 20. SUM() with GROUP BY

**Description:**  
This query groups employees by department and calculates the total salary for each department.

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department;
```

### Example Result

| department | total_salary |
|---|---:|
| HR | 105000 |
| IT | 210000 |
| Sales | 110000 |

### Important

The `NULL` salary of Ava Thomas is ignored.

---

# 21. SUM() with WHERE

**Description:**  
This query first selects employees from the `IT` department and then calculates their total salary.

```sql
SELECT
    SUM(salary) AS total_it_salary
FROM employees
WHERE department = 'IT';
```

### Calculation

```text
60000 + 70000 + 80000
= 210000
```

---

# 22. SUM() with HAVING

**Description:**  
This query calculates the total salary for each department and returns only departments whose total salary is greater than `150,000`.

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING SUM(salary) > 150000;
```

### Example Result

| department | total_salary |
|---|---:|
| IT | 210000 |

### Why are HR and Sales missing?

```text
HR
→ 105000

Sales
→ 110000

IT
→ 210000
```

Only IT satisfies:

```text
SUM(salary) > 150000
```

---

# 23. Aggregate Functions Comparison

| Function | Purpose | NULL Handling |
|---|---|---|
| `AVG()` | Calculates average | Ignores NULL |
| `COUNT(*)` | Counts rows | Counts all rows |
| `COUNT(column)` | Counts values | Ignores NULL |
| `MAX()` | Finds highest value | Ignores NULL |
| `MIN()` | Finds lowest value | Ignores NULL |
| `SUM()` | Calculates total | Ignores NULL |

---

# 24. One Table — Different Aggregate Questions

Using the same `employees` table, we can answer different business questions:

### Average salary

```sql
SELECT AVG(salary)
FROM employees;
```

**Question answered:**  
> What is the average salary?

---

### Number of employees

```sql
SELECT COUNT(*)
FROM employees;
```

**Question answered:**  
> How many employees are there?

---

### Highest salary

```sql
SELECT MAX(salary)
FROM employees;
```

**Question answered:**  
> What is the highest salary?

---

### Lowest salary

```sql
SELECT MIN(salary)
FROM employees;
```

**Question answered:**  
> What is the lowest salary?

---

### Total salary

```sql
SELECT SUM(salary)
FROM employees;
```

**Question answered:**  
> What is the total salary?

---

# 25. Aggregate Functions + GROUP BY

This is one of the most important concepts to understand.

Without `GROUP BY`:

```sql
SELECT
    AVG(salary)
FROM employees;
```

You get one result for the entire table.

With `GROUP BY`:

```sql
SELECT
    department,
    AVG(salary)
FROM employees
GROUP BY department;
```

You get one result for each department.

Think about it like this:

```text
Without GROUP BY
        ↓
Entire table
        ↓
One aggregate result


With GROUP BY
        ↓
Separate groups
        ↓
One aggregate result per group
```

---

# 26. WHERE vs HAVING with Aggregate Functions

This distinction is extremely important.

## WHERE

**Description:**  
`WHERE` filters individual rows before grouping and aggregation.

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
WHERE salary >= 50000
GROUP BY department;
```

Here, employees with salary below `50,000` are removed **before** the average is calculated.

---

## HAVING

**Description:**  
`HAVING` filters groups after `GROUP BY` and aggregation have been performed.

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) >= 55000;
```

Here, the average salary is calculated for each department first, and then departments are filtered based on that average.

---

# 27. SQL Learning Order

When solving aggregate-function problems, think in this order:

```text
1. FROM
   ↓
2. WHERE
   ↓
3. GROUP BY
   ↓
4. Aggregate Function
   ↓
5. HAVING
   ↓
6. SELECT result
```

For example:

> "Find departments whose average salary is greater than 55,000."

Think:

```text
employees
    ↓
GROUP BY department
    ↓
AVG(salary)
    ↓
HAVING AVG(salary) > 55000
```

Then write:

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 55000;
```

---

# বাংলা — PostgreSQL Aggregate Functions শেখার গাইড

Aggregate function একাধিক row-এর উপর calculation করে এবং সাধারণত একটি result অথবা প্রতিটি group-এর জন্য একটি result দেয়।

প্রধান Aggregate Functions:

- `AVG()` → Average বের করে
- `COUNT()` → Row/value count করে
- `MAX()` → সর্বোচ্চ value বের করে
- `MIN()` → সর্বনিম্ন value বের করে
- `SUM()` → Total বের করে

এগুলো সাধারণত `WHERE`, `GROUP BY` এবং `HAVING`-এর সাথে ব্যবহার করা হয়।

---

# ১. Learning Table তৈরি

আমরা একই `employees` table ব্যবহার করে `AVG()`, `COUNT()`, `MAX()`, `MIN()` এবং `SUM()` শিখব।

## ১.১ `employees` Table তৈরি

**কী করছে:**  
Employee-এর basic information রাখা হচ্ছে। `salary` ব্যবহার করে বিভিন্ন aggregate calculation করব এবং `department` ব্যবহার করে `GROUP BY` ও `HAVING` বুঝব।

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50),
    department VARCHAR(50),
    salary NUMERIC(10, 2)
);
```

---

## ১.২ Employee Data Insert

**কী করছে:**  
বিভিন্ন department-এর employee এবং salary insert করা হচ্ছে। `Ava Thomas`-এর salary ইচ্ছাকৃতভাবে `NULL` রাখা হয়েছে, যাতে aggregate function-এর `NULL` behavior বোঝা যায়।

```sql
INSERT INTO employees (
    employee_id,
    employee_name,
    department,
    salary
)
VALUES
(1, 'James Carter', 'IT', 60000),
(2, 'Emily Johnson', 'IT', 70000),
(3, 'Michael Brown', 'HR', 50000),
(4, 'Sophia Davis', 'HR', 55000),
(5, 'Daniel Wilson', 'Sales', 45000),
(6, 'Olivia Taylor', 'Sales', 65000),
(7, 'William Anderson', 'IT', 80000),
(8, 'Ava Thomas', 'Sales', NULL);
```

---

# ২. AVG()

`AVG()` numeric values-এর arithmetic average বের করে।

## ২.১ Average Salary

**কী করছে:**  
সব employee-এর average salary বের করছে। `salary`-এর `NULL` value calculation-এ ধরা হবে না।

```sql
SELECT
    AVG(salary) AS average_salary
FROM employees;
```

### মনে রাখবে

`AVG()`:

```text
NULL ignore করে
```

কিন্তু:

```text
NULL = 0 ধরে না
```

---

# ৩. AVG() + GROUP BY

**কী করছে:**  
Employee-দের department অনুযায়ী group করে প্রতিটি department-এর average salary বের করছে।

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

### Concept

```text
GROUP BY
→ Department অনুযায়ী group

AVG()
→ প্রতিটি group-এর average
```

---

# ৪. AVG() + WHERE

**কী করছে:**  
প্রথমে শুধু `Sales` department-এর employee filter করছে, তারপর তাদের average salary বের করছে।

```sql
SELECT
    AVG(salary) AS average_salary
FROM employees
WHERE department = 'Sales';
```

### গুরুত্বপূর্ণ

`WHERE` আগে row filter করে।

তারপর `AVG()` সেই filtered rows-এর উপর কাজ করে।

---

# ৫. AVG() + HAVING

**কী করছে:**  
প্রতিটি department-এর average salary বের করে শুধু যেসব department-এর average salary `55,000`-এর বেশি, সেগুলো দেখাচ্ছে।

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 55000;
```

### `WHERE` vs `HAVING`

```text
WHERE
→ Row filter করে

HAVING
→ Group filter করে
```

---

# ৬. COUNT()

`COUNT()` row অথবা non-NULL value count করে।

দুইভাবে বেশি ব্যবহার হয়:

```sql
COUNT(*)
```

এবং:

```sql
COUNT(column_name)
```

### পার্থক্য

```text
COUNT(*)
→ সব row count করে

COUNT(column)
→ শুধু non-NULL value count করে
```

---

# ৭. COUNT(*) — Total Employees

**কী করছে:**  
`employees` table-এর প্রতিটি row count করছে। কোনো column-এ `NULL` থাকলেও সেই row count হবে।

```sql
SELECT
    COUNT(*) AS total_employees
FROM employees;
```

Result:

```text
8
```

---

# ৮. COUNT(column) — Non-NULL Salary Count

**কী করছে:**  
যেসব employee-এর salary `NULL` নয়, শুধু তাদের count করছে।

```sql
SELECT
    COUNT(salary) AS employees_with_salary
FROM employees;
```

Result:

```text
7
```

কারণ 8 জন employee থাকলেও একজনের salary `NULL`।

---

# ৯. COUNT() + GROUP BY

**কী করছে:**  
Department অনুযায়ী employee group করে প্রতিটি department-এ কতজন employee আছে তা count করছে।

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employees
GROUP BY department;
```

### Concept

```text
IT
→ 3 employees

HR
→ 2 employees

Sales
→ 3 employees
```

---

# ১০. COUNT() + HAVING

**কী করছে:**  
প্রথমে department অনুযায়ী employee count করছে। তারপর শুধু যেসব department-এ 2-এর বেশি employee আছে সেগুলো রাখছে।

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```

### কেন HR আসবে না?

```text
HR → 2
```

কিন্তু condition:

```text
COUNT(*) > 2
```

তাই HR বাদ যাবে।

---

# ১১. MAX()

`MAX()` কোনো column-এর সবচেয়ে বড় value বের করে।

Numeric, date এবং text value-এর ক্ষেত্রেও ব্যবহার করা যায়।

`NULL` value ignore করে।

---

# ১২. Highest Salary

**কী করছে:**  
সব employee-এর মধ্যে সবচেয়ে বেশি salary বের করছে।

```sql
SELECT
    MAX(salary) AS highest_salary
FROM employees;
```

Result:

```text
80000
```

---

# ১৩. MAX() + GROUP BY

**কী করছে:**  
প্রতিটি department-এর employee group করে সেই department-এর সবচেয়ে বেশি salary বের করছে।

```sql
SELECT
    department,
    MAX(salary) AS highest_salary
FROM employees
GROUP BY department;
```

### Concept

```text
Department group
       ↓
MAX(salary)
       ↓
সেই group-এর highest salary
```

---

# ১৪. MIN()

`MIN()` কোনো column-এর সবচেয়ে ছোট value বের করে।

Numeric, date এবং text-এর সাথে ব্যবহার করা যায়।

`NULL` ignore করে।

---

# ১৫. Lowest Salary

**কী করছে:**  
সব employee-এর মধ্যে সবচেয়ে কম non-NULL salary বের করছে।

```sql
SELECT
    MIN(salary) AS lowest_salary
FROM employees;
```

Result:

```text
45000
```

---

# ১৬. MIN() + GROUP BY

**কী করছে:**  
প্রতিটি department-এর মধ্যে সবচেয়ে কম salary বের করছে।

```sql
SELECT
    department,
    MIN(salary) AS lowest_salary
FROM employees
GROUP BY department;
```

---

# ১৭. MIN() with Text

**কী করছে:**  
`MIN()` শুধু numeric data-এর জন্য নয়। Text column-এর ক্ষেত্রেও minimum value বের করতে পারে।

```sql
SELECT
    MIN(employee_name) AS first_employee
FROM employees;
```

এখানে `MIN()` সবচেয়ে ছোট/প্রথম text value অনুযায়ী result দেবে।

**মনে রাখবে:** এটি shortest name খুঁজছে না; text ordering অনুযায়ী minimum value খুঁজছে।

---

# ১৮. SUM()

`SUM()` numeric column-এর non-NULL values-এর total বের করে।

---

# ১৯. Total Salary

**কী করছে:**  
সব non-NULL salary যোগ করে মোট salary বের করছে।

```sql
SELECT
    SUM(salary) AS total_salary
FROM employees;
```

### গুরুত্বপূর্ণ

`NULL` salary যোগ হবে না।

অর্থাৎ:

```text
60000
+ 70000
+ 50000
+ 55000
+ 45000
+ 65000
+ 80000
= 425000
```

---

# ২০. SUM() + GROUP BY

**কী করছে:**  
Department অনুযায়ী employee group করে প্রতিটি department-এর মোট salary বের করছে।

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department;
```

### Concept

```text
IT
→ 210000

HR
→ 105000

Sales
→ 110000
```

`Ava Thomas`-এর `NULL` salary total-এর মধ্যে ধরা হবে না।

---

# ২১. SUM() + WHERE

**কী করছে:**  
প্রথমে শুধু `IT` department-এর employee নির্বাচন করছে, তারপর তাদের total salary বের করছে।

```sql
SELECT
    SUM(salary) AS total_it_salary
FROM employees
WHERE department = 'IT';
```

Calculation:

```text
60000 + 70000 + 80000
= 210000
```

---

# ২২. SUM() + HAVING

**কী করছে:**  
প্রতিটি department-এর total salary বের করে শুধু যেসব department-এর total salary `150,000`-এর বেশি সেগুলো দেখাচ্ছে।

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING SUM(salary) > 150000;
```

### কেন শুধু IT?

```text
IT    → 210000 ✓
HR    → 105000 ✗
Sales → 110000 ✗
```

শুধু IT-এর total salary `150000`-এর বেশি।

---

# ২৩. সব Aggregate Function একসাথে

একই `employees` table ব্যবহার করে:

### Average

**কী প্রশ্নের উত্তর দিচ্ছে:**  
সব employee-এর average salary কত?

```sql
SELECT AVG(salary)
FROM employees;
```

### Count

**কী প্রশ্নের উত্তর দিচ্ছে:**  
কতজন employee আছে?

```sql
SELECT COUNT(*)
FROM employees;
```

### Maximum

**কী প্রশ্নের উত্তর দিচ্ছে:**  
সবচেয়ে বেশি salary কত?

```sql
SELECT MAX(salary)
FROM employees;
```

### Minimum

**কী প্রশ্নের উত্তর দিচ্ছে:**  
সবচেয়ে কম salary কত?

```sql
SELECT MIN(salary)
FROM employees;
```

### Total

**কী প্রশ্নের উত্তর দিচ্ছে:**  
সব employee-এর total salary কত?

```sql
SELECT SUM(salary)
FROM employees;
```

---

# ২৪. Aggregate Functions + GROUP BY

এটি সবচেয়ে গুরুত্বপূর্ণ concept-এর একটি।

### GROUP BY ছাড়া

**কী করছে:**  
পুরো table-এর জন্য একটি aggregate result তৈরি করছে।

```sql
SELECT
    AVG(salary)
FROM employees;
```

Result:

```text
একটি average
```

### GROUP BY সহ

**কী করছে:**  
Department অনুযায়ী আলাদা group তৈরি করে প্রতিটি group-এর জন্য আলাদা average বের করছে।

```sql
SELECT
    department,
    AVG(salary)
FROM employees
GROUP BY department;
```

Result:

```text
IT    → একটি average
HR    → একটি average
Sales → একটি average
```

### সহজভাবে

```text
GROUP BY ছাড়া
→ পুরো table
→ ১টি aggregate result


GROUP BY সহ
→ একাধিক group
→ প্রতিটি group-এর জন্য ১টি result
```

---

# ২৫. WHERE vs HAVING

এই পার্থক্যটি খুব ভালোভাবে বুঝতে হবে।

## WHERE

**কী করছে:**  
Aggregate calculation-এর আগে individual rows filter করছে।

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
WHERE salary >= 50000
GROUP BY department;
```

এখানে `salary < 50000` employee-রা আগে বাদ যাবে। তারপর average calculation হবে।

---

## HAVING

**কী করছে:**  
প্রথমে group তৈরি এবং aggregate calculation করছে। তারপর aggregate result-এর উপর ভিত্তি করে group filter করছে।

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) >= 55000;
```

এখানে:

```text
প্রথমে department group
        ↓
প্রতিটি department-এর AVG()
        ↓
AVG() >= 55000
        ↓
শুধু matching departments
```

---

# ২৬. Aggregate Query চিন্তা করার Learning Process

যখন কোনো aggregate problem আসবে, আগে requirement-টাকে ভেঙে চিন্তা করো।

### Example:

> "Find departments whose average salary is greater than 55,000."

প্রথমে ভাবো:

```text
আমার table কোনটি?
        ↓
employees

কী অনুযায়ী group করব?
        ↓
department

কী calculate করব?
        ↓
AVG(salary)

কোন group রাখব?
        ↓
AVG(salary) > 55000
```

তারপর SQL:

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 55000;
```

---

# ২৭. Quick Reference

| Function | কী করে |
|---|---|
| `AVG()` | Average বের করে |
| `COUNT(*)` | সব row count করে |
| `COUNT(column)` | Non-NULL value count করে |
| `MAX()` | Highest value বের করে |
| `MIN()` | Lowest value বের করে |
| `SUM()` | Total বের করে |

### NULL Behavior

| Function | NULL কী করে? |
|---|---|
| `AVG()` | Ignore |
| `COUNT(*)` | Row count করে, তাই NULL column থাকলেও row count হবে |
| `COUNT(column)` | Ignore |
| `MAX()` | Ignore |
| `MIN()` | Ignore |
| `SUM()` | Ignore |

---