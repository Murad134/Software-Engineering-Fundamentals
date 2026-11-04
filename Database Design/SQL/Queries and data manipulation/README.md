# PostgreSQL SQL Operations & Querying Guide

**Purpose:** Learn PostgreSQL data manipulation, set operators, comparison operators, conditional expressions, and PL/pgSQL control flow.

---

# Part 1: English

## Table of Contents

1. [UNION Operator](#1-union-operator)
2. [INTERSECT Operator](#2-intersect-operator)
3. [ANY Operator](#3-any-operator)
4. [ALL Operator](#4-all-operator)
5. [EXISTS Operator](#5-exists-operator)
6. [INSERT Statement](#6-insert-statement)
7. [UPDATE Statement](#7-update-statement)
8. [DELETE Statement](#8-delete-statement)
9. [COALESCE Function](#9-coalesce-function)
10. [NULLIF Function](#10-nullif-function)
11. [CAST Operator](#11-cast-operator)
12. [IF Statement](#12-if-statement)

---

## 1. UNION Operator

The `UNION` operator combines the results of two or more `SELECT` statements into a single result set.

**Key Points:**
- Automatically removes duplicate rows.
- Each `SELECT` must return the same number of columns.
- Corresponding columns must have compatible data types.
- `ORDER BY` can sort the final combined result.

### Syntax

**Description:** Combines rows returned by two queries and removes duplicates.

```sql
SELECT column_1, column_2
FROM table_1

UNION

SELECT column_1, column_2
FROM table_2;
```

### Example 1: Combine Results Using UNION

**Description:** Combines student records from two sections and removes duplicate result rows.

```sql
SELECT student_id, student_name, course
FROM section_a

UNION

SELECT student_id, student_name, course
FROM section_b;
```

### Example 2: UNION with ORDER BY

**Description:** Combines students from both sections and sorts the final result by student name.

```sql
SELECT student_id, student_name, course
FROM section_a

UNION

SELECT student_id, student_name, course
FROM section_b

ORDER BY student_name;
```

### Example 3: UNION with WHERE

**Description:** Combines students from both sections while excluding Physics records from each query.

```sql
SELECT student_name, course
FROM section_a
WHERE course <> 'Physics'

UNION

SELECT student_name, course
FROM section_b
WHERE course <> 'Physics';
```

**Important:** Use `UNION ALL` when you want to retain duplicate rows.

---

## 2. INTERSECT Operator

The `INTERSECT` operator returns only the distinct rows that are common to the results of multiple `SELECT` queries.

**Key Points:**
- Returns common rows.
- Removes duplicate result rows.
- Corresponding columns must have compatible data types.
- Supports `ORDER BY` for sorting the final result.

### Syntax

**Description:** Returns rows that exist in both query results.

```sql
SELECT column1, column2
FROM table1

INTERSECT

SELECT column1, column2
FROM table2;
```

### Example 1: Basic INTERSECT

**Description:** Returns course records that are available in both online and offline course tables.

```sql
SELECT *
FROM online_courses

INTERSECT

SELECT *
FROM offline_courses;
```

**Important:** Both queries must return the same number of columns with compatible data types.

---

## 3. ANY Operator

The `ANY` operator compares a value against a set of values returned by a subquery or an array.

The condition becomes `TRUE` if at least one comparison is true.

**Key Points:**
- Works with comparison operators such as `=`, `>`, `<`, `>=`, `<=`, and `<>`.
- Commonly used with subqueries and arrays.
- `= ANY(array)` can be used similarly to `IN (values)`.

### Syntax

**Description:** Compares an expression against at least one value returned by a subquery.

```sql
SELECT column_1, column_2
FROM table_name
WHERE expression comparison_operator ANY (
    SELECT column_name
    FROM another_table
);
```

### Example 1: ANY with an Array

**Description:** Returns employees whose salary equals either 45000 or 65000.

```sql
SELECT *
FROM employee
WHERE salary = ANY (ARRAY[45000, 65000]);
```

### Example 2: ANY with a Subquery

**Description:** Returns employees whose salary is greater than at least one department's minimum salary.

```sql
SELECT employee_name
FROM employee
WHERE salary > ANY (
    SELECT min_salary
    FROM department
);
```

### Example 3: Excluding Values with ANY

**Description:** Returns employees whose salary is not equal to either 45000 or 65000.

```sql
SELECT *
FROM employee
WHERE NOT (salary = ANY (ARRAY[45000, 65000]));
```

### Example 4: ANY with Multiple Conditions

**Description:** Returns employees whose salary is greater than at least one specified value and whose employee ID is greater than 101.

```sql
SELECT employee_name, salary
FROM employee
WHERE salary > ANY (ARRAY[40000, 60000])
  AND employee_id > 101;
```

**Important:** `> ANY (ARRAY[40000, 60000])` means greater than at least one value, not necessarily both.

---

## 4. ALL Operator

The `ALL` operator compares a value against every value returned by a subquery or an array.

The condition becomes `TRUE` only when the comparison is true for every value.

**Key Points:**
- Works with comparison operators.
- Commonly used with subqueries and arrays.
- `> ALL` means greater than every value.
- `= ALL` means equal to every value.

### Syntax

**Description:** Compares an expression against every value returned by a subquery.

```sql
SELECT column1, column2
FROM table_name
WHERE expression comparison_operator ALL (
    SELECT column_name
    FROM another_table
);
```

### Example 1: ALL with an Array

**Description:** Returns orders whose amount is greater than both 2000 and 10000.

```sql
SELECT *
FROM Orders
WHERE OrderAmount > ALL (ARRAY[2000, 10000]);
```

### Example 2: ALL with a Subquery

**Description:** Returns customers whose order amount is greater than the price of every product.

```sql
SELECT CustomerName
FROM Orders
WHERE OrderAmount > ALL (
    SELECT Price
    FROM Products
);
```

**Important:**
- `> ALL` requires the value to be greater than every returned value.
- If the subquery returns no rows, `ALL` comparisons evaluate to true.
- `NULL` values can affect the comparison result.

---

## 5. EXISTS Operator

The `EXISTS` operator checks whether a subquery returns at least one row.

**Key Points:**
- Returns `TRUE` when the subquery returns one or more rows.
- Returns `FALSE` when the subquery returns no rows.
- Commonly used with correlated subqueries.
- `SELECT 1` is commonly used because the actual selected value does not matter.

### Syntax

**Description:** Returns records from a table when matching rows exist in another table.

```sql
SELECT column1, column2
FROM table_name
WHERE EXISTS (
    SELECT 1
    FROM another_table
    WHERE condition
);
```

### Example 1: Students Enrolled in Courses

**Description:** Returns students who have at least one matching enrollment record.

```sql
SELECT student_id, student_name
FROM students s
WHERE EXISTS (
    SELECT 1
    FROM enrollments e
    WHERE s.student_id = e.student_id
);
```

**Learning Note:** This is a correlated subquery because the inner query references `s.student_id` from the outer query.

---

## 6. INSERT Statement

The `INSERT` statement adds new rows to a table.

**Key Points:**
- Can insert one or multiple rows.
- Can insert values into selected columns.
- Columns omitted from the insert must allow their default values or `NULL`, or otherwise be generated appropriately.

### Syntax

**Description:** Inserts a new record using the specified column values.

```sql
INSERT INTO table_name (
    column_1,
    column_2,
    column_3
)
VALUES (
    value_1,
    value_2,
    value_3
);
```

### Example 1: Insert a Single Row

**Description:** Inserts one employee record into the employee table.

```sql
INSERT INTO employee (
    employee_id,
    employee_name,
    age,
    salary
)
VALUES (
    101,
    'John',
    28,
    50000
);
```

### Example 2: Insert Multiple Rows

**Description:** Inserts multiple product records using a single INSERT statement.

```sql
INSERT INTO Products (
    ProductID,
    ProductName,
    Price
)
VALUES
    (101, 'Laptop', '75000'),
    (102, 'Keyboard', '2500'),
    (103, 'Mouse', '1200');
```

---

## 7. UPDATE Statement

The `UPDATE` statement modifies existing records in a table.

**Key Points:**
- `SET` defines the new column values.
- `WHERE` identifies the rows to update.
- Multiple columns can be updated in one statement.
- Without `WHERE`, every row in the table is updated.

### Syntax

**Description:** Updates specified columns for rows that satisfy the given condition.

```sql
UPDATE table_name
SET column_1 = value_1,
    column_2 = value_2
WHERE condition;
```

### Example 1: Update Multiple Columns

**Description:** Updates the price and stock quantity of the book whose ID is 3.

```sql
UPDATE books
SET price = 550,
    stock = 30
WHERE book_id = 3;
```

### Example 2: Verify Updated Records

**Description:** Retrieves all book records to verify the changes made by the UPDATE statement.

```sql
SELECT *
FROM books;
```

**Important:** Always verify your `WHERE` condition before executing an UPDATE statement.

---

## 8. DELETE Statement

The `DELETE` statement removes existing rows from a table.

**Key Points:**
- `WHERE` specifies which records should be deleted.
- Without `WHERE`, all rows are deleted.
- The table structure remains unchanged.
- Foreign key constraints may prevent deletion.

### Syntax

**Description:** Deletes records that satisfy the specified condition.

```sql
DELETE FROM table_name
WHERE condition;
```

### Example 1: Delete a Single Row

**Description:** Deletes the customer whose customer ID is 2.

```sql
DELETE FROM customers
WHERE customer_id = 2;
```

### Example 2: Verify Deleted Records

**Description:** Retrieves the remaining customer records after deletion.

```sql
SELECT *
FROM customers;
```

### Example 3: Delete Multiple Rows

**Description:** Deletes all customers whose membership is Gold.

```sql
DELETE FROM customers
WHERE membership = 'Gold';
```

### Example 4: Verify Remaining Customers

**Description:** Retrieves the customers who remain in the table after deletion.

```sql
SELECT *
FROM customers;
```

**Important:** Use a transaction when appropriate for sensitive deletion operations, and verify the target rows before committing.

---

## 9. COALESCE Function

The `COALESCE()` function returns the first non-`NULL` expression from a list of expressions.

**Key Points:**
- Handles missing or unknown values.
- Evaluates expressions from left to right.
- Returns `NULL` if all expressions are `NULL`.
- Arguments must be convertible to a common data type.

### Syntax

**Description:** Returns the first available non-NULL value from the provided expressions.

```sql
COALESCE(expression1, expression2, ..., expressionN)
```

### Example 1: Replace NULL with a Default Value

**Description:** Displays `Unknown` when the employee name is NULL.

```sql
SELECT employee_id,
       COALESCE(employee_name, 'Unknown') AS employee_name
FROM employee;
```

### Example 2: Handle NULL in Salary

**Description:** Displays zero when an employee's salary is NULL.

```sql
SELECT employee_name,
       COALESCE(salary, 0) AS salary
FROM employee;
```

**Learning Note:** `COALESCE()` is useful for presentation and reporting, but replacing `NULL` with zero should reflect the actual business meaning.

---

## 10. NULLIF Function

The `NULLIF()` function compares two expressions.

- Returns `NULL` if both expressions are equal.
- Otherwise, returns the first expression.

### Syntax

**Description:** Returns NULL when two expressions are equal; otherwise, returns the first expression.

```sql
NULLIF(expression_1, expression_2)
```

### Example 1: Equal Values

**Description:** Returns NULL because both values are equal.

```sql
SELECT NULLIF(10, 10) AS result;
```

### Example 2: Different Values

**Description:** Returns 10 because the two values are different.

```sql
SELECT NULLIF(10, 20) AS result;
```

### Example 3: Prevent Division by Zero

**Description:** Returns NULL instead of causing division by zero when the denominator is zero.

```sql
SELECT 100 / NULLIF(denominator, 0) AS result
FROM calculations;
```

**Learning Note:** `NULLIF(denominator, 0)` converts a zero denominator to `NULL`, making the division result `NULL`.

---

## 11. CAST Operator

The `CAST` operator converts a value from one data type to another.

**Key Points:**
- Helps perform calculations using compatible types.
- Converts values into the required data type.
- Conversion may fail when the source value is invalid.

### Syntax

**Description:** Converts an expression into the specified data type using CAST.

```sql
CAST(expression AS data_type)
```

**Description:** Converts an expression into the specified data type using PostgreSQL's shorthand syntax.

```sql
expression::data_type
```

### Example 1: Create Products Table

**Description:** Creates a products table where the price is stored as text.

```sql
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(50),
    Price VARCHAR(20)
);
```

### Example 2: Insert Product Records

**Description:** Inserts three sample products whose prices are stored as strings.

```sql
INSERT INTO Products (
    ProductID,
    ProductName,
    Price
)
VALUES
    (101, 'Laptop', '75000'),
    (102, 'Keyboard', '2500'),
    (103, 'Mouse', '1200');
```

### Example 3: Basic CAST

**Description:** Converts the text-based Price column into an integer in the query result.

```sql
SELECT ProductName,
       CAST(Price AS INTEGER) AS Price
FROM Products;
```

### Example 4: CAST Using Shorthand

**Description:** Converts the Price column into an integer using PostgreSQL's `::` syntax.

```sql
SELECT ProductName,
       Price::INTEGER AS Price
FROM Products;
```

**Learning Note:** For a real product database, a numeric data type such as `NUMERIC(12,2)` is generally more appropriate for monetary values than `VARCHAR`.

---

## 12. IF Statement

The `IF` statement is a conditional control-flow statement in PL/pgSQL.

It is used inside PL/pgSQL blocks, functions, procedures, and triggers.

**Key Points:**
- Executes statements based on conditions.
- Supports `IF`, `IF...ELSE`, and `IF...ELSIF...ELSE`.
- It is not a standalone SQL query.
- For conditional expressions inside a normal `SELECT`, PostgreSQL also supports `CASE`.

### Example 1: IF Statement

**Description:** Executes a statement only when the specified condition is true.

```sql
IF condition THEN
    statements;
END IF;
```

### Example 2: IF...ELSE Statement

**Description:** Executes one branch when the condition is true and another branch when it is false.

```sql
IF condition THEN
    statements;
ELSE
    statements;
END IF;
```

### Example 3: IF...ELSIF...ELSE Statement

**Description:** Evaluates multiple conditions and executes the first matching branch, or ELSE when none match.

```sql
IF condition1 THEN
    statements;
ELSIF condition2 THEN
    statements;
ELSE
    statements;
END IF;
```

### Example 4: Complete PL/pgSQL Example

**Description:** Classifies an employee's salary as High or Standard using conditional logic inside a PL/pgSQL block.

```sql
DO $$
DECLARE
    employee_salary NUMERIC := 65000;
BEGIN
    IF employee_salary >= 60000 THEN
        RAISE NOTICE 'High Salary';
    ELSE
        RAISE NOTICE 'Standard Salary';
    END IF;
END $$;
```

**Learning Note:** `ELSIF` is PostgreSQL's spelling in PL/pgSQL; it is not `ELSEIF`.

---

# Part 2: বাংলা

## ১. UNION Operator

`UNION` ব্যবহার করে দুই বা তার বেশি `SELECT` query-এর result একসাথে combine করা যায়।

**গুরুত্বপূর্ণ বিষয়:**
- Duplicate row স্বয়ংক্রিয়ভাবে remove করে।
- প্রতিটি `SELECT`-এ একই সংখ্যক column থাকতে হবে।
- Corresponding column-এর data type compatible হতে হবে।
- `ORDER BY` দিয়ে final result sort করা যায়।

### Syntax

**বর্ণনা:** দুটি query-এর result একত্র করে এবং duplicate row বাদ দেয়।

```sql
SELECT column_1, column_2
FROM table_1

UNION

SELECT column_1, column_2
FROM table_2;
```

### Example 1: UNION দিয়ে Result Combine

**বর্ণনা:** দুটি section-এর student record combine করে duplicate result বাদ দেয়।

```sql
SELECT student_id, student_name, course
FROM section_a

UNION

SELECT student_id, student_name, course
FROM section_b;
```

### Example 2: UNION with ORDER BY

**বর্ণনা:** দুই section-এর student record combine করে student name অনুযায়ী sort করে।

```sql
SELECT student_id, student_name, course
FROM section_a

UNION

SELECT student_id, student_name, course
FROM section_b

ORDER BY student_name;
```

### Example 3: UNION with WHERE

**বর্ণনা:** দুটি section থেকে Physics course বাদ দিয়ে বাকি record combine করে।

```sql
SELECT student_name, course
FROM section_a
WHERE course <> 'Physics'

UNION

SELECT student_name, course
FROM section_b
WHERE course <> 'Physics';
```

**মনে রাখবে:** Duplicate row রাখতে চাইলে `UNION ALL` ব্যবহার করবে।

---

## ২. INTERSECT Operator

`INTERSECT` একাধিক `SELECT` query-এর মধ্যে common বা মিল থাকা row return করে।

**গুরুত্বপূর্ণ বিষয়:**
- Common row return করে।
- Duplicate result row বাদ দেয়।
- Corresponding column-এর data type compatible হতে হবে।
- `ORDER BY` ব্যবহার করা যায়।

### Syntax

**বর্ণনা:** দুটি query-এর result-এর মধ্যে common record return করে।

```sql
SELECT column1, column2
FROM table1

INTERSECT

SELECT column1, column2
FROM table2;
```

### Example 1: Basic INTERSECT

**বর্ণনা:** Online এবং offline দুই course table-এ থাকা common course record return করে।

```sql
SELECT *
FROM online_courses

INTERSECT

SELECT *
FROM offline_courses;
```

**মনে রাখবে:** দুই query-তে একই সংখ্যক column এবং compatible data type থাকতে হবে।

---

## ৩. ANY Operator

`ANY` কোনো expression-কে subquery বা array-এর একাধিক value-এর সাথে compare করে।

কমপক্ষে একটি comparison `TRUE` হলে condition `TRUE` হয়।

### Example 1: ANY with Array

**বর্ণনা:** যেসব employee-এর salary 45000 অথবা 65000, তাদের return করে।

```sql
SELECT *
FROM employee
WHERE salary = ANY (ARRAY[45000, 65000]);
```

### Example 2: ANY with Subquery

**বর্ণনা:** যেসব employee-এর salary কমপক্ষে একটি department-এর minimum salary-এর চেয়ে বেশি, তাদের return করে।

```sql
SELECT employee_name
FROM employee
WHERE salary > ANY (
    SELECT min_salary
    FROM department
);
```

### Example 3: ANY দিয়ে Value Exclude

**বর্ণনা:** যেসব employee-এর salary 45000 এবং 65000—কোনোটির সমান নয়, তাদের return করে।

```sql
SELECT *
FROM employee
WHERE NOT (salary = ANY (ARRAY[45000, 65000]));
```

### Example 4: Multiple Conditions

**বর্ণনা:** Salary কমপক্ষে একটি নির্দিষ্ট value-এর চেয়ে বেশি এবং employee ID 101-এর বেশি এমন employee return করে।

```sql
SELECT employee_name, salary
FROM employee
WHERE salary > ANY (ARRAY[40000, 60000])
  AND employee_id > 101;
```

**মনে রাখবে:** `> ANY` মানে অন্তত একটি value-এর চেয়ে বড়, সব value-এর চেয়ে বড় নয়।

---

## ৪. ALL Operator

`ALL` কোনো expression-কে subquery বা array-এর প্রতিটি value-এর সাথে compare করে।

প্রতিটি comparison `TRUE` হলে condition `TRUE` হয়।

### Example 1: ALL with Array

**বর্ণনা:** যেসব order-এর amount 2000 এবং 10000—দুটির চেয়েই বেশি, সেগুলো return করে।

```sql
SELECT *
FROM Orders
WHERE OrderAmount > ALL (ARRAY[2000, 10000]);
```

### Example 2: ALL with Subquery

**বর্ণনা:** যেসব order-এর amount সব product-এর price-এর চেয়ে বেশি, সেসব order-এর customer name return করে।

```sql
SELECT CustomerName
FROM Orders
WHERE OrderAmount > ALL (
    SELECT Price
    FROM Products
);
```

**মনে রাখবে:**
- `> ALL` মানে প্রতিটি value-এর চেয়ে বড় হতে হবে।
- Subquery কোনো row return না করলে `ALL` comparison `TRUE` হয়।
- `NULL` comparison-এর ফলাফলকে প্রভাবিত করতে পারে।

---

## ৫. EXISTS Operator

`EXISTS` check করে subquery অন্তত একটি row return করে কি না।

- Row থাকলে `TRUE`।
- কোনো row না থাকলে `FALSE`।
- Correlated subquery-তে এটি বেশি ব্যবহৃত হয়।

### Example 1: Enrolled Students

**বর্ণনা:** যেসব student-এর অন্তত একটি matching enrollment record আছে, তাদের return করে।

```sql
SELECT student_id, student_name
FROM students s
WHERE EXISTS (
    SELECT 1
    FROM enrollments e
    WHERE s.student_id = e.student_id
);
```

**Learning Note:** এখানে inner query outer query-এর `student_id` ব্যবহার করছে, তাই এটি correlated subquery।

---

## ৬. INSERT Statement

`INSERT` ব্যবহার করে table-এ নতুন record যোগ করা হয়।

### Example 1: Insert Single Row

**বর্ণনা:** Employee table-এ একটি নতুন employee record insert করে।

```sql
INSERT INTO employee (
    employee_id,
    employee_name,
    age,
    salary
)
VALUES (
    101,
    'John',
    28,
    50000
);
```

### Example 2: Insert Multiple Rows

**বর্ণনা:** একটি query ব্যবহার করে একসাথে তিনটি product record insert করে।

```sql
INSERT INTO Products (
    ProductID,
    ProductName,
    Price
)
VALUES
    (101, 'Laptop', '75000'),
    (102, 'Keyboard', '2500'),
    (103, 'Mouse', '1200');
```

**মনে রাখবে:** Insert-এর সময় কোনো column বাদ দিলে সেটির default value, `NULL` অথবা generated value ব্যবহারের উপযুক্ত ব্যবস্থা থাকতে হবে।

---

## ৭. UPDATE Statement

`UPDATE` ব্যবহার করে existing record পরিবর্তন করা হয়।

### Example 1: Update Multiple Columns

**বর্ণনা:** `book_id = 3` বইটির price এবং stock একসাথে update করে।

```sql
UPDATE books
SET price = 550,
    stock = 30
WHERE book_id = 3;
```

### Example 2: Verify Updated Records

**বর্ণনা:** Update করার পর books table-এর record দেখে পরিবর্তন যাচাই করে।

```sql
SELECT *
FROM books;
```

**মনে রাখবে:** `WHERE` ছাড়া `UPDATE` চালালে table-এর সব row update হবে।

---

## ৮. DELETE Statement

`DELETE` ব্যবহার করে table থেকে existing row মুছে ফেলা হয়।

### Example 1: Delete Single Row

**বর্ণনা:** `customer_id = 2` customer-এর record delete করে।

```sql
DELETE FROM customers
WHERE customer_id = 2;
```

### Example 2: Verify Deleted Records

**বর্ণনা:** Delete করার পর অবশিষ্ট customer record return করে।

```sql
SELECT *
FROM customers;
```

### Example 3: Delete Multiple Rows

**বর্ণনা:** যেসব customer-এর membership Gold, তাদের সব record delete করে।

```sql
DELETE FROM customers
WHERE membership = 'Gold';
```

### Example 4: Verify Remaining Customers

**বর্ণনা:** Delete করার পর table-এ থাকা customer-দের record return করে।

```sql
SELECT *
FROM customers;
```

**মনে রাখবে:** `WHERE` ছাড়া `DELETE` চালালে সব row delete হবে, তবে table structure থাকবে।

---

## ৯. COALESCE Function

`COALESCE()` একাধিক expression থেকে প্রথম non-`NULL` value return করে।

### Example 1: NULL-এর পরিবর্তে Default Value

**বর্ণনা:** Employee name `NULL` হলে `Unknown` দেখায়।

```sql
SELECT employee_id,
       COALESCE(employee_name, 'Unknown') AS employee_name
FROM employee;
```

### Example 2: NULL Salary Handle

**বর্ণনা:** Employee salary `NULL` হলে zero দেখায়।

```sql
SELECT employee_name,
       COALESCE(salary, 0) AS salary
FROM employee;
```

**মনে রাখবে:** `NULL`-কে zero দিয়ে replace করা উচিত কি না, তা business rule-এর ওপর নির্ভর করে।

---

## ১০. NULLIF Function

`NULLIF()` দুটি expression compare করে।

- দুটি value সমান হলে `NULL` return করে।
- আলাদা হলে প্রথম value return করে।

### Example 1: Equal Values

**বর্ণনা:** দুটি value সমান হওয়ায় `NULL` return করে।

```sql
SELECT NULLIF(10, 10) AS result;
```

### Example 2: Different Values

**বর্ণনা:** দুটি value আলাদা হওয়ায় 10 return করে।

```sql
SELECT NULLIF(10, 20) AS result;
```

### Example 3: Division by Zero Prevent

**বর্ণনা:** Denominator zero হলে সেটিকে `NULL` বানিয়ে division-by-zero error এড়ায়।

```sql
SELECT 100 / NULLIF(denominator, 0) AS result
FROM calculations;
```

**Learning Note:** Denominator zero হলে result `NULL` হবে।

---

## ১১. CAST Operator

`CAST` ব্যবহার করে একটি value-এর data type অন্য data type-এ convert করা যায়।

### Example 1: Create Products Table

**বর্ণনা:** Product-এর price text হিসেবে সংরক্ষণ করার জন্য products table তৈরি করে।

```sql
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(50),
    Price VARCHAR(20)
);
```

### Example 2: Insert Product Records

**বর্ণনা:** তিনটি sample product insert করে, যাদের price string হিসেবে সংরক্ষিত।

```sql
INSERT INTO Products (
    ProductID,
    ProductName,
    Price
)
VALUES
    (101, 'Laptop', '75000'),
    (102, 'Keyboard', '2500'),
    (103, 'Mouse', '1200');
```

### Example 3: Basic CAST

**বর্ণনা:** Query result-এ Price column-কে text থেকে integer-এ convert করে।

```sql
SELECT ProductName,
       CAST(Price AS INTEGER) AS Price
FROM Products;
```

### Example 4: CAST Shorthand

**বর্ণনা:** PostgreSQL-এর `::` syntax ব্যবহার করে Price-কে integer-এ convert করে।

```sql
SELECT ProductName,
       Price::INTEGER AS Price
FROM Products;
```

**মনে রাখবে:** Real-world database-এ monetary value-এর জন্য `VARCHAR`-এর পরিবর্তে `NUMERIC(12,2)` ব্যবহার করা সাধারণত বেশি উপযুক্ত।

---

## ১২. IF Statement

`IF` হলো PL/pgSQL-এর conditional control-flow statement।

এটি PL/pgSQL block, function, procedure এবং trigger-এর মধ্যে ব্যবহার করা যায়।

### Example 1: IF

**বর্ণনা:** নির্দিষ্ট condition `TRUE` হলে statement execute করে।

```sql
IF condition THEN
    statements;
END IF;
```

### Example 2: IF...ELSE

**বর্ণনা:** Condition `TRUE` হলে একটি branch এবং `FALSE` হলে অন্য branch execute করে।

```sql
IF condition THEN
    statements;
ELSE
    statements;
END IF;
```

### Example 3: IF...ELSIF...ELSE

**বর্ণনা:** একাধিক condition check করে প্রথম matching branch execute করে, কোনোটি match না করলে ELSE execute করে।

```sql
IF condition1 THEN
    statements;
ELSIF condition2 THEN
    statements;
ELSE
    statements;
END IF;
```

### Example 4: Complete PL/pgSQL Example

**বর্ণনা:** Employee salary-এর ভিত্তিতে employee-কে High Salary অথবা Standard Salary হিসেবে classify করে।

```sql
DO $$
DECLARE
    employee_salary NUMERIC := 65000;
BEGIN
    IF employee_salary >= 60000 THEN
        RAISE NOTICE 'High Salary';
    ELSE
        RAISE NOTICE 'Standard Salary';
    END IF;
END $$;
```

**মনে রাখবে:** PL/pgSQL-এ `ELSIF` ব্যবহার হয়, `ELSEIF` নয়।

---