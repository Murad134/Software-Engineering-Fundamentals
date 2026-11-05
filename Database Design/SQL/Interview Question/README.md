# PostgreSQL SQL Query Interview Questions

## English

This guide contains commonly asked SQL query interview questions covering:

- Data Retrieval and Filtering
- String Functions
- Sorting and Limiting
- `WHERE`, `IN`, `NOT IN`, `LIKE`, `BETWEEN`
- Aggregate Functions
- `GROUP BY` and `HAVING`
- `INNER JOIN` and `LEFT JOIN`
- Subqueries
- Correlated Subqueries
- Self Joins
- `UNION ALL`
- Odd and Even Records
- Top-N and Nth Highest Values
- Date and Time Functions
- `CREATE TABLE AS`
- `UPDATE`

> **Learning approach:** For every question, first understand **what information is required**, then identify the table/columns, then choose the SQL operation needed.

---

# Sample Tables

The questions use three main tables:

```text
Student
Program
Scholarship
```

The exact sample data may vary, but the important columns used in these queries are:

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

# 1. Convert FIRST_NAME to Uppercase

### Question

Write a SQL query to fetch `FIRST_NAME` from the `Student` table in uppercase and use `STUDENT_NAME` as the alias.

### Description

We need to transform the values in `FIRST_NAME` into uppercase. The `UPPER()` function performs the transformation, while `AS STUDENT_NAME` gives the output column a readable name.

```sql
SELECT
    UPPER(FIRST_NAME) AS STUDENT_NAME
FROM Student;
```

### Key Learning

```text
UPPER()
→ Converts text to uppercase.

AS
→ Gives an alias to the output column.
```

---

# 2. Find Unique MAJOR Values

### Question

Write a SQL query to fetch unique values of `MAJOR` from the `Student` table.

### Description

We only want each major to appear once. `DISTINCT` removes duplicate values from the result.

```sql
SELECT DISTINCT
    MAJOR
FROM Student;
```

### Alternative

A `GROUP BY` can also produce one row per major:

```sql
SELECT
    MAJOR
FROM Student
GROUP BY MAJOR;
```

### Key Learning

For simply removing duplicates, `DISTINCT` is generally clearer.

---

# 3. Get the First 3 Characters of FIRST_NAME

### Question

Write a SQL query to print the first 3 characters of `FIRST_NAME`.

### Description

`SUBSTRING()` extracts a portion of a string. In PostgreSQL, the starting position is `1`.

```sql
SELECT
    SUBSTRING(FIRST_NAME, 1, 3) AS FIRST_THREE_CHARACTERS
FROM Student;
```

### Example

```text
Michael
   ↓
Mic
```

### Key Learning

```text
SUBSTRING(text, start_position, length)
```

---

# 4. Find the Position of 'a' in 'Grace'

### Question

Find the position of the letter `a` in the first name `Grace`.

### Description

PostgreSQL does not use MySQL's `INSTR()` function. PostgreSQL provides `POSITION()` to find the location of a substring.

We can use `LOWER()` so the search is case-insensitive.

```sql
SELECT
    POSITION('a' IN LOWER(FIRST_NAME)) AS position_of_a
FROM Student
WHERE FIRST_NAME = 'Grace';
```

### Result

```text
3
```

Because:

```text
G r a c e
1 2 3 4 5
```

---

# 5. Find Unique MAJOR Values and Their Length

### Question

Fetch unique `MAJOR` values and print the length of each major.

### Description

`DISTINCT` ensures each major appears once, while `LENGTH()` calculates the number of characters in the major name.

```sql
SELECT DISTINCT
    MAJOR,
    LENGTH(MAJOR) AS major_length
FROM Student;
```

### Key Learning

Two operations are being performed:

```text
DISTINCT
→ Remove duplicate majors

LENGTH()
→ Count characters
```

---

# 6. Replace 'a' with 'A'

### Question

Print `FIRST_NAME` after replacing lowercase `a` with uppercase `A`.

### Description

`REPLACE()` searches for a specific substring and replaces it with another value.

```sql
SELECT
    REPLACE(FIRST_NAME, 'a', 'A') AS updated_name
FROM Student;
```

### Example

```text
Grace
  ↓
GrAce
```

Only lowercase `a` is replaced.

---

# 7. Combine FIRST_NAME and LAST_NAME

### Question

Print `FIRST_NAME` and `LAST_NAME` as one column named `COMPLETE_NAME`.

### Description

We need to combine two text columns with a space between them. PostgreSQL's `CONCAT()` function is suitable for this.

```sql
SELECT
    CONCAT(FIRST_NAME, ' ', LAST_NAME) AS COMPLETE_NAME
FROM Student;
```

### Example

```text
Jack + Smith
      ↓
Jack Smith
```

---

# 8. Sort Students by FIRST_NAME and MAJOR

### Question

Display all students ordered by `FIRST_NAME` ascending and `MAJOR` descending.

### Description

`ORDER BY` sorts the result. The first sorting condition is `FIRST_NAME ASC`. If multiple students have the same first name, `MAJOR DESC` determines their order.

```sql
SELECT *
FROM Student
ORDER BY
    FIRST_NAME ASC,
    MAJOR DESC;
```

### Key Learning

```text
ORDER BY
    first_column ASC,
    second_column DESC;
```

The second column is used as a tie-breaker.

---

# 9. Find Students Named Noah or Ava

### Question

Display students whose `FIRST_NAME` is either `Noah` or `Ava`.

### Description

`IN` allows us to compare a column against multiple possible values without writing multiple `OR` conditions.

```sql
SELECT *
FROM Student
WHERE FIRST_NAME IN ('Noah', 'Ava');
```

### Equivalent Logic

```text
FIRST_NAME = 'Noah'
OR
FIRST_NAME = 'Ava'
```

---

# 10. Exclude Jack and Liam

### Question

Display students whose `FIRST_NAME` is not `Jack` or `Liam`.

### Description

`NOT IN` excludes rows whose values match any value in the provided list.

```sql
SELECT *
FROM Student
WHERE FIRST_NAME NOT IN ('Jack', 'Liam');
```

---

# 11. Find Names Ending with 'a'

### Question

Find students whose `FIRST_NAME` ends with `a`.

### Description

In a `LIKE` pattern, `%` represents any sequence of characters. Therefore, `%a` means any string ending with `a`.

```sql
SELECT *
FROM Student
WHERE FIRST_NAME LIKE '%a';
```

### Pattern

```text
%a
││
│└── Must end with 'a'
└── Any characters before it
```

---

# 12. Find 5-Letter Names Ending with 'a'

### Question

Find students whose `FIRST_NAME` contains exactly five characters and ends with `a`.

### Description

The `_` wildcard represents exactly one character. Therefore, four `_` characters followed by `a` represent exactly five characters.

```sql
SELECT *
FROM Student
WHERE FIRST_NAME LIKE '____a';
```

### Pattern

```text
_ _ _ _ a
│ │ │ │ └── a
└────────── Four arbitrary characters
```

---

# 13. Find GPA Between 9.00 and 9.99

### Question

Find students whose GPA is between `9.00` and `9.99`.

### Description

`BETWEEN` checks whether a value falls within an inclusive range.

```sql
SELECT *
FROM Student
WHERE GPA BETWEEN 9.00 AND 9.99;
```

### Important

`BETWEEN` includes both boundaries:

```text
9.00 <= GPA <= 9.99
```

---

# 14. Count Computer Science Students

### Question

Find the number of students whose major is `Computer Science`.

### Description

First filter the rows using `WHERE`, then count the remaining rows using `COUNT(*)`.

```sql
SELECT
    COUNT(*) AS total_count
FROM Student
WHERE MAJOR = 'Computer Science';
```

### Learning Flow

```text
Student
   ↓
WHERE MAJOR = 'Computer Science'
   ↓
COUNT(*)
```

---

# 15. Full Names with GPA Between 8.5 and 9.5

### Question

Fetch the full names of students whose GPA is between `8.5` and `9.5`.

### Description

Two operations are required:

1. Combine first and last names.
2. Filter students by GPA.

```sql
SELECT
    CONCAT(FIRST_NAME, ' ', LAST_NAME) AS FULL_NAME
FROM Student
WHERE GPA BETWEEN 8.5 AND 9.5;
```

---

# 16. Count Students per MAJOR

### Question

Find the number of students for each major and sort the result in descending order of student count.

### Description

`GROUP BY` creates one group for each major. `COUNT(*)` counts students in each group, and `ORDER BY` sorts the groups from highest count to lowest count.

```sql
SELECT
    MAJOR,
    COUNT(*) AS TOTAL_COUNT
FROM Student
GROUP BY MAJOR
ORDER BY TOTAL_COUNT DESC;
```

### Learning Flow

```text
GROUP BY MAJOR
      ↓
COUNT(*)
      ↓
ORDER BY count DESC
```

---

# 17. Students Who Received Scholarships

### Question

Display students who have received scholarships, including their names, scholarship amounts, and scholarship dates.

### Description

We need data from both `Student` and `Scholarship`. `INNER JOIN` returns only students who have a matching scholarship record.

```sql
SELECT
    Student.FIRST_NAME,
    Student.LAST_NAME,
    Scholarship.SCHOLARSHIP_AMOUNT,
    Scholarship.SCHOLARSHIP_DATE
FROM Student
INNER JOIN Scholarship
    ON Student.STUDENT_ID = Scholarship.STUDENT_REF_ID;
```

### Key Learning

```text
Student.STUDENT_ID
        =
Scholarship.STUDENT_REF_ID
```

Only matching records are returned.

---

# 18. Show Odd Student IDs

### Question

Display students whose `STUDENT_ID` is odd.

### Description

The modulo operator `%` returns the remainder after division. An odd number leaves a remainder of `1` when divided by `2`.

```sql
SELECT *
FROM Student
WHERE STUDENT_ID % 2 <> 0;
```

### Logic

```text
Odd number % 2
→ 1

Even number % 2
→ 0
```

---

# 19. Show Even Student IDs

### Question

Display students whose `STUDENT_ID` is even.

### Description

An even number is perfectly divisible by `2`, so the remainder is `0`.

```sql
SELECT *
FROM Student
WHERE STUDENT_ID % 2 = 0;
```

---

# 20. All Students with Scholarship Information

### Question

List all students and their scholarship information if they received any.

### Description

We must keep every student, including students without scholarships. Therefore, `Student` is the left table and we use `LEFT JOIN`.

```sql
SELECT
    Student.FIRST_NAME,
    Student.LAST_NAME,
    Scholarship.SCHOLARSHIP_AMOUNT,
    Scholarship.SCHOLARSHIP_DATE
FROM Student
LEFT JOIN Scholarship
    ON Student.STUDENT_ID = Scholarship.STUDENT_REF_ID;
```

### Important

If a student has no scholarship:

```text
SCHOLARSHIP_AMOUNT → NULL
SCHOLARSHIP_DATE   → NULL
```

---

# 21. Top 5 Students by GPA

### Question

Display the top 5 students with the highest GPA.

### Description

First sort students by GPA in descending order, then use `LIMIT 5` to keep only the first five rows.

```sql
SELECT *
FROM Student
ORDER BY GPA DESC
LIMIT 5;
```

### Learning Flow

```text
ORDER BY GPA DESC
        ↓
Highest GPA first
        ↓
LIMIT 5
        ↓
Keep first 5
```

---

# 22. Find the 5th Highest GPA

### Question

Find the student record at position 5 when students are ordered by GPA descending.

### Description

In PostgreSQL, `OFFSET 4` skips the first four rows and `LIMIT 1` returns the next row.

```sql
SELECT *
FROM Student
ORDER BY GPA DESC
OFFSET 4
LIMIT 1;
```

### Important

```text
OFFSET 4
→ Skip first 4 rows

LIMIT 1
→ Take the next row
```

### Note

This finds the **5th row**, not necessarily the 5th distinct GPA.

If duplicate GPAs exist, a distinct-ranking query is needed.

---

# 23. Find the 5th Highest Distinct GPA Without LIMIT

### Question

Find the 5th highest distinct GPA without using `LIMIT`.

### Description

The correlated subquery counts how many distinct GPA values are greater than or equal to the current GPA. When that count is `5`, the current GPA is the 5th highest distinct GPA.

```sql
SELECT DISTINCT
    s1.GPA
FROM Student s1
WHERE 5 = (
    SELECT COUNT(DISTINCT s2.GPA)
    FROM Student s2
    WHERE s2.GPA >= s1.GPA
);
```

### Key Learning

This is a **correlated subquery** because the inner query references `s1.GPA` from the outer query.

---

# 24. Find Students with the Same GPA

### Question

Find students who have the same GPA as another student.

### Description

We compare the `Student` table with itself. This is a self-join. The condition `s1.STUDENT_ID <> s2.STUDENT_ID` prevents a student from being matched with their own row.

```sql
SELECT DISTINCT
    s1.*
FROM Student s1
INNER JOIN Student s2
    ON s1.GPA = s2.GPA
   AND s1.STUDENT_ID <> s2.STUDENT_ID;
```

### Learning Flow

```text
Student s1
    ↕
Student s2

Same GPA
+
Different Student ID
```

---

# 25. Find the Second Highest GPA

### Question

Find the second highest GPA using a subquery.

### Description

The inner query finds the highest GPA. The outer query excludes that value and then finds the maximum remaining GPA.

```sql
SELECT
    MAX(GPA) AS second_highest_gpa
FROM Student
WHERE GPA < (
    SELECT MAX(GPA)
    FROM Student
);
```

### Learning Flow

```text
Inner query
→ Find highest GPA

Outer query
→ Exclude highest GPA

MAX()
→ Find next highest GPA
```

---

# 26. Show Every Row Twice

### Question

Write a query that displays every row from `Student` twice.

### Description

`UNION ALL` combines the result sets of two queries and keeps duplicate rows.

```sql
SELECT *
FROM Student

UNION ALL

SELECT *
FROM Student
ORDER BY STUDENT_ID;
```

### Important Difference

```text
UNION
→ Removes duplicate rows.

UNION ALL
→ Keeps duplicate rows.
```

---

# 27. Find Students Without Scholarships

### Question

Find `STUDENT_ID` values for students who have not received scholarships.

### Description

The subquery returns student IDs that have scholarships. `NOT IN` excludes those IDs from the Student table.

```sql
SELECT
    STUDENT_ID
FROM Student
WHERE STUDENT_ID NOT IN (
    SELECT STUDENT_REF_ID
    FROM Scholarship
);
```

### Important PostgreSQL Note

For production SQL, `NOT EXISTS` is often a safer pattern when the subquery column can contain `NULL`:

```sql
SELECT
    s.STUDENT_ID
FROM Student s
WHERE NOT EXISTS (
    SELECT 1
    FROM Scholarship sc
    WHERE sc.STUDENT_REF_ID = s.STUDENT_ID
);
```

---

# 28. Fetch the First 50% of Records

### Question

Fetch approximately the first 50% of records from the table.

### Description

In PostgreSQL, we can calculate half of the row count and use it as the `LIMIT`.

```sql
SELECT *
FROM Student
LIMIT (
    SELECT FLOOR(COUNT(*) / 2)
    FROM Student
);
```

### Important

The exact meaning of "first" depends on ordering.

For deterministic results, specify an `ORDER BY`:

```sql
SELECT *
FROM Student
ORDER BY STUDENT_ID
LIMIT (
    SELECT FLOOR(COUNT(*) / 2)
    FROM Student
);
```

---

# 29. Majors with Fewer Than 4 Students

### Question

Find majors that have fewer than 4 students.

### Description

We first group students by major, count the students in each group, and then use `HAVING` to keep only groups with fewer than 4 students.

```sql
SELECT
    MAJOR,
    COUNT(*) AS MAJOR_COUNT
FROM Student
GROUP BY MAJOR
HAVING COUNT(*) < 4;
```

### Important

`HAVING` is used because we are filtering an aggregate result.

---

# 30. Count Students in Each Major

### Question

Show every major together with the number of students in that major.

### Description

`GROUP BY MAJOR` creates one group for each major, and `COUNT(*)` counts the students inside each group.

```sql
SELECT
    MAJOR,
    COUNT(*) AS ALL_MAJOR
FROM Student
GROUP BY MAJOR;
```

### Example

```text
Computer Science → 5
Business         → 3
Mathematics      → 4
```

---

# 31. Fetch the Last Record

### Question

Show the last record from the `Student` table.

### Description

If `STUDENT_ID` represents increasing record order, `MAX(STUDENT_ID)` can identify the row with the highest ID.

```sql
SELECT *
FROM Student
WHERE STUDENT_ID = (
    SELECT MAX(STUDENT_ID)
    FROM Student
);
```

### Important

This means the record with the highest `STUDENT_ID`, not necessarily the physically last row stored by PostgreSQL.

---

# 32. Fetch the First Record

### Question

Show the first record from the `Student` table.

### Description

Assuming the smallest `STUDENT_ID` represents the first record, `MIN(STUDENT_ID)` identifies it.

```sql
SELECT *
FROM Student
WHERE STUDENT_ID = (
    SELECT MIN(STUDENT_ID)
    FROM Student
);
```

---

# 33. Fetch the Last 5 Records

### Question

Fetch the last five records and display them in ascending `STUDENT_ID` order.

### Description

First, sort by `STUDENT_ID DESC` and take the last five records. Then the outer query sorts those five records back into ascending order for easier reading.

```sql
SELECT *
FROM (
    SELECT *
    FROM Student
    ORDER BY STUDENT_ID DESC
    LIMIT 5
) AS subquery
ORDER BY STUDENT_ID ASC;
```

### Learning Flow

```text
Student
   ↓
ORDER BY STUDENT_ID DESC
   ↓
LIMIT 5
   ↓
Reverse the display order
   ↓
ORDER BY STUDENT_ID ASC
```

---

# 34. Find the Top 3 Distinct GPAs Using Correlated Subquery

### Question

Find the three highest distinct GPA values.

### Description

For each GPA, the correlated subquery counts how many distinct GPA values are greater than or equal to it. GPAs ranked 1, 2, and 3 are returned.

```sql
SELECT DISTINCT
    s1.GPA
FROM Student s1
WHERE 3 >= (
    SELECT COUNT(DISTINCT s2.GPA)
    FROM Student s2
    WHERE s1.GPA <= s2.GPA
)
ORDER BY s1.GPA DESC;
```

### Key Learning

This is a correlated subquery because the inner query uses:

```text
s1.GPA
```

from the outer query.

---

# 35. Find the Bottom 3 Distinct GPAs

### Question

Find the three lowest distinct GPA values using a correlated subquery.

### Description

For each GPA, the inner query counts how many distinct GPA values are less than or equal to it. The first three ranks are returned.

```sql
SELECT DISTINCT
    s1.GPA
FROM Student s1
WHERE 3 >= (
    SELECT COUNT(DISTINCT s2.GPA)
    FROM Student s2
    WHERE s1.GPA >= s2.GPA
)
ORDER BY s1.GPA ASC;
```

---

# 36. Find the Second Highest Distinct GPA

### Question

Find the second highest distinct GPA.

### Description

The correlated subquery counts distinct GPAs greater than or equal to the current GPA. If that count is exactly 2, the GPA is the second highest distinct value.

```sql
SELECT DISTINCT
    s1.GPA
FROM Student s1
WHERE 2 = (
    SELECT COUNT(DISTINCT s2.GPA)
    FROM Student s2
    WHERE s1.GPA <= s2.GPA
)
ORDER BY s1.GPA DESC;
```

---

# 37. Maximum GPA for Each Major

### Question

Find each major and the highest GPA within that major.

### Description

`GROUP BY MAJOR` creates one group per major, and `MAX(GPA)` finds the highest GPA inside each group.

```sql
SELECT
    MAJOR,
    MAX(GPA) AS MAX_GPA
FROM Student
GROUP BY MAJOR;
```

### Learning Flow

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

# 38. Find Student(s) with the Highest GPA

### Question

Find the names of students who have the highest GPA.

### Description

The subquery first finds the maximum GPA. The outer query then returns every student whose GPA equals that value. Therefore, ties are handled correctly.

```sql
SELECT
    FIRST_NAME,
    LAST_NAME,
    GPA
FROM Student
WHERE GPA = (
    SELECT MAX(GPA)
    FROM Student
);
```

### Important

If multiple students have the same highest GPA, all of them are returned.

---

# 39. Show Current Date and Time

### Question

Show the current date and current date/time.

### Description

PostgreSQL provides `CURRENT_DATE` for the current date and `CURRENT_TIMESTAMP` for the current date and time.

```sql
SELECT
    CURRENT_DATE AS current_date,
    CURRENT_TIMESTAMP AS current_timestamp;
```

### Important

These are PostgreSQL-style equivalents of commonly seen MySQL expressions such as `CURDATE()` and `NOW()`.

---

# 40. Clone a Table

### Question

Create a new table containing the data and column structure of the `Student` table.

### Description

`CREATE TABLE AS SELECT` creates a new table from the result of a query. This example copies the selected columns and their data.

```sql
CREATE TABLE CloneTable AS
SELECT *
FROM Student;
```

### Important

This is useful for creating a simple copy for testing or analysis.

It should not be assumed to copy every aspect of the original table's definition, such as all indexes, triggers, or constraints.

---

# 41. Update GPA of Computer Science Students

### Question

Update the GPA of all students whose major is `Computer Science` to `7.5`.

### Description

`UPDATE` modifies existing rows. The `WHERE` condition is critical because it determines which students will be changed.

```sql
UPDATE Student
SET GPA = 7.5
WHERE MAJOR = 'Computer Science';
```

### Important

Never forget the `WHERE` clause when you only intend to update selected rows.

Without it:

```sql
UPDATE Student
SET GPA = 7.5;
```

every student would be updated.

---

# 42. Average GPA for Each Major

### Question

Find the average GPA for each major.

### Description

`GROUP BY MAJOR` creates one group for each major, and `AVG(GPA)` calculates the average GPA within each group.

```sql
SELECT
    MAJOR,
    AVG(GPA) AS AVERAGE_GPA
FROM Student
GROUP BY MAJOR;
```

---

# 43. Top 3 Students by GPA

### Question

Show the top 3 students with the highest GPA.

### Description

Sort the students by GPA from highest to lowest and return only the first three rows.

```sql
SELECT *
FROM Student
ORDER BY GPA DESC
LIMIT 3;
```

### Learning Pattern

```text
ORDER BY GPA DESC
        ↓
Highest first
        ↓
LIMIT 3
        ↓
Top 3
```

---

# 44. Count Students with GPA Greater Than 7.5 per Major

### Question

Find the number of students in each major whose GPA is greater than `7.5`.

### Description

First, `WHERE` removes students whose GPA is `7.5` or lower. Then `GROUP BY` creates major groups and `COUNT()` counts the remaining students.

```sql
SELECT
    MAJOR,
    COUNT(*) AS HIGH_GPA_COUNT
FROM Student
WHERE GPA > 7.5
GROUP BY MAJOR;
```

### Important Learning Flow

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

# 45. Find Students with the Same GPA as Jack Smith

### Question

Find students who have the same GPA as `Jack Smith`.

### Description

The subquery first finds Jack Smith's GPA. The outer query then finds students whose GPA matches that value.

```sql
SELECT *
FROM Student
WHERE GPA = (
    SELECT GPA
    FROM Student
    WHERE STUDENT_ID = 201
);
```

### How it works

```text
Inner query
→ Find Jack Smith's GPA

        ↓

Outer query
→ Find students with the same GPA
```

### Important

If several students have the same GPA, all matching students will be returned.

---

# SQL Interview Problem-Solving Patterns

The most useful skill is not memorizing 45 queries. It is recognizing the pattern behind the question.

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

---

# Pattern 2 — Unique Values

Typical question:

> "Find unique majors."

Think:

```sql
DISTINCT
```

Example:

```sql
SELECT DISTINCT MAJOR
FROM Student;
```

---

# Pattern 3 — Counting

Typical question:

> "How many students?"

Think:

```sql
COUNT()
```

Example:

```sql
SELECT COUNT(*)
FROM Student;
```

---

# Pattern 4 — Group-Level Calculation

Typical question:

> "Find the average GPA for each major."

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

---

# Pattern 5 — Filtering Groups

Typical question:

> "Find majors having more than 3 students."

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

---

# Pattern 6 — Combining Tables

Typical question:

> "Show students and their scholarships."

Think:

```text
JOIN
```

Example:

```sql
SELECT
    s.FIRST_NAME,
    sc.SCHOLARSHIP_AMOUNT
FROM Student s
INNER JOIN Scholarship sc
    ON s.STUDENT_ID = sc.STUDENT_REF_ID;
```

---

# Pattern 7 — Keep All Records from One Table

Typical question:

> "Show all students, even those without scholarships."

Think:

```text
LEFT JOIN
```

Example:

```sql
SELECT
    s.FIRST_NAME,
    sc.SCHOLARSHIP_AMOUNT
FROM Student s
LEFT JOIN Scholarship sc
    ON s.STUDENT_ID = sc.STUDENT_REF_ID;
```

---

# Pattern 8 — Highest / Lowest

Typical words:

```text
highest
maximum
lowest
minimum
```

Think:

```text
MAX()
MIN()
```

Example:

```sql
SELECT MAX(GPA)
FROM Student;
```

---

# Pattern 9 — Top N

Typical question:

> "Find the top 5 students."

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

---

# Pattern 10 — Nth Highest

Typical question:

> "Find the second highest GPA."

There are multiple approaches.

### Using OFFSET

```sql
SELECT GPA
FROM Student
ORDER BY GPA DESC
OFFSET 1
LIMIT 1;
```

This finds the second **row**.

### Using DISTINCT

```sql
SELECT DISTINCT GPA
FROM Student
ORDER BY GPA DESC
OFFSET 1
LIMIT 1;
```

This finds the second **distinct GPA**.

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

---

# Pattern 11 — Same Value

Typical question:

> "Find students with the same GPA."

Think:

```text
SELF JOIN
```

Example:

```sql
SELECT DISTINCT
    s1.*
FROM Student s1
JOIN Student s2
    ON s1.GPA = s2.GPA
   AND s1.STUDENT_ID <> s2.STUDENT_ID;
```

---

# Pattern 12 — Missing Related Records

Typical question:

> "Find students who did not receive scholarships."

A common approach is:

```text
NOT EXISTS
```

Example:

```sql
SELECT
    s.STUDENT_ID
FROM Student s
WHERE NOT EXISTS (
    SELECT 1
    FROM Scholarship sc
    WHERE sc.STUDENT_REF_ID = s.STUDENT_ID
);
```

---

# Pattern 13 — Odd / Even

Typical question:

> "Find odd student IDs."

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

---

# Pattern 14 — String Questions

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

```text
UPPER()
LOWER()
SUBSTRING()
REPLACE()
LENGTH()
CONCAT()
POSITION()
```

---

# Pattern 15 — Update Questions

Typical question:

> "Update GPA for Computer Science students."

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

# Final SQL Interview Thinking Framework

When an interviewer gives you a SQL problem, don't immediately start typing.

First identify the requirement.

```text
1. What data do I need?
        ↓
2. Which table(s) contain that data?
        ↓
3. Do I need to filter rows?
        ↓
4. Do I need DISTINCT?
        ↓
5. Do I need JOIN?
        ↓
6. Do I need GROUP BY?
        ↓
7. Do I need an aggregate function?
        ↓
8. Do I need HAVING?
        ↓
9. Do I need sorting?
        ↓
10. Do I need LIMIT/OFFSET?
        ↓
11. Do I need a subquery?
```

## Example

Question:

> Find departments having more than 3 students with GPA greater than 7.5.

Think step by step:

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

SQL:

```sql
SELECT
    MAJOR,
    COUNT(*) AS student_count
FROM Student
WHERE GPA > 7.5
GROUP BY MAJOR
HAVING COUNT(*) > 3;
```

The important skill for SQL interviews is therefore:

> **Understand the requirement → identify the SQL operation → build the query step by step.**

---

## বাংলা

# PostgreSQL SQL Query Interview Questions — শেখার গাইড

এই guide-এর উদ্দেশ্য শুধু 45টি query মুখস্থ করা নয়। বরং interview-তে একটি SQL problem দেখলে **কীভাবে চিন্তা করে query বানাতে হবে** সেটা শেখা।

এখানে আমরা শিখব:

- Data Retrieval
- Filtering
- String Functions
- `DISTINCT`
- `WHERE`
- `IN` / `NOT IN`
- `LIKE`
- `BETWEEN`
- `ORDER BY`
- `LIMIT` / `OFFSET`
- `COUNT()`
- `AVG()`
- `MAX()`
- `MIN()`
- `GROUP BY`
- `HAVING`
- `INNER JOIN`
- `LEFT JOIN`
- Subquery
- Correlated Subquery
- Self Join
- `UNION ALL`
- Odd / Even
- Top-N / Nth Highest
- `UPDATE`
- Date and Time
- `CREATE TABLE AS`

---

# ১. FIRST_NAME Uppercase করা

**কী করছে:**  
`FIRST_NAME`-এর text uppercase করছে এবং output column-এর নাম `STUDENT_NAME` দিচ্ছে।

```sql
SELECT
    UPPER(FIRST_NAME) AS STUDENT_NAME
FROM Student;
```

---

# ২. Unique MAJOR বের করা

**কী করছে:**  
একই major একাধিকবার থাকলেও result-এ প্রতিটি major একবার দেখাবে।

```sql
SELECT DISTINCT
    MAJOR
FROM Student;
```

---

# ৩. FIRST_NAME-এর প্রথম ৩টি Character

**কী করছে:**  
`SUBSTRING()` ব্যবহার করে নামের শুরু থেকে ৩টি character বের করছে।

```sql
SELECT
    SUBSTRING(FIRST_NAME, 1, 3) AS FIRST_THREE_CHARACTERS
FROM Student;
```

---

# ৪. 'Grace'-এর মধ্যে 'a'-এর Position

**কী করছে:**  
`POSITION()` ব্যবহার করে `Grace` নামের মধ্যে `a` কোন position-এ আছে তা বের করছে।

```sql
SELECT
    POSITION('a' IN LOWER(FIRST_NAME)) AS position_of_a
FROM Student
WHERE FIRST_NAME = 'Grace';
```

Result:

```text
3
```

কারণ:

```text
G r a c e
1 2 3 4 5
```

---

# ৫. Unique MAJOR এবং Length

**কী করছে:**  
প্রতিটি unique major বের করছে এবং `LENGTH()` দিয়ে major-এর character count করছে।

```sql
SELECT DISTINCT
    MAJOR,
    LENGTH(MAJOR) AS major_length
FROM Student;
```

---

# ৬. 'a' কে 'A' দিয়ে Replace

**কী করছে:**  
`FIRST_NAME`-এর মধ্যে থাকা lowercase `a`-কে uppercase `A` দিয়ে replace করছে।

```sql
SELECT
    REPLACE(FIRST_NAME, 'a', 'A') AS updated_name
FROM Student;
```

---

# ৭. FIRST_NAME + LAST_NAME

**কী করছে:**  
First name এবং last name একসাথে করে একটি full name তৈরি করছে।

```sql
SELECT
    CONCAT(FIRST_NAME, ' ', LAST_NAME) AS COMPLETE_NAME
FROM Student;
```

---

# ৮. FIRST_NAME এবং MAJOR দিয়ে Sort

**কী করছে:**  
প্রথমে `FIRST_NAME` ascending এবং একই first name হলে `MAJOR` descending order-এ result দেখাচ্ছে।

```sql
SELECT *
FROM Student
ORDER BY
    FIRST_NAME ASC,
    MAJOR DESC;
```

---

# ৯. Noah অথবা Ava

**কী করছে:**  
যেসব student-এর first name `Noah` অথবা `Ava`, তাদের বের করছে।

```sql
SELECT *
FROM Student
WHERE FIRST_NAME IN ('Noah', 'Ava');
```

---

# ১০. Jack এবং Liam বাদ দেওয়া

**কী করছে:**  
`Jack` এবং `Liam` নামের student বাদ দিয়ে বাকি students দেখাচ্ছে।

```sql
SELECT *
FROM Student
WHERE FIRST_NAME NOT IN ('Jack', 'Liam');
```

---

# ১১. 'a' দিয়ে শেষ হওয়া Name

**কী করছে:**  
`LIKE '%a'` ব্যবহার করে যেসব নাম `a` দিয়ে শেষ হয় সেগুলো খুঁজছে।

```sql
SELECT *
FROM Student
WHERE FIRST_NAME LIKE '%a';
```

---

# ১২. Exactly 5 Characters এবং শেষে 'a'

**কী করছে:**  
চারটি `_` + একটি `a` দিয়ে exactly 5-character name খুঁজছে।

```sql
SELECT *
FROM Student
WHERE FIRST_NAME LIKE '____a';
```

### মনে রাখবে

```text
_
→ exactly one character

%
→ zero বা তার বেশি character
```

---

# ১৩. GPA 9.00 থেকে 9.99

**কী করছে:**  
`BETWEEN` ব্যবহার করে 9.00 থেকে 9.99 পর্যন্ত GPA-এর student বের করছে।

```sql
SELECT *
FROM Student
WHERE GPA BETWEEN 9.00 AND 9.99;
```

`BETWEEN` দুই boundary-ই include করে।

---

# ১৪. Computer Science Student Count

**কী করছে:**  
প্রথমে Computer Science students filter করছে, তারপর তাদের count করছে।

```sql
SELECT
    COUNT(*) AS total_count
FROM Student
WHERE MAJOR = 'Computer Science';
```

---

# ১৫. GPA 8.5 থেকে 9.5-এর মধ্যে Full Name

**কী করছে:**  
First name এবং last name combine করছে এবং GPA range দিয়ে students filter করছে।

```sql
SELECT
    CONCAT(FIRST_NAME, ' ', LAST_NAME) AS FULL_NAME
FROM Student
WHERE GPA BETWEEN 8.5 AND 9.5;
```

---

# ১৬. প্রতিটি MAJOR-এর Student Count

**কী করছে:**  
Major অনুযায়ী group তৈরি করছে, প্রতিটি group-এর student count করছে এবং বেশি count থেকে কম count-এ sort করছে।

```sql
SELECT
    MAJOR,
    COUNT(*) AS TOTAL_COUNT
FROM Student
GROUP BY MAJOR
ORDER BY TOTAL_COUNT DESC;
```

---

# ১৭. Scholarship পাওয়া Students

**কী করছে:**  
Student এবং Scholarship table JOIN করছে। শুধু যাদের scholarship record আছে তাদের দেখাচ্ছে।

```sql
SELECT
    Student.FIRST_NAME,
    Student.LAST_NAME,
    Scholarship.SCHOLARSHIP_AMOUNT,
    Scholarship.SCHOLARSHIP_DATE
FROM Student
INNER JOIN Scholarship
    ON Student.STUDENT_ID = Scholarship.STUDENT_REF_ID;
```

---

# ১৮. Odd Student ID

**কী করছে:**  
`STUDENT_ID % 2 <> 0` দিয়ে odd ID বের করছে।

```sql
SELECT *
FROM Student
WHERE STUDENT_ID % 2 <> 0;
```

---

# ১৯. Even Student ID

**কী করছে:**  
`STUDENT_ID % 2 = 0` দিয়ে even ID বের করছে।

```sql
SELECT *
FROM Student
WHERE STUDENT_ID % 2 = 0;
```

---

# ২০. সব Students + Scholarship Information

**কী করছে:**  
সব student দেখাবে। Scholarship না থাকলে scholarship-related column-এ `NULL` থাকবে।

```sql
SELECT
    Student.FIRST_NAME,
    Student.LAST_NAME,
    Scholarship.SCHOLARSHIP_AMOUNT,
    Scholarship.SCHOLARSHIP_DATE
FROM Student
LEFT JOIN Scholarship
    ON Student.STUDENT_ID = Scholarship.STUDENT_REF_ID;
```

এখানে `LEFT JOIN` কারণ:

```text
সব Student রাখতে হবে
        ↓
LEFT JOIN
```

---

# ২১. Top 5 Students

**কী করছে:**  
GPA descending order-এ সাজিয়ে প্রথম 5টি record দেখাচ্ছে।

```sql
SELECT *
FROM Student
ORDER BY GPA DESC
LIMIT 5;
```

---

# ২২. 5th Row

**কী করছে:**  
প্রথম 4টি row skip করে পরের 1টি row নিচ্ছে।

```sql
SELECT *
FROM Student
ORDER BY GPA DESC
OFFSET 4
LIMIT 1;
```

### মনে রাখবে

```text
OFFSET 4
→ প্রথম 4টি বাদ

LIMIT 1
→ পরের 1টি নাও
```

এটি **5th row**, 5th distinct GPA নয়।

---

# ২৩. LIMIT ছাড়া 5th Highest Distinct GPA

**কী করছে:**  
Correlated subquery দিয়ে current GPA-এর চেয়ে বড় বা সমান কতগুলো distinct GPA আছে তা count করছে। Count 5 হলে সেটি 5th highest distinct GPA।

```sql
SELECT DISTINCT
    s1.GPA
FROM Student s1
WHERE 5 = (
    SELECT COUNT(DISTINCT s2.GPA)
    FROM Student s2
    WHERE s2.GPA >= s1.GPA
);
```

---

# ২৪. Same GPA Students

**কী করছে:**  
একই `Student` table-কে দুইবার ব্যবহার করে একই GPA-এর students খুঁজছে।

```sql
SELECT DISTINCT
    s1.*
FROM Student s1
INNER JOIN Student s2
    ON s1.GPA = s2.GPA
   AND s1.STUDENT_ID <> s2.STUDENT_ID;
```

এটি একটি **SELF JOIN**।

---

# ২৫. Second Highest GPA

**কী করছে:**  
প্রথমে highest GPA বের করছে। তারপর highest GPA-এর চেয়ে ছোট GPA-গুলোর মধ্যে সবচেয়ে বড় GPA বের করছে।

```sql
SELECT
    MAX(GPA) AS second_highest_gpa
FROM Student
WHERE GPA < (
    SELECT MAX(GPA)
    FROM Student
);
```

---

# ২৬. প্রতিটি Row দুইবার দেখানো

**কী করছে:**  
একই table দুইবার SELECT করে `UNION ALL` দিয়ে combine করছে। `UNION ALL` duplicate remove করে না।

```sql
SELECT *
FROM Student

UNION ALL

SELECT *
FROM Student
ORDER BY STUDENT_ID;
```

### মনে রাখবে

```text
UNION
→ Duplicate remove করে

UNION ALL
→ Duplicate রাখে
```

---

# ২৭. Scholarship পায়নি এমন Students

**কী করছে:**  
Scholarship পাওয়া students-এর IDs subquery থেকে নিয়ে তাদের বাদ দিচ্ছে।

```sql
SELECT
    STUDENT_ID
FROM Student
WHERE STUDENT_ID NOT IN (
    SELECT STUDENT_REF_ID
    FROM Scholarship
);
```

PostgreSQL-এ `NULL`-related edge case থাকলে `NOT EXISTS` বেশি robust:

```sql
SELECT
    s.STUDENT_ID
FROM Student s
WHERE NOT EXISTS (
    SELECT 1
    FROM Scholarship sc
    WHERE sc.STUDENT_REF_ID = s.STUDENT_ID
);
```

---

# ২৮. First 50%

**কী করছে:**  
Total row count-এর অর্ধেক calculate করে সেই সংখ্যক row return করছে।

```sql
SELECT *
FROM Student
ORDER BY STUDENT_ID
LIMIT (
    SELECT FLOOR(COUNT(*) / 2)
    FROM Student
);
```

`ORDER BY` ব্যবহার করা হয়েছে যাতে "first" কোন rows হবে তা deterministic হয়।

---

# ২৯. 4-এর কম Students থাকা MAJOR

**কী করছে:**  
প্রতিটি major-এর student count করছে এবং যেসব major-এ 4-এর কম student আছে শুধু সেগুলো দেখাচ্ছে।

```sql
SELECT
    MAJOR,
    COUNT(*) AS MAJOR_COUNT
FROM Student
GROUP BY MAJOR
HAVING COUNT(*) < 4;
```

এখানে `HAVING` কারণ আমরা aggregate result filter করছি।

---

# ৩০. প্রতিটি MAJOR-এর Student Count

**কী করছে:**  
প্রতিটি major-এর জন্য কতজন student আছে তা দেখাচ্ছে।

```sql
SELECT
    MAJOR,
    COUNT(*) AS ALL_MAJOR
FROM Student
GROUP BY MAJOR;
```

---

# ৩১. Last Record

**কী করছে:**  
সবচেয়ে বড় `STUDENT_ID`-এর record বের করছে।

```sql
SELECT *
FROM Student
WHERE STUDENT_ID = (
    SELECT MAX(STUDENT_ID)
    FROM Student
);
```

### Important

এটি table-এর physically "last row" নয়।

এটি highest `STUDENT_ID`-এর row।

---

# ৩২. First Record

**কী করছে:**  
সবচেয়ে ছোট `STUDENT_ID`-এর record বের করছে।

```sql
SELECT *
FROM Student
WHERE STUDENT_ID = (
    SELECT MIN(STUDENT_ID)
    FROM Student
);
```

---

# ৩৩. Last 5 Records

**কী করছে:**  
প্রথমে ID descending করে শেষের 5টি record নেয়। তারপর outer query-তে ascending order-এ দেখায়।

```sql
SELECT *
FROM (
    SELECT *
    FROM Student
    ORDER BY STUDENT_ID DESC
    LIMIT 5
) AS subquery
ORDER BY STUDENT_ID ASC;
```

---

# ৩৪. Top 3 Distinct GPA

**কী করছে:**  
Correlated subquery ব্যবহার করে GPA-এর ranking বের করছে এবং top 3 distinct GPA return করছে।

```sql
SELECT DISTINCT
    s1.GPA
FROM Student s1
WHERE 3 >= (
    SELECT COUNT(DISTINCT s2.GPA)
    FROM Student s2
    WHERE s1.GPA <= s2.GPA
)
ORDER BY s1.GPA DESC;
```

---

# ৩৫. Bottom 3 Distinct GPA

**কী করছে:**  
প্রতিটি GPA-এর নিচে বা সমান কতগুলো distinct GPA আছে তা count করে সবচেয়ে ছোট তিনটি GPA বের করছে।

```sql
SELECT DISTINCT
    s1.GPA
FROM Student s1
WHERE 3 >= (
    SELECT COUNT(DISTINCT s2.GPA)
    FROM Student s2
    WHERE s1.GPA >= s2.GPA
)
ORDER BY s1.GPA ASC;
```

---

# ৩৬. Second Highest Distinct GPA

**কী করছে:**  
প্রতিটি GPA-এর চেয়ে বড় বা সমান distinct GPA count করছে। Count 2 হলে সেটি second highest distinct GPA।

```sql
SELECT DISTINCT
    s1.GPA
FROM Student s1
WHERE 2 = (
    SELECT COUNT(DISTINCT s2.GPA)
    FROM Student s2
    WHERE s1.GPA <= s2.GPA
)
ORDER BY s1.GPA DESC;
```

---

# ৩৭. প্রতিটি MAJOR-এর Highest GPA

**কী করছে:**  
Major অনুযায়ী group করে প্রতিটি major-এর highest GPA বের করছে।

```sql
SELECT
    MAJOR,
    MAX(GPA) AS MAX_GPA
FROM Student
GROUP BY MAJOR;
```

---

# ৩৮. Highest GPA পাওয়া Students

**কী করছে:**  
Subquery দিয়ে প্রথমে maximum GPA বের করছে। তারপর সেই GPA-এর সমান সব student return করছে।

```sql
SELECT
    FIRST_NAME,
    LAST_NAME,
    GPA
FROM Student
WHERE GPA = (
    SELECT MAX(GPA)
    FROM Student
);
```

একাধিক student-এর একই highest GPA থাকলে সবাই return হবে।

---

# ৩৯. Current Date and Time

**কী করছে:**  
বর্তমান date এবং current date-time দেখাচ্ছে।

```sql
SELECT
    CURRENT_DATE AS current_date,
    CURRENT_TIMESTAMP AS current_timestamp;
```

---

# ৪০. Table Clone

**কী করছে:**  
`Student` table-এর query result থেকে একটি নতুন `CloneTable` তৈরি করছে।

```sql
CREATE TABLE CloneTable AS
SELECT *
FROM Student;
```

এটি simple testing বা data copy-এর জন্য ব্যবহার করা যায়।

তবে এটি original table-এর সব indexes, triggers বা constraints copy করবে—এমন ধরে নেওয়া যাবে না।

---

# ৪১. Computer Science Students-এর GPA Update

**কী করছে:**  
শুধু `Computer Science` major-এর students-এর GPA `7.5` করছে।

```sql
UPDATE Student
SET GPA = 7.5
WHERE MAJOR = 'Computer Science';
```

### খুব গুরুত্বপূর্ণ

`WHERE` বাদ দিলে:

```sql
UPDATE Student
SET GPA = 7.5;
```

সব student-এর GPA পরিবর্তন হয়ে যাবে।

---

# ৪২. প্রতিটি MAJOR-এর Average GPA

**কী করছে:**  
Major অনুযায়ী group করে প্রতিটি major-এর average GPA বের করছে।

```sql
SELECT
    MAJOR,
    AVG(GPA) AS AVERAGE_GPA
FROM Student
GROUP BY MAJOR;
```

---

# ৪৩. Top 3 Students

**কী করছে:**  
Highest GPA থেকে sort করে প্রথম 3 students return করছে।

```sql
SELECT *
FROM Student
ORDER BY GPA DESC
LIMIT 3;
```

---

# ৪৪. GPA > 7.5 Student Count per MAJOR

**কী করছে:**  
প্রথমে GPA `7.5`-এর বেশি students filter করছে। এরপর major অনুযায়ী group করে count করছে।

```sql
SELECT
    MAJOR,
    COUNT(*) AS HIGH_GPA_COUNT
FROM Student
WHERE GPA > 7.5
GROUP BY MAJOR;
```

### চিন্তার ধাপ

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

# ৪৫. Jack Smith-এর Same GPA

**কী করছে:**  
Subquery দিয়ে Jack Smith-এর GPA বের করছে। তারপর সেই GPA-এর সমান GPA যাদের, তাদের return করছে।

```sql
SELECT *
FROM Student
WHERE GPA = (
    SELECT GPA
    FROM Student
    WHERE STUDENT_ID = 201
);
```
## 46. Find the Second Highest Salary

**Question:** Write a SQL query to find the second highest salary from the `employees` table.

**Approach 1: Using `MAX()` and a Subquery**

This query first finds the highest salary, excludes it, and then finds the maximum salary among the remaining records.

```sql
SELECT MAX(salary) AS second_largest_salary
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

**How It Works:**

1. The inner query finds the highest salary using `MAX(salary)`.
2. The `WHERE` condition excludes the highest salary.
3. The outer `MAX()` finds the highest salary among the remaining records.
4. The result is the second-highest **distinct salary**.

**Approach 2: Using `DENSE_RANK()`**

This approach ranks salaries in descending order. It is useful when duplicate salaries exist and you want to find the second-highest distinct salary.

```sql
SELECT salary
FROM (
    SELECT
        salary,
        DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
    FROM employees
) AS ranked_salaries
WHERE salary_rank = 2;
```

**How It Works:**

- `DENSE_RANK()` assigns the same rank to duplicate salaries.
- The highest salary receives rank `1`.
- The second-highest distinct salary receives rank `2`.
- The outer query returns the salary with rank `2`.

**Interview Tip:**

For a basic interview question, the `MAX()` with subquery approach is a simple and effective answer. If the interviewer asks about duplicate salaries or ranking, demonstrate the `DENSE_RANK()` approach.

---

## ৪৬. দ্বিতীয় সর্বোচ্চ Salary বের করা

**প্রশ্ন:** `employees` টেবিল থেকে দ্বিতীয় সর্বোচ্চ salary বের করার জন্য SQL query লিখো।

**`MAX()` এবং Subquery ব্যবহার করে**

এই query প্রথমে সর্বোচ্চ salary বের করে, তারপর সেটি বাদ দিয়ে বাকি salary-গুলোর মধ্যে সর্বোচ্চ salary বের করে।

```sql
SELECT MAX(salary) AS second_largest_salary
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

**কীভাবে কাজ করে:**

1. Inner query `MAX(salary)` ব্যবহার করে সর্বোচ্চ salary বের করে।
2. `WHERE` condition সর্বোচ্চ salary-টি বাদ দেয়।
3. Outer query বাকি salary-গুলোর মধ্যে সর্বোচ্চ salary বের করে।
4. Result হিসেবে দ্বিতীয় সর্বোচ্চ **distinct salary** পাওয়া যায়।

---

# SQL Interview-এ Query কীভাবে চিন্তা করবে

45টি query মুখস্থ করার চেয়ে নিচের patterns বুঝতে পারা বেশি গুরুত্বপূর্ণ।

## ১. Filter করতে হবে?

```text
WHERE
```

```sql
SELECT *
FROM Student
WHERE GPA > 8.0;
```

---

## ২. Unique value?

```text
DISTINCT
```

```sql
SELECT DISTINCT MAJOR
FROM Student;
```

---

## ৩. Count?

```text
COUNT()
```

```sql
SELECT COUNT(*)
FROM Student;
```

---

## ৪. Group অনুযায়ী calculation?

```text
GROUP BY + Aggregate Function
```

```sql
SELECT
    MAJOR,
    AVG(GPA)
FROM Student
GROUP BY MAJOR;
```

---

## ৫. Group filter?

```text
HAVING
```

```sql
SELECT
    MAJOR,
    COUNT(*)
FROM Student
GROUP BY MAJOR
HAVING COUNT(*) > 3;
```

---

## ৬. দুই table combine?

```text
JOIN
```

```sql
SELECT
    s.FIRST_NAME,
    sc.SCHOLARSHIP_AMOUNT
FROM Student s
INNER JOIN Scholarship sc
    ON s.STUDENT_ID = sc.STUDENT_REF_ID;
```

---

## ৭. Left table-এর সব record রাখতে হবে?

```text
LEFT JOIN
```

```sql
SELECT
    s.FIRST_NAME,
    sc.SCHOLARSHIP_AMOUNT
FROM Student s
LEFT JOIN Scholarship sc
    ON s.STUDENT_ID = sc.STUDENT_REF_ID;
```

---

## ৮. Highest / Lowest?

```text
MAX()
MIN()
```

```sql
SELECT MAX(GPA)
FROM Student;
```

---

## ৯. Top N?

```text
ORDER BY DESC + LIMIT
```

```sql
SELECT *
FROM Student
ORDER BY GPA DESC
LIMIT 5;
```

---

## ১০. Nth Highest?

এখানে প্রথমে decide করবে:

```text
Nth row?
```

নাকি:

```text
Nth distinct value?
```

### Nth row

```sql
SELECT GPA
FROM Student
ORDER BY GPA DESC
OFFSET 4
LIMIT 1;
```

### Nth distinct GPA

```sql
SELECT DISTINCT GPA
FROM Student
ORDER BY GPA DESC
OFFSET 4
LIMIT 1;
```

---

## ১১. Same Value?

```text
SELF JOIN
```

```sql
SELECT DISTINCT
    s1.*
FROM Student s1
JOIN Student s2
    ON s1.GPA = s2.GPA
   AND s1.STUDENT_ID <> s2.STUDENT_ID;
```

---

## ১২. Related Record নেই?

`NOT EXISTS` একটি গুরুত্বপূর্ণ pattern।

```sql
SELECT
    s.STUDENT_ID
FROM Student s
WHERE NOT EXISTS (
    SELECT 1
    FROM Scholarship sc
    WHERE sc.STUDENT_REF_ID = s.STUDENT_ID
);
```

---

## ১৩. Odd / Even?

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

---

## ১৪. String Operation?

মনে রাখবে:

```text
UPPER()
LOWER()
SUBSTRING()
REPLACE()
LENGTH()
CONCAT()
POSITION()
```

---

# Final SQL Interview Thinking Framework

Interview-এ query দেখেই code লেখা শুরু করবে না।

প্রথমে requirement ভাঙবে:

```text
1. কী data দরকার?
        ↓
2. কোন table-এ data আছে?
        ↓
3. Row filter করতে হবে?
        ↓
4. DISTINCT লাগবে?
        ↓
5. JOIN লাগবে?
        ↓
6. GROUP BY লাগবে?
        ↓
7. Aggregate function লাগবে?
        ↓
8. Group filter করতে হবে?
        ↓
9. ORDER BY লাগবে?
        ↓
10. LIMIT/OFFSET লাগবে?
        ↓
11. Subquery লাগবে?
```

### Example

Question:

> Find majors having more than 3 students with GPA greater than 7.5.

প্রথমে চিন্তা:

```text
Student table
      ↓
GPA > 7.5 filter
      ↓
Group by MAJOR
      ↓
Count students
      ↓
Count > 3
```

তারপর query:

```sql
SELECT
    MAJOR,
    COUNT(*) AS student_count
FROM Student
WHERE GPA > 7.5
GROUP BY MAJOR
HAVING COUNT(*) > 3;
```
