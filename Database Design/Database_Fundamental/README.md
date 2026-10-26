# Database Fundamentals — Beginner's Learning Guide
### Database Design & Database Management Systems

A beginner-friendly guide to understanding database fundamentals using a University Management System as a practical example.

## Learning Objectives

By completing this guide, you will understand:

- Database, DBMS, and RDBMS
- Database Schema, Table, Row, and Column
- Primary Key, Foreign Key, Candidate Key, and Composite Key
- UNIQUE, NOT NULL, CHECK, and DEFAULT constraints
- One-to-One, One-to-Many, and Many-to-Many relationships
- Entity Relationship Diagram (ERD)

**Example System:** University Management System  
**Database:** PostgreSQL

---

# Part 1: English Version

## 1. Database Fundamentals

### 1.1 What is a Database?

A **Database** is an organized collection of data that can be stored, accessed, managed, and updated efficiently.

**Example:** A university database may store:

- Student information
- Teacher information
- Course information
- Student enrollments
- Examination results

### 1.2 What is a DBMS?

A **Database Management System (DBMS)** is software used to create, store, retrieve, update, and manage databases.

**Examples:**

- PostgreSQL
- MySQL
- Microsoft SQL Server
- Oracle Database
- SQLite

**Why do we need a DBMS?**

- Store and organize data.
- Retrieve data efficiently.
- Enforce data integrity.
- Control access and permissions.
- Manage concurrent transactions.
- Support backup and recovery.

### 1.3 What is an RDBMS?

A **Relational Database Management System (RDBMS)** is a type of DBMS that organizes data into related tables consisting of rows and columns.

Tables can be connected through keys and relationships.

**Examples:** PostgreSQL, MySQL, SQL Server, Oracle Database.

| Concept | Meaning |
|---|---|
| Database | Organized collection of data |
| DBMS | Software for managing databases |
| RDBMS | DBMS based on the relational model |

---

## 2. Database Structure

### 2.1 What is a Database Schema?

A **Database Schema** defines the structure of a database, including tables, columns, data types, constraints, relationships, and other database objects.

Example:

```sql
CREATE SCHEMA university;
```

In PostgreSQL, a schema is a namespace inside a database.

### 2.2 What is a Table?

A **Table** stores related data in rows and columns.

Example: `students`

| student_id | name | email |
|---|---|---|
| 1 | Rahim | rahim@example.com |
| 2 | Karim | karim@example.com |

### 2.3 What is a Row?

A **Row** represents one complete record in a table.

Example:

```text
1 | Rahim | rahim@example.com
```

This row represents one student.

### 2.4 What is a Column?

A **Column** represents an attribute or property of an entity.

Example:

- `student_id`: Student identifier
- `name`: Student's name
- `email`: Student's email address

Each column has a defined data type.

---

## 3. Keys in Database Design

Keys help uniquely identify records and establish relationships between tables.

### 3.1 Primary Key (PK)

A **Primary Key** uniquely identifies each row in a table.

**Characteristics:**

- Must contain unique values.
- Cannot contain NULL.
- A table can have only one primary key constraint.
- A primary key can contain multiple columns.

Example:

```sql
CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

Here, `student_id` uniquely identifies each student.

### 3.2 Foreign Key (FK)

A **Foreign Key** establishes a relationship between tables by referencing a primary key or another eligible unique key.

Example:

```sql
CREATE TABLE departments (
    department_id BIGINT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

**Why use a Foreign Key?**

- Maintain referential integrity.
- Prevent invalid references.
- Define relationships between tables.

A foreign key does not automatically have to be unique or NOT NULL.

### 3.3 Candidate Key

A **Candidate Key** is a minimal set of attributes that can uniquely identify each row.

Example:

Suppose each student has:

- `student_id`
- `email`
- `phone_number`

If all three are unique and non-NULL, each may qualify as a candidate key.

A candidate key must be minimal: removing any attribute from it should make it unable to uniquely identify a row.

One candidate key is selected as the primary key. Other candidate keys can be implemented using UNIQUE constraints, with appropriate NULL rules.

### 3.4 Composite Key

A **Composite Key** consists of two or more columns that together uniquely identify a record.

Example:

```sql
CREATE TABLE enrollments (
    student_id BIGINT,
    course_id BIGINT,
    enrollment_date DATE NOT NULL,
    PRIMARY KEY (student_id, course_id)
);
```

Here, the combination of `student_id` and `course_id` identifies an enrollment.

This design assumes a student can enroll in a particular course only once.

If repeated enrollments are allowed, the key design must change.

---

## 4. Database Constraints

Constraints enforce rules to protect data integrity.

### 4.1 UNIQUE

Ensures that values in a column or column combination are unique.

```sql
CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    email VARCHAR(255) UNIQUE
);
```

In PostgreSQL, a normal UNIQUE constraint permits multiple NULL values by default.

Use `NOT NULL` as well if the value must always exist.

### 4.2 NOT NULL

Prevents a column from containing NULL.

```sql
CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

Use it when the attribute is mandatory.

### 4.3 CHECK

Ensures that a value satisfies a specified condition.

```sql
CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    age INT CHECK (age >= 16)
);
```

**Important:** A CHECK constraint passes when its expression evaluates to TRUE or NULL. Use NOT NULL separately when NULL must not be allowed.

### 4.4 DEFAULT

Provides a value automatically when an INSERT statement omits that column.

```sql
CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    status VARCHAR(20) DEFAULT 'active'
);
```

Example:

```sql
INSERT INTO students (student_id)
VALUES (1);
```

The `status` value becomes `active`.

**Note:** DEFAULT does not prevent explicit NULL values unless another constraint does.

---

## 5. Relationships in Database Design

Relationships describe how entities are associated.

### 5.1 One-to-One (1:1)

One record in Table A is associated with at most one record in Table B, and vice versa.

**Example:** User and User Profile.

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(100) NOT NULL
);

CREATE TABLE user_profiles (
    profile_id BIGINT PRIMARY KEY,
    user_id BIGINT UNIQUE NOT NULL REFERENCES users(user_id),
    bio TEXT
);
```

The UNIQUE constraint on `user_id` prevents multiple profiles for the same user.

This structure allows a user to have zero or one profile. Every profile must belong to one user.

### 5.2 One-to-Many (1:N)

One record in Table A can be associated with multiple records in Table B.

**Example:** One department has many students.

```sql
CREATE TABLE departments (
    department_id BIGINT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT NOT NULL
        REFERENCES departments(department_id)
);
```

Here:

- One department can have many students.
- Each student belongs to one department.

The foreign key is placed on the many side.

### 5.3 Many-to-Many (M:N)

Multiple records in Table A can be associated with multiple records in Table B.

**Example:** Students enroll in multiple courses, and each course has multiple students.

A **Junction Table** (also called an Associative Table) resolves the many-to-many relationship.

```sql
CREATE TABLE courses (
    course_id BIGINT PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL
);

CREATE TABLE enrollments (
    student_id BIGINT REFERENCES students(student_id),
    course_id BIGINT REFERENCES courses(course_id),
    enrollment_date DATE NOT NULL DEFAULT CURRENT_DATE,
    PRIMARY KEY (student_id, course_id)
);
```

The `enrollments` table connects students and courses.

It also stores relationship-specific data, such as `enrollment_date`.

---

## 6. Entity Relationship Diagram (ERD)

An **Entity Relationship Diagram (ERD)** visually represents entities, their attributes, and their relationships.

### 6.1 Main ERD Components

- **Entity:** A real-world object, such as Student or Course.
- **Attribute:** A property, such as name or email.
- **Relationship:** An association between entities.
- **Cardinality:** Defines relationship quantity, such as 1:1, 1:N, or M:N.
- **Optionality:** Indicates whether participation is mandatory or optional.

### 6.2 Sample University ERD

```mermaid
erDiagram
    DEPARTMENT ||--o{ STUDENT : has
    STUDENT ||--o{ ENROLLMENT : makes
    COURSE ||--o{ ENROLLMENT : receives

    DEPARTMENT {
        bigint department_id PK
        varchar department_name
    }

    STUDENT {
        bigint student_id PK
        varchar name
        bigint department_id FK
    }

    COURSE {
        bigint course_id PK
        varchar course_name
    }

    ENROLLMENT {
        bigint student_id PK, FK
        bigint course_id PK, FK
        date enrollment_date
    }
```

**How to read this diagram:**

- A department can have zero or many students.
- Each student belongs to exactly one department in this design.
- A student can have zero or many enrollments.
- A course can have zero or many enrollments.
- Each enrollment refers to one student and one course.

---

## 7. Quick Revision

| Concept | Purpose |
|---|---|
| Database | Stores organized data |
| DBMS | Manages databases |
| RDBMS | Manages relational data |
| Schema | Defines database structure |
| Table | Stores related records |
| Row | Represents one record |
| Column | Represents an attribute |
| Primary Key | Uniquely identifies a row |
| Foreign Key | Maintains relationships |
| Candidate Key | Minimal unique identifier |
| Composite Key | Uses multiple columns as a key |
| UNIQUE | Prevents duplicate key values |
| NOT NULL | Requires a value |
| CHECK | Enforces a condition |
| DEFAULT | Supplies an omitted value |
| ERD | Visualizes database relationships |

---

## 8. Practical Learning Tasks

Complete these tasks using PostgreSQL:

- [ ] Create a database named `university_db`.
- [ ] Create `departments`, `students`, and `courses` tables.
- [ ] Add appropriate primary keys and foreign keys.
- [ ] Add UNIQUE, NOT NULL, CHECK, and DEFAULT constraints.
- [ ] Insert at least 5 departments, 10 students, and 5 courses.
- [ ] Create an `enrollments` junction table.
- [ ] Insert enrollment records.
- [ ] Test duplicate primary keys.
- [ ] Test invalid foreign keys.
- [ ] Test UNIQUE and CHECK constraints.
- [ ] Draw an ERD using Mermaid or dbdiagram.io.

### Practice Questions

1. What is the difference between a DBMS and an RDBMS?
2. Why should a primary key be unique and NOT NULL?
3. What is the difference between a candidate key and a primary key?
4. Why do we need a junction table for M:N relationships?
5. What is the difference between UNIQUE and PRIMARY KEY?
6. What happens when a referenced parent record is deleted?
7. Why is a foreign key alone insufficient to enforce a one-to-one relationship?

---

## 9. Recommended Learning Path

1. Database Fundamentals
2. Requirement Analysis and Business Rules
3. ER Modeling and Relationship Design
4. Database Schema Design
5. Normalization (1NF, 2NF, 3NF)
6. SQL Implementation
7. Indexes and Query Optimization
8. Transactions and Concurrency Control
9. Real-World Database Design Projects

**Next Project:** Train Ticket Booking System

Learn database design by converting business requirements into entities, relationships, constraints, and a normalized PostgreSQL schema.

---

# Part 2: বাংলা Version

## Database Fundamentals — নতুন শিক্ষার্থীদের জন্য গাইড

Database Design এবং Database Management System শেখার জন্য একটি Beginner-Friendly Guide।

### শেখার উদ্দেশ্য

এই গাইড শেষ করার পর তুমি বুঝতে পারবে:

- Database, DBMS এবং RDBMS কী।
- Database Schema, Table, Row এবং Column কী।
- Primary Key, Foreign Key, Candidate Key এবং Composite Key কী।
- UNIQUE, NOT NULL, CHECK এবং DEFAULT Constraints কী।
- One-to-One, One-to-Many এবং Many-to-Many Relationships কী।
- Entity Relationship Diagram (ERD) কীভাবে বুঝতে ও তৈরি করতে হয়।

**উদাহরণ:** University Management System  
**Database:** PostgreSQL

---

## ১. Database Fundamentals

### ১.১ Database কী?

**Database** হলো সুসংগঠিতভাবে সংরক্ষিত Data-এর একটি সংগ্রহ, যা সহজে Access, Manage, Retrieve এবং Update করা যায়।

**উদাহরণ:** একটি University Database-এ থাকতে পারে:

- Student Information
- Teacher Information
- Course Information
- Student Enrollments
- Examination Results

### ১.২ DBMS কী?

**Database Management System (DBMS)** হলো এমন একটি Software, যা Database তৈরি, সংরক্ষণ, অনুসন্ধান, পরিবর্তন এবং পরিচালনা করতে ব্যবহৃত হয়।

**উদাহরণ:**

- PostgreSQL
- MySQL
- Microsoft SQL Server
- Oracle Database
- SQLite

**কেন DBMS ব্যবহার করি?**

- Data সংরক্ষণ ও Organize করার জন্য।
- Efficiently Data Retrieve করার জন্য।
- Data Integrity বজায় রাখার জন্য।
- User Access ও Permissions নিয়ন্ত্রণ করার জন্য।
- Concurrent Transactions পরিচালনা করার জন্য।
- Backup ও Recovery সমর্থন করার জন্য।

### ১.৩ RDBMS কী?

**Relational Database Management System (RDBMS)** হলো DBMS-এর একটি ধরন, যেখানে Data-কে Row ও Column-সমৃদ্ধ Related Table-এর মাধ্যমে সংগঠিত করা হয়।

Table-গুলোর মধ্যে Key এবং Relationship-এর মাধ্যমে সংযোগ তৈরি করা যায়।

**উদাহরণ:** PostgreSQL, MySQL, SQL Server, Oracle Database।

| বিষয় | অর্থ |
|---|---|
| Database | সুসংগঠিত Data-এর সংগ্রহ |
| DBMS | Database পরিচালনার Software |
| RDBMS | Relational Model-ভিত্তিক DBMS |

---

## ২. Database Structure

### ২.১ Database Schema কী?

**Database Schema** হলো Database-এর Structure বা কাঠামোর সংজ্ঞা।

এতে থাকতে পারে:

- Tables
- Columns
- Data Types
- Constraints
- Relationships
- অন্যান্য Database Objects

উদাহরণ:

```sql
CREATE SCHEMA university;
```

PostgreSQL-এ Schema হলো Database-এর ভেতরের একটি Namespace।

### ২.২ Table কী?

**Table** হলো Related Data-কে Row এবং Column আকারে সংরক্ষণ করার কাঠামো।

উদাহরণ: `students`

| student_id | name | email |
|---|---|---|
| 1 | Rahim | rahim@example.com |
| 2 | Karim | karim@example.com |

### ২.৩ Row কী?

**Row** হলো Table-এর একটি সম্পূর্ণ Record।

উদাহরণ:

```text
1 | Rahim | rahim@example.com
```

এই Row-টি একজন Student-এর তথ্য প্রকাশ করে।

### ২.৪ Column কী?

**Column** হলো কোনো Entity-এর একটি Attribute বা Property।

উদাহরণ:

- `student_id`: Student-এর Identifier
- `name`: Student-এর নাম
- `email`: Student-এর Email Address

প্রতিটি Column-এর একটি নির্দিষ্ট Data Type থাকে।

---

## ৩. Keys in Database Design

Key ব্যবহার করা হয় Record-কে Uniqueভাবে শনাক্ত করতে এবং Table-এর মধ্যে Relationship তৈরি করতে।

### ৩.১ Primary Key (PK)

**Primary Key** হলো এমন একটি Column অথবা Column-এর সমন্বয়, যা Table-এর প্রতিটি Row-কে Uniqueভাবে শনাক্ত করে।

**বৈশিষ্ট্য:**

- প্রতিটি Value Unique হতে হবে।
- NULL হতে পারবে না।
- একটি Table-এ একটি Primary Key Constraint থাকে।
- Primary Key একাধিক Column নিয়েও তৈরি হতে পারে।

উদাহরণ:

```sql
CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

এখানে `student_id` প্রতিটি Student-কে আলাদাভাবে শনাক্ত করে।

### ৩.২ Foreign Key (FK)

**Foreign Key** হলো এমন একটি Column বা Column-এর সমন্বয়, যা অন্য Table-এর Primary Key অথবা উপযুক্ত UNIQUE Key-কে Reference করে।

উদাহরণ:

```sql
CREATE TABLE departments (
    department_id BIGINT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

**Foreign Key কেন ব্যবহার করি?**

- Referential Integrity বজায় রাখতে।
- Invalid Reference প্রতিরোধ করতে।
- Table-এর মধ্যে Relationship তৈরি করতে।

Foreign Key-এর Value অবশ্যই Unique বা NOT NULL হতে হবে, এমন নয়।

### ৩.৩ Candidate Key

**Candidate Key** হলো এমন একটি Minimal Attribute বা Attribute-এর সমন্বয়, যা প্রতিটি Row-কে Uniqueভাবে শনাক্ত করতে পারে।

ধরা যাক, একজন Student-এর রয়েছে:

- `student_id`
- `email`
- `phone_number`

যদি তিনটি Attribute-ই Unique এবং NOT NULL হয়, তাহলে প্রত্যেকটি Candidate Key হতে পারে।

Candidate Key অবশ্যই Minimal হতে হবে। অর্থাৎ, এর কোনো Attribute বাদ দিলে সেটি আর Uniqueভাবে Record শনাক্ত করতে পারবে না।

Candidate Key-গুলোর মধ্যে একটি Primary Key হিসেবে নির্বাচন করা হয়। অন্য Candidate Key-গুলো উপযুক্ত NULL Rules-সহ UNIQUE Constraint দিয়ে বাস্তবায়ন করা যায়।

### ৩.৪ Composite Key

**Composite Key** হলো দুই বা তার বেশি Column-এর সমন্বয়ে তৈরি Key, যা একসঙ্গে একটি Record-কে Uniqueভাবে শনাক্ত করে।

উদাহরণ:

```sql
CREATE TABLE enrollments (
    student_id BIGINT,
    course_id BIGINT,
    enrollment_date DATE NOT NULL,
    PRIMARY KEY (student_id, course_id)
);
```

এখানে `student_id` এবং `course_id` একসঙ্গে একটি Enrollment শনাক্ত করে।

এই Design অনুযায়ী, একজন Student একটি নির্দিষ্ট Course-এ একবারই Enroll করতে পারবে।

একই Course-এ পুনরায় Enrollment অনুমোদন করতে হলে Key Design পরিবর্তন করতে হবে।

---

## ৪. Database Constraints

Constraints ব্যবহার করে Data Integrity বজায় রাখা হয়।

### ৪.১ UNIQUE

একটি Column অথবা একাধিক Column-এর Combination-এ Duplicate Value প্রতিরোধ করে।

```sql
CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    email VARCHAR(255) UNIQUE
);
```

PostgreSQL-এ সাধারণ UNIQUE Constraint Defaultভাবে একাধিক NULL Value অনুমোদন করে।

কোনো Value অবশ্যই থাকতে হলে `NOT NULL`-ও ব্যবহার করতে হবে।

### ৪.২ NOT NULL

কোনো Column-এ NULL Value রাখা প্রতিরোধ করে।

```sql
CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

যে Attribute অবশ্যই থাকতে হবে, সেখানে এটি ব্যবহার করা হয়।

### ৪.৩ CHECK

কোনো Value নির্দিষ্ট Condition পূরণ করছে কি না, তা যাচাই করে।

```sql
CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    age INT CHECK (age >= 16)
);
```

**গুরুত্বপূর্ণ:** PostgreSQL-এ CHECK Expression-এর ফলাফল TRUE অথবা NULL হলে Constraint Pass করে।

তাই NULL অনুমোদন করা যাবে না হলে আলাদাভাবে `NOT NULL` ব্যবহার করতে হবে।

### ৪.৪ DEFAULT

INSERT করার সময় কোনো Column-এর Value উল্লেখ না করলে স্বয়ংক্রিয়ভাবে একটি নির্দিষ্ট Value প্রদান করে।

```sql
CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    status VARCHAR(20) DEFAULT 'active'
);
```

উদাহরণ:

```sql
INSERT INTO students (student_id)
VALUES (1);
```

এখানে `status`-এর Value হবে `active`।

**মনে রাখবে:** DEFAULT Constraint Explicitভাবে দেওয়া NULL Value প্রতিরোধ করে না। এজন্য প্রয়োজন অনুযায়ী NOT NULL ব্যবহার করতে হয়।

---

## ৫. Relationships in Database Design

Relationship দিয়ে একাধিক Entity-এর মধ্যে সংযোগ বোঝানো হয়।

### ৫.১ One-to-One (1:1)

Table A-এর একটি Record, Table B-এর সর্বোচ্চ একটি Record-এর সঙ্গে সম্পর্কিত হতে পারে এবং উল্টোটিও একইভাবে প্রযোজ্য।

**উদাহরণ:** User এবং User Profile।

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(100) NOT NULL
);

CREATE TABLE user_profiles (
    profile_id BIGINT PRIMARY KEY,
    user_id BIGINT UNIQUE NOT NULL REFERENCES users(user_id),
    bio TEXT
);
```

`user_id`-এর UNIQUE Constraint নিশ্চিত করে যে একজন User-এর একাধিক Profile থাকবে না।

এই Structure অনুযায়ী:

- একজন User-এর Profile নাও থাকতে পারে।
- একজন User-এর সর্বোচ্চ একটি Profile থাকতে পারে।
- প্রতিটি Profile-এর অবশ্যই একজন User থাকতে হবে।

### ৫.২ One-to-Many (1:N)

Table A-এর একটি Record, Table B-এর একাধিক Record-এর সঙ্গে সম্পর্কিত হতে পারে।

**উদাহরণ:** একটি Department-এর অনেক Student থাকতে পারে।

```sql
CREATE TABLE departments (
    department_id BIGINT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id BIGINT NOT NULL
        REFERENCES departments(department_id)
);
```

এখানে:

- একটি Department-এর অনেক Student থাকতে পারে।
- প্রতিটি Student একটি Department-এর অন্তর্ভুক্ত।

One-to-Many Relationship-এর ক্ষেত্রে সাধারণত Many Side-এ Foreign Key রাখা হয়।

### ৫.৩ Many-to-Many (M:N)

Table A-এর একাধিক Record, Table B-এর একাধিক Record-এর সঙ্গে সম্পর্কিত হতে পারে।

**উদাহরণ:** একজন Student একাধিক Course-এ Enroll করতে পারে এবং প্রতিটি Course-এ একাধিক Student থাকতে পারে।

এই Relationship বাস্তবায়নের জন্য **Junction Table** বা **Associative Table** ব্যবহার করা হয়।

```sql
CREATE TABLE courses (
    course_id BIGINT PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL
);

CREATE TABLE enrollments (
    student_id BIGINT REFERENCES students(student_id),
    course_id BIGINT REFERENCES courses(course_id),
    enrollment_date DATE NOT NULL DEFAULT CURRENT_DATE,
    PRIMARY KEY (student_id, course_id)
);
```

এখানে `enrollments` Table, Students এবং Courses-কে Connect করে।

এতে Relationship-সম্পর্কিত Data-ও রাখা যায়, যেমন `enrollment_date`।

---

## ৬. Entity Relationship Diagram (ERD)

**Entity Relationship Diagram (ERD)** হলো Database-এর Entity, Attribute এবং Relationship-এর একটি Visual Representation।

### ৬.১ ERD-এর প্রধান Components

- **Entity:** বাস্তব জগতের কোনো Object, যেমন Student বা Course।
- **Attribute:** Entity-এর Property, যেমন Name বা Email।
- **Relationship:** Entity-গুলোর মধ্যে Association।
- **Cardinality:** Relationship-এর সংখ্যা নির্ধারণ করে, যেমন 1:1, 1:N, বা M:N।
- **Optionality:** Relationship-এ অংশগ্রহণ বাধ্যতামূলক নাকি ঐচ্ছিক, তা বোঝায়।

### ৬.২ Sample University ERD

```mermaid
erDiagram
    DEPARTMENT ||--o{ STUDENT : has
    STUDENT ||--o{ ENROLLMENT : makes
    COURSE ||--o{ ENROLLMENT : receives

    DEPARTMENT {
        bigint department_id PK
        varchar department_name
    }

    STUDENT {
        bigint student_id PK
        varchar name
        bigint department_id FK
    }

    COURSE {
        bigint course_id PK
        varchar course_name
    }

    ENROLLMENT {
        bigint student_id PK, FK
        bigint course_id PK, FK
        date enrollment_date
    }
```

**ERD কীভাবে পড়বে?**

- একটি Department-এর শূন্য বা একাধিক Student থাকতে পারে।
- এই Design অনুযায়ী প্রতিটি Student ঠিক একটি Department-এর অন্তর্ভুক্ত।
- একজন Student-এর শূন্য বা একাধিক Enrollment থাকতে পারে।
- একটি Course-এর শূন্য বা একাধিক Enrollment থাকতে পারে।
- প্রতিটি Enrollment একজন Student এবং একটি Course-কে Reference করে।

---

## ৭. Quick Revision

| Concept | কাজ |
|---|---|
| Database | Data সংরক্ষণ করে |
| DBMS | Database পরিচালনা করে |
| RDBMS | Relational Data পরিচালনা করে |
| Schema | Database-এর Structure নির্ধারণ করে |
| Table | Related Record সংরক্ষণ করে |
| Row | একটি Record প্রকাশ করে |
| Column | একটি Attribute প্রকাশ করে |
| Primary Key | Row-কে Uniqueভাবে শনাক্ত করে |
| Foreign Key | Relationship ও Referential Integrity বজায় রাখে |
| Candidate Key | Minimal Unique Identifier |
| Composite Key | একাধিক Column দিয়ে তৈরি Key |
| UNIQUE | Duplicate Value প্রতিরোধ করে |
| NOT NULL | Value থাকা বাধ্যতামূলক করে |
| CHECK | নির্দিষ্ট Condition প্রয়োগ করে |
| DEFAULT | Value না দিলে Default Value প্রদান করে |
| ERD | Database Relationship Visualize করে |

---

## ৮. Practical Learning Tasks

PostgreSQL ব্যবহার করে নিচের কাজগুলো সম্পন্ন করো:

- [ ] `university_db` নামে একটি Database তৈরি করো।
- [ ] `departments`, `students` এবং `courses` Table তৈরি করো।
- [ ] উপযুক্ত Primary Key ও Foreign Key যুক্ত করো।
- [ ] UNIQUE, NOT NULL, CHECK এবং DEFAULT Constraints যুক্ত করো।
- [ ] কমপক্ষে ৫টি Department, ১০টি Student এবং ৫টি Course Insert করো।
- [ ] `enrollments` নামে একটি Junction Table তৈরি করো।
- [ ] Enrollment Record Insert করো।
- [ ] Duplicate Primary Key Insert করে পরীক্ষা করো।
- [ ] Invalid Foreign Key Insert করে পরীক্ষা করো।
- [ ] UNIQUE ও CHECK Constraints পরীক্ষা করো।
- [ ] Mermaid অথবা dbdiagram.io দিয়ে ERD তৈরি করো।

### Practice Questions

১. DBMS এবং RDBMS-এর মধ্যে পার্থক্য কী?

২. Primary Key কেন Unique এবং NOT NULL হতে হয়?

৩. Candidate Key এবং Primary Key-এর মধ্যে পার্থক্য কী?

৪. Many-to-Many Relationship-এর জন্য Junction Table কেন প্রয়োজন?

৫. UNIQUE এবং PRIMARY KEY-এর মধ্যে পার্থক্য কী?

৬. Reference করা Parent Record Delete করলে কী হতে পারে?

৭. শুধু Foreign Key ব্যবহার করে One-to-One Relationship নিশ্চিত করা যায় না কেন?

---

## ৯. Recommended Learning Path

১. Database Fundamentals

২. Requirement Analysis এবং Business Rules

৩. ER Modeling এবং Relationship Design

৪. Database Schema Design

৫. Normalization (1NF, 2NF, 3NF)

৬. SQL Implementation

৭. Indexes এবং Query Optimization

৮. Transactions এবং Concurrency Control

৯. Real-World Database Design Projects

**পরবর্তী Project:** Train Ticket Booking System

বাস্তব Business Requirements থেকে Entity, Relationship, Constraints এবং Normalized PostgreSQL Schema তৈরি করার মাধ্যমে Database Design শেখো।

---

## Conclusion

Database Design শেখার মূল উদ্দেশ্য শুধু Table তৈরি করা নয়; বরং সঠিকভাবে Data Model করা, Relationship নির্ধারণ করা, Integrity বজায় রাখা এবং বাস্তব Business Rules-কে Database Schema-তে রূপান্তর করা।
