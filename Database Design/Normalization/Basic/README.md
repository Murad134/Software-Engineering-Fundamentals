# Database Normalization

## What is Normalization?

Normalization is the process of organizing data in a database to reduce data redundancy and improve data integrity.

It involves dividing larger tables into smaller related tables and establishing relationships between them.

**Main Goals of Normalization:**

- Reduce data redundancy.
- Maintain data consistency.
- Eliminate Insertion, Update, and Deletion Anomalies.
- Improve database structure and maintainability.
- Ensure data integrity.

### Commonly Used Normal Forms

1. First Normal Form (1NF)
2. Second Normal Form (2NF)
3. Third Normal Form (3NF)
4. Boyce-Codd Normal Form (BCNF)
5. Fourth Normal Form (4NF)
6. Fifth Normal Form (5NF)

---

## Why Do We Need Normalization?

The main purpose of normalization is to eliminate data redundancy and prevent database anomalies.

When the same information is stored in multiple places, it can create inconsistencies and data integrity problems.

### Types of Database Anomalies

There are three major types of anomalies:

### 1. Insertion Anomaly

An insertion anomaly occurs when we cannot insert certain data into a table without having other unrelated data.

**Example:**

Suppose a new course is created, but no student has enrolled in that course yet. If student and course information are stored in the same table, inserting the new course information may become difficult.

### 2. Update Anomaly

An update anomaly occurs when the same data is stored in multiple rows, and updating only some of those rows creates inconsistency.

**Example:**

Suppose a course name changes from `Database` to `Advanced Database`. If we update only some rows but forget the others, the database will contain inconsistent information.

### 3. Deletion Anomaly

A deletion anomaly occurs when deleting one record unintentionally removes other important information.

**Example:**

Suppose only one student is enrolled in a particular course. If we delete that student's record, we may also lose the course information stored in the same row.

**Summary:**

| Anomaly | Description |
|---|---|
| Insertion Anomaly | Difficulty inserting new data |
| Update Anomaly | Inconsistent data after updating |
| Deletion Anomaly | Unintended loss of important data |

---

## First Normal Form (1NF)

**Key Principle: Atomicity**

First Normal Form (1NF) requires that every cell in a table contains only a single atomic value.

### Rules of 1NF

- Each cell must contain a single value.
- No multivalued attributes are allowed.
- Each row should be uniquely identifiable, typically using a primary key.
- Values in a column should belong to the same domain.

### Example: Without 1NF

| StudentID | Name | Phone |
|---|---|---|
| 101 | Rahim | 017111, 018222 |
| 102 | Karim | 019333, 016444 |

**Problem:**

The Phone column contains multiple values in a single cell. Therefore, this table violates 1NF.

### Example: With 1NF

| StudentID | Name | Phone |
|---|---|---|
| 101 | Rahim | 017111 |
| 101 | Rahim | 018222 |
| 102 | Karim | 019333 |
| 102 | Karim | 016444 |

Now, every cell contains a single atomic value.

Another approach is to create a separate table for phone numbers.

**Student Table**

| StudentID (PK) | Name |
|---|---|
| 101 | Rahim |
| 102 | Karim |

**StudentPhone Table**

| StudentID (FK) | Phone |
|---|---|
| 101 | 017111 |
| 101 | 018222 |
| 102 | 019333 |
| 102 | 016444 |

**Remember:** 1NF = One Cell = One Value.

---

## Second Normal Form (2NF)

**Key Principle: Full Functional Dependency**

Second Normal Form (2NF) requires:

1. The table must already be in 1NF.
2. There must be no partial dependency of non-prime attributes on any candidate key.

### What is a Composite Key?

A composite key is a key consisting of two or more attributes that together uniquely identify a record.

**Example:**

In a StudentCourse table, `(StudentID, CourseID)` can uniquely identify a student's enrollment in a particular course.

### What is Partial Dependency?

Partial dependency occurs when a non-prime attribute depends on only a proper subset of a composite candidate key rather than the entire key.

### Example: Without 2NF

| StudentID | CourseID | StudentName | CourseName | Grade |
|---|---|---|---|---|
| 101 | C01 | Rahim | Database | A |
| 101 | C02 | Rahim | Networking | B |
| 102 | C01 | Karim | Database | A |

**Composite Primary Key:** `(StudentID, CourseID)`

**Functional Dependencies:**

```text
StudentID → StudentName

CourseID → CourseName

(StudentID, CourseID) → Grade
```

**Problem:**

- StudentName depends only on StudentID.
- CourseName depends only on CourseID.
- Grade depends on both StudentID and CourseID.

StudentName and CourseName have partial dependencies because they depend on only a part of the composite key.

Therefore, this table violates 2NF.

### Example: With 2NF

To eliminate partial dependencies, divide the table into three related tables.

**1. Student Table**

| StudentID (PK) | StudentName |
|---|---|
| 101 | Rahim |
| 102 | Karim |

**2. Course Table**

| CourseID (PK) | CourseName |
|---|---|
| C01 | Database |
| C02 | Networking |

**3. StudentCourse Table**

| StudentID (PK, FK) | CourseID (PK, FK) | Grade |
|---|---|---|
| 101 | C01 | A |
| 101 | C02 | B |
| 102 | C01 | A |

Now, every non-prime attribute depends on the entire candidate key of its table.

There is no partial dependency, so the tables satisfy 2NF.

**Remember:** 2NF = 1NF + No Partial Dependency.

---

## Third Normal Form (3NF)

**Key Principle: Elimination of Transitive Dependency**

Third Normal Form (3NF) requires:

1. The table must already be in 2NF.
2. Every non-prime attribute must be non-transitively dependent on every candidate key.

### What is Transitive Dependency?

Transitive dependency occurs when a non-key attribute depends on another non-key attribute rather than depending directly on a candidate key.

**Example:**

```text
StudentID → DepartmentID

DepartmentID → DepartmentName
```

Here:

- StudentID determines DepartmentID.
- DepartmentID determines DepartmentName.

Therefore:

```text
StudentID → DepartmentName
```

This is an example of transitive dependency.

### Example: Without 3NF

**Student Table**

| StudentID | StudentName | DepartmentID | DepartmentName |
|---|---|---|---|
| 101 | Rahim | D01 | CSE |
| 102 | Karim | D01 | CSE |
| 103 | Sakib | D02 | EEE |

**Functional Dependencies:**

```text
StudentID → StudentName

StudentID → DepartmentID

DepartmentID → DepartmentName
```

**Problem:**

- DepartmentName depends on DepartmentID.
- DepartmentID depends on StudentID.
- Therefore, DepartmentName has a transitive dependency on StudentID.

This creates unnecessary data redundancy.

### Example: With 3NF

To eliminate transitive dependency, divide the table into two related tables.

**1. Student Table**

| StudentID (PK) | StudentName | DepartmentID (FK) |
|---|---|---|
| 101 | Rahim | D01 |
| 102 | Karim | D01 |
| 103 | Sakib | D02 |

**2. Department Table**

| DepartmentID (PK) | DepartmentName |
|---|---|
| D01 | CSE |
| D02 | EEE |

Now:

- StudentName depends on StudentID.
- DepartmentID depends on StudentID.
- DepartmentName depends on DepartmentID.

The transitive dependency is eliminated from the Student table.

Therefore, the tables satisfy 3NF.

**Remember:** 3NF = 2NF + No Transitive Dependency (in the usual non-prime attribute case).

### Formal Definition of 3NF

For every non-trivial functional dependency `X → A`, at least one of the following conditions must hold:

1. X is a superkey.
2. A is a prime attribute.

This is the formal definition of 3NF.

---

## Prime Attribute vs Non-Prime Attribute

Understanding prime and non-prime attributes is important for 2NF and 3NF.

**Prime Attribute:**

An attribute that is part of at least one candidate key is called a prime attribute.

**Non-Prime Attribute:**

An attribute that is not part of any candidate key is called a non-prime attribute.

**Example:**

Suppose the candidate key is `(StudentID, CourseID)`.

| Attribute | Type |
|---|---|
| StudentID | Prime Attribute |
| CourseID | Prime Attribute |
| StudentName | Non-Prime Attribute |
| CourseName | Non-Prime Attribute |
| Grade | Non-Prime Attribute |

---

## Quick Comparison: 1NF vs 2NF vs 3NF

| Normal Form | Main Requirement | Eliminates |
|---|---|---|
| 1NF | Atomic values | Multivalued attributes |
| 2NF | 1NF + No partial dependency | Partial dependency |
| 3NF | 2NF + Formal 3NF condition | Transitive dependency in common cases |

### Easy Way to Remember

- **1NF:** Every cell contains a single atomic value.
- **2NF:** Every non-prime attribute must fully depend on every candidate key.
- **3NF:** Non-prime attributes must not depend transitively on candidate keys.

---