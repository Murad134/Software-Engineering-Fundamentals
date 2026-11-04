# PostgreSQL – Database & SQL Querying Fundamentals

**Level:** Beginner  
**Purpose:** Database Design & SQL Implementation Learning  
**Database:** PostgreSQL

---

# Part 1: English Version

## Table of Contents

1. [Database Management](#1-database-management)
2. [Table Management](#2-table-management)
3. [Querying Data](#3-querying-data)
4. [Filtering Data](#4-filtering-data)
5. [Sorting Data](#5-sorting-data)
6. [Grouping Data](#6-grouping-data)
7. [Filtering Groups](#7-filtering-groups)
8. [Limiting Results](#8-limiting-results)
9. [IN Operator](#9-in-operator)
10. [NULL Handling](#10-null-handling)
11. [LIKE and NOT LIKE](#11-like-and-not-like)
12. [BETWEEN Operator](#12-between-operator)
13. [Important SQL Concepts](#13-important-sql-concepts)
14. [Practice Tasks](#14-practice-tasks)

---

# 1. Database Management

A database is an organized environment for storing, managing, and retrieving related data.

PostgreSQL supports multiple databases on a single server.

A database can contain tables, views, indexes, functions, sequences, and other database objects.

## 1.1 Create a Database

```sql
CREATE DATABASE mydatabase;
```

**Description:** Creates a new database named `mydatabase` for storing related database objects and data.

**Note:** Database creation requires appropriate privileges.

## 1.2 Rename a Database

```sql
ALTER DATABASE database_name
RENAME TO new_database_name;
```

**Description:** Renames an existing database without deleting its stored data or database objects.

**Important:**
- Connect to another database before renaming the target database.
- The target database must not have active connections.
- Appropriate ownership or privileges are required.

## 1.3 Drop a Database

```sql
DROP DATABASE database_name;
```

**Description:** Permanently removes the specified database and its contained objects, including tables, views, and functions.

**Important:**
- Dropping a database is destructive.
- The operation cannot be rolled back as part of a normal transaction.
- You cannot drop the database to which you are currently connected.
- Active connections can prevent the operation.
- `WITH (FORCE)` is available in supported PostgreSQL versions, but it may still fail in certain situations.

Example:

```sql
DROP DATABASE mydatabase;
```

**Description:** Deletes the database named `mydatabase` and all the objects contained in it.

---

# 2. Table Management

## 2.1 CREATE TABLE

The `CREATE TABLE` statement creates a new table by defining its columns, data types, and constraints.

### Syntax

```sql
CREATE TABLE table_name (
    column_1 data_type [constraint],
    column_2 data_type [constraint],
    column_n data_type [constraint]
);
```

**Description:** Defines a new table with specified column names, data types, and optional constraints.

### Example: Create an Employee Table

```sql
CREATE TABLE employee (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    department VARCHAR(50),
    salary NUMERIC(10,2) CHECK (salary >= 0),
    joining_date DATE DEFAULT CURRENT_DATE
);
```

**Description:** Creates an employee table with a primary key, required names, an optional department, a non-negative salary constraint, and a default joining date.

### Understanding the Constraints

| Constraint | Purpose |
|---|---|
| `PRIMARY KEY` | Uniquely identifies each row and does not allow NULL. |
| `NOT NULL` | Prevents NULL values. |
| `CHECK` | Enforces a specified condition. |
| `DEFAULT` | Supplies a default value when one is not provided. |
| `UNIQUE` | Prevents duplicate values for the constrained key. |
| `FOREIGN KEY` | Maintains referential integrity between tables. |

**Important:** `employee_id INT PRIMARY KEY` does not automatically generate IDs.

To generate IDs automatically:

```sql
CREATE TABLE employee (
    employee_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    department VARCHAR(50),
    salary NUMERIC(10,2) CHECK (salary >= 0),
    joining_date DATE DEFAULT CURRENT_DATE
);
```

**Description:** Creates an employee table where PostgreSQL automatically generates employee IDs using an identity column.

## 2.2 ALTER TABLE

The `ALTER TABLE` statement modifies the structure of an existing table without deleting existing data by default.

### Add a Column

```sql
ALTER TABLE employee
ADD COLUMN email VARCHAR(100);
```

**Description:** Adds a new nullable `email` column to the existing employee table.

### Rename a Column

```sql
ALTER TABLE employee
RENAME COLUMN email TO employee_email;
```

**Description:** Renames the `email` column to `employee_email` without changing its existing values.

### Change a Column Data Type

```sql
ALTER TABLE employee
ALTER COLUMN salary TYPE NUMERIC(12,2);
```

**Description:** Changes the salary column's data type to `NUMERIC(12,2)` to support a larger precision.

### Set a Default Value

```sql
ALTER TABLE employee
ALTER COLUMN department SET DEFAULT 'IT';
```

**Description:** Sets `IT` as the default department for future inserts that omit the department column or use `DEFAULT`.

### Remove a Default Value

```sql
ALTER TABLE employee
ALTER COLUMN department DROP DEFAULT;
```

**Description:** Removes the department column's default value without changing existing records.

### Drop a Column

```sql
ALTER TABLE employee
DROP COLUMN employee_email;
```

**Description:** Removes the `employee_email` column and its stored values from the employee table.

### Rename a Table

```sql
ALTER TABLE employee
RENAME TO employees;
```

**Description:** Renames the employee table to `employees` while preserving its existing records.

### Add a Constraint

```sql
ALTER TABLE employees
ADD CONSTRAINT employee_salary_check
CHECK (salary >= 0);
```

**Description:** Adds a named constraint that prevents negative salary values in the employees table.

**Note:** Adding constraints may fail if existing rows violate them. Some schema changes can also require significant locking or data rewriting.

## 2.3 DROP TABLE

Removes a table and its contained data.

```sql
DROP TABLE employee;
```

**Description:** Permanently removes the employee table, including its data, indexes, and constraints.

To avoid an error if the table does not exist:

```sql
DROP TABLE IF EXISTS employee;
```

**Description:** Drops the employee table only if it exists, preventing an error when the table is absent.

**Important:** Dependencies may prevent the operation.

## 2.4 TRUNCATE TABLE

Removes all rows while preserving the table structure.

### Truncate a Single Table

```sql
TRUNCATE TABLE employee;
```

**Description:** Removes all rows from the employee table while preserving its structure, indexes, and constraints.

### Truncate Multiple Tables

```sql
TRUNCATE TABLE employee, department;
```

**Description:** Removes all rows from both employee and department tables in a single statement.

### Reset Identity Values

```sql
TRUNCATE TABLE employee
RESTART IDENTITY;
```

**Description:** Removes all employee records and resets sequences owned by identity or serial columns.

**Important:**
- `TRUNCATE` does not support a `WHERE` clause.
- It removes all rows from the specified tables.
- It normally takes an `ACCESS EXCLUSIVE` lock.
- It can be rolled back when executed within a transaction.
- `RESTART IDENTITY` resets owned sequences.
- Foreign key dependencies may prevent truncation unless related tables are handled appropriately.

### DROP vs TRUNCATE vs DELETE

| Statement | Removes Rows | Removes Structure | WHERE |
|---|---|---|---|
| `DELETE` | Yes | No | Yes |
| `TRUNCATE` | All rows | No | No |
| `DROP TABLE` | Yes | Yes | No |

---

# 3. Querying Data

The `SELECT` statement retrieves data from a table.

## 3.1 Select Specific Columns

```sql
SELECT first_name, last_name, salary
FROM employee;
```

**Description:** Retrieves only the first name, last name, and salary columns from the employee table.

## 3.2 Select All Columns

```sql
SELECT *
FROM employee;
```

**Description:** Retrieves all columns from every row in the employee table.

**Best Practice:** Select only the columns required by your application instead of using `SELECT *` unnecessarily.

## 3.3 Retrieve Unique Values

```sql
SELECT DISTINCT department
FROM employee;
```

**Description:** Retrieves unique department values, returning each distinct value only once, including one NULL if present.

---

# 4. Filtering Data

The `WHERE` clause filters rows based on a condition.

### Syntax

```sql
SELECT column_1, column_2
FROM table_name
WHERE condition;
```

**Description:** Retrieves the specified columns only from rows that satisfy the given filtering condition.

## 4.1 Comparison Operators

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `<>` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

Example:

```sql
SELECT *
FROM employee
WHERE salary > 50000;
```

**Description:** Retrieves employees whose salary is greater than 50,000.

## 4.2 Multiple Conditions with AND

```sql
SELECT *
FROM employee
WHERE department = 'IT'
AND salary > 50000;
```

**Description:** Retrieves employees who belong to the IT department and earn more than 50,000.

Both conditions must be true.

## 4.3 Multiple Conditions with OR

```sql
SELECT *
FROM employee
WHERE department = 'IT'
OR department = 'HR';
```

**Description:** Retrieves employees who belong to either the IT department or the HR department.

At least one condition must be true.

## 4.4 Using NOT

```sql
SELECT *
FROM employee
WHERE NOT (department = 'IT');
```

**Description:** Retrieves employees whose department is not IT, excluding rows where department is NULL.

**Note:** NULL comparisons evaluate to UNKNOWN, not TRUE or FALSE.

## 4.5 WHERE with UPDATE

```sql
UPDATE employee
SET salary = 60000
WHERE employee_id = 1;
```

**Description:** Updates the salary of the employee whose ID is 1 to 60,000.

**Warning:** Without a `WHERE` clause, an `UPDATE` statement affects every row.

---

# 5. Sorting Data – ORDER BY

The `ORDER BY` clause sorts query results.

### Syntax

```sql
SELECT column_1, column_2
FROM table_name
ORDER BY column_1 [ASC | DESC];
```

**Description:** Retrieves the specified columns and sorts the returned rows by the selected column in ascending or descending order.

- `ASC`: Ascending order (default).
- `DESC`: Descending order.

## 5.1 Ascending Order

```sql
SELECT *
FROM employee
ORDER BY salary ASC;
```

**Description:** Retrieves all employees sorted by salary from lowest to highest, with NULL values first by default.

## 5.2 Descending Order

```sql
SELECT *
FROM employee
ORDER BY salary DESC;
```

**Description:** Retrieves all employees sorted by salary from highest to lowest, with NULL values first by default.

## 5.3 Sort by Multiple Columns

```sql
SELECT *
FROM employee
ORDER BY department ASC, salary DESC;
```

**Description:** Sorts employees by department alphabetically and then by salary from highest to lowest within each department.

## 5.4 ORDER BY with WHERE

```sql
SELECT *
FROM employee
WHERE salary > 50000
ORDER BY salary DESC;
```

**Description:** Retrieves employees earning more than 50,000 and sorts them by salary from highest to lowest.

## 5.5 ORDER BY with LIMIT

```sql
SELECT *
FROM employee
ORDER BY salary DESC NULLS LAST, employee_id ASC
LIMIT 2;
```

**Description:** Retrieves the two highest-paid employees, places NULL salaries last, and uses employee ID to break salary ties.

**Important:** Use a unique tie-breaker such as `employee_id` for predictable results when values are equal.

---

# 6. Grouping Data – GROUP BY

The `GROUP BY` clause groups rows that share the same values in specified columns.

It is commonly used with aggregate functions.

### Common Aggregate Functions

| Function | Purpose |
|---|---|
| `COUNT()` | Counts rows or non-NULL values. |
| `SUM()` | Calculates a total. |
| `AVG()` | Calculates an average. |
| `MIN()` | Finds the minimum value. |
| `MAX()` | Finds the maximum value. |

## 6.1 Find Unique Departments

```sql
SELECT department
FROM employee
GROUP BY department
ORDER BY department;
```

**Description:** Groups employees by department and returns one row per distinct department value.

`DISTINCT` is generally simpler when only unique values are needed.

```sql
SELECT DISTINCT department
FROM employee;
```

**Description:** Returns each unique department value without explicitly grouping the rows.

## 6.2 Count Employees by Department

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employee
GROUP BY department
ORDER BY department;
```

**Description:** Counts the employees in each department and displays the department-wise totals.

## 6.3 Calculate Average Salary by Department

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employee
GROUP BY department;
```

**Description:** Calculates the average non-NULL salary for each department.

`AVG(salary)` ignores NULL salary values.

## 6.4 Calculate Total Salary by Department

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employee
GROUP BY department;
```

**Description:** Calculates the total non-NULL salary amount for each department.

## 6.5 Group by Multiple Columns

```sql
SELECT
    department,
    joining_date,
    COUNT(*) AS total_employees
FROM employee
GROUP BY department, joining_date
ORDER BY department, joining_date;
```

**Description:** Groups employees by both department and joining date, then counts the employees in each group.

**Important:** In a grouped query, each selected expression must be grouped, aggregated, or otherwise valid under PostgreSQL's grouping rules.

---

# 7. Filtering Groups – HAVING

The `HAVING` clause filters groups after grouping.

### Syntax

```sql
SELECT column_1, aggregate_function(column_2)
FROM table_name
GROUP BY column_1
HAVING aggregate_function(column_2) condition;
```

**Description:** Groups rows by the selected column and returns only groups that satisfy the aggregate condition.

## 7.1 HAVING with COUNT()

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employee
GROUP BY department
HAVING COUNT(*) > 1;
```

**Description:** Displays departments containing more than one employee.

## 7.2 HAVING with SUM()

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employee
GROUP BY department
HAVING SUM(salary) > 100000;
```

**Description:** Displays departments whose total non-NULL salary amount exceeds 100,000.

## 7.3 HAVING with AVG()

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employee
GROUP BY department
HAVING AVG(salary) > 50000;
```

**Description:** Displays departments whose average non-NULL salary exceeds 50,000.

## 7.4 WHERE vs HAVING

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employee
WHERE salary > 30000
GROUP BY department
HAVING SUM(salary) > 80000;
```

**Description:** Filters out employees earning 30,000 or less, groups the remaining rows by department, and returns departments with a total salary above 80,000.

- `WHERE`: Filters individual rows before grouping.
- `HAVING`: Filters groups after grouping.

## 7.5 HAVING with Multiple Conditions

```sql
SELECT
    department,
    COUNT(*) AS total_employees,
    SUM(salary) AS total_salary
FROM employee
GROUP BY department
HAVING COUNT(*) >= 2
   AND SUM(salary) > 100000;
```

**Description:** Returns departments with at least two employees and a total non-NULL salary amount exceeding 100,000.

**Learning Note:** `HAVING COUNT(*) = 0` does not return groups with zero rows because groups are formed from existing rows only.

---

# 8. Limiting Results – LIMIT

The `LIMIT` clause restricts the number of rows returned.

## 8.1 Retrieve the First Three Rows

```sql
SELECT *
FROM employee
LIMIT 3;
```

**Description:** Returns up to three employee rows without guaranteeing which rows will be selected.

Without `ORDER BY`, the selected rows are not guaranteed to be consistent.

## 8.2 Retrieve the Two Highest-Paid Employees

```sql
SELECT *
FROM employee
ORDER BY salary DESC NULLS LAST, employee_id ASC
LIMIT 2;
```

**Description:** Returns up to two employees with the highest non-NULL salaries, using employee ID to break ties.

## 8.3 LIMIT with WHERE

```sql
SELECT *
FROM employee
WHERE salary > 50000
ORDER BY employee_id
LIMIT 2;
```

**Description:** Retrieves up to two employees earning more than 50,000, ordered by employee ID.

## 8.4 Pagination with LIMIT and OFFSET

```sql
SELECT *
FROM employee
ORDER BY employee_id
LIMIT 10 OFFSET 20;
```

**Description:** Skips the first 20 employees and retrieves the next 10 rows in employee ID order.

**Note:** Large OFFSET values can become expensive. Keyset pagination may be more efficient for large datasets.

---

# 9. IN Operator

The `IN` operator checks whether a value matches any value in a list or subquery.

## 9.1 IN with Numbers

```sql
SELECT *
FROM employee
WHERE employee_id IN (1, 3, 5);
```

**Description:** Retrieves employees whose IDs are 1, 3, or 5.

## 9.2 IN with Strings

```sql
SELECT *
FROM employee
WHERE department IN ('IT', 'HR');
```

**Description:** Retrieves employees who belong to either the IT department or the HR department.

## 9.3 NOT IN

```sql
SELECT *
FROM employee
WHERE department NOT IN ('IT', 'HR');
```

**Description:** Retrieves employees whose department is neither IT nor HR, excluding NULL department values.

**Important:** `NOT IN` can produce unexpected results when the list or subquery contains NULL.

For example, if a `NOT IN` subquery returns NULL, the comparison may evaluate to UNKNOWN and exclude otherwise expected rows.

For more reliable exclusion with a subquery, consider `NOT EXISTS`.

## 9.4 IN with a Subquery

```sql
SELECT *
FROM employee
WHERE department IN (
    SELECT department
    FROM department
    WHERE is_active = TRUE
);
```

**Description:** Retrieves employees whose department matches a department marked as active in the department table.

---

# 10. NULL Handling

NULL represents missing or unknown information.

NULL is different from:
- `0`
- Empty string `''`
- `FALSE`

## 10.1 Find NULL Values

```sql
SELECT *
FROM employee
WHERE department IS NULL;
```

**Description:** Retrieves employees whose department value is missing or unknown.

## 10.2 Find Non-NULL Values

```sql
SELECT *
FROM employee
WHERE department IS NOT NULL;
```

**Description:** Retrieves employees whose department column contains a non-NULL value.

## 10.3 Count Employees with NULL Department

```sql
SELECT COUNT(*) AS null_departments
FROM employee
WHERE department IS NULL;
```

**Description:** Counts employees whose department value is NULL.

## 10.4 Filter NULL with Another Condition

```sql
SELECT *
FROM employee
WHERE department = 'IT'
AND salary IS NULL;
```

**Description:** Retrieves IT department employees whose salary is NULL.

## 10.5 Replace NULL with a Default Display Value

```sql
SELECT
    first_name,
    COALESCE(department, 'Unassigned') AS department
FROM employee;
```

**Description:** Displays each employee's first name and substitutes `Unassigned` whenever the department value is NULL.

`COALESCE()` returns the first non-NULL expression.

**Important:** Use `IS NULL`, not `= NULL`.

---

# 11. LIKE and NOT LIKE

The `LIKE` operator matches text against a pattern.

### Wildcard Characters

| Wildcard | Meaning |
|---|---|
| `%` | Zero or more characters. |
| `_` | Exactly one character. |

## 11.1 Starts With

```sql
SELECT *
FROM employee
WHERE first_name LIKE 'M%';
```

**Description:** Retrieves employees whose first name starts with the uppercase letter `M`.

## 11.2 Ends With

```sql
SELECT *
FROM employee
WHERE first_name LIKE '%n';
```

**Description:** Retrieves employees whose first name ends with the lowercase letter `n`.

## 11.3 Contains

```sql
SELECT *
FROM employee
WHERE first_name LIKE '%ur%';
```

**Description:** Retrieves employees whose first name contains the substring `ur`.

## 11.4 Single Character Matching

```sql
SELECT *
FROM employee
WHERE first_name LIKE 'M_rad';
```

**Description:** Retrieves employees whose first name matches the pattern `M_rad`, where `_` represents exactly one character.

## 11.5 NOT LIKE

```sql
SELECT *
FROM employee
WHERE first_name NOT LIKE 'M%';
```

**Description:** Retrieves employees whose first name does not start with uppercase `M`, excluding NULL names.

**Important:**
- `LIKE` is case-sensitive in PostgreSQL.
- `ILIKE` provides case-insensitive matching.
- `NOT LIKE` also excludes NULL values because the comparison becomes UNKNOWN.

Example:

```sql
SELECT *
FROM employee
WHERE first_name ILIKE 'm%';
```

**Description:** Retrieves employees whose first name starts with `m` or `M`, using case-insensitive pattern matching.

---

# 12. BETWEEN Operator

The `BETWEEN` operator filters values within an inclusive range.

Both boundaries are included.

## 12.1 BETWEEN with Numeric Values

```sql
SELECT *
FROM employee
WHERE salary BETWEEN 30000 AND 60000;
```

**Description:** Retrieves employees whose salary is between 30,000 and 60,000, including both boundaries.

Equivalent to:

```sql
SELECT *
FROM employee
WHERE salary >= 30000
AND salary <= 60000;
```

**Description:** Retrieves employees within the same inclusive salary range using explicit comparison operators.

## 12.2 NOT BETWEEN

```sql
SELECT *
FROM employee
WHERE salary NOT BETWEEN 30000 AND 60000;
```

**Description:** Retrieves employees whose non-NULL salary is below 30,000 or above 60,000.

## 12.3 BETWEEN with Dates

```sql
SELECT *
FROM employee
WHERE joining_date BETWEEN DATE '2025-01-01'
                        AND DATE '2025-12-31';
```

**Description:** Retrieves employees whose joining date falls within the 2025 calendar year, including both date boundaries.

## 12.4 BETWEEN with ORDER BY

```sql
SELECT *
FROM employee
WHERE salary BETWEEN 30000 AND 60000
ORDER BY salary DESC;
```

**Description:** Retrieves employees earning between 30,000 and 60,000 and sorts them from highest to lowest salary.

**Important:** `BETWEEN` includes both boundaries.

For timestamp ranges, prefer half-open intervals:

```sql
SELECT *
FROM employee
WHERE created_at >= TIMESTAMP '2025-01-01 00:00:00'
  AND created_at <  TIMESTAMP '2026-01-01 00:00:00';
```

**Description:** Retrieves records created during 2025 by including the start timestamp and excluding the start of 2026.

This approach avoids missing records with fractional seconds at the end of a date range.

---

# 13. Important SQL Concepts

## 13.1 Logical Query Processing Order

A simplified logical processing order:

1. `FROM` / `JOIN`
2. `WHERE`
3. `GROUP BY`
4. `HAVING`
5. `SELECT`
6. `DISTINCT`
7. `ORDER BY`
8. `LIMIT` / `OFFSET`

This is a conceptual processing order, not necessarily the physical execution order chosen by PostgreSQL's query planner.

## 13.2 Query Clause Overview

| Clause | Purpose |
|---|---|
| `SELECT` | Selects output columns or expressions. |
| `FROM` | Specifies source tables. |
| `WHERE` | Filters rows. |
| `GROUP BY` | Creates groups. |
| `HAVING` | Filters groups. |
| `ORDER BY` | Sorts results. |
| `LIMIT` | Restricts returned rows. |
| `OFFSET` | Skips rows. |

## 13.3 Aggregate Function Behavior

```sql
SELECT
    COUNT(*) AS total_rows,
    COUNT(salary) AS non_null_salaries,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary
FROM employee;
```

**Description:** Returns the total row count, non-NULL salary count, sum of salaries, and average salary for the employee table.

- `COUNT(*)` counts all rows.
- `COUNT(salary)` counts non-NULL salary values.
- `SUM(salary)` ignores NULL values.
- `AVG(salary)` ignores NULL values.
- `SUM()` and `AVG()` return NULL when there are no non-NULL input values.

---

# 14. Practice Tasks

Use the `employee` table created earlier.

## Beginner Tasks

- [ ] Retrieve all employees.
- [ ] Retrieve only employee names and salaries.
- [ ] Find employees with a salary greater than 50,000.
- [ ] Find employees belonging to the IT department.
- [ ] Find employees whose department is NULL.
- [ ] Find employees whose first name starts with `M`.
- [ ] Find employees belonging to IT or HR.
- [ ] Find employees with salaries between 30,000 and 60,000.

## Intermediate Tasks

- [ ] Sort employees by salary in descending order.
- [ ] Retrieve the three highest-paid employees.
- [ ] Count employees in each department.
- [ ] Calculate the average salary for each department.
- [ ] Find departments with more than five employees.
- [ ] Find departments whose total salary exceeds 200,000.
- [ ] Retrieve employees who joined during 2025.
- [ ] Implement pagination using LIMIT and OFFSET.

## Advanced Thinking Tasks

- [ ] What happens when `department` is NULL in a `NOT IN` query?
- [ ] Why should a production query use deterministic ordering with pagination?
- [ ] Why is `COUNT(*)` different from `COUNT(salary)`?
- [ ] Why can `HAVING COUNT(*) = 0` not return empty departments?
- [ ] When should you use `EXISTS` or `NOT EXISTS` instead of `IN`?
- [ ] Why can `LIKE '%text%'` be expensive on a large table?
- [ ] How would you analyze a slow query using `EXPLAIN ANALYZE`?

---

# Part 2: বাংলা সংস্করণ

# PostgreSQL – Database ও SQL Querying Fundamentals

## সূচিপত্র

1. Database Management
2. Table Management
3. Data Query করা
4. Data Filter করা
5. Data Sort করা
6. Data Group করা
7. Group Filter করা
8. Result Limit করা
9. IN Operator
10. NULL Handling
11. LIKE ও NOT LIKE
12. BETWEEN Operator
13. গুরুত্বপূর্ণ SQL Concepts
14. Practice Tasks

---

# ১. Database Management

Database হলো সম্পর্কিত Data সংরক্ষণ, পরিচালনা এবং Retrieve করার একটি সংগঠিত ব্যবস্থা।

PostgreSQL-এ একটি Server-এর মধ্যে একাধিক Database থাকতে পারে।

একটি Database-এর মধ্যে থাকতে পারে Tables, Views, Indexes, Functions, Sequences এবং অন্যান্য Database Objects।

## ১.১ Database তৈরি করা

```sql
CREATE DATABASE mydatabase;
```

**বর্ণনা:** `mydatabase` নামে একটি নতুন Database তৈরি করে, যেখানে সম্পর্কিত Data এবং Database Objects রাখা যাবে।

Database তৈরি করতে প্রয়োজনীয় Privileges থাকতে হবে।

## ১.২ Database Rename করা

```sql
ALTER DATABASE database_name
RENAME TO new_database_name;
```

**বর্ণনা:** Existing Database-এর Data বা Objects Delete না করে Database-এর নাম পরিবর্তন করে।

**গুরুত্বপূর্ণ:**
- যে Database Rename করবে, সেটি ছাড়া অন্য Database-এ Connect করতে হবে।
- Target Database-এ Active Connection থাকা যাবে না।
- প্রয়োজনীয় Ownership বা Privileges থাকতে হবে।

## ১.৩ Database Delete করা

```sql
DROP DATABASE database_name;
```

**বর্ণনা:** নির্দিষ্ট Database এবং এর মধ্যে থাকা Tables, Views, Functions-সহ অন্যান্য Objects স্থায়ীভাবে মুছে দেয়।

**গুরুত্বপূর্ণ:**
- এটি একটি Destructive Operation।
- সাধারণ Transaction-এর মধ্যে এই Operation Rollback করা যায় না।
- বর্তমানে যে Database-এ Connected আছো, সেটি Drop করা যাবে না।
- Active Connection থাকলে Operation ব্যর্থ হতে পারে।
- Supported PostgreSQL Version-এ `WITH (FORCE)` ব্যবহার করা যায়, তবে কিছু পরিস্থিতিতে এটিও ব্যর্থ হতে পারে।

উদাহরণ:

```sql
DROP DATABASE mydatabase;
```

**বর্ণনা:** `mydatabase` নামের Database এবং এর মধ্যে থাকা সব Objects Delete করে।

---

# ২. Table Management

## ২.১ CREATE TABLE

`CREATE TABLE` ব্যবহার করে নতুন Table তৈরি করা হয়।

এখানে Column Name, Data Type এবং Constraints নির্ধারণ করা হয়।

### Syntax

```sql
CREATE TABLE table_name (
    column_1 data_type [constraint],
    column_2 data_type [constraint],
    column_n data_type [constraint]
);
```

**বর্ণনা:** নির্দিষ্ট Column Name, Data Type এবং Optional Constraints দিয়ে নতুন Table তৈরি করে।

### উদাহরণ: Employee Table তৈরি করা

```sql
CREATE TABLE employee (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    department VARCHAR(50),
    salary NUMERIC(10,2) CHECK (salary >= 0),
    joining_date DATE DEFAULT CURRENT_DATE
);
```

**বর্ণনা:** Employee Table তৈরি করে, যেখানে Primary Key, Required Name, Optional Department, Non-negative Salary Constraint এবং Default Joining Date রয়েছে।

### Constraints-এর কাজ

| Constraint | কাজ |
|---|---|
| `PRIMARY KEY` | প্রতিটি Row-কে Uniquely Identify করে এবং NULL অনুমোদন করে না। |
| `NOT NULL` | NULL Value সংরক্ষণ করতে বাধা দেয়। |
| `CHECK` | নির্দিষ্ট Condition enforce করে। |
| `DEFAULT` | Value না দিলে Default Value প্রদান করে। |
| `UNIQUE` | Constrained Key-তে Duplicate Value প্রতিরোধ করে। |
| `FOREIGN KEY` | Table-এর মধ্যে Referential Integrity বজায় রাখে। |

**গুরুত্বপূর্ণ:** `employee_id INT PRIMARY KEY` নিজে থেকে ID Generate করে না।

Automatically ID Generate করতে:

```sql
CREATE TABLE employee (
    employee_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    department VARCHAR(50),
    salary NUMERIC(10,2) CHECK (salary >= 0),
    joining_date DATE DEFAULT CURRENT_DATE
);
```

**বর্ণনা:** Employee Table তৈরি করে, যেখানে PostgreSQL Identity Column ব্যবহার করে Automatically Employee ID Generate করে।

## ২.২ ALTER TABLE

`ALTER TABLE` দিয়ে Existing Table-এর Structure পরিবর্তন করা যায়।

সাধারণত Existing Data Delete না করেই Schema পরিবর্তন করা সম্ভব।

### নতুন Column যোগ করা

```sql
ALTER TABLE employee
ADD COLUMN email VARCHAR(100);
```

**বর্ণনা:** Existing Employee Table-এ নতুন Nullable `email` Column যোগ করে।

### Column Rename করা

```sql
ALTER TABLE employee
RENAME COLUMN email TO employee_email;
```

**বর্ণনা:** Existing Value পরিবর্তন না করে `email` Column-এর নাম `employee_email` করে।

### Column-এর Data Type পরিবর্তন করা

```sql
ALTER TABLE employee
ALTER COLUMN salary TYPE NUMERIC(12,2);
```

**বর্ণনা:** Salary Column-এর Data Type `NUMERIC(12,2)` করে, যাতে আরও বেশি Precision রাখা যায়।

### Default Value Set করা

```sql
ALTER TABLE employee
ALTER COLUMN department SET DEFAULT 'IT';
```

**বর্ণনা:** পরবর্তী Insert-এ Department Column বাদ দিলে অথবা `DEFAULT` ব্যবহার করলে `IT` Default Value হিসেবে সেট করে।

### Default Value Remove করা

```sql
ALTER TABLE employee
ALTER COLUMN department DROP DEFAULT;
```

**বর্ণনা:** Existing Record পরিবর্তন না করে Department Column-এর Default Value Remove করে।

### Column Delete করা

```sql
ALTER TABLE employee
DROP COLUMN employee_email;
```

**বর্ণনা:** Employee Table থেকে `employee_email` Column এবং এর Stored Values মুছে দেয়।

### Table Rename করা

```sql
ALTER TABLE employee
RENAME TO employees;
```

**বর্ণনা:** Existing Records সংরক্ষণ করে Employee Table-এর নাম `employees` করে।

### Constraint যোগ করা

```sql
ALTER TABLE employees
ADD CONSTRAINT employee_salary_check
CHECK (salary >= 0);
```

**বর্ণনা:** Employees Table-এ একটি Named Constraint যোগ করে, যা Negative Salary সংরক্ষণ করতে বাধা দেয়।

**নোট:** Existing Data Constraint ভঙ্গ করলে নতুন Constraint যোগ করা ব্যর্থ হতে পারে। কিছু Schema Change-এর জন্য বড় Lock বা Data Rewrite প্রয়োজন হতে পারে।

## ২.৩ DROP TABLE

Table এবং এর মধ্যে থাকা Data মুছে দেয়।

```sql
DROP TABLE employee;
```

**বর্ণনা:** Employee Table, এর Data, Indexes এবং Constraints স্থায়ীভাবে মুছে দেয়।

Table না থাকলে Error এড়াতে:

```sql
DROP TABLE IF EXISTS employee;
```

**বর্ণনা:** Employee Table থাকলেই Drop করে; Table না থাকলে Error দেয় না।

**গুরুত্বপূর্ণ:** অন্য Object-এর Dependency থাকলে Operation ব্যর্থ হতে পারে।

## ২.৪ TRUNCATE TABLE

Table-এর সব Row মুছে দেয়, কিন্তু Table-এর Structure বজায় রাখে।

### একটি Table Truncate করা

```sql
TRUNCATE TABLE employee;
```

**বর্ণনা:** Employee Table-এর সব Row মুছে দেয়, কিন্তু Table-এর Structure, Indexes এবং Constraints বজায় রাখে।

### একাধিক Table Truncate করা

```sql
TRUNCATE TABLE employee, department;
```

**বর্ণনা:** একটি Statement দিয়ে Employee এবং Department—দুইটি Table-এর সব Row মুছে দেয়।

### Identity Value Reset করা

```sql
TRUNCATE TABLE employee
RESTART IDENTITY;
```

**বর্ণনা:** Employee Table-এর সব Row মুছে দেয় এবং Identity বা Serial Column-এর Owned Sequence Reset করে।

**গুরুত্বপূর্ণ:**
- `TRUNCATE`-এ `WHERE` ব্যবহার করা যায় না।
- নির্দিষ্ট Table-এর সব Row মুছে যায়।
- সাধারণত `ACCESS EXCLUSIVE` Lock নেয়।
- Transaction-এর মধ্যে Execute করলে Rollback করা যায়।
- `RESTART IDENTITY` Owned Sequences Reset করে।
- Foreign Key Dependency থাকলে সম্পর্কিত Table Handle না করে Truncate করা সম্ভব নাও হতে পারে।

### DROP বনাম TRUNCATE বনাম DELETE

| Statement | Row Delete করে | Structure Delete করে | WHERE |
|---|---|---|---|
| `DELETE` | হ্যাঁ | না | হ্যাঁ |
| `TRUNCATE` | সব Row | না | না |
| `DROP TABLE` | হ্যাঁ | হ্যাঁ | না |

---

# ৩. Data Query করা

`SELECT` Statement ব্যবহার করে Table থেকে Data Retrieve করা হয়।

## ৩.১ নির্দিষ্ট Column Select করা

```sql
SELECT first_name, last_name, salary
FROM employee;
```

**বর্ণনা:** Employee Table থেকে শুধু First Name, Last Name এবং Salary Column Retrieve করে।

## ৩.২ সব Column Select করা

```sql
SELECT *
FROM employee;
```

**বর্ণনা:** Employee Table-এর প্রতিটি Row থেকে সব Column Retrieve করে।

**Best Practice:** Application-এ যতটুকু Data প্রয়োজন, শুধু সেই Column-গুলো Select করো। অপ্রয়োজনে `SELECT *` ব্যবহার না করাই ভালো।

## ৩.৩ Unique Value বের করা

```sql
SELECT DISTINCT department
FROM employee;
```

**বর্ণনা:** প্রতিটি Unique Department Value একবার করে দেখায়; NULL থাকলে সেটিও একবার দেখায়।

---

# ৪. Data Filter করা – WHERE

`WHERE` Clause ব্যবহার করে নির্দিষ্ট Condition অনুযায়ী Row Filter করা হয়।

### Syntax

```sql
SELECT column_1, column_2
FROM table_name
WHERE condition;
```

**বর্ণনা:** নির্দিষ্ট Filtering Condition পূরণ করে এমন Row থেকে Selected Column Retrieve করে।

## ৪.১ Comparison Operators

| Operator | অর্থ |
|---|---|
| `=` | সমান |
| `<>` | সমান নয় |
| `>` | বড় |
| `<` | ছোট |
| `>=` | বড় অথবা সমান |
| `<=` | ছোট অথবা সমান |

উদাহরণ:

```sql
SELECT *
FROM employee
WHERE salary > 50000;
```

**বর্ণনা:** যেসব Employee-এর Salary 50,000-এর বেশি, তাদের Retrieve করে।

## ৪.২ AND দিয়ে Multiple Conditions

```sql
SELECT *
FROM employee
WHERE department = 'IT'
AND salary > 50000;
```

**বর্ণনা:** IT Department-এর যেসব Employee-এর Salary 50,000-এর বেশি, তাদের Retrieve করে।

এখানে দুইটি Condition-ই True হতে হবে।

## ৪.৩ OR দিয়ে Multiple Conditions

```sql
SELECT *
FROM employee
WHERE department = 'IT'
OR department = 'HR';
```

**বর্ণনা:** IT অথবা HR Department-এর Employee Retrieve করে।

যেকোনো একটি Condition True হলেই হবে।

## ৪.৪ NOT ব্যবহার করা

```sql
SELECT *
FROM employee
WHERE NOT (department = 'IT');
```

**বর্ণনা:** IT Department-এর নয় এমন Employee Retrieve করে, তবে NULL Department-যুক্ত Row বাদ দেয়।

**নোট:** NULL Comparison-এর Result UNKNOWN হয়।

## ৪.৫ UPDATE-এর সঙ্গে WHERE

```sql
UPDATE employee
SET salary = 60000
WHERE employee_id = 1;
```

**বর্ণনা:** Employee ID 1-এর Salary 60,000-এ Update করে।

**সতর্কতা:** `WHERE` ছাড়া `UPDATE` করলে Table-এর সব Row Update হবে।

---

# ৫. Data Sort করা – ORDER BY

`ORDER BY` দিয়ে Query Result Sort করা হয়।

### Syntax

```sql
SELECT column_1, column_2
FROM table_name
ORDER BY column_1 [ASC | DESC];
```

**বর্ণনা:** Selected Column Retrieve করে নির্দিষ্ট Column অনুযায়ী Ascending অথবা Descending Order-এ Sort করে।

- `ASC`: Ascending Order (Default)।
- `DESC`: Descending Order।

## ৫.১ Ascending Order

```sql
SELECT *
FROM employee
ORDER BY salary ASC;
```

**বর্ণনা:** Employee-দের Salary ছোট থেকে বড় ক্রমে দেখায়; Default হিসেবে NULL Salary আগে আসে।

## ৫.২ Descending Order

```sql
SELECT *
FROM employee
ORDER BY salary DESC;
```

**বর্ণনা:** Employee-দের Salary বড় থেকে ছোট ক্রমে দেখায়; Default হিসেবে NULL Salary আগে আসে।

## ৫.৩ Multiple Column দিয়ে Sort করা

```sql
SELECT *
FROM employee
ORDER BY department ASC, salary DESC;
```

**বর্ণনা:** প্রথমে Department Alphabetical Order-এ এবং প্রতিটি Department-এর মধ্যে Salary Descending Order-এ Sort করে।

## ৫.৪ WHERE-এর সঙ্গে ORDER BY

```sql
SELECT *
FROM employee
WHERE salary > 50000
ORDER BY salary DESC;
```

**বর্ণনা:** 50,000-এর বেশি Salary পাওয়া Employee-দের Highest Salary থেকে Lowest Salary অনুযায়ী দেখায়।

## ৫.৫ ORDER BY-এর সঙ্গে LIMIT

```sql
SELECT *
FROM employee
ORDER BY salary DESC NULLS LAST, employee_id ASC
LIMIT 2;
```

**বর্ণনা:** সর্বোচ্চ Salary পাওয়া দুইজন Employee দেখায়; NULL Salary শেষে রাখে এবং সমান Salary হলে Employee ID দিয়ে Sort করে।

**গুরুত্বপূর্ণ:** Salary সমান হলে Predictable Result পেতে `employee_id`-এর মতো Unique Tie-breaker ব্যবহার করো।

---

# ৬. Data Group করা – GROUP BY

`GROUP BY` একই Column Value-যুক্ত Row-গুলোকে Group করে।

সাধারণত Aggregate Function-এর সঙ্গে ব্যবহার করা হয়।

### Common Aggregate Functions

| Function | কাজ |
|---|---|
| `COUNT()` | Row অথবা Non-NULL Value Count করে। |
| `SUM()` | মোট যোগফল বের করে। |
| `AVG()` | Average বের করে। |
| `MIN()` | সর্বনিম্ন Value বের করে। |
| `MAX()` | সর্বোচ্চ Value বের করে। |

## ৬.১ Unique Department বের করা

```sql
SELECT department
FROM employee
GROUP BY department
ORDER BY department;
```

**বর্ণনা:** Department অনুযায়ী Row Group করে প্রতিটি Distinct Department Value একবার করে দেখায়।

শুধু Unique Value প্রয়োজন হলে `DISTINCT` সাধারণত সহজ।

```sql
SELECT DISTINCT department
FROM employee;
```

**বর্ণনা:** Explicit Grouping ছাড়াই প্রতিটি Unique Department Value Retrieve করে।

## ৬.২ প্রতিটি Department-এ Employee Count করা

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employee
GROUP BY department
ORDER BY department;
```

**বর্ণনা:** প্রতিটি Department-এর Employee Count করে Department অনুযায়ী Total দেখায়।

## ৬.৩ প্রতিটি Department-এর Average Salary

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employee
GROUP BY department;
```

**বর্ণনা:** প্রতিটি Department-এর Non-NULL Salary-এর Average বের করে।

`AVG(salary)` NULL Salary-কে হিসাবের মধ্যে নেয় না।

## ৬.৪ প্রতিটি Department-এর Total Salary

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employee
GROUP BY department;
```

**বর্ণনা:** প্রতিটি Department-এর Non-NULL Salary-এর মোট যোগফল বের করে।

## ৬.৫ Multiple Column দিয়ে Group করা

```sql
SELECT
    department,
    joining_date,
    COUNT(*) AS total_employees
FROM employee
GROUP BY department, joining_date
ORDER BY department, joining_date;
```

**বর্ণনা:** Department এবং Joining Date—দুইটি Column অনুযায়ী Group করে প্রতিটি Group-এর Employee Count করে।

**গুরুত্বপূর্ণ:** Grouped Query-তে Selected Expression অবশ্যই Grouped, Aggregated অথবা PostgreSQL-এর Grouping Rules অনুযায়ী Valid হতে হবে।

---

# ৭. Group Filter করা – HAVING

`HAVING` দিয়ে Group তৈরি হওয়ার পরে Group Filter করা হয়।

### Syntax

```sql
SELECT column_1, aggregate_function(column_2)
FROM table_name
GROUP BY column_1
HAVING aggregate_function(column_2) condition;
```

**বর্ণনা:** নির্দিষ্ট Column অনুযায়ী Group তৈরি করে Aggregate Condition পূরণ করে এমন Group-গুলো Return করে।

## ৭.১ HAVING with COUNT()

```sql
SELECT
    department,
    COUNT(*) AS total_employees
FROM employee
GROUP BY department
HAVING COUNT(*) > 1;
```

**বর্ণনা:** যেসব Department-এ একাধিক Employee আছে, সেগুলো দেখায়।

## ৭.২ HAVING with SUM()

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employee
GROUP BY department
HAVING SUM(salary) > 100000;
```

**বর্ণনা:** যেসব Department-এর Total Non-NULL Salary 100,000-এর বেশি, সেগুলো দেখায়।

## ৭.৩ HAVING with AVG()

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employee
GROUP BY department
HAVING AVG(salary) > 50000;
```

**বর্ণনা:** যেসব Department-এর Average Non-NULL Salary 50,000-এর বেশি, সেগুলো দেখায়।

## ৭.৪ WHERE বনাম HAVING

```sql
SELECT
    department,
    SUM(salary) AS total_salary
FROM employee
WHERE salary > 30000
GROUP BY department
HAVING SUM(salary) > 80000;
```

**বর্ণনা:** 30,000 বা তার কম Salary-যুক্ত Employee-দের বাদ দিয়ে বাকি Employee-দের Department অনুযায়ী Group করে যেসব Department-এর Total Salary 80,000-এর বেশি, সেগুলো দেখায়।

- `WHERE`: Group হওয়ার আগে Individual Row Filter করে।
- `HAVING`: Group হওয়ার পরে Group Filter করে।

## ৭.৫ Multiple Conditions দিয়ে HAVING

```sql
SELECT
    department,
    COUNT(*) AS total_employees,
    SUM(salary) AS total_salary
FROM employee
GROUP BY department
HAVING COUNT(*) >= 2
   AND SUM(salary) > 100000;
```

**বর্ণনা:** যেসব Department-এ অন্তত দুইজন Employee এবং Total Non-NULL Salary 100,000-এর বেশি, সেগুলো Return করে।

**Learning Note:** `HAVING COUNT(*) = 0` দিয়ে Zero Employee-যুক্ত Department পাওয়া যাবে না, কারণ Group তৈরি হয় Existing Row থেকে।

---

# ৮. Result Limit করা – LIMIT

`LIMIT` দিয়ে Query Result-এর Row সংখ্যা সীমাবদ্ধ করা হয়।

## ৮.১ প্রথম তিনটি Row বের করা

```sql
SELECT *
FROM employee
LIMIT 3;
```

**বর্ণনা:** Employee Table থেকে সর্বোচ্চ তিনটি Row Return করে, তবে নির্দিষ্ট কোন Row আসবে তা নিশ্চিত নয়।

`ORDER BY` ছাড়া কোন Row আসবে, তা নির্দিষ্টভাবে নিশ্চিত নয়।

## ৮.২ সর্বোচ্চ Salary পাওয়া দুইজন Employee

```sql
SELECT *
FROM employee
ORDER BY salary DESC NULLS LAST, employee_id ASC
LIMIT 2;
```

**বর্ণনা:** সর্বোচ্চ Non-NULL Salary পাওয়া সর্বোচ্চ দুইজন Employee দেখায় এবং সমান Salary হলে Employee ID দিয়ে Sort করে।

## ৮.৩ WHERE-এর সঙ্গে LIMIT

```sql
SELECT *
FROM employee
WHERE salary > 50000
ORDER BY employee_id
LIMIT 2;
```

**বর্ণনা:** 50,000-এর বেশি Salary-যুক্ত সর্বোচ্চ দুইজন Employee Employee ID অনুযায়ী দেখায়।

## ৮.৪ LIMIT এবং OFFSET দিয়ে Pagination

```sql
SELECT *
FROM employee
ORDER BY employee_id
LIMIT 10 OFFSET 20;
```

**বর্ণনা:** Employee ID অনুযায়ী প্রথম ২০টি Row Skip করে পরবর্তী সর্বোচ্চ ১০টি Row দেখায়।

**নোট:** বড় OFFSET Query-কে Expensive করতে পারে। বড় Dataset-এর ক্ষেত্রে Keyset Pagination বেশি Efficient হতে পারে।

---

# ৯. IN Operator

`IN` Operator দিয়ে কোনো Value List অথবা Subquery-এর যেকোনো Value-এর সঙ্গে Match করে কি না পরীক্ষা করা হয়।

## ৯.১ Number দিয়ে IN

```sql
SELECT *
FROM employee
WHERE employee_id IN (1, 3, 5);
```

**বর্ণনা:** Employee ID 1, 3 অথবা 5—এমন Employee Retrieve করে।

## ৯.২ String দিয়ে IN

```sql
SELECT *
FROM employee
WHERE department IN ('IT', 'HR');
```

**বর্ণনা:** IT অথবা HR Department-এর Employee Retrieve করে।

## ৯.৩ NOT IN

```sql
SELECT *
FROM employee
WHERE department NOT IN ('IT', 'HR');
```

**বর্ণনা:** IT এবং HR Department ছাড়া অন্য Non-NULL Department-এর Employee Retrieve করে।

**গুরুত্বপূর্ণ:** List অথবা Subquery-তে NULL থাকলে `NOT IN` Unexpected Result দিতে পারে।

উদাহরণস্বরূপ, `NOT IN` Subquery থেকে NULL Return হলে Comparison UNKNOWN হতে পারে এবং প্রত্যাশিত Row-ও বাদ পড়তে পারে।

Subquery-এর ক্ষেত্রে নির্ভরযোগ্য Exclusion-এর জন্য `NOT EXISTS` বিবেচনা করতে পারো।

## ৯.৪ Subquery-এর সঙ্গে IN

```sql
SELECT *
FROM employee
WHERE department IN (
    SELECT department
    FROM department
    WHERE is_active = TRUE
);
```

**বর্ণনা:** Department Table-এ Active হিসেবে চিহ্নিত Department-এর সঙ্গে Match করা Employee Retrieve করে।

---

# ১০. NULL Handling

NULL সাধারণত Missing অথবা Unknown Information বোঝায়।

NULL এবং নিচের Value-গুলো এক নয়:
- `0`
- Empty String `''`
- `FALSE`

## ১০.১ NULL Value খুঁজে বের করা

```sql
SELECT *
FROM employee
WHERE department IS NULL;
```

**বর্ণনা:** যেসব Employee-এর Department Value Missing অথবা Unknown, তাদের Retrieve করে।

## ১০.২ Non-NULL Value খুঁজে বের করা

```sql
SELECT *
FROM employee
WHERE department IS NOT NULL;
```

**বর্ণনা:** যেসব Employee-এর Department Column-এ Non-NULL Value আছে, তাদের Retrieve করে।

## ১০.৩ NULL Department-যুক্ত Employee Count করা

```sql
SELECT COUNT(*) AS null_departments
FROM employee
WHERE department IS NULL;
```

**বর্ণনা:** NULL Department-যুক্ত Employee-এর সংখ্যা Count করে।

## ১০.৪ অন্য Condition-এর সঙ্গে NULL Filter করা

```sql
SELECT *
FROM employee
WHERE department = 'IT'
AND salary IS NULL;
```

**বর্ণনা:** IT Department-এর যেসব Employee-এর Salary NULL, তাদের Retrieve করে।

## ১০.৫ NULL-এর পরিবর্তে Default Display Value

```sql
SELECT
    first_name,
    COALESCE(department, 'Unassigned') AS department
FROM employee;
```

**বর্ণনা:** প্রতিটি Employee-এর First Name দেখায় এবং Department NULL হলে `Unassigned` দেখায়।

`COALESCE()` প্রথম Non-NULL Expression Return করে।

**গুরুত্বপূর্ণ:** `= NULL` নয়, `IS NULL` ব্যবহার করো।

---

# ১১. LIKE এবং NOT LIKE

`LIKE` Operator Pattern অনুযায়ী Text Match করে।

### Wildcard Characters

| Wildcard | অর্থ |
|---|---|
| `%` | শূন্য বা একাধিক Character। |
| `_` | ঠিক একটি Character। |

## ১১.১ নির্দিষ্ট Character দিয়ে শুরু

```sql
SELECT *
FROM employee
WHERE first_name LIKE 'M%';
```

**বর্ণনা:** যেসব Employee-এর First Name বড় হাতের `M` দিয়ে শুরু, তাদের Retrieve করে।

## ১১.২ নির্দিষ্ট Character দিয়ে শেষ

```sql
SELECT *
FROM employee
WHERE first_name LIKE '%n';
```

**বর্ণনা:** যেসব Employee-এর First Name ছোট হাতের `n` দিয়ে শেষ, তাদের Retrieve করে।

## ১১.৩ Text-এর মধ্যে নির্দিষ্ট অংশ খোঁজা

```sql
SELECT *
FROM employee
WHERE first_name LIKE '%ur%';
```

**বর্ণনা:** যেসব Employee-এর First Name-এর মধ্যে `ur` Substring রয়েছে, তাদের Retrieve করে।

## ১১.৪ Single Character Matching

```sql
SELECT *
FROM employee
WHERE first_name LIKE 'M_rad';
```

**বর্ণনা:** `M_rad` Pattern-এর সঙ্গে Match করে এমন First Name Retrieve করে, যেখানে `_` ঠিক একটি Character বোঝায়।

## ১১.৫ NOT LIKE

```sql
SELECT *
FROM employee
WHERE first_name NOT LIKE 'M%';
```

**বর্ণনা:** যেসব Employee-এর First Name বড় হাতের `M` দিয়ে শুরু নয়, তাদের Retrieve করে; NULL Name বাদ দেয়।

**গুরুত্বপূর্ণ:**
- PostgreSQL-এ `LIKE` Case-sensitive।
- Case-insensitive Matching-এর জন্য `ILIKE` ব্যবহার করা যায়।
- `NOT LIKE`-ও NULL Value বাদ দেয়, কারণ Comparison-এর Result UNKNOWN হয়।

উদাহরণ:

```sql
SELECT *
FROM employee
WHERE first_name ILIKE 'm%';
```

**বর্ণনা:** যেসব Employee-এর First Name `m` অথবা `M` দিয়ে শুরু, তাদের Case-insensitive Matching-এর মাধ্যমে Retrieve করে।

---

# ১২. BETWEEN Operator

`BETWEEN` Operator দিয়ে নির্দিষ্ট Range-এর মধ্যে থাকা Value Filter করা হয়।

এখানে দুইটি Boundary-ই Included থাকে।

## ১২.১ Numeric Value দিয়ে BETWEEN

```sql
SELECT *
FROM employee
WHERE salary BETWEEN 30000 AND 60000;
```

**বর্ণনা:** যেসব Employee-এর Salary 30,000 থেকে 60,000-এর মধ্যে, উভয় Boundary-সহ, তাদের Retrieve করে।

এর সমতুল্য:

```sql
SELECT *
FROM employee
WHERE salary >= 30000
AND salary <= 60000;
```

**বর্ণনা:** Explicit Comparison Operator ব্যবহার করে একই Inclusive Salary Range-এর Employee Retrieve করে।

## ১২.২ NOT BETWEEN

```sql
SELECT *
FROM employee
WHERE salary NOT BETWEEN 30000 AND 60000;
```

**বর্ণনা:** যেসব Employee-এর Non-NULL Salary 30,000-এর নিচে অথবা 60,000-এর উপরে, তাদের Retrieve করে।

## ১২.৩ Date দিয়ে BETWEEN

```sql
SELECT *
FROM employee
WHERE joining_date BETWEEN DATE '2025-01-01'
                        AND DATE '2025-12-31';
```

**বর্ণনা:** 2025 Calendar Year-এ Join করা Employee Retrieve করে, যেখানে দুই Date Boundary-ই Included।

## ১২.৪ ORDER BY-এর সঙ্গে BETWEEN

```sql
SELECT *
FROM employee
WHERE salary BETWEEN 30000 AND 60000
ORDER BY salary DESC;
```

**বর্ণনা:** 30,000 থেকে 60,000 Salary-যুক্ত Employee Retrieve করে এবং Highest Salary থেকে Lowest Salary অনুযায়ী Sort করে।

**গুরুত্বপূর্ণ:** `BETWEEN` দুই Boundary-ই Include করে।

Timestamp Range-এর ক্ষেত্রে Half-open Interval ব্যবহার করা ভালো:

```sql
SELECT *
FROM employee
WHERE created_at >= TIMESTAMP '2025-01-01 00:00:00'
  AND created_at <  TIMESTAMP '2026-01-01 00:00:00';
```

**বর্ণনা:** 2025 সালে তৈরি হওয়া Record Retrieve করে, যেখানে Start Timestamp Included এবং 2026 সালের শুরুর Timestamp Excluded।

এতে Date Range-এর শেষ মুহূর্তে Fractional Seconds-সহ থাকা Record বাদ পড়ার ঝুঁকি এড়ানো যায়।

---

# ১৩. গুরুত্বপূর্ণ SQL Concepts

## ১৩.১ Logical Query Processing Order

একটি Simplified Logical Processing Order:

1. `FROM` / `JOIN`
2. `WHERE`
3. `GROUP BY`
4. `HAVING`
5. `SELECT`
6. `DISTINCT`
7. `ORDER BY`
8. `LIMIT` / `OFFSET`

এটি Conceptual Processing Order। PostgreSQL Query Planner বাস্তবে অন্য Execution Strategy ব্যবহার করতে পারে।

## ১৩.২ Query Clause Overview

| Clause | কাজ |
|---|---|
| `SELECT` | Output Column বা Expression নির্বাচন করে। |
| `FROM` | Source Table নির্ধারণ করে। |
| `WHERE` | Row Filter করে। |
| `GROUP BY` | Group তৈরি করে। |
| `HAVING` | Group Filter করে। |
| `ORDER BY` | Result Sort করে। |
| `LIMIT` | Returned Row সীমাবদ্ধ করে। |
| `OFFSET` | Row Skip করে। |

## ১৩.৩ Aggregate Function-এর আচরণ

```sql
SELECT
    COUNT(*) AS total_rows,
    COUNT(salary) AS non_null_salaries,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary
FROM employee;
```

**বর্ণনা:** Employee Table-এর Total Row Count, Non-NULL Salary Count, Total Salary এবং Average Salary বের করে।

- `COUNT(*)` সব Row Count করে।
- `COUNT(salary)` শুধু Non-NULL Salary Count করে।
- `SUM(salary)` NULL Value Ignore করে।
- `AVG(salary)` NULL Value Ignore করে।
- কোনো Non-NULL Input না থাকলে `SUM()` এবং `AVG()` NULL Return করে।

---
