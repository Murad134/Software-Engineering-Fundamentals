# B. SQL Query Practice – Exam Solutions

This section contains common SQL query problems for **exam, interview, and practical SQL preparation**.

## Sample Tables

The queries are based on two sample tables:

- `Employees`
- `Departments`

---

## 1. Find the Highest Salary from the Employees Table

### Query

```sql
SELECT MAX(Salary) AS HighestSalary
FROM Employees;
```

### Explanation

`MAX()` returns the highest value from the `Salary` column.

### Output

```text
60000
```

---

## 2. Find the Second-Highest Distinct Salary

### Query

```sql
SELECT MAX(Salary) AS SecondHighestSalary
FROM Employees
WHERE Salary < (
    SELECT MAX(Salary)
    FROM Employees
);
```

### Explanation

The subquery first finds the highest salary.

```sql
SELECT MAX(Salary)
FROM Employees;
```

Then the outer query finds the maximum salary that is less than the highest salary.

### Output

```text
50000
```

---

## 3. Find the Top 3 Highest-Paid Employees

### Query

```sql
SELECT *
FROM Employees
ORDER BY Salary DESC
LIMIT 3;
```

### Explanation

- `ORDER BY Salary DESC` sorts employees from highest salary to lowest.
- `LIMIT 3` returns only the first 3 employees.

### Output

```text
Hasan
Rahim
Karim
```

> **SQL Server:** Use `TOP 3` instead of `LIMIT 3`.

```sql
SELECT TOP 3 *
FROM Employees
ORDER BY Salary DESC;
```

---

## 4. Count Employees in Each Department

### Query

```sql
SELECT DepartmentID, COUNT(*) AS TotalEmployees
FROM Employees
GROUP BY DepartmentID;
```

### Explanation

`GROUP BY DepartmentID` creates a group for each department, while `COUNT(*)` counts the employees in each group.

### Key Concept

```text
GROUP BY → Creates groups
COUNT()  → Counts rows in each group
```

---

## 5. Find Employees Whose Salary Is Greater Than 40000

### Query

```sql
SELECT *
FROM Employees
WHERE Salary > 40000;
```

### Explanation

The `WHERE` clause filters employees based on their salary.

Only employees whose salary is greater than `40000` are returned.

---

## 6. Find the Average Salary of Employees

### Query

```sql
SELECT AVG(Salary) AS AverageSalary
FROM Employees;
```

### Explanation

`AVG()` calculates the average value of the `Salary` column.

### Output

```text
46250
```

---

## 7. Find the Department with the Highest Average Salary

### Query

```sql
SELECT DepartmentID, AVG(Salary) AS AverageSalary
FROM Employees
GROUP BY DepartmentID
ORDER BY AverageSalary DESC
LIMIT 1;
```

### Explanation

1. `GROUP BY DepartmentID` groups employees by department.
2. `AVG(Salary)` calculates the average salary for each department.
3. `ORDER BY AverageSalary DESC` sorts departments from highest average salary to lowest.
4. `LIMIT 1` returns the department with the highest average salary.

### Output

```text
IT – 55000
```

> **SQL Server:** Use `TOP 1` instead of `LIMIT 1`.

---

## 8. Write an INNER JOIN Query Using Employees and Departments

### Query

```sql
SELECT Employees.Name, Departments.DepartmentName
FROM Employees
INNER JOIN Departments
ON Employees.DepartmentID = Departments.DepartmentID;
```

### Explanation

`INNER JOIN` returns only the records that have matching values in both tables.

### Join Condition

```sql
Employees.DepartmentID = Departments.DepartmentID
```

This connects an employee with their corresponding department.

### Key Concept

```text
INNER JOIN
    ↓
Only matching records from both tables
```

---

## 9. Write a LEFT JOIN Query Using Two Tables

### Query

```sql
SELECT Employees.Name, Departments.DepartmentName
FROM Employees
LEFT JOIN Departments
ON Employees.DepartmentID = Departments.DepartmentID;
```

### Explanation

`LEFT JOIN` returns:

- All employees from the `Employees` table.
- Matching departments from the `Departments` table.
- `NULL` if an employee does not have a matching department.

### Key Concept

```text
LEFT JOIN
    ↓
All records from the LEFT table
+
Matching records from the RIGHT table
```

---

## 10. Update the Salary of a Specific Employee

### Query

```sql
UPDATE Employees
SET Salary = 55000
WHERE EmployeeID = 1;
```

### Explanation

This updates the salary of the employee whose `EmployeeID` is `1`.

- `UPDATE` → modifies existing data.
- `SET` → specifies the new value.
- `WHERE` → identifies the specific record.

> **Important:** Always use an appropriate `WHERE` condition when updating specific records.

---

## 11. Delete an Employee Based on EmployeeID

### Query

```sql
DELETE FROM Employees
WHERE EmployeeID = 4;
```

### Explanation

This deletes the employee whose `EmployeeID` is `4`.

> **Important:** Without a `WHERE` clause, all records from the table may be deleted.

---

## 12. Find Duplicate Records in a Table

### Query

```sql
SELECT Name, COUNT(*) AS Total
FROM Employees
GROUP BY Name
HAVING COUNT(*) > 1;
```

### Explanation

1. `GROUP BY Name` groups employees with the same name.
2. `COUNT(*)` counts how many times each name appears.
3. `HAVING COUNT(*) > 1` returns only names appearing more than once.

### Key Concept

```text
GROUP BY
    ↓
Create groups
    ↓
COUNT()
    ↓
Count records
    ↓
HAVING
    ↓
Filter groups
```

---

## 13. Find Employees Earning More Than the Average Salary

### Query

```sql
SELECT *
FROM Employees
WHERE Salary > (
    SELECT AVG(Salary)
    FROM Employees
);
```

### Explanation

The subquery calculates the average salary:

```sql
SELECT AVG(Salary)
FROM Employees;
```

The outer query then finds employees whose salary is greater than that average.

### Output

```text
Rahim
Hasan
```

### Key Concept

This is an example of a **subquery**.

```text
Outer Query
     ↑
     |
Subquery → Calculate Average Salary
```

---

## 14. Retrieve Employees Ordered by Salary in Descending Order

### Query

```sql
SELECT *
FROM Employees
ORDER BY Salary DESC;
```

### Explanation

`ORDER BY Salary DESC` sorts employees from the highest salary to the lowest salary.

### Sorting

```text
DESC → Highest → Lowest

ASC  → Lowest → Highest
```

Example:

```text
60000
50000
40000
35000
```

---

## 15. Find Departments Having More Than 2 Employees

### Query

```sql
SELECT DepartmentID, COUNT(*) AS TotalEmployees
FROM Employees
GROUP BY DepartmentID
HAVING COUNT(*) > 2;
```

### Explanation

- `GROUP BY` groups employees by department.
- `COUNT(*)` counts employees in each department.
- `HAVING COUNT(*) > 2` returns only departments having more than 2 employees.

### Output

```text
No records
```

---

## 16. Find the Minimum and Maximum Salary

### Query

```sql
SELECT
    MIN(Salary) AS MinimumSalary,
    MAX(Salary) AS MaximumSalary
FROM Employees;
```

### Explanation

- `MIN()` returns the lowest salary.
- `MAX()` returns the highest salary.

### Output

```text
Minimum = 35000
Maximum = 60000
```

---

## 17. Find the Total Salary of Each Department

### Query

```sql
SELECT DepartmentID, SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY DepartmentID;
```

### Explanation

`SUM(Salary)` calculates the total salary of employees in each department.

### Key Concept

```text
GROUP BY DepartmentID
        +
SUM(Salary)
        ↓
Total salary for each department
```

---

## 18. Find Employees Who Do Not Belong to Any Department

### Query

```sql
SELECT *
FROM Employees
WHERE DepartmentID IS NULL;
```

### Explanation

`IS NULL` checks whether the `DepartmentID` has no value.

### Important

Do **not** write:

```sql
WHERE DepartmentID = NULL;
```

This is incorrect.

Use:

```sql
WHERE DepartmentID IS NULL;
```

For non-NULL values:

```sql
WHERE DepartmentID IS NOT NULL;
```

---

## 19. Find the Third-Highest Distinct Salary

### Query

```sql
SELECT DISTINCT Salary
FROM Employees
ORDER BY Salary DESC
LIMIT 1 OFFSET 2;
```

### Explanation

First, salaries are sorted in descending order:

```text
1st → 60000
2nd → 50000
3rd → 40000
4th → 35000
```

`OFFSET 2` skips the first two salaries.

`LIMIT 1` then returns the next salary.

### Output

```text
40000
```

### Key Concept

```text
OFFSET 2
    ↓
Skip first 2 records

LIMIT 1
    ↓
Return the next 1 record
```

---

## 20. Retrieve Employees Whose Names Start with a Specific Letter

### Query

```sql
SELECT *
FROM Employees
WHERE Name LIKE 'R%';
```

### Explanation

The `LIKE` operator is used for pattern matching.

`'R%'` means:

- The name must start with `R`.
- `%` represents zero or more characters.

### Example

If the table contains:

```text
Rahim
Rafi
Hasan
Karim
```

The query returns:

```text
Rahim
Rafi
```

### Key Concept

```text
'R%'   → Starts with R

'%R'   → Ends with R

'%R%'  → Contains R
```