# PostgreSQL JOINs — Learning Guide

## English

A `JOIN` is used to combine rows from two or more tables based on a related column.

For learning, we will use the same `students` and `enrollments` tables for most JOIN examples. This makes it easier to understand how the result changes when we switch from `INNER JOIN` to `LEFT JOIN`, `RIGHT JOIN`, and `FULL JOIN`.

---

# 1. Create the Learning Tables

## 1.1 Create `students` Table

**Description:**  
This table stores basic information about students. `student_id` uniquely identifies each student and will be used to connect students with their enrollments.

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    age INT,
    city VARCHAR(50)
);
```

---

## 1.2 Insert Student Data

**Description:**  
These sample records give us five students. Later, we will use them to understand which students have enrollments and which students do not.

```sql
INSERT INTO students (
    student_id,
    student_name,
    age,
    city
)
VALUES
(101, 'James Carter', 22, 'New York'),
(102, 'Emily Johnson', 21, 'Chicago'),
(103, 'Michael Brown', 23, 'Dallas'),
(104, 'Sophia Davis', 20, 'Boston'),
(105, 'Daniel Wilson', 24, 'Houston');
```

---

## 1.3 Create `enrollments` Table

**Description:**  
This table stores course enrollment information. `student_id` represents the student who enrolled in a course.

```sql
CREATE TABLE enrollments (
    enrollment_id INT PRIMARY KEY,
    student_id INT,
    course_id INT,
    course_name VARCHAR(100)
);
```

---

## 1.4 Insert Enrollment Data

**Description:**  
These records intentionally contain both matching and unmatched `student_id` values. `101`, `102`, and `103` exist in the `students` table, while `106` does not. This helps us understand the difference between different JOIN types.

```sql
INSERT INTO enrollments (
    enrollment_id,
    student_id,
    course_id,
    course_name
)
VALUES
(1, 101, 501, 'Database Systems'),
(2, 101, 502, 'Computer Networks'),
(3, 102, 503, 'Operating Systems'),
(4, 103, 504, 'Software Engineering'),
(5, 106, 505, 'Artificial Intelligence');
```

---

# 2. INNER JOIN

## 2.1 Basic INNER JOIN

**Description:**  
This query combines `students` and `enrollments` using `student_id`. `INNER JOIN` returns only the rows where a matching `student_id` exists in both tables.

```sql
SELECT
    s.student_name,
    e.course_name
FROM students s
INNER JOIN enrollments e
    ON s.student_id = e.student_id;
```

### Expected Result

| student_name | course_name |
|---|---|
| James Carter | Database Systems |
| James Carter | Computer Networks |
| Emily Johnson | Operating Systems |
| Michael Brown | Software Engineering |

**Why are Sophia Davis and Daniel Wilson missing?**  
Because they do not have matching records in `enrollments`.

**Why is Artificial Intelligence missing?**  
Because `student_id = 106` does not exist in `students`.

---

## 2.2 INNER JOIN with WHERE

**Description:**  
This query first joins students with their enrollments and then filters the result to show only students enrolled in `Database Systems`.

```sql
SELECT
    s.student_name,
    e.course_name
FROM students s
INNER JOIN enrollments e
    ON s.student_id = e.student_id
WHERE e.course_name = 'Database Systems';
```

### Expected Result

| student_name | course_name |
|---|---|
| James Carter | Database Systems |

### Important Learning Point

`ON` determines **how the tables are related**.

`WHERE` determines **which rows we want from the joined result**.

---

# 3. LEFT JOIN

## 3.1 Basic LEFT JOIN

**Description:**  
This query keeps **all students** from the `students` table and adds their enrollment information when a matching record exists. If a student has no enrollment, the enrollment columns become `NULL`.

```sql
SELECT
    s.student_name,
    e.course_name
FROM students s
LEFT JOIN enrollments e
    ON s.student_id = e.student_id;
```

### Expected Result

| student_name | course_name |
|---|---|
| James Carter | Database Systems |
| James Carter | Computer Networks |
| Emily Johnson | Operating Systems |
| Michael Brown | Software Engineering |
| Sophia Davis | NULL |
| Daniel Wilson | NULL |

### Why use LEFT JOIN?

Suppose the requirement is:

> "Show every student, even if they have not enrolled in any course."

Then `LEFT JOIN` is appropriate.

---

## 3.2 Find Students Without Enrollment

**Description:**  
This query finds students who do not have any matching enrollment record. The `LEFT JOIN` keeps all students, and `WHERE e.enrollment_id IS NULL` selects only those without a matching enrollment.

```sql
SELECT
    s.student_name
FROM students s
LEFT JOIN enrollments e
    ON s.student_id = e.student_id
WHERE e.enrollment_id IS NULL;
```

### Expected Result

| student_name |
|---|
| Sophia Davis |
| Daniel Wilson |

### Important Pattern

This is a very common SQL pattern:

```text
LEFT JOIN
    ↓
WHERE right_table.id IS NULL
    ↓
Find records with no matching record
```

---

# 4. RIGHT JOIN

## 4.1 Basic RIGHT JOIN

**Description:**  
This query keeps **all enrollment records** and tries to find the corresponding student. If an enrollment does not have a matching student, the student columns become `NULL`.

```sql
SELECT
    s.student_name,
    e.course_name
FROM students s
RIGHT JOIN enrollments e
    ON s.student_id = e.student_id;
```

### Expected Result

| student_name | course_name |
|---|---|
| James Carter | Database Systems |
| James Carter | Computer Networks |
| Emily Johnson | Operating Systems |
| Michael Brown | Software Engineering |
| NULL | Artificial Intelligence |

### Why is `student_name` NULL?

Because `enrollments` contains:

```text
student_id = 106
```

but the `students` table does not contain student `106`.

### Learning Point

`RIGHT JOIN` means:

> "Keep everything from the right table."

Here, `enrollments` is the right table.

---

# 5. FULL OUTER JOIN

## 5.1 Basic FULL JOIN

**Description:**  
This query keeps **all rows from both tables**. Matching records are combined, while unmatched records from either side are still returned with `NULL` for the missing side.

```sql
SELECT
    s.student_name,
    e.course_name
FROM students s
FULL JOIN enrollments e
    ON s.student_id = e.student_id;
```

### Expected Result

| student_name | course_name |
|---|---|
| James Carter | Database Systems |
| James Carter | Computer Networks |
| Emily Johnson | Operating Systems |
| Michael Brown | Software Engineering |
| Sophia Davis | NULL |
| Daniel Wilson | NULL |
| NULL | Artificial Intelligence |

### Think About It Like This

```text
students                  enrollments

101 ───────────────────── 101   ✓
102 ───────────────────── 102   ✓
103 ───────────────────── 103   ✓
104 ───── no match
105 ───── no match
106 ───── no match ────── 106
```

`FULL JOIN` keeps everything from both sides.

---

## 5.2 Find Only Unmatched Records

**Description:**  
This query uses `FULL JOIN` but filters out the matching rows. Therefore, it shows only records that exist in one table but have no corresponding record in the other table.

```sql
SELECT
    s.student_name,
    e.course_name
FROM students s
FULL JOIN enrollments e
    ON s.student_id = e.student_id
WHERE s.student_id IS NULL
   OR e.student_id IS NULL;
```

### Expected Result

| student_name | course_name |
|---|---|
| Sophia Davis | NULL |
| Daniel Wilson | NULL |
| NULL | Artificial Intelligence |

### Learning Point

The condition:

```sql
s.student_id IS NULL
OR e.student_id IS NULL
```

means:

> "Show me rows where one side does not have a matching record."

---

# 6. NATURAL JOIN

## 6.1 Basic NATURAL JOIN

**Description:**  
`NATURAL JOIN` automatically joins tables using columns that have the same name in both tables. In our tables, `student_id` is the common column, so PostgreSQL uses it automatically.

```sql
SELECT
    student_name,
    course_id,
    course_name
FROM students
NATURAL JOIN enrollments;
```

### Expected Result

| student_name | course_id | course_name |
|---|---:|---|
| James Carter | 501 | Database Systems |
| James Carter | 502 | Computer Networks |
| Emily Johnson | 503 | Operating Systems |
| Michael Brown | 504 | Software Engineering |

### Important Warning

`NATURAL JOIN` can be convenient for learning, but it can be risky in real projects because PostgreSQL automatically uses **all same-named columns**.

For production code, this is usually clearer:

```sql
SELECT
    s.student_name,
    e.course_id,
    e.course_name
FROM students s
INNER JOIN enrollments e
    ON s.student_id = e.student_id;
```

Here, we explicitly tell PostgreSQL which columns should be used for the relationship.

---

# 7. SELF JOIN

A `SELF JOIN` means joining a table with itself.

We need a different example because a student table does not naturally demonstrate a hierarchical relationship.

## 7.1 Create Employees Table

**Description:**  
This table stores employees and their managers. `manager_id` contains the `employee_id` of another employee in the same table.

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50),
    manager_id INT
);
```

---

## 7.2 Insert Employee Data

**Description:**  
These records create an employee-manager hierarchy. John is the manager of Alice and David, while Alice is the manager of Emma and Michael.

```sql
INSERT INTO employees (
    employee_id,
    employee_name,
    manager_id
)
VALUES
(1, 'John Smith', NULL),
(2, 'Alice Brown', 1),
(3, 'David Wilson', 1),
(4, 'Emma Davis', 2),
(5, 'Michael Taylor', 2);
```

---

## 7.3 Basic SELF JOIN

**Description:**  
The same `employees` table is used twice: `e` represents the employee and `m` represents the manager. The query connects `e.manager_id` with `m.employee_id` to find each employee's manager.

```sql
SELECT
    e.employee_name AS employee,
    m.employee_name AS manager
FROM employees e
INNER JOIN employees m
    ON e.manager_id = m.employee_id;
```

### Expected Result

| employee | manager |
|---|---|
| Alice Brown | John Smith |
| David Wilson | John Smith |
| Emma Davis | Alice Brown |
| Michael Taylor | Alice Brown |

### How to Understand It

Think of the same table as two logical tables:

```text
employees e                 employees m
(Employee)                  (Manager)

e.manager_id  ───────────→  m.employee_id
```

The table is physically the same, but we give it two aliases so we can compare different rows within that table.

---

## 7.4 SELF JOIN with WHERE

**Description:**  
This query finds employees whose manager is `John Smith`. The JOIN establishes the employee-manager relationship, while `WHERE` filters the manager.

```sql
SELECT
    e.employee_name AS employee,
    m.employee_name AS manager
FROM employees e
INNER JOIN employees m
    ON e.manager_id = m.employee_id
WHERE m.employee_name = 'John Smith';
```

### Expected Result

| employee | manager |
|---|---|
| Alice Brown | John Smith |
| David Wilson | John Smith |

---

# 8. JOIN Comparison

| JOIN | What does it keep? |
|---|---|
| `INNER JOIN` | Only matching rows |
| `LEFT JOIN` | All rows from left table + matching rows from right |
| `RIGHT JOIN` | All rows from right table + matching rows from left |
| `FULL JOIN` | All rows from both tables |
| `NATURAL JOIN` | Matching rows using same-named columns |
| `SELF JOIN` | Rows from the same table related to other rows |

---

# 9. How to Think About JOINs

Before writing a JOIN, ask four questions.

### Step 1 — Which tables do I need?

Example:

```text
students
enrollments
```

### Step 2 — How are they related?

```text
students.student_id
        ↓
enrollments.student_id
```

### Step 3 — Which records must remain?

Ask:

```text
Only matching?
All students?
All enrollments?
Everything from both?
```

This determines the JOIN type.

### Step 4 — Do I need additional filtering?

If yes, use `WHERE`.

For example:

```sql
WHERE e.course_name = 'Database Systems';
```

---

---

# বাংলা — PostgreSQL JOIN শেখার গাইড

`JOIN` ব্যবহার করা হয় একাধিক table-এর related data একসাথে দেখানোর জন্য।

এই শেখার ক্ষেত্রে আমরা একই `students` এবং `enrollments` table ব্যবহার করব, যাতে JOIN পরিবর্তন করলে result কীভাবে পরিবর্তিত হয় তা সহজে বোঝা যায়।

---

# ১. Learning Tables তৈরি

## ১.১ `students` Table তৈরি

**কী করছে:**  
এই table-এ student-এর basic information রাখা হচ্ছে। `student_id` প্রত্যেক student-কে uniquely identify করবে এবং পরে `enrollments` table-এর সাথে relationship তৈরি করতে ব্যবহার হবে।

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    age INT,
    city VARCHAR(50)
);
```

---

## ১.২ Student Data Insert

**কী করছে:**  
এখানে পাঁচজন student insert করা হচ্ছে। পরে JOIN ব্যবহার করে দেখব কার enrollment আছে এবং কার নেই।

```sql
INSERT INTO students (
    student_id,
    student_name,
    age,
    city
)
VALUES
(101, 'James Carter', 22, 'New York'),
(102, 'Emily Johnson', 21, 'Chicago'),
(103, 'Michael Brown', 23, 'Dallas'),
(104, 'Sophia Davis', 20, 'Boston'),
(105, 'Daniel Wilson', 24, 'Houston');
```

---

## ১.৩ `enrollments` Table তৈরি

**কী করছে:**  
এই table-এ student কোন course-এ enrollment করেছে সেই information রাখা হচ্ছে। `student_id` দিয়ে student-এর সাথে enrollment-এর relationship তৈরি হবে।

```sql
CREATE TABLE enrollments (
    enrollment_id INT PRIMARY KEY,
    student_id INT,
    course_id INT,
    course_name VARCHAR(100)
);
```

---

## ১.৪ Enrollment Data Insert

**কী করছে:**  
এখানে ইচ্ছাকৃতভাবে matching এবং unmatched দুই ধরনের data রাখা হয়েছে। `101`, `102`, `103` students table-এ আছে, কিন্তু `106` নেই। এতে বিভিন্ন JOIN ভালোভাবে বোঝা যাবে।

```sql
INSERT INTO enrollments (
    enrollment_id,
    student_id,
    course_id,
    course_name
)
VALUES
(1, 101, 501, 'Database Systems'),
(2, 101, 502, 'Computer Networks'),
(3, 102, 503, 'Operating Systems'),
(4, 103, 504, 'Software Engineering'),
(5, 106, 505, 'Artificial Intelligence');
```

---

# ২. INNER JOIN

## ২.১ Basic INNER JOIN

**কী করছে:**  
`students` এবং `enrollments` table-কে `student_id` দিয়ে join করছে। `INNER JOIN` শুধু সেই rows return করবে যেগুলোর দুই table-এই matching `student_id` আছে।

```sql
SELECT
    s.student_name,
    e.course_name
FROM students s
INNER JOIN enrollments e
    ON s.student_id = e.student_id;
```

### সহজভাবে

```text
students                 enrollments

101  ──────────────────  101   ✓
102  ──────────────────  102   ✓
103  ──────────────────  103   ✓
104  ───── no match
105  ───── no match
106  ───── no match ────  106
```

তাই `INNER JOIN` শুধু `101`, `102`, `103`-এর matching data দেখাবে।

---

## ২.২ INNER JOIN + WHERE

**কী করছে:**  
প্রথমে students এবং enrollments-এর matching records বের করছে। তারপর `WHERE` ব্যবহার করে শুধু `Database Systems` course-এর enrollment দেখাচ্ছে।

```sql
SELECT
    s.student_name,
    e.course_name
FROM students s
INNER JOIN enrollments e
    ON s.student_id = e.student_id
WHERE e.course_name = 'Database Systems';
```

### মনে রাখবে

```text
ON
→ Table দুটির relationship তৈরি করে।

WHERE
→ JOIN করার পর কোন rows দেখতে চাই তা filter করে।
```

---

# ৩. LEFT JOIN

## ৩.১ Basic LEFT JOIN

**কী করছে:**  
`students` table-এর **সব student** রাখবে। কোনো student-এর enrollment না থাকলে `course_name`-এ `NULL` দেখাবে।

```sql
SELECT
    s.student_name,
    e.course_name
FROM students s
LEFT JOIN enrollments e
    ON s.student_id = e.student_id;
```

### কেন Sophia এবং Daniel থাকবে?

কারণ `LEFT JOIN` বলছে:

> "বাম পাশের table-এর সব record রাখো।"

এখানে:

```text
LEFT TABLE  = students
RIGHT TABLE = enrollments
```

তাই enrollment না থাকলেও student থাকবে।

---

## ৩.২ Enrollment নেই এমন Student খোঁজা

**কী করছে:**  
প্রথমে সব student রাখছে। তারপর `e.enrollment_id IS NULL` দিয়ে যাদের কোনো matching enrollment নেই শুধু তাদের বের করছে।

```sql
SELECT
    s.student_name
FROM students s
LEFT JOIN enrollments e
    ON s.student_id = e.student_id
WHERE e.enrollment_id IS NULL;
```

### খুব গুরুত্বপূর্ণ Pattern

```text
LEFT JOIN
    ↓
WHERE right_table.id IS NULL
    ↓
যাদের matching record নেই তাদের খুঁজে বের করা
```

বাস্তব project-এ এই pattern অনেক ব্যবহার হয়।

---

# ৪. RIGHT JOIN

## ৪.১ Basic RIGHT JOIN

**কী করছে:**  
`enrollments` table-এর **সব enrollment** রাখবে। কোনো enrollment-এর matching student না থাকলে `student_name` হবে `NULL`।

```sql
SELECT
    s.student_name,
    e.course_name
FROM students s
RIGHT JOIN enrollments e
    ON s.student_id = e.student_id;
```

এখানে `enrollments` হলো right table।

তাই:

```text
RIGHT JOIN
    ↓
Right table-এর সব record রাখো
```

`student_id = 106`-এর কোনো student নেই, তাই:

```text
student_name = NULL
course_name  = Artificial Intelligence
```

---

# ৫. FULL OUTER JOIN

## ৫.১ Basic FULL JOIN

**কী করছে:**  
দুই table-এর **সব record** রাখছে। যেখানে matching আছে সেখানে data combine হবে, আর যেখানে matching নেই সেখানে অপর পাশের column-এ `NULL` থাকবে।

```sql
SELECT
    s.student_name,
    e.course_name
FROM students s
FULL JOIN enrollments e
    ON s.student_id = e.student_id;
```

### সহজভাবে

```text
LEFT TABLE-এর সব
        +
RIGHT TABLE-এর সব
        ↓
FULL JOIN
```

তাই:

```text
Sophia Davis       → enrollment নেই
Daniel Wilson      → enrollment নেই
Artificial Intelligence → student নেই
```

সবগুলো result-এ থাকবে।

---

## ৫.২ শুধু Unmatched Records বের করা

**কী করছে:**  
`FULL JOIN` দিয়ে দুই table-এর সব record নেওয়া হচ্ছে। তারপর `WHERE` দিয়ে শুধু যেসব record-এর এক পাশে matching data নেই সেগুলো রাখা হচ্ছে।

```sql
SELECT
    s.student_name,
    e.course_name
FROM students s
FULL JOIN enrollments e
    ON s.student_id = e.student_id
WHERE s.student_id IS NULL
   OR e.student_id IS NULL;
```

### এখানে কী হচ্ছে?

```text
s.student_id IS NULL
→ Student নেই

OR

e.student_id IS NULL
→ Enrollment নেই
```

অর্থাৎ:

> "যেখানে দুই table-এর মধ্যে এক পাশে data missing, শুধু সেগুলো দেখাও।"

---

# ৬. NATURAL JOIN

## ৬.১ Basic NATURAL JOIN

**কী করছে:**  
`NATURAL JOIN` দুই table-এর একই নামের column নিজে থেকে খুঁজে সেই column দিয়ে JOIN করে। আমাদের দুই table-এ `student_id` common হওয়ায় PostgreSQL সেটি ব্যবহার করবে।

```sql
SELECT
    student_name,
    course_id,
    course_name
FROM students
NATURAL JOIN enrollments;
```

### Important

`NATURAL JOIN` দেখতে সহজ হলেও production project-এ সাবধানতার সাথে ব্যবহার করা উচিত।

কারণ ভবিষ্যতে দুই table-এ নতুন একই নামের column যোগ হলে সেটিও JOIN condition-এর অংশ হয়ে যেতে পারে।

তাই সাধারণত explicit JOIN বেশি পরিষ্কার:

```sql
SELECT
    s.student_name,
    e.course_id,
    e.course_name
FROM students s
INNER JOIN enrollments e
    ON s.student_id = e.student_id;
```

এখানে আমরা পরিষ্কারভাবে বলে দিচ্ছি:

```text
students.student_id
        =
enrollments.student_id
```

---

# ৭. SELF JOIN

`SELF JOIN` মানে একই table-কে নিজের সাথেই JOIN করা।

Employee-manager relationship বোঝানোর জন্য এখানে আলাদা `employees` table ব্যবহার করব।

## ৭.১ `employees` Table তৈরি

**কী করছে:**  
Employee এবং তার manager-এর information একই table-এ রাখা হচ্ছে। `manager_id` অন্য একজন employee-এর `employee_id`-কে reference করছে।

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50),
    manager_id INT
);
```

---

## ৭.২ Employee Data Insert

**কী করছে:**  
এখানে employee hierarchy তৈরি করা হচ্ছে। John-এর manager নেই। Alice এবং David-এর manager John। আবার Emma এবং Michael-এর manager Alice।

```sql
INSERT INTO employees (
    employee_id,
    employee_name,
    manager_id
)
VALUES
(1, 'John Smith', NULL),
(2, 'Alice Brown', 1),
(3, 'David Wilson', 1),
(4, 'Emma Davis', 2),
(5, 'Michael Taylor', 2);
```

---

## ৭.৩ Basic SELF JOIN

**কী করছে:**  
একই `employees` table-কে দুইবার ব্যবহার করা হচ্ছে।

```text
e → employee
m → manager
```

তারপর:

```text
e.manager_id = m.employee_id
```

এর মাধ্যমে employee-এর manager বের করা হচ্ছে।

```sql
SELECT
    e.employee_name AS employee,
    m.employee_name AS manager
FROM employees e
INNER JOIN employees m
    ON e.manager_id = m.employee_id;
```

### সহজভাবে

```text
employees e                  employees m
(Employee)                   (Manager)

e.manager_id  ───────────→   m.employee_id
```

Table একই, কিন্তু alias আলাদা।

---

## ৭.৪ SELF JOIN + WHERE

**কী করছে:**  
Employee-manager relationship তৈরি করার পর `WHERE` দিয়ে শুধু যেসব employee-এর manager `John Smith`, তাদের বের করছে।

```sql
SELECT
    e.employee_name AS employee,
    m.employee_name AS manager
FROM employees e
INNER JOIN employees m
    ON e.manager_id = m.employee_id
WHERE m.employee_name = 'John Smith';
```

Result হবে:

```text
Alice Brown  → John Smith
David Wilson → John Smith
```

---

# ৮. JOIN গুলো কীভাবে মনে রাখবে?

| JOIN | সহজ অর্থ |
|---|---|
| `INNER JOIN` | দুই table-এ matching record চাই |
| `LEFT JOIN` | Left table-এর সব record চাই |
| `RIGHT JOIN` | Right table-এর সব record চাই |
| `FULL JOIN` | দুই table-এর সব record চাই |
| `NATURAL JOIN` | Same-name column দিয়ে automatic JOIN |
| `SELF JOIN` | একই table-এর row-কে অন্য row-এর সাথে JOIN |

---

# ৯. JOIN শেখার সবচেয়ে গুরুত্বপূর্ণ চিন্তার পদ্ধতি

প্রতিবার JOIN লেখার আগে নিজেকে ৪টি প্রশ্ন করো:

### ১. কোন table লাগবে?

```text
students
enrollments
```

### ২. তাদের relationship কী?

```text
students.student_id
        ↓
enrollments.student_id
```

### ৩. কোন records রাখতে চাই?

নিজেকে জিজ্ঞেস করো:

```text
শুধু matching?
সব students?
সব enrollments?
দুই table-এর সব?
```

এটার উত্তর থেকেই JOIN type নির্ধারণ হবে।

### ৪. কোনো additional filter দরকার?

যদি দরকার হয়:

```sql
WHERE e.course_name = 'Database Systems';
```

---
