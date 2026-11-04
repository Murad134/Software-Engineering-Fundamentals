# PostgreSQL Constraints & Data Integrity

**Purpose:** Understand how PostgreSQL constraints maintain data accuracy, consistency, and relationships between tables.

**Topics Covered:**
- Primary Key
- Foreign Key
- CHECK Constraint
- UNIQUE Constraint
- NOT NULL Constraint

---

# Part 1: English

## Table of Contents

1. [Primary Key](#1-primary-key)
2. [Foreign Key](#2-foreign-key)
3. [CHECK Constraint](#3-check-constraint)
4. [UNIQUE Constraint](#4-unique-constraint)
5. [NOT NULL Constraint](#5-not-null-constraint)
6. [Learning Checklist](#6-learning-checklist)

---

## 1. Primary Key

A **Primary Key** uniquely identifies each record in a table.

### Key Points

- Each table can have only one Primary Key constraint.
- A Primary Key can consist of one or multiple columns.
- Primary Key values must be unique.
- Primary Key columns cannot contain `NULL`.
- PostgreSQL automatically creates a unique index for a Primary Key.

### 1.1 Define Primary Key During Table Creation

**Description:** Creates a table with `OrderID` as its Primary Key to uniquely identify each order.

```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerName VARCHAR(50),
    OrderDate DATE
);
```

### 1.2 Define Primary Key Using Table-Level Constraint

**Description:** Defines a Primary Key using a separate table-level constraint declaration.

```sql
CREATE TABLE table_name (
    column1 data_type,
    column2 data_type,
    PRIMARY KEY (column1)
);
```

### 1.3 Add Primary Key to an Existing Table

**Description:** Adds a Primary Key constraint to the existing `OrderID` column.

```sql
ALTER TABLE Orders
ADD CONSTRAINT PK_Orders
PRIMARY KEY (OrderID);
```

**Important:** Before adding a Primary Key to an existing table, ensure that the target column contains no duplicate or `NULL` values.

---

## 2. Foreign Key

A **Foreign Key** establishes a relationship between two tables by ensuring that values in the child table reference existing values in the parent table.

It maintains **referential integrity** and prevents invalid references.

### Key Points

- Connects related tables.
- Prevents invalid references.
- Helps prevent orphan records.
- Supports actions such as `CASCADE`, `SET NULL`, and `RESTRICT`.
- Can be defined during table creation or added later using `ALTER TABLE`.

### 2.1 Define Foreign Key During Table Creation

**Description:** Creates a table with a Foreign Key that references the Primary Key of a parent table.

```sql
CREATE TABLE table_name (
    column1 data_type,
    column2 data_type,

    CONSTRAINT constraint_name
    FOREIGN KEY (column_name)
    REFERENCES parent_table(parent_column)
);
```

### 2.2 Add Foreign Key to an Existing Table

**Description:** Adds a Foreign Key constraint to an existing table and references a column in the parent table.

```sql
ALTER TABLE table_name
ADD CONSTRAINT constraint_name
FOREIGN KEY (column_name)
REFERENCES parent_table(parent_column);
```

### 2.3 Insert an Invalid Foreign Key

**Description:** Attempts to insert a course referencing a student ID that does not exist in the parent table.

```sql
INSERT INTO course (
    course_name,
    instructor_name,
    student_id
)
VALUES (
    'Computer Networks',
    'Dr. Miller',
    105
);
```

**Expected Behavior:** If `student_id = 105` does not exist in the `students` table, PostgreSQL rejects the insert because it violates the Foreign Key constraint.

### 2.4 Delete a Referenced Parent Record

**Description:** Attempts to delete a student who is referenced by a record in the child table.

```sql
DELETE FROM students
WHERE student_id = 101;
```

**Expected Behavior:** PostgreSQL prevents the deletion when the student is referenced by the child table and no suitable deletion action is configured.

### 2.5 Add Foreign Key to an Existing Table

**Description:** Creates an exams table without a Foreign Key constraint.

```sql
CREATE TABLE exams (
    exam_id INT PRIMARY KEY,
    student_id INT,
    marks INT
);
```

**Description:** Adds a Foreign Key that requires every referenced student ID to exist in the students table.

```sql
ALTER TABLE exams
ADD CONSTRAINT fk_exam_student
FOREIGN KEY (student_id)
REFERENCES students(student_id);
```

### 2.6 Insert an Invalid Foreign Key After Adding the Constraint

**Description:** Attempts to insert an exam record with a student ID that does not exist in the students table.

```sql
INSERT INTO exams
VALUES (201, 110, 90);
```

**Expected Behavior:** If `student_id = 110` does not exist in `students`, PostgreSQL rejects the insert.

### Foreign Key Actions

| Action | Description |
|---|---|
| CASCADE | Automatically propagates the configured update or deletion to related rows. |
| SET NULL | Sets the referencing Foreign Key value to NULL. |
| RESTRICT | Prevents the referenced operation when dependent rows exist. |
| NO ACTION | Checks referential integrity and rejects the operation if the constraint is violated. |

---

## 3. CHECK Constraint

A **CHECK Constraint** ensures that values inserted or updated in a table satisfy a specified condition.

It is used to enforce business rules at the database level.

### Key Points

- Prevents invalid values.
- Maintains data integrity.
- Supports column-level and table-level validation.
- Applies to both `INSERT` and `UPDATE` operations.

### 3.1 Define CHECK Constraint During Table Creation

**Description:** Creates a Products table where price must be greater than zero and stock cannot be negative.

```sql
CREATE TABLE Products (
    ProductID INT,
    ProductName VARCHAR(50),
    Price NUMERIC CHECK (Price > 0),
    Stock INT CHECK (Stock >= 0)
);
```

### 3.2 Insert Sample Records

**Description:** Inserts five product records that satisfy the defined CHECK conditions.

```sql
INSERT INTO Products VALUES
(101, 'Laptop', 75000, 10),
(102, 'Keyboard', 2500, 25),
(103, 'Mouse', 1200, 15),
(104, 'Monitor', 18000, 8),
(105, 'Printer', 15000, 12);
```

### 3.3 Insert Valid Data

**Description:** Inserts a product with a positive price and non-negative stock value.

```sql
INSERT INTO Products
VALUES (103, 'Mouse', 1200, 15);
```

**Expected Behavior:** The record satisfies both CHECK conditions and is inserted successfully.

### 3.4 Insert Invalid Data

**Description:** Attempts to insert a product with a negative price, violating the CHECK condition.

```sql
INSERT INTO Products
VALUES (104, 'Monitor', -25000, 5);
```

**Expected Behavior:** PostgreSQL rejects the insert because `Price > 0` is not satisfied.

### 3.5 Add CHECK Constraint to an Existing Table

**Description:** Creates an Orders table before adding a CHECK constraint.

```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerName VARCHAR(50),
    Quantity INT
);
```

**Description:** Adds a CHECK constraint that requires every order quantity to be greater than zero.

```sql
ALTER TABLE Orders
ADD CONSTRAINT chk_quantity
CHECK (Quantity > 0);
```

**Expected Behavior:** Future inserted or updated records must satisfy `Quantity > 0`.

---

## 4. UNIQUE Constraint

A **UNIQUE Constraint** ensures that values in a column or a combination of columns are unique across a table.

### Key Points

- Prevents duplicate values.
- A table can have multiple UNIQUE constraints.
- Can apply to one or multiple columns.
- Unlike a Primary Key, a UNIQUE column can contain `NULL` values unless `NOT NULL` is also specified.
- PostgreSQL creates a unique index to enforce the constraint.

### 4.1 Define UNIQUE Constraint During Table Creation

**Description:** Creates a users table where each username must be unique.

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    city VARCHAR(50)
);
```

**Description:** Inserts two users with different usernames, satisfying the UNIQUE constraint.

```sql
INSERT INTO users VALUES
(1, 'james01', 'New York'),
(2, 'emily02', 'Chicago');
```

### 4.2 Verify the UNIQUE Constraint

**Description:** Attempts to insert a user with a username that already exists.

```sql
INSERT INTO users
VALUES
(3, 'james01', 'Boston');
```

**Expected Behavior:** PostgreSQL rejects the insert because `james01` already exists.

### 4.3 Add UNIQUE Constraint to an Existing Table

**Description:** Creates a suppliers table before adding a UNIQUE constraint to its email column.

```sql
CREATE TABLE suppliers (
    supplier_id INT PRIMARY KEY,
    supplier_name VARCHAR(50),
    email VARCHAR(100)
);
```

**Description:** Adds a UNIQUE constraint to prevent duplicate supplier email addresses.

```sql
ALTER TABLE suppliers
ADD CONSTRAINT uq_supplier_email
UNIQUE (email);
```

### 4.4 Insert Duplicate Data After Adding UNIQUE

**Description:** Inserts the first supplier record with an email address.

```sql
INSERT INTO suppliers VALUES
(101, 'ABC Traders', 'contact@abc.com');
```

**Description:** Attempts to insert another supplier using the same email address.

```sql
INSERT INTO suppliers VALUES
(102, 'XYZ Supplies', 'contact@abc.com');
```

**Expected Behavior:** PostgreSQL rejects the second insert because the email already exists.

---

## 5. NOT NULL Constraint

A **NOT NULL Constraint** ensures that a column cannot store `NULL` values.

It is useful for fields that must always contain a value.

### Key Points

- Enforces mandatory fields.
- Prevents `NULL` values in specified columns.
- Improves data consistency.
- Can be defined during table creation or added later.

### 5.1 Define NOT NULL During Table Creation

**Description:** Creates an Employees table where EmployeeName is mandatory and cannot contain NULL.

```sql
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    EmployeeName VARCHAR(50) NOT NULL,
    Department VARCHAR(50),
    Salary NUMERIC
);
```

**Description:** Inserts two employee records with valid, non-NULL employee names.

```sql
INSERT INTO Employees VALUES
(101, 'James Carter', 'Sales', 55000),
(102, 'Emily Johnson', 'Finance', 62000);
```

### 5.2 Insert NULL into a NOT NULL Column

**Description:** Attempts to insert an employee with a NULL name, violating the NOT NULL constraint.

```sql
INSERT INTO Employees
VALUES
(103, NULL, 'Marketing', 48000);
```

**Expected Behavior:** PostgreSQL rejects the insert because `EmployeeName` cannot contain NULL.

### 5.3 Remove NOT NULL from an Existing Column

**Description:** Removes the NOT NULL constraint from the EmployeeName column.

```sql
ALTER TABLE Employees
ALTER COLUMN EmployeeName
DROP NOT NULL;
```

### 5.4 Insert NULL After Removing NOT NULL

**Description:** Inserts an employee with a NULL name after the NOT NULL constraint has been removed.

```sql
INSERT INTO Employees
VALUES
(103, NULL, 'Marketing', 48000);
```

**Expected Behavior:** PostgreSQL allows the insert because the EmployeeName column no longer has the NOT NULL constraint.

---

## 6. Learning Checklist

- [ ] Understand why a Primary Key is needed.
- [ ] Define a Primary Key during table creation.
- [ ] Add a Primary Key to an existing table.
- [ ] Understand parent and child table relationships.
- [ ] Define and add Foreign Key constraints.
- [ ] Understand Foreign Key actions: CASCADE, SET NULL, RESTRICT, and NO ACTION.
- [ ] Prevent invalid references using Foreign Keys.
- [ ] Define CHECK constraints for business rules.
- [ ] Test valid and invalid values using CHECK.
- [ ] Add CHECK constraints to existing tables.
- [ ] Understand UNIQUE versus PRIMARY KEY.
- [ ] Prevent duplicate values using UNIQUE.
- [ ] Understand how UNIQUE handles NULL values.
- [ ] Enforce mandatory fields using NOT NULL.
- [ ] Add and remove NOT NULL constraints using ALTER TABLE.

### Important Comparison

| Constraint | Main Purpose | Allows NULL? |
|---|---|---|
| PRIMARY KEY | Uniquely identifies each row | No |
| FOREIGN KEY | Maintains relationships between tables | Yes, unless NOT NULL is also specified |
| UNIQUE | Prevents duplicate values | Yes, by default |
| CHECK | Enforces a specified condition | Yes, unless NOT NULL is also specified |
| NOT NULL | Requires a value in a column | No |

---

# Part 2: বাংলা

## ১. Primary Key

**Primary Key** একটি table-এর প্রতিটি record-কে uniquely identify করে।

### গুরুত্বপূর্ণ বিষয়

- একটি table-এ একটি Primary Key constraint থাকতে পারে।
- Primary Key একটি বা একাধিক column নিয়ে গঠিত হতে পারে।
- Primary Key-এর value duplicate হতে পারবে না।
- Primary Key-তে `NULL` রাখা যায় না।
- PostgreSQL স্বয়ংক্রিয়ভাবে unique index তৈরি করে।

### ১.১ Table তৈরি করার সময় Primary Key নির্ধারণ

**বর্ণনা:** Orders table তৈরি করে এবং OrderID-কে Primary Key হিসেবে নির্ধারণ করে।

```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerName VARCHAR(50),
    OrderDate DATE
);
```

### ১.২ Table-Level Constraint ব্যবহার করে Primary Key

**বর্ণনা:** Column definition-এর বাইরে আলাদাভাবে Primary Key constraint নির্ধারণ করে।

```sql
CREATE TABLE table_name (
    column1 data_type,
    column2 data_type,
    PRIMARY KEY (column1)
);
```

### ১.৩ Existing Table-এ Primary Key যোগ করা

**বর্ণনা:** আগে থেকে তৈরি Orders table-এর OrderID column-এ Primary Key যোগ করে।

```sql
ALTER TABLE Orders
ADD CONSTRAINT PK_Orders
PRIMARY KEY (OrderID);
```

**মনে রাখবে:** Existing table-এ Primary Key যোগ করার আগে সংশ্লিষ্ট column-এ duplicate এবং `NULL` value থাকা যাবে না।

---

## ২. Foreign Key

**Foreign Key** দুটি table-এর মধ্যে relationship তৈরি করে। এটি নিশ্চিত করে যে child table-এর value parent table-এর existing record-কে reference করছে।

এটি database-এর **Referential Integrity** বজায় রাখে।

### গুরুত্বপূর্ণ বিষয়

- দুটি related table-এর মধ্যে relationship তৈরি করে।
- Invalid reference প্রতিরোধ করে।
- Orphan record প্রতিরোধ করতে সাহায্য করে।
- `CASCADE`, `SET NULL`, `RESTRICT`-এর মতো action support করে।
- Table তৈরির সময় অথবা পরে `ALTER TABLE` দিয়ে যোগ করা যায়।

### ২.১ Table তৈরি করার সময় Foreign Key নির্ধারণ

**বর্ণনা:** একটি table তৈরি করে যার Foreign Key parent table-এর column-কে reference করে।

```sql
CREATE TABLE table_name (
    column1 data_type,
    column2 data_type,

    CONSTRAINT constraint_name
    FOREIGN KEY (column_name)
    REFERENCES parent_table(parent_column)
);
```

### ২.২ Existing Table-এ Foreign Key যোগ করা

**বর্ণনা:** Existing table-এর একটি column-এ Foreign Key constraint যোগ করে।

```sql
ALTER TABLE table_name
ADD CONSTRAINT constraint_name
FOREIGN KEY (column_name)
REFERENCES parent_table(parent_column);
```

### ২.৩ Invalid Foreign Key Insert

**বর্ণনা:** এমন একটি course insert করার চেষ্টা করে যার student ID parent table-এ নেই।

```sql
INSERT INTO course (
    course_name,
    instructor_name,
    student_id
)
VALUES (
    'Computer Networks',
    'Dr. Miller',
    105
);
```

**Expected Behavior:** `students` table-এ `student_id = 105` না থাকলে PostgreSQL insert reject করবে।

### ২.৪ Referenced Parent Record Delete

**বর্ণনা:** Child table-এ reference থাকা একটি student record delete করার চেষ্টা করে।

```sql
DELETE FROM students
WHERE student_id = 101;
```

**Expected Behavior:** Student record-টি child table-এ reference করা থাকলে এবং উপযুক্ত deletion action নির্ধারণ করা না থাকলে PostgreSQL delete করতে বাধা দেবে।

### ২.৫ Existing Table-এ Foreign Key যোগ করা

**বর্ণনা:** Foreign Key ছাড়া একটি exams table তৈরি করে।

```sql
CREATE TABLE exams (
    exam_id INT PRIMARY KEY,
    student_id INT,
    marks INT
);
```

**বর্ণনা:** Exams table-এর student_id-কে students table-এর student_id-এর সাথে reference করায়।

```sql
ALTER TABLE exams
ADD CONSTRAINT fk_exam_student
FOREIGN KEY (student_id)
REFERENCES students(student_id);
```

### ২.৬ Foreign Key যোগ করার পর Invalid Data Insert

**বর্ণনা:** Students table-এ নেই এমন student ID ব্যবহার করে exam record insert করার চেষ্টা করে।

```sql
INSERT INTO exams
VALUES (201, 110, 90);
```

**Expected Behavior:** `students` table-এ `student_id = 110` না থাকলে PostgreSQL insert reject করবে।

### Foreign Key Actions

| Action | কাজ |
|---|---|
| CASCADE | নির্ধারিত update বা delete action related row-তেও প্রয়োগ করে। |
| SET NULL | Child table-এর Foreign Key value `NULL` করে দেয়। |
| RESTRICT | Referenced record-এর ওপর নির্ভরশীল row থাকলে operation প্রতিরোধ করে। |
| NO ACTION | Constraint violation হলে operation reject করে। |

---

## ৩. CHECK Constraint

**CHECK Constraint** নিশ্চিত করে যে insert অথবা update করা value নির্দিষ্ট condition পূরণ করছে।

এটি database level-এ business rule enforce করতে ব্যবহৃত হয়।

### গুরুত্বপূর্ণ বিষয়

- Invalid value প্রতিরোধ করে।
- Data integrity বজায় রাখে।
- Column-level এবং table-level validation করা যায়।
- `INSERT` এবং `UPDATE` উভয় ক্ষেত্রেই কাজ করে।

### ৩.১ Table তৈরি করার সময় CHECK Constraint নির্ধারণ

**বর্ণনা:** Products table তৈরি করে যেখানে Price অবশ্যই zero-এর বেশি এবং Stock negative হতে পারবে না।

```sql
CREATE TABLE Products (
    ProductID INT,
    ProductName VARCHAR(50),
    Price NUMERIC CHECK (Price > 0),
    Stock INT CHECK (Stock >= 0)
);
```

### ৩.২ Sample Records Insert

**বর্ণনা:** CHECK condition পূরণ করে এমন পাঁচটি product record insert করে।

```sql
INSERT INTO Products VALUES
(101, 'Laptop', 75000, 10),
(102, 'Keyboard', 2500, 25),
(103, 'Mouse', 1200, 15),
(104, 'Monitor', 18000, 8),
(105, 'Printer', 15000, 12);
```

### ৩.৩ Valid Data Insert

**বর্ণনা:** Positive price এবং non-negative stock-সহ একটি product insert করে।

```sql
INSERT INTO Products
VALUES (103, 'Mouse', 1200, 15);
```

**Expected Behavior:** Record-টি CHECK condition পূরণ করায় সফলভাবে insert হবে।

### ৩.৪ Invalid Data Insert

**বর্ণনা:** Negative price দিয়ে product insert করার চেষ্টা করে, যা CHECK condition ভঙ্গ করে।

```sql
INSERT INTO Products
VALUES (104, 'Monitor', -25000, 5);
```

**Expected Behavior:** `Price > 0` condition পূরণ না হওয়ায় PostgreSQL insert reject করবে।

### ৩.৫ Existing Table-এ CHECK Constraint যোগ করা

**বর্ণনা:** CHECK constraint যোগ করার আগে একটি Orders table তৈরি করে।

```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerName VARCHAR(50),
    Quantity INT
);
```

**বর্ণনা:** Quantity অবশ্যই zero-এর বেশি হতে হবে এমন CHECK constraint যোগ করে।

```sql
ALTER TABLE Orders
ADD CONSTRAINT chk_quantity
CHECK (Quantity > 0);
```

**Expected Behavior:** পরবর্তীতে insert অথবা update করা প্রতিটি record-এ `Quantity > 0` condition পূরণ করতে হবে।

---

## ৪. UNIQUE Constraint

**UNIQUE Constraint** নিশ্চিত করে যে একটি column অথবা একাধিক column-এর combination-এ duplicate value থাকবে না।

### গুরুত্বপূর্ণ বিষয়

- Duplicate value প্রতিরোধ করে।
- একটি table-এ একাধিক UNIQUE constraint থাকতে পারে।
- একটি অথবা একাধিক column-এর ওপর প্রয়োগ করা যায়।
- `NOT NULL` না থাকলে UNIQUE column-এ `NULL` রাখা যায়।
- PostgreSQL constraint enforce করার জন্য unique index তৈরি করে।

### ৪.১ Table তৈরি করার সময় UNIQUE Constraint নির্ধারণ

**বর্ণনা:** Users table তৈরি করে যেখানে প্রতিটি username অবশ্যই unique হতে হবে।

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    city VARCHAR(50)
);
```

**বর্ণনা:** আলাদা username ব্যবহার করে দুটি user record insert করে।

```sql
INSERT INTO users VALUES
(1, 'james01', 'New York'),
(2, 'emily02', 'Chicago');
```

### ৪.২ UNIQUE Constraint যাচাই

**বর্ণনা:** আগে থেকেই থাকা username ব্যবহার করে নতুন user insert করার চেষ্টা করে।

```sql
INSERT INTO users
VALUES
(3, 'james01', 'Boston');
```

**Expected Behavior:** `james01` আগে থেকেই থাকায় PostgreSQL insert reject করবে।

### ৪.৩ Existing Table-এ UNIQUE Constraint যোগ করা

**বর্ণনা:** Supplier-এর email column-এ UNIQUE constraint যোগ করার আগে suppliers table তৈরি করে।

```sql
CREATE TABLE suppliers (
    supplier_id INT PRIMARY KEY,
    supplier_name VARCHAR(50),
    email VARCHAR(100)
);
```

**বর্ণনা:** Supplier-এর email address duplicate হওয়া প্রতিরোধ করার জন্য UNIQUE constraint যোগ করে।

```sql
ALTER TABLE suppliers
ADD CONSTRAINT uq_supplier_email
UNIQUE (email);
```

### ৪.৪ UNIQUE Constraint যোগ করার পর Duplicate Data Insert

**বর্ণনা:** একটি email address ব্যবহার করে প্রথম supplier record insert করে।

```sql
INSERT INTO suppliers VALUES
(101, 'ABC Traders', 'contact@abc.com');
```

**বর্ণনা:** একই email address ব্যবহার করে দ্বিতীয় supplier record insert করার চেষ্টা করে।

```sql
INSERT INTO suppliers VALUES
(102, 'XYZ Supplies', 'contact@abc.com');
```

**Expected Behavior:** একই email address আগে থেকেই থাকায় PostgreSQL দ্বিতীয় insert reject করবে।

---

## ৫. NOT NULL Constraint

**NOT NULL Constraint** নিশ্চিত করে যে একটি column-এ কখনো `NULL` value রাখা যাবে না।

যেসব field-এ অবশ্যই value থাকতে হবে, সেগুলোর জন্য এটি ব্যবহার করা হয়।

### গুরুত্বপূর্ণ বিষয়

- Mandatory field enforce করে।
- নির্দিষ্ট column-এ `NULL` value প্রতিরোধ করে।
- Data consistency বজায় রাখে।
- Table তৈরির সময় অথবা পরে যোগ করা যায়।

### ৫.১ Table তৈরি করার সময় NOT NULL Constraint নির্ধারণ

**বর্ণনা:** Employees table তৈরি করে যেখানে EmployeeName অবশ্যই দিতে হবে এবং NULL হতে পারবে না।

```sql
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    EmployeeName VARCHAR(50) NOT NULL,
    Department VARCHAR(50),
    Salary NUMERIC
);
```

**বর্ণনা:** Valid এবং non-NULL employee name ব্যবহার করে দুটি employee record insert করে।

```sql
INSERT INTO Employees VALUES
(101, 'James Carter', 'Sales', 55000),
(102, 'Emily Johnson', 'Finance', 62000);
```

### ৫.২ NOT NULL Column-এ NULL Insert

**বর্ণনা:** EmployeeName-এ NULL দিয়ে record insert করার চেষ্টা করে, যা NOT NULL constraint ভঙ্গ করে।

```sql
INSERT INTO Employees
VALUES
(103, NULL, 'Marketing', 48000);
```

**Expected Behavior:** EmployeeName NULL হতে না পারায় PostgreSQL insert reject করবে।

### ৫.৩ Existing Column থেকে NOT NULL সরানো

**বর্ণনা:** EmployeeName column থেকে NOT NULL constraint সরিয়ে দেয়।

```sql
ALTER TABLE Employees
ALTER COLUMN EmployeeName
DROP NOT NULL;
```

### ৫.৪ NOT NULL সরানোর পর NULL Insert

**বর্ণনা:** NOT NULL constraint সরানোর পর EmployeeName-এ NULL দিয়ে নতুন employee record insert করে।

```sql
INSERT INTO Employees
VALUES
(103, NULL, 'Marketing', 48000);
```

**Expected Behavior:** EmployeeName column-এ আর NOT NULL constraint না থাকায় PostgreSQL insert allow করবে।

---