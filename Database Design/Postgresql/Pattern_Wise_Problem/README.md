# SQL Interview Problem-Solving Patterns

The most useful skill is not memorizing SQL queries. It is recognizing the pattern behind the question.

**Database:** PostgreSQL
## Table of Contents

1. [Pattern 1: Filtering Data](#pattern-1-filtering-data)
2. [Pattern 2: Finding Unique Values](#pattern-2-finding-unique-values)
3. [Pattern 3: Counting Records](#pattern-3-counting-records)
4. [Pattern 4: Group-Level Calculation](#pattern-4-group-level-calculation)
5. [Pattern 5: Filtering Groups](#pattern-5-filtering-groups)
6. [Pattern 6: INNER JOIN](#pattern-6-inner-join)
7. [Pattern 7: LEFT JOIN](#pattern-7-left-join)
8. [Pattern 8: Finding Highest and Lowest Values](#pattern-8-finding-highest-and-lowest-values)
9. [Pattern 9: Top N Records](#pattern-9-top-n-records)
10. [Pattern 10: Finding the Nth Highest Value](#pattern-10-finding-the-nth-highest-value)
11. [Pattern 11: Finding Duplicate Values](#pattern-11-finding-duplicate-values)
12. [Pattern 12: Finding Missing Related Records](#pattern-12-finding-missing-related-records)
13. [Pattern 13: Odd and Even Records](#pattern-13-odd-and-even-records)
14. [Pattern 14: String Manipulation](#pattern-14-string-manipulation)
15. [Pattern 15: Updating Records](#pattern-15-updating-records)

16. [Quick Revision](#quick-revision)
17. [Interview Tips](#interview-tips)


---

## Pattern 1 — Filtering

**Think:**
```sql
WHERE
```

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