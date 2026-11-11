# School Admission System

A concurrency-safe online school admission system designed to manage **First-Come, First-Served (FCFS)** admissions without a lottery mechanism.

The system focuses on fair seat allocation, temporary seat reservations, payment verification, automatic hold expiration, database normalization, and preventing overbooking under concurrent requests.

This project was developed as a take-home hiring assignment for **OnnoRokom Projukti Limited — Assistant Software Engineer Recruitment**.

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Analysis](#2-problem-analysis)
3. [Functional Requirements](#3-functional-requirements)
4. [Business Rules and Assumptions](#4-business-rules-and-assumptions)
5. [Technology Stack](#5-technology-stack)
6. [System Architecture](#6-system-architecture)
7. [Database Design](#7-database-design)
8. [Database Normalization](#8-database-normalization)
9. [Entity Relationships](#9-entity-relationships)
10. [How to Think About API Design](#10-how-to-think-about-api-design)
11. [REST API Design](#11-rest-api-design)
12. [Admission Workflow](#12-admission-workflow)
13. [Concurrency Control](#13-concurrency-control)
14. [Payment Processing](#14-payment-processing)
15. [Automatic Hold Expiration](#15-automatic-hold-expiration)
16. [API Error Handling](#16-api-error-handling)
17. [Security Considerations](#17-security-considerations)
18. [Edge Cases](#18-edge-cases)
19. [Environment Configuration](#19-environment-configuration)
20. [Docker Setup](#20-docker-setup)
21. [Testing Strategy](#21-testing-strategy)
22. [Future Improvements](#22-future-improvements)
23. [Key Engineering Concepts](#23-key-engineering-concepts)

---

# 1. Project Overview

The School Admission System allows students to apply for admission to different classes and shifts through an online platform.

Each class offering has a predefined seat capacity. Students are admitted according to the First-Come, First-Served (FCFS) principle.

For example:

| Academic Year | Class | Shift | Total Seats |
|---|---|---|---:|
| 2027 | Class 6 | Morning | 120 |
| 2027 | Class 6 | Day | 100 |
| 2027 | Class 7 | Morning | 100 |
| 2027 | Class 7 | Day | 80 |

When a student applies:

1. The system validates the student's information.
2. It checks the selected class offering.
3. It verifies seat availability.
4. It temporarily reserves a seat for 10 minutes.
5. The student completes the payment process.
6. The system verifies the payment.
7. The admission is confirmed after successful payment.
8. If payment is not completed within 10 minutes, the reservation expires and the seat becomes available again.

## Core Objective

The most important responsibility of the system is to prevent overbooking.

The following invariant must always remain true:

```text
Confirmed Seats + Active Held Seats <= Total Seats
```

The database, not the frontend, is the final authority for seat availability.

---

# 2. Problem Analysis

Before writing code or designing APIs, the first step is understanding the actual business problem.

A real-world problem should be broken down into smaller responsibilities.

## 2.1 Understand the Business Scenario

Consider the following situation:

A school has only 10 available seats in Class 6 Morning Shift.

At the same time, 100 students submit admission requests.

If the system simply checks the available seats and then creates reservations, multiple requests might read the same available seat count.

For example:

```text
Initial Available Seats = 1

Request A checks availability -> 1 seat
Request B checks availability -> 1 seat

Request A reserves the seat.
Request B also reserves the seat.

Result: 2 reservations for 1 seat.
```

This is a race condition.

The system must guarantee that only one request can successfully reserve the last available seat.

## 2.2 Identify the Main Entities

From the business scenario, identify the important nouns.

| Business Concept | Database Entity |
|---|---|
| School | schools |
| Academic session | academic_years |
| Class | classes |
| Shift | class_shifts |
| Class and shift capacity | class_offerings |
| Student | students |
| Admission request | admission_applications |
| Temporary reservation | admission_holds |
| Payment transaction | payments |
| Payment notification | payment_events |
| Admission status history | admission_status_histories |
| Administrative activity | audit_logs |

These entities help us understand the database structure and identify the resources that the API needs to manage.

## 2.3 Identify the Main Actions

Next, identify what users and administrators need to do.

| Actor | Action |
|---|---|
| Student | View available class offerings |
| Student | Submit an admission application |
| Student | Reserve a seat |
| Student | View reservation details |
| Student | Complete payment |
| Student | View application history |
| Student | Cancel an eligible reservation |
| System | Expire unpaid reservations |
| System | Verify payment events |
| Admin | Manage schools and academic sessions |
| Admin | Manage classes and shifts |
| Admin | Configure seat capacity |
| Admin | Monitor applications and payments |

## 2.4 Identify Constraints

Business constraints are important because they directly influence database design and API behavior.

Examples:

- A class offering has a fixed seat capacity.
- A student cannot create duplicate active applications for the same offering.
- A student can hold a seat for only 10 minutes.
- An expired reservation cannot be confirmed.
- A cancelled or expired reservation must not consume a seat.
- A successful payment must be verified before admission confirmation.
- Two students cannot reserve the same final seat.
- A student cannot access another student's application.

**Key lesson:** API and database design should come from business requirements, not from randomly creating endpoints or tables.

---

# 3. Functional Requirements

## 3.1 Student Module

- Submit student information.
- Use a 17-digit Birth Registration Number for identification.
- View available academic sessions.
- View available classes and shifts.
- Submit an admission application.
- View application details.
- View admission status.
- View previous applications.

## 3.2 Admission Module

- Check available seats.
- Create a temporary reservation.
- Set a 10-minute expiration time.
- Confirm admission after verified payment.
- Cancel an eligible reservation.
- Automatically expire unpaid reservations.
- Prevent duplicate active applications.
- Prevent overbooking under concurrent requests.

## 3.3 Payment Module

- Create payment attempts.
- Track payment status.
- Verify payment gateway responses.
- Process payment webhooks.
- Prevent duplicate webhook processing.
- Maintain payment event history.

## 3.4 Administration Module

- Manage schools.
- Manage academic years.
- Manage classes.
- Manage shifts.
- Configure seat capacity.
- View admission applications.
- Monitor payment transactions.

---

# 4. Business Rules and Assumptions

The following assumptions define the scope of this project.

| Rule | Description |
|---|---|
| Admission Policy | First-Come, First-Served |
| Lottery | Not supported |
| Student Identification | 17-digit Birth Registration Number |
| Authentication | Depends on the implemented authentication mechanism |
| Reservation Duration | 10 minutes |
| Payment | Simulated or integrated gateway, depending on implementation |
| Seat Allocation | Database transaction with row-level locking |
| Duplicate Application | Not allowed for the same student and offering while active or confirmed |
| Expired Reservation | Seat becomes available again |
| Confirmation | Only after verified successful payment |
| Cancellation | Only eligible reservations can be cancelled |

### Important FCFS clarification

FCFS is determined by the order in which reservation transactions successfully acquire the database lock and serialize.

It does not guarantee the exact order in which HTTP requests reach the server, because network latency and server scheduling can differ.

---

# 5. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Programming Language | TypeScript |
| Build Tool | Vite |
| Backend | ASP.NET Core Web API |
| Backend Language | C# |
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Database Provider | Npgsql |
| Containerization | Docker |
| Orchestration | Docker Compose |
| API Documentation | Swagger / OpenAPI |

---

# 6. System Architecture

The project follows a **Layered Architecture / Modular Monolith** approach.

It is not a microservices architecture.

```mermaid
flowchart TD
    A[Student / Admin] --> B[React + TypeScript Frontend]
    B --> C[ASP.NET Core Web API]

    C --> D[Controllers / API Layer]
    D --> E[Application Services]
    E --> F[Domain Logic]
    E --> G[Infrastructure Layer]

    G --> H[(PostgreSQL Database)]
    G --> I[Payment Gateway]

    J[Background Expiry Worker] --> H
```

## 6.1 Presentation Layer

Responsible for:

- Receiving HTTP requests.
- Validating request formats.
- Returning HTTP responses.
- Exposing REST API endpoints.

## 6.2 Application Layer

Responsible for:

- Admission application workflows.
- Seat reservation operations.
- Payment processing orchestration.
- Transaction coordination.

## 6.3 Domain Layer

Contains business rules such as:

- Admission status transitions.
- Reservation expiration rules.
- Seat allocation policies.
- Payment confirmation rules.

## 6.4 Infrastructure Layer

Responsible for:

- PostgreSQL database access.
- Entity Framework Core.
- Database transactions.
- External payment gateway integration.
- Persistence implementations.

## 6.5 Background Worker

A .NET `BackgroundService` can periodically identify and expire overdue reservations.

---

# 7. Database Design

Database design is not simply about creating tables and columns. It starts with understanding the business requirements and identifying how information should be stored, related, and maintained.

For this project, the database must support:

- School and academic session management.
- Class and shift configuration.
- Student registration.
- Admission applications.
- Temporary seat reservations.
- Payment transactions.
- Payment event tracking.
- Admission status history.
- Data integrity and concurrency control.

The goal is to design a relational database that maintains data consistency, avoids unnecessary duplication, and supports reliable admission processing.

## 7.1 How to Think About Database Design

When solving a real-world problem, database design should start with business analysis rather than immediately creating tables.

A practical approach is:

```mermaid
flowchart TD
    A[Understand Business Problem]
    B[Identify Business Requirements]
    C[Identify Entities]
    D[Identify Attributes]
    E[Identify Relationships]
    F[Identify Constraints]
    G[Apply Normalization]
    H[Design Tables and Keys]
    I[Create Indexes]
    J[Validate Database Design]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

### Step 1: Understand the Business Problem

First, understand what information the system needs to manage.

Example:

A school wants to build an online admission system where students can apply for different classes and shifts.

Each class and shift has a fixed number of seats. Students receive a temporary reservation for 10 minutes and must complete payment to confirm admission.

Before designing the database, identify the information the system needs to store:

- School information.
- Academic year information.
- Class and shift information.
- Available seat capacity.
- Student information.
- Admission application details.
- Reservation information.
- Payment information.
- Payment event history.

**Key question:** What information must the system remember to perform its business operations?

### Step 2: Identify Business Entities

An entity represents an important real-world object or concept about which the system needs to store information.

A useful technique is to identify important nouns in the business requirements.

Example:

```text
A student applies to a class offering in a school
during an academic year.

The student receives a temporary seat reservation
and completes payment to confirm admission.
```

Extract the nouns:

```text
School
Student
Class
Class Offering
Academic Year
Admission Application
Seat Reservation
Payment
Payment Event
```

These nouns are potential database entities.

For this project:

| Business Concept | Database Entity |
|---|---|
| School | schools |
| Academic session | academic_years |
| Academic class | classes |
| Morning or Day shift | class_shifts |
| Class and shift seat capacity | class_offerings |
| Student | students |
| Admission request | admission_applications |
| Temporary seat reservation | admission_holds |
| Payment transaction | payments |
| Payment notification | payment_events |
| Admission status changes | admission_status_histories |
| Administrative activity | audit_logs |

**Important:** Not every noun must become a separate table. Some nouns may be attributes, value objects, or relationships. Decide based on their independent identity, lifecycle, and business requirements.

### Step 3: Identify Attributes

After identifying entities, determine what information each entity needs to store.

For example, consider the Student entity.

Ask:

- How do we identify a student?
- What information is required for registration?
- Which information must be unique?
- Which fields are mandatory?
- Which fields can be optional?

Possible attributes:

```text
Student
--------
id
birth_registration_number
first_name
last_name
date_of_birth
gender
created_at
updated_at
```

Similarly, an admission application needs:

```text
AdmissionApplication
--------------------
id
application_number
student_id
class_offering_id
status
submitted_at
updated_at
```

An important design principle is to store information where it logically belongs.

For example, student name belongs in `students`, not repeatedly in every payment and admission record.

### Step 4: Identify Relationships Between Entities

Next, understand how entities are connected.

Ask questions such as:

- Can one school have multiple classes?
- Can one academic year contain multiple class offerings?
- Can one student submit multiple applications?
- Can one application have multiple payment attempts?
- Can one payment receive multiple webhook events?

These questions help identify relationship cardinality.

Example:

| Relationship | Cardinality |
|---|---|
| School → Academic Years | One-to-Many |
| School → Classes | One-to-Many |
| Class → Class Offerings | One-to-Many |
| Academic Year → Class Offerings | One-to-Many |
| Student → Admission Applications | One-to-Many |
| Class Offering → Admission Applications | One-to-Many |
| Admission Application → Payments | One-to-Many |
| Payment → Payment Events | One-to-Many |

### Step 5: Identify Primary Keys and Foreign Keys

Every entity needs a way to identify its records.

**Primary Key (PK)** uniquely identifies a row.

**Foreign Key (FK)** connects one table to another and maintains referential integrity.

Example:

```text
students
--------
id (PK)
birth_registration_number
first_name

admission_applications
----------------------
id (PK)
student_id (FK)
class_offering_id (FK)
status
```

Here:

- `students.id` identifies a student.
- `admission_applications.student_id` references that student.
- `admission_applications.class_offering_id` references the selected offering.

Use UUID primary keys if that fits the project's identifier strategy.

### Step 6: Identify Business Constraints

Database constraints protect important business rules even when requests come from different API endpoints or application instances.

Ask:

- Can two students use the same Birth Registration Number?
- Can a student create duplicate active applications?
- Can an offering have zero or negative seats?
- Can a payment event be processed twice?
- Can an application reference a nonexistent student?

Examples:

| Business Rule | Database Constraint |
|---|---|
| Birth Registration Number must be unique | UNIQUE |
| Seat capacity must be positive | CHECK |
| Application must reference a valid student | FOREIGN KEY |
| Application must reference a valid offering | FOREIGN KEY |
| Payment reference must be unique | UNIQUE |
| Duplicate provider event must be rejected | UNIQUE |

Example:

```sql
ALTER TABLE class_offerings
ADD CONSTRAINT chk_total_seats_positive
CHECK (total_seats > 0);
```

```sql
CREATE UNIQUE INDEX uq_student_birth_registration
ON students (birth_registration_number);
```

### Step 7: Apply Database Normalization

After identifying entities, attributes, and relationships, normalize the schema.

Normalization helps:

- Reduce redundant data.
- Avoid update anomalies.
- Avoid insertion anomalies.
- Avoid deletion anomalies.
- Maintain consistent information.

For this project, use First Normal Form (1NF), Second Normal Form (2NF), and Third Normal Form (3NF) as the primary design guidelines.

See [Database Normalization](#8-database-normalization) for detailed examples.

### Step 8: Convert the Design into Tables

Now the entities can be translated into relational database tables.

For example:

```text
School
   |
   +---- Academic Years
   |
   +---- Classes
   |
   +---- Class Shifts

Academic Year
   |
   +---- Class Offerings

Class
   |
   +---- Class Offerings

Student
   |
   +---- Admission Applications
               |
               +---- Admission Holds
               |
               +---- Payments
                        |
                        +---- Payment Events
```

Each table stores information about one logical entity, and foreign keys represent the relationships.

### Step 9: Identify Indexes

After designing tables and constraints, identify frequently queried columns.

For example:

- Finding a student by Birth Registration Number.
- Finding applications by student.
- Finding applications by class offering and status.
- Finding expired holds.
- Finding payments by application.
- Finding payment events by provider event ID.

Indexes improve query performance, but they also introduce storage and write overhead. Add indexes according to actual query patterns.

### Step 10: Validate the Database Design

Before implementing the schema, test it against real business scenarios.

Ask:

1. Can one student apply to different class offerings?
2. Can one application have multiple payment attempts?
3. Can a payment have multiple webhook events?
4. Can an expired hold release its reserved seat?
5. Can duplicate active applications be prevented?
6. Can two simultaneous requests reserve the last seat?
7. Can previous academic year records remain available when a new session starts?

If the schema cannot represent these scenarios correctly, revisit the entities, relationships, constraints, or transaction design.

**Key takeaway:** A good database schema is derived from business requirements, not from guessing table names.

---

## 7.2 Database Tables

Based on the above analysis, the proposed database contains 12 core tables.

| Module | Table | Responsibility |
|---|---|---|
| Organization | schools | School information |
| Academic | academic_years | Academic sessions |
| Academic | classes | Class information |
| Academic | class_shifts | Shift information |
| Academic | class_offerings | Seat capacity for a class and shift |
| Student | students | Student information |
| Admission | admission_applications | Admission requests |
| Admission | admission_holds | Temporary seat reservations |
| Payment | payments | Payment transactions |
| Payment | payment_events | Payment event history |
| Audit | admission_status_histories | Admission status transitions |
| Audit | audit_logs | Administrative activities |

### 7.2.1 Database Tables

The proposed core schema contains 12 tables.

| **Module**   | **Table**                  | **Responsibility**                           |
| ------------ | -------------------------- | -------------------------------------------- |
| Organization | schools                    | School information                           |
| Academic     | academic_years             | Academic sessions                            |
| Academic     | classes                    | Class information                            |
| Academic     | class_shifts               | Shift information                            |
| Academic     | class_offerings            | Seat capacity for a specific class and shift |
| Student      | students                   | Student information                          |
| Admission    | admission_applications     | Admission requests                           |
| Admission    | admission_holds            | Temporary seat reservations                  |
| Payment      | payments                   | Payment attempts and transactions            |
| Payment      | payment_events             | Payment gateway event history                |
| Audit        | admission_status_histories | Admission status changes                     |
| Audit        | audit_logs                 | Administrative activity history              |


- UUID (Universally Unique Identifier) → Who is this record?

- TIMESTAMPTZ (Timestamp with Time Zone) → When did this happen?

- VARCHAR (Variable Character) → What text should we store?
- Constraint নির্ধারণ করে একটি table-এ কী ধরনের data insert, update বা store করা যাবে।

### 7.2.2 schools

**Database Design Questions**

Before defining the attributes of the `schools` table, ask:

- How do we uniquely identify a school?
- What information is required when registering a school?
- Should each school have a unique school code?
- Can two schools have the same name?
- Which fields are mandatory?
- Which fields can be optional?
- Do we need to store the school's address and contact information?
- Do we need to track when the school was created or updated?

Stores school information.

| **Column** | **Type**     | **Constraint** |
| ---------- | ------------ | -------------- |
| id         | UUID         | Primary Key    |
| name       | VARCHAR(200) | NOT NULL       |
| code       | VARCHAR(50)  | UNIQUE         |
| address    | TEXT         | NULL           |
| phone      | VARCHAR(20)  | NULL           |
| email      | VARCHAR(150) | NULL           |
| created_at | TIMESTAMPTZ  | NOT NULL       |
| updated_at | TIMESTAMPTZ  | NOT NULL       |

```sql
CREATE TABLE schools (
    id UUID PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    code VARCHAR(50) UNIQUE,
    address TEXT,
    phone VARCHAR(20),
    email VARCHAR(150),
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);
```

### 7.2.3 academic_years

**Database Design Questions**

Before defining the attributes of the `academic_years` table, ask:

- How do we identify an academic year?
- Which school does this academic year belong to?
- What information is required to create an academic year?
- Should an academic year have a unique name within a school?
- Do we need to store the start date and end date?
- Can a school have multiple academic years?
- Do we need to track whether admission is currently open?
- Which fields are mandatory?
- Which fields can be optional?

Stores academic sessions.

| **Column**     | **Type**    | **Constraint** |
| -------------- | ----------- | -------------- |
| id             | UUID        | Primary Key    |
| school_id      | UUID        | Foreign Key    |
| name           | VARCHAR(50) | NOT NULL       |
| start_date     | DATE        | NOT NULL       |
| end_date       | DATE        | NOT NULL       |
| admission_open | BOOLEAN     | DEFAULT FALSE  |
| created_at     | TIMESTAMPTZ | NOT NULL       |

Unique constraint:

```
UNIQUE (school_id, name)
```

```sql
CREATE TABLE academic_years (
    id UUID PRIMARY KEY,
    school_id UUID NOT NULL,
    name VARCHAR(50) NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    admission_open BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL,

    CONSTRAINT fk_academic_years_school
        FOREIGN KEY (school_id)
        REFERENCES schools(id),

    CONSTRAINT uq_academic_year_school_name
        UNIQUE (school_id, name)
);
```

Example: 2027 Academic Session.

### 7.2.4 classes

**Database Design Questions**

Before defining the attributes of the `classes` table, ask:

- How do we identify a class?
- Which school does this class belong to?
- What information is required to create a class?
- Should each class have a unique code?
- Can two classes have the same name within a school?
- Do we need to store both class name and class code?
- Which fields are mandatory?
- Which fields can be optional?
- Do we need to track when the class was created?

Stores academic class information.

| **Column** | **Type**     | **Constraint** |
| ---------- | ------------ | -------------- |
| id         | UUID         | Primary Key    |
| school_id  | UUID         | Foreign Key    |
| name       | VARCHAR(100) | NOT NULL       |
| code       | VARCHAR(30)  | NOT NULL       |
| created_at | TIMESTAMPTZ  | NOT NULL       |

```sql
CREATE TABLE classes (
    id UUID PRIMARY KEY,
    school_id UUID NOT NULL,
    name VARCHAR(100) NOT NULL,
    code VARCHAR(30) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL,

    CONSTRAINT fk_classes_school
        FOREIGN KEY (school_id)
        REFERENCES schools(id)
);
```

Example: Class 6, Class 7, Class 8.

### 7.2.5 class_shifts

**Database Design Questions**

Before defining the attributes of the `class_shifts` table, ask:

- How do we identify a class shift?
- Which school does this shift belong to?
- What information is required to create a shift?
- Do we need shift names such as Morning, Day, or Evening?
- Can a school have multiple shifts?
- Should shift names be unique within a school?
- Which fields are mandatory?
- Which fields can be optional?
- Do we need to track when a shift was created?

Stores available shifts.

| **Column** | **Type**    | **Constraint** |
| ---------- | ----------- | -------------- |
| id         | UUID        | Primary Key    |
| school_id  | UUID        | Foreign Key    |
| name       | VARCHAR(50) | NOT NULL       |
| created_at | TIMESTAMPTZ | NOT NULL       |

```sql
CREATE TABLE class_shifts (
    id UUID PRIMARY KEY,
    school_id UUID NOT NULL,
    name VARCHAR(50) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL,

    CONSTRAINT fk_class_shifts_school
        FOREIGN KEY (school_id)
        REFERENCES schools(id)
);
```

Example:

- Morning
- Day
- Evening

### 7.2.6 class_offerings

**Database Design Questions**

Before defining the attributes of the `class_offerings` table, ask:

- How do we identify a class offering?
- Which academic year does this offering belong to?
- Which class and shift are associated with this offering?
- What information is required to create an offering?
- Do we need to store the total seat capacity?
- Can the same class have different shifts?
- Should the combination of academic year, class, and shift be unique?
- How do we know whether admission is open for this offering?
- Can the seat capacity be zero or negative?
- Which fields are mandatory?
- Which fields can be optional?

Represents a specific class and shift for an academic year.

This table is the seat inventory for admission.

| **Column**       | **Type**    | **Constraint** |
| ---------------- | ----------- | -------------- |
| id               | UUID        | Primary Key    |
| academic_year_id | UUID        | Foreign Key    |
| class_id         | UUID        | Foreign Key    |
| shift_id         | UUID        | Foreign Key    |
| total_seats      | INTEGER     | CHECK > 0      |
| admission_open   | BOOLEAN     | DEFAULT TRUE   |
| created_at       | TIMESTAMPTZ | NOT NULL       |
| updated_at       | TIMESTAMPTZ | NOT NULL       |

Unique constraint:

```
UNIQUE (academic_year_id, class_id, shift_id)
```

```sql
CREATE TABLE class_offerings (
    id UUID PRIMARY KEY,
    academic_year_id UUID NOT NULL,
    class_id UUID NOT NULL,
    shift_id UUID NOT NULL,
    total_seats INTEGER CHECK (total_seats > 0),
    admission_open BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL,

    CONSTRAINT fk_offerings_academic_year
        FOREIGN KEY (academic_year_id)
        REFERENCES academic_years(id),

    CONSTRAINT fk_offerings_class
        FOREIGN KEY (class_id)
        REFERENCES classes(id),

    CONSTRAINT fk_offerings_shift
        FOREIGN KEY (shift_id)
        REFERENCES class_shifts(id),

    CONSTRAINT uq_class_offering
        UNIQUE (academic_year_id, class_id, shift_id)
);
```

Example:

| **Academic Year** | **Class** | **Shift** | **Total Seats** |
| ----------------- | --------- | --------- | --------------- |
| 2027              | Class 6   | Morning   | 120             |
| 2027              | Class 6   | Day       | 100             |
| 2027              | Class 7   | Morning   | 100             |
| 2027              | Class 7   | Day       | 80              |

The system locks this row during seat allocation.

### 7.2.7 students

**Database Design Questions**

Before defining the attributes of the `students` table, ask:

- How do we identify a student?
- What information is required for registration?
- Which information must be unique?
- Should every student have a unique birth registration number?
- Do we need to store the student's first name and last name separately?
- Do we need to store the date of birth?
- Is gender mandatory or optional?
- Which fields are mandatory?
- Which fields can be optional?
- Do we need to track when the student record was created or updated?

Stores student identity information.

| **Column**                | **Type**     | **Constraint**   |
| ------------------------- | ------------ | ---------------- |
| id                        | UUID         | Primary Key      |
| birth_registration_number | VARCHAR(17)  | UNIQUE, NOT NULL |
| first_name                | VARCHAR(100) | NOT NULL         |
| last_name                 | VARCHAR(100) | NULL             |
| date_of_birth             | DATE         | NOT NULL         |
| gender                    | VARCHAR(20)  | NULL             |
| created_at                | TIMESTAMPTZ  | NOT NULL         |
| updated_at                | TIMESTAMPTZ  | NOT NULL         |

```sql
CREATE TABLE students (
    id UUID PRIMARY KEY,
    birth_registration_number VARCHAR(17) UNIQUE NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100),
    date_of_birth DATE NOT NULL,
    gender VARCHAR(20),
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);
```

**Why VARCHAR(17) instead of BIGINT?**

Birth Registration Numbers are identifiers, not values used for mathematical calculations.

Using a string preserves leading zeros and avoids numeric formatting issues.

### 7.2.8 admission_applications

**Database Design Questions**

Before defining the attributes of the `admission_applications` table, ask:

- How do we identify an admission application?
- Should every application have a unique application number?
- Which student submitted this application?
- Which class offering is the student applying for?
- What information is required when submitting an application?
- Do we need to store the application submission date?
- What application statuses do we need to support?
- Can a student submit multiple applications?
- How do we track application status changes?
- Which fields are mandatory?
- Which fields can be optional?

Stores actual admission applications.

| **Column**         | **Type**    | **Constraint** |
| ------------------ | ----------- | -------------- |
| id                 | UUID        | Primary Key    |
| application_number | VARCHAR(50) | UNIQUE         |
| student_id         | UUID        | Foreign Key    |
| class_offering_id  | UUID        | Foreign Key    |
| status             | VARCHAR(30) | NOT NULL       |
| submitted_at       | TIMESTAMPTZ | NOT NULL       |
| updated_at         | TIMESTAMPTZ | NOT NULL       |

```sql
CREATE TABLE admission_applications (
    id UUID PRIMARY KEY,
    application_number VARCHAR(50) UNIQUE,
    student_id UUID NOT NULL,
    class_offering_id UUID NOT NULL,
    status VARCHAR(30) NOT NULL,
    submitted_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL,

    CONSTRAINT fk_applications_student
        FOREIGN KEY (student_id)
        REFERENCES students(id),

    CONSTRAINT fk_applications_offering
        FOREIGN KEY (class_offering_id)
        REFERENCES class_offerings(id)
);
```

Possible statuses:

- SUBMITTED
- RESERVED
- CONFIRMED
- REJECTED
- CANCELLED
- EXPIRED

### 7.2.9 admission_holds

**Database Design Questions**

Before defining the attributes of the `admission_holds` table, ask:

- How do we identify an admission hold?
- Which admission application does this hold belong to?
- Why do we need a temporary seat reservation?
- What information is required when creating a hold?
- Do we need to store the hold expiration time?
- What statuses can a hold have?
- How do we identify whether a hold is active or expired?
- Can one application have multiple hold records?
- Which fields are mandatory?
- Which fields can be optional?
- Do we need to track when the hold was created or updated?

Stores temporary seat reservations.

| **Column**     | **Type**    | **Constraint** |
| -------------- | ----------- | -------------- |
| id             | UUID        | Primary Key    |
| application_id | UUID        | Foreign Key    |
| status         | VARCHAR(20) | NOT NULL       |
| expires_at     | TIMESTAMPTZ | NOT NULL       |
| created_at     | TIMESTAMPTZ | NOT NULL       |
| updated_at     | TIMESTAMPTZ | NOT NULL       |

Possible statuses:

- HELD
- CONFIRMED
- EXPIRED
- CANCELLED

A hold is created when a student successfully reserves a seat.

### 7.2.10 payments

**Database Design Questions**

Before defining the attributes of the `payments` table, ask:

- How do we identify a payment?
- Which admission application does this payment belong to?
- Should every payment have a unique payment reference?
- What information is required to create a payment?
- Do we need to store the payment amount and currency?
- Do we need to store the payment gateway transaction ID?
- Which payment methods do we need to support?
- What payment statuses do we need to support?
- Do we need to store the successful payment date?
- Can a payment exist without a gateway transaction ID?
- Which fields are mandatory?
- Which fields can be optional?

Stores payment attempts and transaction information.

| **Column**             | **Type**      | **Constraint** |
| ---------------------- | ------------- | -------------- |
| id                     | UUID          | Primary Key    |
| application_id         | UUID          | Foreign Key    |
| payment_reference      | VARCHAR(100)  | UNIQUE         |
| gateway_transaction_id | VARCHAR(150)  | NULL           |
| amount                 | NUMERIC(12,2) | NOT NULL       |
| currency               | VARCHAR(3)    | DEFAULT 'BDT'  |
| payment_method         | VARCHAR(30)   | NULL           |
| status                 | VARCHAR(20)   | NOT NULL       |
| paid_at                | TIMESTAMPTZ   | NULL           |
| created_at             | TIMESTAMPTZ   | NOT NULL       |
| updated_at             | TIMESTAMPTZ   | NOT NULL       |

Possible statuses:

- PENDING
- PROCESSING
- SUCCESS
- FAILED
- CANCELLED
- REFUNDED

An application may have multiple payment attempts.

For example, a student may retry payment after an earlier attempt fails.

### 7.2.11 payment_events

**Database Design Questions**

Before defining the attributes of the `payment_events` table, ask:

- How do we identify a payment event?
- Which payment does this event belong to?
- Does every payment event need a unique provider event ID?
- What information do we receive from the payment gateway?
- Do we need to store the original webhook payload?
- What types of payment events do we need to handle?
- How do we track whether an event has been processed?
- Do we need to store the event received time and processed time?
- What happens if event processing fails?
- Which fields are mandatory?
- Which fields can be optional?

Stores payment gateway webhook events.

| **Column**        | **Type**     | **Constraint** |
| ----------------- | ------------ | -------------- |
| id                | UUID         | Primary Key    |
| payment_id        | UUID         | Foreign Key    |
| provider_event_id | VARCHAR(150) | UNIQUE         |
| event_type        | VARCHAR(100) | NOT NULL       |
| payload           | JSONB        | NOT NULL       |
| processing_status | VARCHAR(20)  | NOT NULL       |
| received_at       | TIMESTAMPTZ  | NOT NULL       |
| processed_at      | TIMESTAMPTZ  | NULL           |
| error_message     | TEXT         | NULL           |

Why do we need this table?

Payment gateways may send the same webhook multiple times.

By storing the provider event ID and enforcing uniqueness, the system can detect duplicate events and avoid processing the same event more than once.

The original event payload also helps with debugging and auditing.

### 7.2.12 admission_status_histories

**Database Design Questions**

Before defining the attributes of the `admission_status_histories` table, ask:

- How do we identify an admission status history record?
- Which admission application does this record belong to?
- Why do we need to maintain status history?
- Do we need to store the previous status?
- Do we need to store the new status?
- Should we record the reason for each status change?
- Do we need to store when the status was changed?
- Can one application have multiple status history records?
- Which fields are mandatory?
- Which fields can be optional?

Tracks admission status transitions.

| **Column**      | **Type**    | **Constraint** |
| --------------- | ----------- | -------------- |
| id              | UUID        | Primary Key    |
| application_id  | UUID        | Foreign Key    |
| previous_status | VARCHAR(30) | NULL           |
| new_status      | VARCHAR(30) | NOT NULL       |
| reason          | TEXT        | NULL           |
| changed_at      | TIMESTAMPTZ | NOT NULL       |

Example:

| **Previous Status** | **New Status** | **Reason**          |
| ------------------- | -------------- | ------------------- |
| NULL                | SUBMITTED      | Application created |
| SUBMITTED           | RESERVED       | Seat reserved       |
| RESERVED            | CONFIRMED      | Payment verified    |

### 7.2.13 audit_logs

**Database Design Questions**

Before defining the attributes of the `audit_logs` table, ask:

- How do we identify an audit log record?
- Which school does this log belong to?
- Who performed the action?
- What action was performed?
- Which entity or record was affected?
- Do we need to store the entity type and entity ID?
- Should we store additional information in metadata?
- Do we need to track when the action occurred?
- Can the actor ID be empty for system-generated actions?
- Which fields are mandatory?
- Which fields can be optional?

Tracks important administrative activities.

| **Column**  | **Type**     | **Constraint** |
| ----------- | ------------ | -------------- |
| id          | UUID         | Primary Key    |
| school_id   | UUID         | Foreign Key    |
| actor_id    | UUID         | NULL           |
| action      | VARCHAR(100) | NOT NULL       |
| entity_type | VARCHAR(100) | NOT NULL       |
| entity_id   | UUID         | NOT NULL       |
| metadata    | JSONB        | NULL           |
| created_at  | TIMESTAMPTZ  | NOT NULL       |

Example: An administrator changes the seat capacity of Class 6 Morning Shift.

### 7.2.15 Common Database Design Questions

Before finalizing any database table, ask these common questions:

| **Category** | **Questions** |
| --- | --- |
| Identification | How do we uniquely identify this record? |
| Primary Key | What should be the primary key? |
| Foreign Key | Which other table does this entity depend on? |
| Required Fields | Which fields are mandatory? |
| Optional Fields | Which fields can be NULL? |
| Unique Constraint | Which fields or combinations must be unique? |
| Data Type | What data type should each attribute use? |
| Default Value | Does any field need a default value? |
| Validation | What validation rules should be applied? |
| Status | Does this entity need a status field? |
| Timestamps | Do we need `created_at` and `updated_at`? |
| Relationships | Is the relationship one-to-one, one-to-many, or many-to-many? |

### 7.2.16 Recommended Database Design Workflow

1. **Identify the Entity** — Identify the entity, such as Student, School, Payment, or Admission Application.
2. **Ask Requirement Questions** — Understand how the entity works and what information it needs.
3. **Identify Attributes** — Convert the answers into database columns.
4. **Define Constraints** — Identify Primary Keys, Foreign Keys, UNIQUE, NOT NULL, CHECK, and DEFAULT constraints.
5. **Define Relationships** — Determine how the entity connects to other tables.
6. **Finalize the Table Structure** — Decide column names, data types, constraints, and relationships.

**Important:** Database design should start with understanding the business requirements, not directly creating columns. First ask the questions, understand the answers, and then convert those answers into attributes and constraints.

### 7.2.14 Additional Tables

These tables can be introduced when the corresponding features are required.

| **Table**           | **Purpose**                                              |
| ------------------- | -------------------------------------------------------- |
| guardians           | Parent or guardian information                           |
| student_guardians   | Many-to-many relationship between students and guardians |
| users               | Authentication information                               |
| roles               | User roles such as ADMIN and STAFF                       |
| user_roles          | User-role mapping                                        |
| admission_documents | Student documents and uploaded files                     |
| payment_refunds     | Refund transaction history                               |
| notifications       | Email and SMS notification history                       |
| outbox_events       | Reliable background event publishing                     |

---

# 8. Database Normalization

Database normalization is the process of organizing relational data to reduce unnecessary duplication and prevent data anomalies.

The main objectives are:

- Reduce data redundancy.
- Maintain data consistency.
- Prevent insertion anomalies.
- Prevent update anomalies.
- Prevent deletion anomalies.
- Create clear relationships between entities.

For this project, the database should generally follow **Third Normal Form (3NF)**.

## 8.1 What happens without normalization?

Imagine storing all admission information in a single table.

### Unnormalized Example

| Student Name | Birth Reg. No. | Class | Shift | School | Payment Status |
|---|---|---|---|---|---|
| Rahim | 12345678901234567 | Class 6 | Morning | ABC School | SUCCESS |
| Karim | 12345678901234568 | Class 6 | Morning | ABC School | PENDING |
| Rahim | 12345678901234567 | Class 7 | Day | ABC School | FAILED |

Problems:

1. School information is repeated.
2. Student information is repeated.
3. Class information is repeated.
4. Updating school details requires multiple row updates.
5. Deleting an admission record may accidentally remove the only copy of related information.

These are examples of database anomalies.

## 8.2 First Normal Form (1NF)

A table is in First Normal Form when:

- Each column contains atomic values.
- Each cell contains a single value.
- There are no repeating groups or arrays of values in ordinary relational columns.
- Each row can be uniquely identified.

### Before 1NF

| Student ID | Student Name | Selected Shifts |
|---|---|---|
| 1 | Rahim | Morning, Day |
| 2 | Karim | Morning |

The `Selected Shifts` column contains multiple values.

### After 1NF

| Student ID | Student Name | Shift |
|---|---|---|
| 1 | Rahim | Morning |
| 1 | Rahim | Day |
| 2 | Karim | Morning |

In the actual design, shifts are stored separately in `class_shifts` and connected through `class_offerings`.

**Why is 1NF important?**

It makes data easier to query, filter, update, and relate through foreign keys.

## 8.3 Second Normal Form (2NF)

A table is in Second Normal Form when:

- It is already in 1NF.
- Every non-key attribute depends on the entire candidate key.
- There are no partial dependencies on part of a composite candidate key.

Consider this table:

| Student ID | Class Offering ID | Student Name | Class Name |
|---|---|---|---|
| 1 | 101 | Rahim | Class 6 |
| 2 | 101 | Karim | Class 6 |
| 1 | 102 | Rahim | Class 7 |

Assume the combination `(Student ID, Class Offering ID)` identifies each admission application.

Here:

- `Student Name` depends only on `Student ID`.
- `Class Name` depends on `Class Offering ID`.
- Neither depends on the complete composite key.

These are partial dependencies.

### After 2NF

Separate the information into appropriate tables:

**students**

| Student ID | Student Name |
|---|---|
| 1 | Rahim |
| 2 | Karim |

**class_offerings**

| Offering ID | Class Name |
|---|---|
| 101 | Class 6 |
| 102 | Class 7 |

**admission_applications**

| Application ID | Student ID | Offering ID |
|---|---|---|
| A1 | 1 | 101 |
| A2 | 2 | 101 |
| A3 | 1 | 102 |

**Why is 2NF important?**

Student information and class information can be updated independently without updating every admission record.

## 8.4 Third Normal Form (3NF)

A table is in Third Normal Form when:

- It is already in 2NF.
- Non-key attributes do not depend transitively on a candidate key.
- Non-key attributes depend on the key, the whole key, and nothing but the key.

Consider:

| Application ID | Student ID | Student Name | School ID | School Name |
|---|---|---|---|---|
| A1 | 1 | Rahim | S1 | ABC School |
| A2 | 2 | Karim | S1 | ABC School |

Dependencies:

```text
Application ID -> Student ID
Student ID -> Student Name

School ID -> School Name
```

The application table should not store student name and school name repeatedly.

### After 3NF

**students**

```text
id
birth_registration_number
first_name
last_name
date_of_birth
```

**schools**

```text
id
name
code
address
```

**admission_applications**

```text
id
student_id
class_offering_id
status
submitted_at
```

Now:

- Student details are stored in `students`.
- School details are stored in `schools`.
- Application details are stored in `admission_applications`.
- Relationships are maintained using foreign keys.

**Why is 3NF important?**

It reduces transitive dependencies and helps maintain consistency when the same student or school is associated with multiple applications.

## 8.5 Normalization Summary

| Normal Form | Main Rule | Project Example |
|---|---|---|
| 1NF | Atomic values | Store one shift reference per offering |
| 2NF | No partial dependency | Separate student and offering details from application |
| 3NF | No transitive dependency | Store school and student details in their own tables |

### Important Note

Normalization does not mean every piece of data must always be in a separate table.

For example:

- `class_offerings.total_seats` is stored there because it belongs to that offering.
- `payments.amount` is stored because it records the amount associated with a particular payment attempt.
- `payment_events.payload` uses JSONB because webhook payloads are semi-structured event data.

The objective is to model relationships correctly, not to create unnecessary tables.

---

# 9. Entity Relationships

The main relationships are:

| Relationship | Type |
|---|---|
| School → Academic Years | One-to-Many |
| School → Classes | One-to-Many |
| School → Class Shifts | One-to-Many |
| Academic Year → Class Offerings | One-to-Many |
| Class → Class Offerings | One-to-Many |
| Class Shift → Class Offerings | One-to-Many |
| Student → Admission Applications | One-to-Many |
| Class Offering → Admission Applications | One-to-Many |
| Admission Application → Admission Holds | One-to-Many |
| Admission Application → Payments | One-to-Many |
| Payment → Payment Events | One-to-Many |
| Admission Application → Status Histories | One-to-Many |

```mermaid
erDiagram
    SCHOOLS ||--o{ ACADEMIC_YEARS : has
    SCHOOLS ||--o{ CLASSES : offers
    SCHOOLS ||--o{ CLASS_SHIFTS : defines

    ACADEMIC_YEARS ||--o{ CLASS_OFFERINGS : contains
    CLASSES ||--o{ CLASS_OFFERINGS : included_in
    CLASS_SHIFTS ||--o{ CLASS_OFFERINGS : assigned_to

    STUDENTS ||--o{ ADMISSION_APPLICATIONS : submits
    CLASS_OFFERINGS ||--o{ ADMISSION_APPLICATIONS : receives

    ADMISSION_APPLICATIONS ||--o{ ADMISSION_HOLDS : has
    ADMISSION_APPLICATIONS ||--o{ PAYMENTS : has

    PAYMENTS ||--o{ PAYMENT_EVENTS : receives
    ADMISSION_APPLICATIONS ||--o{ ADMISSION_STATUS_HISTORIES : tracks
```

---

# 10. How to Think About API Design

API design should start with the business problem, not with HTTP methods.

A useful process is:

```mermaid
flowchart TD
    A[Understand Business Requirements]
    B[Identify Actors]
    C[Identify Resources]
    D[Understand Relationships]
    E[Define Business Rules]
    F[Map Actions to HTTP Methods]
    G[Design Request and Response]
    H[Define Validation and Errors]
    I[Consider Security and Edge Cases]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

## Step 1: Understand the Business Requirements

First, understand what the system should accomplish.

Example:

A student wants to apply for Class 6 Morning Shift.

The system must:

1. Identify the student.
2. Identify the selected class offering.
3. Check whether admission is open.
4. Check available seats.
5. Create an application.
6. Reserve a seat temporarily.
7. Return reservation details.

This describes a business workflow.

## Step 2: Identify Actors

An actor is someone or something that interacts with the system.

For this project:

| Actor | Responsibility |
|---|---|
| Student | Submit and track admission applications |
| Admin | Manage admission configuration |
| Payment Gateway | Process payment and send payment events |
| Background Worker | Expire overdue reservations |

The actor helps determine who can access which API.

## Step 3: Identify Resources

Look for important nouns in the requirements.

For example:

```text
School
Academic Year
Class
Shift
Class Offering
Student
Admission Application
Admission Hold
Payment
Payment Event
```

These nouns often become API resources.

Example:

```http
GET /api/classes
GET /api/class-offerings
POST /api/admission-applications
GET /api/admission-applications/{id}
GET /api/payments/{id}
```

## Step 4: Understand Resource Relationships

An admission application belongs to a student and a class offering.

```text
Student
   |
   | submits
   v
Admission Application
   |
   | selects
   v
Class Offering
```

This helps us decide which identifiers should appear in API paths or request bodies.

For example:

```http
POST /api/class-offerings/{offeringId}/admission-applications
```

This communicates that an application is being submitted for a particular offering.

Another valid design is:

```http
POST /api/admission-applications
```

with `classOfferingId` in the request body.

Both approaches can work. Choose a consistent API style based on the resource relationship and project requirements.

## Step 5: Map Business Actions to HTTP Methods

Use HTTP methods according to the intended operation.

| HTTP Method | Purpose | Example |
|---|---|---|
| GET | Retrieve a resource | Get available offerings |
| POST | Create a resource or trigger an operation | Submit application |
| PUT | Replace a resource | Update full offering configuration |
| PATCH | Partially update a resource | Update admission status |
| DELETE | Delete or remove a resource | Cancel an eligible hold |

Do not choose HTTP methods randomly.

For example, creating an application should use `POST`, not `GET`, because it changes server-side state.

## Step 6: Design Request and Response Contracts

An API contract defines:

- Endpoint.
- HTTP method.
- Required headers.
- Request body.
- Response body.
- Status codes.
- Validation rules.
- Error responses.

Example:

```http
POST /api/class-offerings/{offeringId}/admission-applications
Content-Type: application/json
```

Request:

```json
{
  "birthRegistrationNumber": "01234567890123456",
  "firstName": "Rahim",
  "lastName": "Uddin",
  "dateOfBirth": "2012-05-15"
}
```

Successful response:

```json
{
  "applicationId": "9a9b7d8a-0000-4000-8000-000000000001",
  "applicationNumber": "ADM-2027-000001",
  "status": "RESERVED",
  "hold": {
    "holdId": "7b7b7d8a-0000-4000-8000-000000000001",
    "expiresAt": "2027-01-01T10:10:00Z"
  }
}
```

The response should provide enough information for the frontend to continue the workflow.

## Step 7: Define Validation Rules

Examples:

- Birth Registration Number must contain exactly 17 digits.
- First name cannot be empty.
- Selected offering must exist.
- Admission must be open.
- The student must not have an active duplicate application.
- Available seat count must be greater than zero.

Validation should happen at the API boundary, but important business invariants must also be protected by database constraints and transactions.

## Step 8: Think About Edge Cases

For every endpoint, ask:

- What if the resource does not exist?
- What if the student submits duplicate data?
- What if the last seat is reserved by another request?
- What if payment fails?
- What if the same webhook arrives multiple times?
- What if the reservation expires during payment?
- What if the database is unavailable?

These questions make API design more reliable.

## Step 9: Consider Security

Before exposing an API, decide:

- Who can access it?
- Does the user own the requested application?
- Is the endpoint administrative?
- Is payment verification trusted?
- Can an unauthorized user modify another student's data?

A client-provided student ID is not proof of identity. Use authenticated identity and server-side authorization in a production implementation.

---

# 11. REST API Design

The following API contracts represent the proposed system design. Endpoint availability and request/response fields should be aligned with the actual backend implementation.

Base URL:

```text
http://localhost:8080/api
```

## 11.1 School APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /schools | Create a school |
| GET | /schools | Get all schools |
| GET | /schools/{schoolId} | Get school details |
| PUT | /schools/{schoolId} | Update school |
| DELETE | /schools/{schoolId} | Delete an eligible school |

## 11.2 Academic Year APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /academic-years | Create an academic year |
| GET | /academic-years | Get academic years |
| GET | /academic-years/{id} | Get academic year details |
| PATCH | /academic-years/{id}/admission-status | Open or close admission |

## 11.3 Class and Shift APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /classes | Create a class |
| GET | /classes | Get all classes |
| GET | /classes/{id} | Get class details |
| POST | /class-shifts | Create a shift |
| GET | /class-shifts | Get available shifts |

## 11.4 Class Offering APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /class-offerings | Create a class offering |
| GET | /class-offerings | Get available offerings |
| GET | /class-offerings/{id} | Get offering details |
| PATCH | /class-offerings/{id} | Update offering configuration |

Example:

```http
GET /api/class-offerings?academicYearId={id}&classId={id}
```

Response:

```json
{
  "items": [
    {
      "id": "offering-id",
      "className": "Class 6",
      "shiftName": "Morning",
      "totalSeats": 120,
      "availableSeats": 25,
      "admissionOpen": true
    }
  ]
}
```

Available seats are an informational snapshot. The reservation endpoint must recheck capacity inside a transaction.

## 11.5 Admission Application APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /class-offerings/{id}/admission-applications | Submit an application |
| GET | /admission-applications/{id} | Get application details |
| GET | /me/admission-applications | Get current student's applications |
| POST | /admission-applications/{id}/cancel | Cancel an eligible application |

Example application request:

```http
POST /api/class-offerings/{offeringId}/admission-applications
Content-Type: application/json
```

```json
{
  "birthRegistrationNumber": "01234567890123456",
  "firstName": "Rahim",
  "lastName": "Uddin",
  "dateOfBirth": "2012-05-15"
}
```

Example response:

```json
{
  "applicationId": "application-id",
  "applicationNumber": "ADM-2027-000001",
  "status": "RESERVED",
  "holdId": "hold-id",
  "expiresAt": "2027-01-01T10:10:00Z"
}
```

## 11.6 Admission Hold APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | /admission-holds/{id} | Get hold details |
| POST | /admission-holds/{id}/cancel | Cancel an eligible hold |

Example response:

```json
{
  "id": "hold-id",
  "status": "HELD",
  "expiresAt": "2027-01-01T10:10:00Z",
  "remainingSeconds": 420
}
```

`remainingSeconds` is only a display convenience. The backend must always validate the actual expiry using authoritative server/database time.

## 11.7 Payment APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | /admission-applications/{id}/payments | Create a payment attempt |
| GET | /payments/{id} | Get payment details |
| GET | /me/payments | Get current student's payments |
| POST | /payment-webhooks/{provider} | Receive provider webhook |

Example payment creation:

```http
POST /api/admission-applications/{applicationId}/payments
```

Request:

```json
{
  "paymentMethod": "SIMULATED"
}
```

Response:

```json
{
  "paymentId": "payment-id",
  "paymentReference": "PAY-2027-000001",
  "amount": 1500.00,
  "currency": "BDT",
  "status": "PENDING"
}
```

For a simulated payment, a development-only endpoint may simulate success or failure. Never expose an unprotected endpoint that allows a real client to declare its own payment successful in production.

## 11.8 API Design Summary

| Resource | Main Operations |
|---|---|
| Schools | Create, Read, Update |
| Academic Years | Create, Read, Update |
| Classes | Create, Read, Update |
| Class Shifts | Create, Read |
| Class Offerings | Create, Read, Update |
| Admission Applications | Create, Read, Cancel |
| Admission Holds | Read, Cancel |
| Payments | Create, Read |
| Payment Webhooks | Receive and process events |

---

# 12. Admission Workflow

## 12.1 Application and Reservation Flow

```mermaid
sequenceDiagram
    participant S as Student
    participant API as ASP.NET Core API
    participant DB as PostgreSQL

    S->>API: Submit admission application
    API->>API: Validate request
    API->>DB: Begin transaction
    API->>DB: Lock class_offering row
    DB-->>API: Locked offering

    API->>DB: Check duplicate application
    API->>DB: Expire overdue holds
    API->>DB: Count occupied seats

    alt Seat available
        API->>DB: Create application
        API->>DB: Create 10-minute hold
        API->>DB: Commit transaction
        API-->>S: Reservation successful
    else No seat available
        API->>DB: Rollback transaction
        API-->>S: 409 Conflict
    end
```

## 12.2 Payment Confirmation Flow

```mermaid
sequenceDiagram
    participant S as Student
    participant API as ASP.NET Core API
    participant PG as Payment Gateway
    participant DB as PostgreSQL

    S->>API: Initiate payment
    API->>DB: Create payment record
    API->>PG: Create payment request
    PG-->>S: Payment interface

    S->>PG: Complete payment
    PG->>API: Payment webhook
    API->>API: Verify signature and transaction

    API->>DB: Begin transaction
    API->>DB: Lock offering and hold
    API->>DB: Validate payment and expiry

    alt Payment verified and hold valid
        API->>DB: Mark payment SUCCESS
        API->>DB: Confirm hold and application
        API->>DB: Commit
    else Invalid, expired or unsuccessful
        API->>DB: Record appropriate outcome
        API->>DB: Commit or rollback as appropriate
    end

    API-->>PG: Acknowledge webhook
```

---

# 13. Concurrency Control

Concurrency is one of the most important challenges in this project.

## 13.1 The Race Condition Problem

Suppose only one seat remains.

Two students send requests at almost the same time.

Without concurrency control:

```text
Request A -> Available seats = 1
Request B -> Available seats = 1

Request A -> Create reservation
Request B -> Create reservation

Final result -> Overbooking
```

## 13.2 Use PostgreSQL Row-Level Locking

Use `SELECT ... FOR UPDATE` inside a transaction.

```sql
BEGIN;

SELECT id, total_seats
FROM class_offerings
WHERE id = @offeringId
FOR UPDATE;

-- Validate admission status.
-- Expire overdue holds.
-- Check duplicate applications.
-- Count occupied seats.
-- Create application and hold if capacity allows.

COMMIT;
```

The row lock ensures competing transactions for the same offering are serialized.

## 13.3 Why Not Use C# lock or SemaphoreSlim?

C# `lock` and `SemaphoreSlim` coordinate threads within one application process.

Consider:

```text
Backend Instance A
Backend Instance B
Backend Instance C
```

A process-local lock in Instance A does not prevent Instance B from processing the same seat at the same time.

Database row-level locking coordinates requests across multiple application instances that share the same PostgreSQL database.

## 13.4 Seat Availability Calculation

A seat is occupied when:

- Its hold is `HELD` and has not expired.
- Its hold is `CONFIRMED`.

Conceptually:

```sql
SELECT COUNT(*)
FROM admission_holds h
JOIN admission_applications a
    ON a.id = h.application_id
WHERE a.class_offering_id = @offeringId
  AND (
      h.status = 'CONFIRMED'
      OR (
          h.status = 'HELD'
          AND h.expires_at > NOW()
      )
  );
```

Then:

```text
Available Seats = Total Seats - Occupied Seats
```

The final capacity check must occur while holding the offering row lock.

## 13.5 Important Invariant

```text
Confirmed Seats + Active Held Seats <= Total Seats
```

Every operation that changes seat occupancy must preserve this invariant.

---

# 14. Payment Processing

Payment processing must be designed carefully because payment gateways can send duplicate, delayed, or unexpected events.

## 14.1 Payment Lifecycle

```text
PENDING
   |
   v
PROCESSING
   |
   +------> SUCCESS
   |
   +------> FAILED
   |
   +------> CANCELLED
```

Refunds should be handled as a separate process if supported.

## 14.2 Duplicate Webhook Handling

A gateway may send the same webhook multiple times.

Use:

- A unique provider event ID.
- Signature verification.
- Transaction reference validation.
- Amount and currency validation.
- Idempotent processing.
- Database transactions.

Example:

```sql
CREATE UNIQUE INDEX uq_payment_provider_event
ON payment_events (provider_event_id);
```

If an event has already been processed, do not perform the same business transition again.

## 14.3 Idempotency

Idempotency means performing the same operation multiple times produces the same effective result.

For example:

```text
First successful webhook:
Payment -> SUCCESS
Application -> CONFIRMED

Duplicate webhook:
Payment remains SUCCESS
Application remains CONFIRMED
```

A duplicate event must not confirm multiple admissions or allocate another seat.

---

# 15. Automatic Hold Expiration

A student gets 10 minutes to complete payment.

The expiration time can be calculated using database time:

```sql
NOW() + INTERVAL '10 minutes'
```

## 15.1 Background Worker

A .NET `BackgroundService` can periodically find expired holds.

Conceptual query:

```sql
UPDATE admission_holds
SET
    status = 'EXPIRED',
    updated_at = NOW()
WHERE status = 'HELD'
  AND expires_at <= NOW();
```

The actual implementation must coordinate with confirmation and reservation operations using a consistent locking and transaction strategy.

## 15.2 Why Do We Need a Background Worker?

Without a worker, an expired reservation might remain marked as `HELD` indefinitely if no new request triggers cleanup.

A background worker ensures overdue holds are eventually transitioned to `EXPIRED`.

However, availability queries must ignore expired holds even if the worker has not run yet.

## 15.3 Hold Expiration Rules

- A hold is valid only before its expiration time.
- An expired hold cannot be confirmed.
- An expired hold must not consume a seat.
- A student can apply again after the old application is no longer active, subject to the duplicate application rules.

---

# 16. API Error Handling

Use appropriate HTTP status codes.

| Status Code | Meaning | Example |
|---|---|---|
| 200 | OK | Successfully retrieved a resource |
| 201 | Created | Application successfully created |
| 204 | No Content | Successfully cancelled a resource |
| 400 | Bad Request | Invalid request format |
| 401 | Unauthorized | User is not authenticated |
| 403 | Forbidden | User is not allowed to access the resource |
| 404 | Not Found | Application does not exist |
| 409 | Conflict | No available seats or duplicate active application |
| 422 | Unprocessable Content | Valid JSON but invalid business input |
| 500 | Internal Server Error | Unexpected server error |
| 503 | Service Unavailable | Required service or database unavailable |

Example error response:

```json
{
  "type": "https://example.com/problems/seat-unavailable",
  "title": "Seat Unavailable",
  "status": 409,
  "detail": "No available seats remain for the selected class offering."
}
```

Use ASP.NET Core Problem Details for consistent API errors.

Do not expose database exceptions, SQL statements, secrets, or internal stack traces to clients.

---

# 17. Security Considerations

Security requirements depend on the actual authentication implementation.

Important production considerations:

- Use proper authentication.
- Use role-based authorization for administrative APIs.
- Verify that a student owns the requested application.
- Validate all incoming request data.
- Store passwords using a suitable password hashing algorithm.
- Never trust client-provided payment status.
- Verify payment gateway webhook signatures.
- Keep connection strings and secrets outside source control.
- Use HTTPS in production.
- Apply rate limiting to sensitive endpoints.
- Avoid exposing unnecessary student personal information.

**Important:** A Birth Registration Number or a custom student ID header is not authentication. It can identify a record, but it does not prove that the caller owns that identity.

---

# 18. Edge Cases

A reliable admission system must handle more than the successful flow.

| Scenario | Expected Behavior |
|---|---|
| Invalid Birth Registration Number | Reject validation |
| Unknown class offering | Return 404 |
| Admission is closed | Reject application |
| No seats available | Return 409 |
| Duplicate active application | Return 409 |
| Two students request the last seat | Only one succeeds |
| Payment fails | Keep admission unconfirmed |
| Payment webhook arrives twice | Process once |
| Payment webhook arrives late | Verify current hold and payment state |
| Hold expires | Mark EXPIRED and release capacity |
| Student cancels a hold | Release the reservation |
| Student accesses another application | Return 403 or appropriate non-disclosing response |
| Backend restarts | Persisted data remains available |
| Database becomes unavailable | Return service error |
| Expiry worker runs multiple times | Processing remains safe and idempotent |
| Confirmation and expiry happen together | Only one valid state transition succeeds |
| Student refreshes the browser | Retrieve current state from backend |

---

# 19. Environment Configuration

Example environment variables:

```env
POSTGRES_DB=school_admission
POSTGRES_USER=postgres
POSTGRES_PASSWORD=change_me
POSTGRES_PORT=5432

ASPNETCORE_ENVIRONMENT=Development
ASPNETCORE_URLS=http://+:8080

ConnectionStrings__DefaultConnection=Host=db;Port=5432;Database=school_admission;Username=postgres;Password=change_me

HOLD_DURATION_SECONDS=600

VITE_API_BASE_URL=http://localhost:8080
```

Do not commit real credentials or production secrets to GitHub.

---

# 20. Docker Setup

If Docker Compose is configured, the application can be started with:

```bash
docker compose up --build
```

Stop the containers:

```bash
docker compose down
```

Remove containers and the database volume:

```bash
docker compose down -v
```

**Warning:** `docker compose down -v` deletes the database volume and its persisted data.

Example local services:

| Service | Port |
|---|---|
| Frontend | 5173 |
| Backend API | 8080 |
| PostgreSQL | 5432 |

Use the actual ports configured in your project.

---

# 21. Testing Strategy

Testing should verify both normal functionality and concurrency behavior.

## 21.1 Unit Tests

Test business rules such as:

- Application validation.
- Hold expiration.
- Admission status transitions.
- Payment status transitions.
- Duplicate application rules.

## 21.2 Integration Tests

Test interactions with PostgreSQL:

- Create an application.
- Reserve a seat.
- Confirm admission.
- Expire a hold.
- Cancel an eligible hold.
- Reject duplicate applications.

## 21.3 Concurrency Tests

Example scenario:

```text
Total Seats = 10
Concurrent Requests = 100

Expected:
Successful Reservations <= 10
Overbooking = 0
```

Use a real PostgreSQL test database or Testcontainers for tests that verify row-level locking and transaction behavior.

An in-memory EF Core provider does not reproduce PostgreSQL row-level locking behavior.

## 21.4 Payment Tests

- Successful payment.
- Failed payment.
- Duplicate webhook.
- Invalid webhook signature.
- Delayed webhook.
- Payment received after hold expiration.

## 21.5 Frontend Tests

- Display available offerings.
- Submit an application.
- Display reservation details.
- Show countdown.
- Refresh and retrieve current application state.
- Display API errors.

---

# 22. Future Improvements

Possible future improvements include:

- Real authentication and authorization.
- Guardian management.
- Student document uploads.
- Real payment gateway integration.
- Email and SMS notifications.
- Administrative dashboard.
- Admission reports.
- Refund management.
- Reliable event processing with the Outbox Pattern.
- Observability and structured logging.
- Rate limiting.
- Automated backups.
- Deployment to a cloud platform.

These are future improvements unless already implemented.

---

# 23. Key Engineering Concepts

This project provides practical experience with the following software engineering concepts.

| Concept | How It Is Used |
|---|---|
| REST API Design | Designing resource-based HTTP endpoints |
| Database Normalization | Reducing data redundancy and dependencies |
| Foreign Keys | Maintaining relational integrity |
| Database Indexing | Improving query performance |
| ACID Transactions | Protecting critical admission operations |
| Row-Level Locking | Preventing concurrent overbooking |
| Race Conditions | Handling simultaneous admission requests |
| Idempotency | Safely processing duplicate payment events |
| Background Processing | Expiring overdue reservations |
| State Management | Managing application, hold, and payment statuses |
| Layered Architecture | Separating application responsibilities |
| Docker | Running application services consistently |
| Integration Testing | Verifying database-dependent behavior |

## Final Takeaway

The main challenge in an online admission system is not simply creating an application form or displaying available seats.

The real engineering challenge is ensuring that:

- Every admission follows the defined FCFS policy.
- Seat capacity is never exceeded.
- Temporary reservations expire correctly.
- Payment events are verified and processed safely.
- Duplicate requests do not create inconsistent records.
- Database relationships preserve data integrity.

The system uses database transactions, row-level locking, normalized relational data, and clear API contracts to address these challenges.

---

**Project:** School Admission System  
**Architecture:** Layered Architecture / Modular Monolith  
**Backend:** ASP.NET Core Web API  
**Frontend:** React + TypeScript  
**Database:** PostgreSQL