# SQL Interview Problem-Solving Patterns

The most useful skill is not memorizing SQL queries. It is recognizing the pattern behind the question.

**Database:** PostgreSQL
## Table of Contents

1. [Pattern 1: Filtering](#pattern-1-filtering)
2. [Pattern 2: Unique Values](#pattern-2-unique-values)
3. [Pattern 3: Counting](#pattern-3-counting)
4. [Pattern 4: Group-Level Calculation](#pattern-4-group-level-calculation)
5. [Pattern 5: Filtering Groups](#pattern-5-filtering-groups)
6. [Pattern 6: Combining Tables](#pattern-6-combining-tables)
7. [Pattern 7: Keep All Records from One Table](#pattern-7-keep-all-records-from-one-table)
8. [Pattern 8: Highest / Lowest](#pattern-8-highest--lowest)
9. [Pattern 9: Top N Records](#pattern-9-top-n-records)
10. [Pattern 10: Nth Highest Value](#pattern-10-nth-highest-value)
11. [Pattern 11: Finding Duplicate Values](#pattern-11-finding-duplicate-values)
12. [Pattern 12: Missing Related Records](#pattern-12-missing-related-records)
13. [Pattern 13: Odd / Even](#pattern-13-odd--even)
14. [Pattern 14: String Manipulation](#pattern-14-string-manipulation)
15. [Pattern 15: Updating Records](#pattern-15-updating-records)
16. [Pattern 16: Primary Key](#pattern-16-primary-key)
17. [Pattern 17: Foreign Key](#pattern-17-foreign-key)
18. [Pattern 18: NOT NULL Constraint](#pattern-18-not-null-constraint)
19. [Pattern 19: UNIQUE Constraint](#pattern-19-unique-constraint)
20. [Pattern 20: CHECK Constraint](#pattern-20-check-constraint)
21. [Pattern 21: DEFAULT Constraint](#pattern-21-default-constraint)
22. [Pattern 22: CASE WHEN](#pattern-22-case-when)
23. [Pattern 23: Subqueries](#pattern-23-subqueries)
24. [Pattern 24: Window Functions](#pattern-24-window-functions)
25. [Pattern 25: Date and Time Functions](#pattern-25-date-and-time-functions)
26. [Pattern 26: UNION and UNION ALL](#pattern-26-union-and-union-all)
27. [Pattern 27: Self Join](#pattern-27-self-join)

28. [Quick Revision](#quick-revision)
29. [Additional Database Fundamentals](#additional-database-fundamentals)
30. [Interview Tips](#interview-tips)


---

## Pattern 1 — Filtering

**Think:**
```sql
WHERE
```
Use `WHERE` to filter individual rows based on a condition.

### Question 1: Retrieve all students whose GPA is between 8.5 and 9.5.

**Answer:**
```sql
SELECT *
FROM Student
WHERE GPA BETWEEN 8.5 AND 9.5;
```

### Question 2: Find students who belong to the Computer Science department.

**Answer:**
```sql
SELECT *
FROM Student
WHERE MAJOR = 'Computer Science';
```

### Question 3: Retrieve students whose GPA is greater than 8.0.

**Answer:**
```sql
SELECT *
FROM Student
WHERE GPA > 8.0;
```

### Question 4: Find students who are not enrolled in the Mathematics major.

**Answer:**
```sql
SELECT *
FROM Student
WHERE MAJOR <> 'Mathematics';
```

---

## Pattern 2 — Unique Values

**Think:**
```sql
DISTINCT
```
Use `DISTINCT` to return only unique values and remove duplicates.

### Question 1: Retrieve all unique majors available in the Student table.

**Answer:**
```sql
SELECT DISTINCT MAJOR
FROM Student;
```

### Question 2: Find the distinct departments in which students are enrolled.

**Answer:**
```sql
SELECT DISTINCT DEPARTMENT
FROM Student;
```

### Question 3: Display each major only once, even if multiple students belong to it.

**Answer:**
```sql
SELECT DISTINCT MAJOR
FROM Student;
```

---

## Pattern 3 — Counting

**Think:**
```sql
COUNT()
```
Use `COUNT()` to count rows or non-NULL values.

### Question 1: Write a query to find the total number of students in the Student table.

**Answer:**
```sql
SELECT COUNT(*) AS total_students
FROM Student;
```

### Question 2: Count how many students are enrolled in the Computer Science major.

**Answer:**
```sql
SELECT COUNT(*) AS total_students
FROM Student
WHERE MAJOR = 'Computer Science';
```

### Question 3: Find the total number of students who have received scholarships.

**Answer:**
```sql
SELECT COUNT(DISTINCT STUDENT_REF_ID) AS total_students
FROM Scholarship;
```

---

## Pattern 4 — Group-Level Calculation

**Think:**
```text
GROUP BY
+
AVG() / COUNT() / MAX() / SUM()
```
Use `GROUP BY` with aggregate functions to calculate a result for each group.

### Question 1: Calculate the average GPA of students for each major.

**Answer:**
```sql
SELECT
    MAJOR,
    AVG(GPA) AS average_gpa
FROM Student
GROUP BY MAJOR;
```

### Question 2: Find the total number of students enrolled in each department.

**Answer:**
```sql
SELECT
    DEPARTMENT,
    COUNT(*) AS total_students
FROM Student
GROUP BY DEPARTMENT;
```

### Question 3: Calculate the maximum GPA for each major.

**Answer:**
```sql
SELECT
    MAJOR,
    MAX(GPA) AS highest_gpa
FROM Student
GROUP BY MAJOR;
```

### Question 4: Find the total salary paid to employees in each department.

**Answer:**
```sql
SELECT
    DEPARTMENT,
    SUM(SALARY) AS total_salary
FROM Employee
GROUP BY DEPARTMENT;
```

---

## Pattern 5 — Filtering Groups

**Think:**
```text
GROUP BY
+
HAVING
```
Use `HAVING` to filter groups after aggregate calculations.

### Question 1: Find all majors that have more than 3 students enrolled.

**Answer:**
```sql
SELECT
    MAJOR,
    COUNT(*) AS total_students
FROM Student
GROUP BY MAJOR
HAVING COUNT(*) > 3;
```

### Question 2: Retrieve departments where the average GPA is greater than 8.0.

**Answer:**
```sql
SELECT
    DEPARTMENT,
    AVG(GPA) AS average_gpa
FROM Student
GROUP BY DEPARTMENT
HAVING AVG(GPA) > 8.0;
```

### Question 3: Find majors where the total number of students is at least 5.

**Answer:**
```sql
SELECT
    MAJOR,
    COUNT(*) AS total_students
FROM Student
GROUP BY MAJOR
HAVING COUNT(*) >= 5;
```

### Question 4: Identify departments where the total salary exceeds 100,000.

**Answer:**
```sql
SELECT
    DEPARTMENT,
    SUM(SALARY) AS total_salary
FROM Employee
GROUP BY DEPARTMENT
HAVING SUM(SALARY) > 100000;
```

---

## Pattern 6 — Combining Tables

**Think:**
```text
INNER JOIN
```
Use `INNER JOIN` to return only rows with matching records in both tables.

### Question 1: Retrieve each student's first name along with their scholarship amount.

**Answer:**
```sql
SELECT
    s.FIRST_NAME,
    sc.SCHOLARSHIP_AMOUNT
FROM Student AS s
INNER JOIN Scholarship AS sc
    ON s.STUDENT_ID = sc.STUDENT_REF_ID;
```

### Question 2: Display student details along with their corresponding scholarship information.

**Answer:**
```sql
SELECT
    s.STUDENT_ID,
    s.FIRST_NAME,
    s.MAJOR,
    sc.SCHOLARSHIP_AMOUNT
FROM Student AS s
INNER JOIN Scholarship AS sc
    ON s.STUDENT_ID = sc.STUDENT_REF_ID;
```

### Question 3: Find the students who have received scholarships and display their scholarship amounts.

**Answer:**
```sql
SELECT
    s.STUDENT_ID,
    s.FIRST_NAME,
    sc.SCHOLARSHIP_AMOUNT
FROM Student AS s
INNER JOIN Scholarship AS sc
    ON s.STUDENT_ID = sc.STUDENT_REF_ID
WHERE sc.SCHOLARSHIP_AMOUNT > 0;
```

---

## Pattern 7 — Keep All Records from One Table

**Think:**
```text
LEFT JOIN
```
Use `LEFT JOIN` to keep every row from the left table, including rows without a match.

### Question 1: Retrieve all students along with their scholarship details, including students who have not received any scholarship.

**Answer:**
```sql
SELECT
    s.STUDENT_ID,
    s.FIRST_NAME,
    sc.SCHOLARSHIP_AMOUNT
FROM Student AS s
LEFT JOIN Scholarship AS sc
    ON s.STUDENT_ID = sc.STUDENT_REF_ID;
```

### Question 2: Display every student and their corresponding scholarship amount, if available.

**Answer:**
```sql
SELECT
    s.FIRST_NAME,
    COALESCE(sc.SCHOLARSHIP_AMOUNT, 0) AS scholarship_amount
FROM Student AS s
LEFT JOIN Scholarship AS sc
    ON s.STUDENT_ID = sc.STUDENT_REF_ID;
```

### Question 3: Find all students, even if they do not have a matching record in the Scholarship table.

**Answer:**
```sql
SELECT
    s.STUDENT_ID,
    s.FIRST_NAME,
    sc.SCHOLARSHIP_AMOUNT
FROM Student AS s
LEFT JOIN Scholarship AS sc
    ON s.STUDENT_ID = sc.STUDENT_REF_ID;
```

---

## Pattern 8 — Highest / Lowest

**Think:**
```sql
MAX()
MIN()
```
Use `MAX()` or `MIN()` to find the highest or lowest value.

### Question 1: Find the highest GPA among all students.

**Answer:**
```sql
SELECT MAX(GPA) AS highest_gpa
FROM Student;
```

### Question 2: Retrieve the student with the lowest GPA.

**Answer:**
```sql
SELECT *
FROM Student
WHERE GPA = (
    SELECT MIN(GPA)
    FROM Student
);
```

### Question 3: Find the maximum and minimum salary in the Employee table.

**Answer:**
```sql
SELECT
    MAX(SALARY) AS highest_salary,
    MIN(SALARY) AS lowest_salary
FROM Employee;
```

### Question 4: Calculate the highest GPA in each major.

**Answer:**
```sql
SELECT
    MAJOR,
    MAX(GPA) AS highest_gpa
FROM Student
GROUP BY MAJOR;
```

---

## Pattern 9 — Top N Records

**Think:**
```text
ORDER BY DESC / ASC
+
LIMIT
```
Use `ORDER BY` with `LIMIT` to retrieve a fixed number of highest or lowest rows.

### Question 1: Retrieve the top 5 students with the highest GPA.

**Answer:**
```sql
SELECT *
FROM Student
ORDER BY GPA DESC
LIMIT 5;
```

### Question 2: Find the 10 highest-paid employees in the company.

**Answer:**
```sql
SELECT *
FROM Employee
ORDER BY SALARY DESC
LIMIT 10;
```

### Question 3: Display the 3 students with the lowest GPA.

**Answer:**
```sql
SELECT *
FROM Student
ORDER BY GPA ASC
LIMIT 3;
```

### Question 4: Retrieve the top 5 students ordered by GPA in descending order.

**Answer:**
```sql
SELECT *
FROM Student
ORDER BY GPA DESC
LIMIT 5;
```

---

## Pattern 10 — Nth Highest Value

**Think:**
```text
ORDER BY
+
OFFSET
+
LIMIT
```
Use `OFFSET` and `LIMIT` to retrieve a specific ranked row or the Nth value.

### Question 1: Write a query to find the second-highest GPA among all students.

**Answer:**
```sql
SELECT GPA
FROM Student
ORDER BY GPA DESC
OFFSET 1
LIMIT 1;
```

### Question 2: Retrieve the third-highest distinct GPA from the Student table.

**Answer:**
```sql
SELECT DISTINCT GPA
FROM Student
ORDER BY GPA DESC
OFFSET 2
LIMIT 1;
```

### Question 3: Find the Nth highest salary from the Employee table.

**Answer:**

Using a parameter for N (replace `:n` with the required position):

```sql
SELECT DISTINCT SALARY
FROM Employee
ORDER BY SALARY DESC
OFFSET (:n - 1)
LIMIT 1;
```

For example, to find the third-highest distinct salary:

```sql
SELECT DISTINCT SALARY
FROM Employee
ORDER BY SALARY DESC
OFFSET 2
LIMIT 1;
```

### Question 4: Find the second-highest salary without using LIMIT or OFFSET.

**Answer:**
```sql
SELECT MAX(SALARY) AS second_highest_salary
FROM Employee
WHERE SALARY < (
    SELECT MAX(SALARY)
    FROM Employee
);
```

**Important:**

- `OFFSET 1` finds the second row, not necessarily the second distinct value.
- `DISTINCT` ensures duplicate values are removed before finding the Nth highest value.
- The subquery approach is useful for understanding nested queries.

---

## Pattern 11 — Finding Duplicate Values

**Think:**
```text
GROUP BY
+
HAVING
```
Use `GROUP BY` and `HAVING` to identify values that occur more than once.

### Question 1: Find all GPA values shared by at least two students.

**Answer:**
```sql
SELECT
    GPA,
    COUNT(*) AS total_students
FROM Student
GROUP BY GPA
HAVING COUNT(*) > 1;
```

### Question 2: Identify duplicate email addresses in the Student table.

**Answer:**
```sql
SELECT
    EMAIL,
    COUNT(*) AS total_count
FROM Student
GROUP BY EMAIL
HAVING COUNT(*) > 1;
```

### Question 3: Retrieve all records where two or more students have the same GPA.

**Answer:**
```sql
SELECT *
FROM Student
WHERE GPA IN (
    SELECT GPA
    FROM Student
    GROUP BY GPA
    HAVING COUNT(*) > 1
);
```

### Question 4: Find students who have identical GPA values with other students.

**Answer:**

Using SELF JOIN:

```sql
SELECT DISTINCT
    s1.*
FROM Student AS s1
JOIN Student AS s2
    ON s1.GPA = s2.GPA
   AND s1.STUDENT_ID <> s2.STUDENT_ID;
```

---

## Pattern 12 — Missing Related Records

**Think:**
```text
NOT EXISTS
```
Use `NOT EXISTS` to find rows that have no matching related record.

### Question 1: Find all students who have not received any scholarships.

**Answer:**
```sql
SELECT
    s.STUDENT_ID,
    s.FIRST_NAME
FROM Student AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM Scholarship AS sc
    WHERE sc.STUDENT_REF_ID = s.STUDENT_ID
);
```

### Question 2: Retrieve students who do not have a matching record in the Scholarship table.

**Answer:**
```sql
SELECT *
FROM Student AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM Scholarship AS sc
    WHERE sc.STUDENT_REF_ID = s.STUDENT_ID
);
```

### Question 3: Find customers who have never placed an order.

**Answer:**
```sql
SELECT
    c.CUSTOMER_ID,
    c.CUSTOMER_NAME
FROM Customer AS c
WHERE NOT EXISTS (
    SELECT 1
    FROM Orders AS o
    WHERE o.CUSTOMER_ID = c.CUSTOMER_ID
);
```

### Question 4: Identify employees who are not assigned to any project.

**Answer:**
```sql
SELECT
    e.EMPLOYEE_ID,
    e.EMPLOYEE_NAME
FROM Employee AS e
WHERE NOT EXISTS (
    SELECT 1
    FROM Employee_Project AS ep
    WHERE ep.EMPLOYEE_ID = e.EMPLOYEE_ID
);
```

---

## Pattern 13 — Odd / Even

**Think:**
```text
% 2
```
Use the modulo operator to separate records with odd and even numbers.

### Question 1: Retrieve all students whose student IDs are odd numbers.

**Answer:**
```sql
SELECT *
FROM Student
WHERE STUDENT_ID % 2 <> 0;
```

### Question 2: Find all students whose student IDs are even numbers.

**Answer:**
```sql
SELECT *
FROM Student
WHERE STUDENT_ID % 2 = 0;
```

### Question 3: Write a query to separate records based on odd and even IDs.

**Answer:**

Odd IDs:

```sql
SELECT *
FROM Student
WHERE STUDENT_ID % 2 = 1;
```

Even IDs:

```sql
SELECT *
FROM Student
WHERE STUDENT_ID % 2 = 0;
```

---

## Pattern 14 — String Manipulation

**Think:**
```sql
UPPER()
LOWER()
SUBSTRING()
REPLACE()
LENGTH()
CONCAT()
POSITION()
```
Use string functions to transform, inspect, combine, or search text values.

### Question 1: Retrieve all student names in uppercase.

**Answer:**
```sql
SELECT
    UPPER(FIRST_NAME) AS student_name
FROM Student;
```

### Question 2: Display student names in lowercase.

**Answer:**
```sql
SELECT
    LOWER(FIRST_NAME) AS student_name
FROM Student;
```

### Question 3: Find the first three characters of each student's name.

**Answer:**
```sql
SELECT
    FIRST_NAME,
    SUBSTRING(FIRST_NAME FROM 1 FOR 3) AS first_three_characters
FROM Student;
```

### Question 4: Replace a specific character or word in a student's name.

**Answer:**
```sql
SELECT
    REPLACE(FIRST_NAME, 'a', 'A') AS updated_name
FROM Student;
```

### Question 5: Find the length of each student's name.

**Answer:**
```sql
SELECT
    FIRST_NAME,
    LENGTH(FIRST_NAME) AS name_length
FROM Student;
```

### Question 6: Combine the first name and last name into a single column.

**Answer:**
```sql
SELECT
    CONCAT(FIRST_NAME, ' ', LAST_NAME) AS full_name
FROM Student;
```

### Question 7: Find the position of a specific character in a student's name.

**Answer:**
```sql
SELECT
    FIRST_NAME,
    POSITION('a' IN FIRST_NAME) AS character_position
FROM Student;
```

---

## Pattern 15 — Updating Records

**Think:**
```text
UPDATE
+
SET
+
WHERE
```
Use `UPDATE`, `SET`, and `WHERE` to change selected existing records safely.

### Question 1: Write an SQL query to update the GPA of all students majoring in Computer Science to 7.5.

**Answer:**
```sql
UPDATE Student
SET GPA = 7.5
WHERE MAJOR = 'Computer Science';
```

### Question 2: Increase the salary of all employees in the IT department by 10%.

**Answer:**
```sql
UPDATE Employee
SET SALARY = SALARY * 1.10
WHERE DEPARTMENT = 'IT';
```

### Question 3: Update the department of a specific employee using their employee ID.

**Answer:**
```sql
UPDATE Employee
SET DEPARTMENT = 'HR'
WHERE EMPLOYEE_ID = 101;
```

### Question 4: Modify the scholarship amount for students who meet a specific condition.

**Answer:**
```sql
UPDATE Scholarship
SET SCHOLARSHIP_AMOUNT = 5000
WHERE STUDENT_REF_ID IN (
    SELECT STUDENT_ID
    FROM Student
    WHERE MAJOR = 'Computer Science'
);
```

---

## Pattern 16 — Primary Key

**Think:**
```text
PRIMARY KEY
```
Use a `PRIMARY KEY` to uniquely identify every row in a table.

**Concept:** A Primary Key uniquely identifies each record in a table. It cannot contain NULL or duplicate values.

### Question 1: Create a Student table with STUDENT_ID as the Primary Key.

**Answer:**
```sql
CREATE TABLE Student (
    STUDENT_ID INT PRIMARY KEY,
    FIRST_NAME VARCHAR(50),
    GPA DECIMAL(3,2)
);
```

### Question 2: Add a Primary Key to an existing table.

**Answer:**
```sql
ALTER TABLE Student
ADD CONSTRAINT pk_student
PRIMARY KEY (STUDENT_ID);
```

### Question 3: Create a table with a Composite Primary Key.

**Answer:**
```sql
CREATE TABLE Student_Course (
    STUDENT_ID INT,
    COURSE_ID INT,
    ENROLLMENT_DATE DATE,
    PRIMARY KEY (STUDENT_ID, COURSE_ID)
);
```

**Important Points:**

- Uniquely identifies each record.
- Cannot contain NULL or duplicate values.
- A table can have only one Primary Key constraint.
- A Primary Key can consist of multiple columns.

---

## Pattern 17 — Foreign Key

**Think:**
```text
FOREIGN KEY
+
REFERENCES
```
Use a `FOREIGN KEY` to connect tables and enforce referential integrity.

**Concept:** A Foreign Key establishes a relationship between two tables and maintains referential integrity.

### Question 1: Create a Scholarship table with a Foreign Key referencing Student.

**Answer:**
```sql
CREATE TABLE Scholarship (
    SCHOLARSHIP_ID INT PRIMARY KEY,
    STUDENT_REF_ID INT,
    SCHOLARSHIP_AMOUNT DECIMAL(10,2),
    FOREIGN KEY (STUDENT_REF_ID)
        REFERENCES Student(STUDENT_ID)
);
```

### Question 2: Add a Foreign Key to an existing table.

**Answer:**
```sql
ALTER TABLE Scholarship
ADD CONSTRAINT fk_student
FOREIGN KEY (STUDENT_REF_ID)
REFERENCES Student(STUDENT_ID);
```

### Question 3: Create a Foreign Key with ON DELETE CASCADE.

**Answer:**
```sql
CREATE TABLE Scholarship (
    SCHOLARSHIP_ID INT PRIMARY KEY,
    STUDENT_REF_ID INT,
    FOREIGN KEY (STUDENT_REF_ID)
        REFERENCES Student(STUDENT_ID)
        ON DELETE CASCADE
);
```

**Important Points:**

- Establishes relationships between tables.
- References a Primary Key or eligible UNIQUE key.
- Maintains referential integrity.
- A table can have multiple Foreign Keys.
- Foreign Key values can contain NULL unless restricted.
- `ON DELETE CASCADE` deletes related child records when the parent is deleted.

---

## Pattern 18 — NOT NULL Constraint

**Think:**
```text
NOT NULL
```
Use `NOT NULL` to require a value in a column.

**Concept:** Ensures that a column cannot contain NULL values.

### Question: Create a Student table where FIRST_NAME and EMAIL cannot be NULL.

**Answer:**
```sql
CREATE TABLE Student (
    STUDENT_ID INT PRIMARY KEY,
    FIRST_NAME VARCHAR(50) NOT NULL,
    EMAIL VARCHAR(100) NOT NULL
);
```

**Important Point:** Every inserted record must provide values for NOT NULL columns.

---

## Pattern 19 — UNIQUE Constraint

**Think:**
```text
UNIQUE
```
Use `UNIQUE` to prevent duplicate non-NULL values in a column or column combination.

**Concept:** Ensures that all non-NULL values in a column or group of columns are unique.

### Question 1: Ensure that every student has a unique email address.

**Answer:**
```sql
CREATE TABLE Student (
    STUDENT_ID INT PRIMARY KEY,
    EMAIL VARCHAR(100) UNIQUE
);
```

### Question 2: Add a UNIQUE constraint to an existing column.

**Answer:**
```sql
ALTER TABLE Student
ADD CONSTRAINT unique_email
UNIQUE (EMAIL);
```

**Important Points:**

- Prevents duplicate values.
- A table can have multiple UNIQUE constraints.
- PostgreSQL allows multiple NULL values in a UNIQUE column by default.
- A UNIQUE constraint can contain multiple columns.

---

## Pattern 20 — CHECK Constraint

**Think:**
```text
CHECK
```
Use `CHECK` to validate inserted or updated values against a condition.

**Concept:** Ensures that inserted or updated values satisfy a specified condition.

### Question 1: Ensure that student GPA is between 0 and 10.

**Answer:**
```sql
CREATE TABLE Student (
    STUDENT_ID INT PRIMARY KEY,
    GPA DECIMAL(3,2)
        CHECK (GPA >= 0 AND GPA <= 10)
);
```

### Question 2: Ensure employee salary is greater than zero.

**Answer:**
```sql
ALTER TABLE Employee
ADD CONSTRAINT check_salary
CHECK (SALARY > 0);
```

---

## Pattern 21 — DEFAULT Constraint

**Think:**
```text
DEFAULT
```
Use `DEFAULT` to provide a value automatically when one is not supplied.

**Concept:** Provides a default value when an INSERT statement does not specify a value for a column.

### Question: Set the default department to 'General' when no department is provided.

**Answer:**
```sql
CREATE TABLE Employee (
    EMPLOYEE_ID INT PRIMARY KEY,
    EMPLOYEE_NAME VARCHAR(100),
    DEPARTMENT VARCHAR(50) DEFAULT 'General'
);
```

---

## Pattern 22 — CASE WHEN

**Think:**
```text
CASE
WHEN
THEN
ELSE
END
```
Use `CASE WHEN` to return different results based on conditions.

**Concept:** Performs conditional operations and returns different values based on specified conditions.

### Question 1: Categorize students based on their GPA.

**Answer:**
```sql
SELECT
    FIRST_NAME,
    GPA,
    CASE
        WHEN GPA >= 9.0 THEN 'Excellent'
        WHEN GPA >= 8.0 THEN 'Very Good'
        WHEN GPA >= 7.0 THEN 'Good'
        ELSE 'Needs Improvement'
    END AS grade_category
FROM Student;
```

### Question 2: Categorize employees based on their salary.

**Answer:**
```sql
SELECT
    EMPLOYEE_NAME,
    SALARY,
    CASE
        WHEN SALARY >= 50000 THEN 'High Salary'
        ELSE 'Low Salary'
    END AS salary_category
FROM Employee;
```

---

## Pattern 23 — Subqueries

**Think:**
```text
SELECT
WHERE
(
    SELECT ...
)
```
Use a subquery to use the result of one query inside another query.

**Concept:** A Subquery is a query written inside another SQL query.

### Question 1: Find students whose GPA is greater than the average GPA.

**Answer:**
```sql
SELECT *
FROM Student
WHERE GPA > (
    SELECT AVG(GPA)
    FROM Student
);
```

### Question 2: Find employees earning more than the average salary.

**Answer:**
```sql
SELECT *
FROM Employee
WHERE SALARY > (
    SELECT AVG(SALARY)
    FROM Employee
);
```

### Question 3: Find students who belong to the same major as student 101.

**Answer:**
```sql
SELECT *
FROM Student
WHERE MAJOR = (
    SELECT MAJOR
    FROM Student
    WHERE STUDENT_ID = 101
)
AND STUDENT_ID <> 101;
```

---

## Pattern 24 — Window Functions

**Think:**
```text
OVER()
PARTITION BY
ORDER BY
```
Use window functions to calculate across related rows without collapsing them.

**Concept:** Window Functions perform calculations across related rows without combining them into a single result row.

### Question 1: Rank students based on GPA.

**Answer:**
```sql
SELECT
    STUDENT_ID,
    FIRST_NAME,
    GPA,
    RANK() OVER (ORDER BY GPA DESC) AS student_rank
FROM Student;
```

### Question 2: Find the highest-paid employee in each department.

**Answer:**
```sql
SELECT *
FROM (
    SELECT
        EMPLOYEE_ID,
        EMPLOYEE_NAME,
        DEPARTMENT,
        SALARY,
        ROW_NUMBER() OVER (
            PARTITION BY DEPARTMENT
            ORDER BY SALARY DESC
        ) AS rn
    FROM Employee
) AS ranked
WHERE rn = 1;
```

### Question 3: Calculate the average GPA for each major without grouping result rows.

**Answer:**
```sql
SELECT
    STUDENT_ID,
    FIRST_NAME,
    MAJOR,
    GPA,
    AVG(GPA) OVER (PARTITION BY MAJOR) AS major_average_gpa
FROM Student;
```

---

## Pattern 25 — Date and Time Functions

**Think:**
```text
CURRENT_DATE
EXTRACT()
AGE()
DATE_TRUNC()
```
Use date and time functions to filter, extract, compare, or calculate dates.

### Question 1: Find employees who joined after January 1, 2025.

**Answer:**
```sql
SELECT *
FROM Employee
WHERE JOINING_DATE > DATE '2025-01-01';
```

### Question 2: Retrieve employees who joined in 2025.

**Answer:**
```sql
SELECT *
FROM Employee
WHERE EXTRACT(YEAR FROM JOINING_DATE) = 2025;
```

### Question 3: Calculate employee experience.

**Answer:**
```sql
SELECT
    EMPLOYEE_NAME,
    AGE(CURRENT_DATE, JOINING_DATE) AS experience
FROM Employee;
```

---

## Pattern 26 — UNION and UNION ALL

**Think:**
```text
UNION
UNION ALL
```
Use `UNION` or `UNION ALL` to combine results from multiple compatible queries.

**Concept:** Combines the results of multiple SELECT statements.

### Question 1: Retrieve a combined list of student and employee names without duplicates.

**Answer:**
```sql
SELECT FIRST_NAME AS NAME
FROM Student
UNION
SELECT EMPLOYEE_NAME AS NAME
FROM Employee;
```

### Question 2: Combine student and employee names while keeping duplicates.

**Answer:**
```sql
SELECT FIRST_NAME AS NAME
FROM Student
UNION ALL
SELECT EMPLOYEE_NAME AS NAME
FROM Employee;
```

**Important Points:**

- `UNION` removes duplicate rows.
- `UNION ALL` keeps duplicate rows.
- Both queries must return the same number of columns.
- Corresponding columns must have compatible data types.

---

## Pattern 27 — Self Join

**Think:**
```text
JOIN
+
SAME TABLE
```
Use a self join to compare rows or find relationships within the same table.

**Concept:** A Self Join joins a table with itself to compare or retrieve related records within the same table.

### Question: Find employees along with their manager names.

**Answer:**
```sql
SELECT
    e.EMPLOYEE_NAME AS employee_name,
    m.EMPLOYEE_NAME AS manager_name
FROM Employee AS e
LEFT JOIN Employee AS m
    ON e.MANAGER_ID = m.EMPLOYEE_ID;
```

---

## Quick Revision — Pattern Recognition

| Interview Question Keywords | SQL Pattern |
|---|---|
| Find, retrieve, filter | WHERE |
| Unique, distinct | DISTINCT |
| How many, total count | COUNT() |
| Average, total per group | GROUP BY + Aggregate Functions |
| More than N groups | GROUP BY + HAVING |
| Combine related tables | INNER JOIN |
| Include unmatched records | LEFT JOIN |
| Highest, lowest | MAX() / MIN() |
| Top N records | ORDER BY + LIMIT |
| Nth highest | DISTINCT + OFFSET / Subquery |
| Duplicate values | GROUP BY + HAVING |
| Without matching records | NOT EXISTS |
| Odd, even | Modulo (%) |
| Uppercase, lowercase, substring | String Functions |
| Modify existing records | UPDATE + SET + WHERE |
| Unique identification | PRIMARY KEY |
| Establish table relationships | FOREIGN KEY |
| Prevent NULL values | NOT NULL |
| Prevent duplicate values | UNIQUE |
| Validate column values | CHECK |
| Set automatic default values | DEFAULT |
| Conditional output | CASE WHEN |
| Nested queries | SUBQUERIES |
| Ranking and analytical calculations | WINDOW FUNCTIONS |
| Date calculations | DATE FUNCTIONS |
| Combine query results | UNION / UNION ALL |
| Compare records in the same table | SELF JOIN |

---

## Additional Database Fundamentals

The following topics are important for understanding database design and writing efficient SQL queries.

| Topic | Important Concepts |
|---|---|
| Primary Key | Simple, Composite, Candidate Key |
| Foreign Key | Referential Integrity, `ON DELETE CASCADE`, `ON DELETE SET NULL` |
| Database Relationships | One-to-One, One-to-Many, Many-to-Many |
| Database Indexing | B-Tree, Composite Index, Index Performance |
| Transactions | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |
| ACID Properties | Atomicity, Consistency, Isolation, Durability |
| Normalization | 1NF, 2NF, 3NF, BCNF |
| Query Optimization | `EXPLAIN`, `EXPLAIN ANALYZE`, Query Performance |

---

## Important Interview Tips

1. Read the question carefully and identify what result the interviewer expects.
2. Identify whether the question requires filtering, grouping, joining, or aggregation.
3. Understand the relationship between tables before writing JOIN queries.
4. Use `WHERE` for filtering individual rows and `HAVING` for filtering groups.
5. Use `DISTINCT` when the question specifically asks for unique values.
6. Use `ORDER BY` with `LIMIT` when retrieving top or bottom records.
7. Always consider duplicate values when solving Nth-highest-value problems.
8. Use `NOT EXISTS` to find records without matching records in another table.
9. Always use an appropriate `WHERE` condition when updating specific records.

**Final Reminder:** The goal is not to memorize SQL queries. The goal is to understand the problem, recognize the SQL pattern, and write the correct query independently.