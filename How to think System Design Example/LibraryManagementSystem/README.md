# Library Management System
## Database Normalization (1NF → 2NF → 3NF) & REST API Design

---

# 1. Project Overview

A Library Management System manages books, authors, publishers, library members, book copies, and borrowing activities.

### Main Objectives

1. Understand Database Normalization.
2. Reduce Data Redundancy.
3. Prevent Insert, Update, and Delete Anomalies.
4. Maintain Data Integrity.
5. Design relational database tables.
6. Establish Primary Key and Foreign Key relationships.
7. Design RESTful APIs.
8. Implement CRUD Operations.
9. Understand API Request and Response.
10. Manage book borrowing and returning.

### Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| Framework | Express.js |
| Database | PostgreSQL |
| API Architecture | REST API |
| Data Format | JSON |
| Authentication | JWT |
| API Testing | Postman |

---

# 2. Database Normalization

Database Normalization is the process of organizing data into multiple related tables to reduce redundancy and improve data integrity.

## 2.1 Normalization Process

```text
Initial Table
     |
     v
Check 1NF
     |
     v
Check 2NF
     |
     +------------------+
     |                  |
    Pass               Fail
     |                  |
     v                  v
 Check 3NF       Remove Partial
     |           Dependency
     |                  |
     +------------------+
              |
              v
          Check 3NF
              |
          +---+---+
          |       |
         Pass    Fail
          |       |
          |       v
          |   Remove Transitive
          |      Dependency
          |       |
          +---+---+
              |
              v
       Final 3NF Tables
```

## 2.2 Important Concepts

### Functional Dependency

When one attribute determines another attribute.

```text
book_id → book_title
```

### Candidate Key

A minimal attribute or combination of attributes that uniquely identifies a row.

### Composite Key

A Primary Key consisting of two or more attributes.

```text
(loan_id, copy_id)
```

### Partial Dependency

A Non-key Attribute depends on only a part of a Composite Candidate Key.

```text
(loan_id, copy_id)

copy_id → book_title
```

### Transitive Dependency

A Non-key Attribute depends on another Non-key Attribute.

```text
book_id → publisher_id

publisher_id → publisher_name
```

---

# 3. Initial Database: Five Tables

Initially, we will consider five tables:

1. `books`
2. `members`
3. `book_loans`
4. `loan_details`
5. `book_authors`

These initial tables contain some redundant information. We will normalize them step by step.

---

# 4. Table 1: books

## Initial Table

| Book ID | ISBN | Book Title | Publisher Name | Publisher Phone | Category Name |
|---|---|---|---|---|---|
| B001 | ISBN001 | Clean Code | Tech Publications | 01711111111 | Programming |
| B002 | ISBN002 | Database Systems | Knowledge Press | 01722222222 | Database |
| B003 | ISBN003 | Effective Java | Tech Publications | 01711111111 | Programming |

### 1NF Check

- Every cell contains an atomic value.
- No multiple values exist in a single cell.
- Every book has a unique Book ID.

**Result: 1NF PASS**

### 2NF Check

Primary Key:

```text
book_id
```

Candidate Keys:

```text
book_id
isbn
```

Both Candidate Keys contain only one attribute.

Therefore, no Partial Dependency exists.

**Result: 2NF PASS**

### 3NF Check

Functional Dependencies:

```text
book_id → publisher_name

publisher_name → publisher_phone
```

Dependency Flow:

```text
book_id
    |
    v
publisher_name
    |
    v
publisher_phone
```

Publisher Phone depends on Publisher Name, which is a Non-key Attribute in the books table.

This creates Transitive Dependency.

**Result: 3NF FAIL**

### Convert into 3NF

Create a separate `publishers` table.

Remove Publisher Name and Publisher Phone from the `books` table.

Use `publisher_id` as a Foreign Key.

### New Table: publishers

| Publisher ID | Publisher Name | Publisher Phone |
|---|---|---|
| PUB001 | Tech Publications | 01711111111 |
| PUB002 | Knowledge Press | 01722222222 |

### Final Table: books

| Book ID | ISBN | Book Title | Publisher ID | Category Name |
|---|---|---|---|---|
| B001 | ISBN001 | Clean Code | PUB001 | Programming |
| B002 | ISBN002 | Database Systems | PUB002 | Database |
| B003 | ISBN003 | Effective Java | PUB001 | Programming |

**Result: 3NF PASS**

Note: In the final design, categories will also be stored in a separate `categories` table.

---

# 5. Table 2: members

## Initial Table

| Member ID | Membership No | Member Name | Email | Phone | Address |
|---|---|---|---|---|---|
| M001 | MEM001 | Murad Hosen | murad@example.com | 01711111111 | Dhaka |
| M002 | MEM002 | Rahim Ahmed | rahim@example.com | 01722222222 | Jashore |
| M003 | MEM003 | Karim Hasan | karim@example.com | 01733333333 | Khulna |

### 1NF Check

- Every cell contains atomic values.
- No repeating groups exist.
- Every member has a unique Member ID.

**Result: 1NF PASS**

### 2NF Check

Primary Key:

```text
member_id
```

Candidate Keys:

```text
member_id
membership_no
email
```

Each Candidate Key contains only one attribute.

No Partial Dependency exists.

**Result: 2NF PASS**

### 3NF Check

Functional Dependency:

```text
member_id → membership_no, member_name,
            email, phone, address
```

No Non-key Attribute determines another Non-key Attribute.

**Result: 3NF PASS**

### Final Table

`members` remains unchanged.

---

# 6. Table 3: book_loans

## Initial Table

| Loan ID | Member Name | Member Phone | Issue Date | Due Date | Status |
|---|---|---|---|---|---|
| L001 | Murad Hosen | 01711111111 | 2027-01-10 | 2027-01-20 | ACTIVE |
| L002 | Rahim Ahmed | 01722222222 | 2027-01-11 | 2027-01-21 | RETURNED |
| L003 | Karim Hasan | 01733333333 | 2027-01-12 | 2027-01-22 | ACTIVE |

### 1NF Check

All cells contain atomic values.

**Result: 1NF PASS**

### 2NF Check

Primary Key:

```text
loan_id
```

Candidate Key:

```text
loan_id
```

No Composite Candidate Key exists.

**Result: 2NF PASS**

### 3NF Check

Functional Dependencies:

```text
loan_id → member_name

member_name → member_phone
```

Dependency Flow:

```text
loan_id
    |
    v
member_name
    |
    v
member_phone
```

Member Phone depends on Member Name.

This creates Transitive Dependency.

**Result: 3NF FAIL**

### Convert into 3NF

Remove Member Name and Member Phone from the `book_loans` table.

Use `member_id` as a Foreign Key.

### Final Table: book_loans

| Loan ID | Member ID | Issue Date | Due Date | Status |
|---|---|---|---|---|
| L001 | M001 | 2027-01-10 | 2027-01-20 | ACTIVE |
| L002 | M002 | 2027-01-11 | 2027-01-21 | RETURNED |
| L003 | M003 | 2027-01-12 | 2027-01-22 | ACTIVE |

**Result: 3NF PASS**

---

# 7. Table 4: loan_details

A single borrowing transaction can contain multiple book copies.

Therefore, `loan_details` will use a Composite Primary Key.

## Initial Table

| Loan ID | Copy ID | Book Title | Member Name | Quantity | Return Date |
|---|---|---|---|---|---|
| L001 | C001 | Clean Code | Murad Hosen | 1 | NULL |
| L001 | C002 | Database Systems | Murad Hosen | 1 | NULL |
| L002 | C003 | Effective Java | Rahim Ahmed | 1 | 2027-01-18 |
| L002 | C004 | Clean Code | Rahim Ahmed | 1 | 2027-01-18 |

### 1NF Check

Every cell contains an atomic value.

A separate row represents each borrowed copy.

**Result: 1NF PASS**

### 2NF Check

Composite Primary Key:

```text
(loan_id, copy_id)
```

Functional Dependencies:

```text
loan_id → member_name

copy_id → book_title
```

Both dependencies use only part of the Composite Key.

These are Partial Dependencies.

**Result: 2NF FAIL**

### Convert into 2NF

Remove Member Name and Book Title from `loan_details`.

Member Name belongs in the `members` table.

Book Title belongs in the `books` table.

The copy information belongs in a separate `book_copies` table.

### New Table: book_copies

| Copy ID | Book ID | Barcode | Copy Status |
|---|---|---|---|
| C001 | B001 | BAR001 | BORROWED |
| C002 | B002 | BAR002 | BORROWED |
| C003 | B003 | BAR003 | AVAILABLE |
| C004 | B001 | BAR004 | AVAILABLE |

### Final Table: loan_details

| Loan ID | Copy ID | Return Date |
|---|---|---|
| L001 | C001 | NULL |
| L001 | C002 | NULL |
| L002 | C003 | 2027-01-18 |
| L002 | C004 | 2027-01-18 |

**Result: 2NF PASS**

### 3NF Check

```text
(loan_id, copy_id) → return_date
```

No Transitive Dependency exists.

**Result: 3NF PASS**

Note: A copy can appear in multiple historical loan records, but it must not have more than one active loan at the same time.

---

# 8. Table 5: book_authors

A book may have multiple authors, and an author may write multiple books.

This is a Many-to-Many relationship.

## Initial Table

| Book ID | Author ID | Book Title | Author Name |
|---|---|---|---|
| B001 | A001 | Clean Code | Robert C. Martin |
| B001 | A002 | Clean Code | Another Author |
| B002 | A003 | Database Systems | Database Author |
| B003 | A001 | Effective Java | Robert C. Martin |

### 1NF Check

All cells contain atomic values.

**Result: 1NF PASS**

### 2NF Check

Composite Primary Key:

```text
(book_id, author_id)
```

Functional Dependencies:

```text
book_id → book_title

author_id → author_name
```

Book Title depends only on `book_id`.

Author Name depends only on `author_id`.

Both are Partial Dependencies.

**Result: 2NF FAIL**

### Convert into 2NF

Create a separate `authors` table.

Store the relationship in the `book_authors` junction table.

### New Table: authors

| Author ID | Author Name |
|---|---|
| A001 | Robert C. Martin |
| A002 | Another Author |
| A003 | Database Author |

### Final Table: book_authors

| Book ID | Author ID |
|---|---|
| B001 | A001 |
| B001 | A002 |
| B002 | A003 |
| B003 | A001 |

### 3NF Check

```text
(book_id, author_id)
```

Both attributes together identify one book-author relationship.

No non-key attributes remain in this junction table.

**Result: 3NF PASS**

---

# 9. Final Normalized Database

After normalization, we have eight tables.

| Table | Responsibility |
|---|---|
| `categories` | Book Category Information |
| `publishers` | Publisher Information |
| `books` | Book Information |
| `authors` | Author Information |
| `book_authors` | Book and Author Relationship |
| `members` | Library Member Information |
| `book_copies` | Physical Book Copy Information |
| `book_loans` | Borrowing Transaction Information |
| `loan_details` | Individual Borrowed Copy Details |

**Total: 9 tables**

## 9.1 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    CATEGORIES ||--o{ BOOKS : categorizes
    PUBLISHERS ||--o{ BOOKS : publishes
    BOOKS ||--o{ BOOK_COPIES : has
    BOOKS ||--o{ BOOK_AUTHORS : written_by
    AUTHORS ||--o{ BOOK_AUTHORS : writes
    MEMBERS ||--o{ BOOK_LOANS : borrows
    BOOK_LOANS ||--o{ LOAN_DETAILS : contains
    BOOK_COPIES ||--o{ LOAN_DETAILS : borrowed_as

    CATEGORIES {
        int category_id PK
        string category_name UK
    }

    PUBLISHERS {
        int publisher_id PK
        string publisher_name
        string publisher_phone
    }

    BOOKS {
        int book_id PK
        string isbn UK
        string book_title
        int publisher_id FK
        int category_id FK
        int publication_year
    }

    AUTHORS {
        int author_id PK
        string author_name
    }

    BOOK_AUTHORS {
        int book_id PK, FK
        int author_id PK, FK
    }

    MEMBERS {
        int member_id PK
        string membership_no UK
        string member_name
        string email UK
        string phone
        string address
    }

    BOOK_COPIES {
        int copy_id PK
        int book_id FK
        string barcode UK
        string copy_status
    }

    BOOK_LOANS {
        int loan_id PK
        int member_id FK
        date issue_date
        date due_date
        string status
    }

    LOAN_DETAILS {
        int loan_id PK, FK
        int copy_id PK, FK
        date return_date
    }
```

---

# 10. SQL Database Schema

The following PostgreSQL schema represents the final normalized database.

## 10.1 Create Database

```sql
CREATE DATABASE library_management;
```

Connect to the database:

```sql
\c library_management;
```

## 10.2 Create Categories Table

```sql
CREATE TABLE categories (
    category_id SERIAL PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL UNIQUE
);
```

## 10.3 Create Publishers Table

```sql
CREATE TABLE publishers (
    publisher_id SERIAL PRIMARY KEY,
    publisher_name VARCHAR(150) NOT NULL,
    publisher_phone VARCHAR(20)
);
```

## 10.4 Create Books Table

```sql
CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    isbn VARCHAR(20) NOT NULL UNIQUE,
    book_title VARCHAR(200) NOT NULL,
    publisher_id INT REFERENCES publishers(publisher_id),
    category_id INT REFERENCES categories(category_id),
    publication_year INT
);
```

## 10.5 Create Authors Table

```sql
CREATE TABLE authors (
    author_id SERIAL PRIMARY KEY,
    author_name VARCHAR(150) NOT NULL
);
```

## 10.6 Create Book Authors Table

```sql
CREATE TABLE book_authors (
    book_id INT NOT NULL REFERENCES books(book_id),
    author_id INT NOT NULL REFERENCES authors(author_id),

    PRIMARY KEY (book_id, author_id)
);
```

## 10.7 Create Members Table

```sql
CREATE TABLE members (
    member_id SERIAL PRIMARY KEY,
    membership_no VARCHAR(30) NOT NULL UNIQUE,
    member_name VARCHAR(150) NOT NULL,
    email VARCHAR(150) UNIQUE,
    phone VARCHAR(20),
    address TEXT
);
```

## 10.8 Create Book Copies Table

```sql
CREATE TABLE book_copies (
    copy_id SERIAL PRIMARY KEY,
    book_id INT NOT NULL REFERENCES books(book_id),
    barcode VARCHAR(50) NOT NULL UNIQUE,
    copy_status VARCHAR(20) NOT NULL DEFAULT 'AVAILABLE'
        CHECK (
            copy_status IN (
                'AVAILABLE',
                'BORROWED',
                'LOST',
                'DAMAGED'
            )
        )
);
```

## 10.9 Create Book Loans Table

```sql
CREATE TABLE book_loans (
    loan_id SERIAL PRIMARY KEY,
    member_id INT NOT NULL REFERENCES members(member_id),
    issue_date DATE NOT NULL DEFAULT CURRENT_DATE,
    due_date DATE NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'
        CHECK (
            status IN (
                'ACTIVE',
                'RETURNED',
                'OVERDUE',
                'CANCELLED'
            )
        ),

    CHECK (due_date >= issue_date)
);
```

## 10.10 Create Loan Details Table

```sql
CREATE TABLE loan_details (
    loan_id INT NOT NULL REFERENCES book_loans(loan_id),
    copy_id INT NOT NULL REFERENCES book_copies(copy_id),
    return_date DATE,

    PRIMARY KEY (loan_id, copy_id)
);
```

## 10.11 Prevent Multiple Active Loans for the Same Copy

```sql
CREATE UNIQUE INDEX unique_active_loan_per_copy
ON loan_details(copy_id)
WHERE return_date IS NULL;
```

This partial unique index prevents a physical book copy from being assigned to multiple active loans.

---

# 11. REST API Design

A REST API allows the frontend application to communicate with the backend using HTTP requests.

For our Library Management System, we will create RESTful APIs for CRUD operations.

## 11.1 Base API URL

```text
http://localhost:5000/api/v1
```

Example:

```http
GET http://localhost:5000/api/v1/books
```

## 11.2 API Architecture

```mermaid
flowchart TD
    A[React Frontend] -->|HTTP Request| B[Express API Server]
    B --> C[Routes]
    C --> D[Middleware]
    D --> E[Controllers]
    E --> F[Services]
    F --> G[PostgreSQL Database]
    G --> F
    F --> E
    E --> H[JSON Response]
    H --> A
```

### Request Flow

1. Frontend sends an HTTP request.
2. Express receives the request.
3. Router matches the API endpoint.
4. Middleware validates authentication and permissions.
5. Controller handles the request.
6. Service performs business logic.
7. PostgreSQL executes the database query.
8. Backend returns a JSON response.

---

# 12. API Endpoints

## 12.1 Category APIs

Base Route:

```text
/api/v1/categories
```

| Method | Endpoint | Description |
|---|---|---|
| GET | `/categories` | Get all categories |
| GET | `/categories/:id` | Get category by ID |
| POST | `/categories` | Create category |
| PUT | `/categories/:id` | Update category |
| DELETE | `/categories/:id` | Delete category |

### Create Category

**POST**

```text
/api/v1/categories
```

Request Body:

```json
{
  "categoryName": "Programming"
}
```

Response:

```json
{
  "success": true,
  "message": "Category created successfully",
  "data": {
    "categoryId": 1,
    "categoryName": "Programming"
  }
}
```

---

## 12.2 Publisher APIs

Base Route:

```text
/api/v1/publishers
```

| Method | Endpoint | Description |
|---|---|---|
| GET | `/publishers` | Get all publishers |
| GET | `/publishers/:id` | Get publisher by ID |
| POST | `/publishers` | Create publisher |
| PUT | `/publishers/:id` | Update publisher |
| DELETE | `/publishers/:id` | Delete publisher |

### Create Publisher

**POST**

```text
/api/v1/publishers
```

Request Body:

```json
{
  "publisherName": "Tech Publications",
  "publisherPhone": "01711111111"
}
```

Response:

```json
{
  "success": true,
  "message": "Publisher created successfully",
  "data": {
    "publisherId": 1,
    "publisherName": "Tech Publications",
    "publisherPhone": "01711111111"
  }
}
```

---

## 12.3 Book APIs

Base Route:

```text
/api/v1/books
```

| Method | Endpoint | Description |
|---|---|---|
| GET | `/books` | Get all books |
| GET | `/books/:id` | Get book by ID |
| POST | `/books` | Create book |
| PUT | `/books/:id` | Update book |
| DELETE | `/books/:id` | Delete book |

### Create Book

**POST**

```text
/api/v1/books
```

Request Body:

```json
{
  "isbn": "9780132350884",
  "bookTitle": "Clean Code",
  "publisherId": 1,
  "categoryId": 1,
  "publicationYear": 2008
}
```

Response:

```json
{
  "success": true,
  "message": "Book created successfully",
  "data": {
    "bookId": 1,
    "isbn": "9780132350884",
    "bookTitle": "Clean Code",
    "publisherId": 1,
    "categoryId": 1,
    "publicationYear": 2008
  }
}
```

### Get Books by Category

```http
GET /api/v1/books?categoryId=1
```

### Search Books

```http
GET /api/v1/books?search=Clean
```

### Get Book Details

```http
GET /api/v1/books/1
```

Example Response:

```json
{
  "success": true,
  "data": {
    "bookId": 1,
    "isbn": "9780132350884",
    "bookTitle": "Clean Code",
    "publisher": {
      "publisherId": 1,
      "publisherName": "Tech Publications"
    },
    "category": {
      "categoryId": 1,
      "categoryName": "Programming"
    },
    "authors": [
      {
        "authorId": 1,
        "authorName": "Robert C. Martin"
      }
    ],
    "copies": {
      "total": 5,
      "available": 3,
      "borrowed": 2
    }
  }
}
```

---

## 12.4 Author APIs

Base Route:

```text
/api/v1/authors
```

| Method | Endpoint | Description |
|---|---|---|
| GET | `/authors` | Get all authors |
| GET | `/authors/:id` | Get author by ID |
| POST | `/authors` | Create author |
| PUT | `/authors/:id` | Update author |
| DELETE | `/authors/:id` | Delete author |
| POST | `/books/:bookId/authors` | Assign author to book |
| DELETE | `/books/:bookId/authors/:authorId` | Remove author from book |

### Create Author

**POST**

```text
/api/v1/authors
```

Request Body:

```json
{
  "authorName": "Robert C. Martin"
}
```

Response:

```json
{
  "success": true,
  "message": "Author created successfully",
  "data": {
    "authorId": 1,
    "authorName": "Robert C. Martin"
  }
}
```

### Assign Author to Book

**POST**

```text
/api/v1/books/1/authors
```

Request Body:

```json
{
  "authorId": 1
}
```

This creates a relationship in the `book_authors` junction table.

---

## 12.5 Member APIs

Base Route:

```text
/api/v1/members
```

| Method | Endpoint | Description |
|---|---|---|
| GET | `/members` | Get all members |
| GET | `/members/:id` | Get member by ID |
| POST | `/members` | Register member |
| PUT | `/members/:id` | Update member |
| DELETE | `/members/:id` | Delete member |

### Register Member

**POST**

```text
/api/v1/members
```

Request Body:

```json
{
  "membershipNo": "MEM001",
  "memberName": "Murad Hosen",
  "email": "murad@example.com",
  "phone": "01711111111",
  "address": "Dhaka, Bangladesh"
}
```

Response:

```json
{
  "success": true,
  "message": "Member registered successfully",
  "data": {
    "memberId": 1,
    "membershipNo": "MEM001",
    "memberName": "Murad Hosen",
    "email": "murad@example.com",
    "phone": "01711111111"
  }
}
```

---

## 12.6 Book Copy APIs

Base Route:

```text
/api/v1/books/:bookId/copies
```

| Method | Endpoint | Description |
|---|---|---|
| GET | `/books/:bookId/copies` | Get copies of a book |
| POST | `/books/:bookId/copies` | Add a physical copy |
| PATCH | `/copies/:copyId/status` | Update copy status |
| GET | `/copies/:copyId` | Get copy details |

### Add Book Copy

**POST**

```text
/api/v1/books/1/copies
```

Request Body:

```json
{
  "barcode": "BAR001"
}
```

Response:

```json
{
  "success": true,
  "message": "Book copy added successfully",
  "data": {
    "copyId": 1,
    "bookId": 1,
    "barcode": "BAR001",
    "copyStatus": "AVAILABLE"
  }
}
```

---

## 12.7 Book Loan APIs

Base Route:

```text
/api/v1/loans
```

| Method | Endpoint | Description |
|---|---|---|
| GET | `/loans` | Get all loans |
| GET | `/loans/:id` | Get loan details |
| POST | `/loans` | Create borrowing transaction |
| PATCH | `/loans/:id/cancel` | Cancel loan if eligible |
| GET | `/members/:memberId/loans` | Get member loan history |
| GET | `/loans/overdue` | Get overdue loans |

### Borrow Books

**POST**

```text
/api/v1/loans
```

Request Body:

```json
{
  "memberId": 1,
  "dueDate": "2027-02-10",
  "copyIds": [1, 2]
}
```

Response:

```json
{
  "success": true,
  "message": "Books borrowed successfully",
  "data": {
    "loanId": 1,
    "memberId": 1,
    "issueDate": "2027-01-10",
    "dueDate": "2027-02-10",
    "status": "ACTIVE",
    "items": [
      {
        "copyId": 1,
        "bookTitle": "Clean Code"
      },
      {
        "copyId": 2,
        "bookTitle": "Database Systems"
      }
    ]
  }
}
```

### Get Loan Details

**GET**

```http
GET /api/v1/loans/1
```

Response:

```json
{
  "success": true,
  "data": {
    "loanId": 1,
    "member": {
      "memberId": 1,
      "memberName": "Murad Hosen"
    },
    "issueDate": "2027-01-10",
    "dueDate": "2027-02-10",
    "status": "ACTIVE",
    "items": [
      {
        "copyId": 1,
        "barcode": "BAR001",
        "bookTitle": "Clean Code",
        "returnDate": null
      }
    ]
  }
}
```

---

## 12.8 Book Return APIs

Base Route:

```text
/api/v1/loans
```

| Method | Endpoint | Description |
|---|---|---|
| PATCH | `/loans/:loanId/copies/:copyId/return` | Return a borrowed copy |
| GET | `/loans/:loanId/returns` | Get returned copy details |

### Return a Book

**PATCH**

```text
/api/v1/loans/1/copies/1/return
```

Request Body:

```json
{
  "returnDate": "2027-01-18"
}
```

Response:

```json
{
  "success": true,
  "message": "Book returned successfully",
  "data": {
    "loanId": 1,
    "copyId": 1,
    "returnDate": "2027-01-18",
    "copyStatus": "AVAILABLE"
  }
}
```

The backend should perform the following operations in a database transaction:

1. Verify that the loan exists.
2. Verify that the copy belongs to that loan.
3. Verify that the copy has not already been returned.
4. Set `return_date`.
5. Change the copy status to `AVAILABLE`.
6. Update the loan status if all copies have been returned.
7. Commit the transaction.

---

# 13. Complete API Endpoint Summary

| Module | Method | Endpoint |
|---|---|---|
| Categories | GET | `/api/v1/categories` |
| Categories | POST | `/api/v1/categories` |
| Categories | PUT | `/api/v1/categories/:id` |
| Categories | DELETE | `/api/v1/categories/:id` |
| Publishers | GET | `/api/v1/publishers` |
| Publishers | POST | `/api/v1/publishers` |
| Publishers | PUT | `/api/v1/publishers/:id` |
| Publishers | DELETE | `/api/v1/publishers/:id` |
| Books | GET | `/api/v1/books` |
| Books | GET | `/api/v1/books/:id` |
| Books | POST | `/api/v1/books` |
| Books | PUT | `/api/v1/books/:id` |
| Books | DELETE | `/api/v1/books/:id` |
| Authors | GET | `/api/v1/authors` |
| Authors | POST | `/api/v1/authors` |
| Authors | PUT | `/api/v1/authors/:id` |
| Authors | DELETE | `/api/v1/authors/:id` |
| Book Authors | POST | `/api/v1/books/:bookId/authors` |
| Members | GET | `/api/v1/members` |
| Members | POST | `/api/v1/members` |
| Members | PUT | `/api/v1/members/:id` |
| Members | DELETE | `/api/v1/members/:id` |
| Book Copies | GET | `/api/v1/books/:bookId/copies` |
| Book Copies | POST | `/api/v1/books/:bookId/copies` |
| Book Copies | PATCH | `/api/v1/copies/:copyId/status` |
| Loans | GET | `/api/v1/loans` |
| Loans | GET | `/api/v1/loans/:id` |
| Loans | POST | `/api/v1/loans` |
| Loans | GET | `/api/v1/loans/overdue` |
| Member Loans | GET | `/api/v1/members/:memberId/loans` |
| Book Return | PATCH | `/api/v1/loans/:loanId/copies/:copyId/return` |

---

# 14. API Query Parameters

Query Parameters help retrieve filtered and paginated data.

### Pagination

```http
GET /api/v1/books?page=1&limit=10
```

### Search Books

```http
GET /api/v1/books?search=Clean
```

### Filter Books by Category

```http
GET /api/v1/books?categoryId=1
```

### Filter Books by Publisher

```http
GET /api/v1/books?publisherId=1
```

### Search Members

```http
GET /api/v1/members?search=Murad
```

### Filter Loans by Status

```http
GET /api/v1/loans?status=ACTIVE
```

### Filter Loans by Member

```http
GET /api/v1/loans?memberId=1
```

### Combined Filtering

```http
GET /api/v1/loans?page=1&limit=10&status=ACTIVE
```

---

# 15. HTTP Status Codes

HTTP Status Codes indicate the result of an API request.

| Status Code | Meaning | Example |
|---|---|---|
| 200 | OK | Data retrieved successfully |
| 201 | Created | New book added |
| 204 | No Content | Successful deletion |
| 400 | Bad Request | Invalid request body |
| 401 | Unauthorized | Missing or invalid JWT |
| 403 | Forbidden | Insufficient permissions |
| 404 | Not Found | Book does not exist |
| 409 | Conflict | Duplicate ISBN or unavailable copy |
| 422 | Unprocessable Entity | Business validation failed |
| 500 | Internal Server Error | Unexpected server error |

### Example Error Response

```json
{
  "success": false,
  "message": "Book copy is not available",
  "error": {
    "code": "BOOK_COPY_UNAVAILABLE"
  }
}
```

---

# 16. API Authentication and Authorization

JWT (JSON Web Token) can be used to authenticate users.

### Authentication Flow

```mermaid
flowchart TD
    A[User Login] --> B[POST /api/v1/auth/login]
    B --> C[Validate Credentials]
    C --> D{Valid?}
    D -->|Yes| E[Generate JWT]
    D -->|No| F[Return 401]
    E --> G[Client Stores Token Securely]
    G --> H[Send Authorization Header]
    H --> I[JWT Middleware]
    I --> J{Token Valid?}
    J -->|Yes| K[Access Protected API]
    J -->|No| F
```

### Login Endpoint

**POST**

```text
/api/v1/auth/login
```

Request Body:

```json
{
  "email": "admin@library.com",
  "password": "your-password"
}
```

Response:

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "accessToken": "your-jwt-token",
    "user": {
      "id": 1,
      "email": "admin@library.com",
      "role": "ADMIN"
    }
  }
}
```

### Authorization Header

```http
Authorization: Bearer your-jwt-token
```

### Example Roles

| Role | Permissions |
|---|---|
| ADMIN | Manage all library resources |
| LIBRARIAN | Manage books, copies, members, and loans |
| MEMBER | Search books and view personal borrowing history |

Note: Authentication users and roles require additional `users` and possibly `roles` tables. They are not included in the nine-table normalization exercise above.

---

# 17. Backend Project Structure

Suggested Node.js and Express.js project structure:

```text
library-management-system/
│
├── backend/
│   │
│   ├── src/
│   │   ├── config/
│   │   │   └── database.js
│   │   │
│   │   ├── routes/
│   │   │   ├── category.routes.js
│   │   │   ├── publisher.routes.js
│   │   │   ├── book.routes.js
│   │   │   ├── author.routes.js
│   │   │   ├── member.routes.js
│   │   │   ├── book-copy.routes.js
│   │   │   └── loan.routes.js
│   │   │
│   │   ├── controllers/
│   │   │   ├── category.controller.js
│   │   │   ├── publisher.controller.js
│   │   │   ├── book.controller.js
│   │   │   ├── author.controller.js
│   │   │   ├── member.controller.js
│   │   │   ├── book-copy.controller.js
│   │   │   └── loan.controller.js
│   │   │
│   │   ├── services/
│   │   │   ├── category.service.js
│   │   │   ├── publisher.service.js
│   │   │   ├── book.service.js
│   │   │   ├── author.service.js
│   │   │   ├── member.service.js
│   │   │   ├── book-copy.service.js
│   │   │   └── loan.service.js
│   │   │
│   │   ├── middlewares/
│   │   │   ├── auth.middleware.js
│   │   │   ├── role.middleware.js
│   │   │   ├── validate.middleware.js
│   │   │   └── error.middleware.js
│   │   │
│   │   ├── utils/
│   │   │   └── response.js
│   │   │
│   │   ├── app.js
│   │   └── server.js
│   │
│   ├── .env
│   ├── .env.example
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
└── README.md
```

### Responsibility of Each Layer

| Layer | Responsibility |
|---|---|
| Routes | Define API endpoints |
| Middleware | Authentication, authorization, validation |
| Controllers | Handle HTTP requests and responses |
| Services | Implement business logic |
| Config | Database configuration |
| Utils | Reusable helper functions |

---

# 18. Important Backend Business Rules

The following business rules should be implemented in the backend.

## 1. Book Validation

A Book must reference an existing Publisher and Category.

## 2. Author Validation

A Book can have multiple Authors.

An Author can be associated with multiple Books.

Use the `book_authors` junction table.

## 3. Member Validation

A Member must have a unique Membership Number.

Email should also be unique when provided.

## 4. Book Copy Validation

Each physical book copy must have a unique Barcode.

A book title can have multiple physical copies.

Example:

```text
Clean Code
    |
    +---- Copy 1 (BAR001)
    |
    +---- Copy 2 (BAR002)
    |
    +---- Copy 3 (BAR003)
```

## 5. Borrowing Validation

- A Member must exist before borrowing a book.
- A Book Copy must exist.
- A Book Copy must have `AVAILABLE` status.
- A copy cannot belong to two active loans simultaneously.
- The due date cannot be earlier than the issue date.

## 6. Return Validation

- A Loan must exist.
- The Copy must belong to the Loan.
- A previously returned copy cannot be returned again.
- The Copy Status must change to `AVAILABLE`.
- Loan Status must become `RETURNED` when all copies have been returned.

## 7. Database Transactions

Borrowing and returning books involve multiple database operations.

Use PostgreSQL Transactions to maintain consistency.

Example Borrowing Flow:

```text
BEGIN TRANSACTION
       |
       v
Check Member
       |
       v
Check Book Copies
       |
       v
Lock Available Copies
       |
       v
Create Loan
       |
       v
Insert Loan Details
       |
       v
Update Copy Status
       |
       v
COMMIT TRANSACTION
```

If any operation fails:

```text
ROLLBACK TRANSACTION
```

Use row-level locking such as `SELECT ... FOR UPDATE` when checking and assigning available copies to prevent concurrent borrowing conflicts.

---

# 19. API Testing with Postman

Postman can be used to test all REST API endpoints.

### Testing Checklist

- [ ] Create a Category.
- [ ] Get All Categories.
- [ ] Create a Publisher.
- [ ] Get All Publishers.
- [ ] Create a Book.
- [ ] Get All Books.
- [ ] Search Books by Title.
- [ ] Filter Books by Category.
- [ ] Create an Author.
- [ ] Assign Author to a Book.
- [ ] Register a Member.
- [ ] Get All Members.
- [ ] Add Physical Book Copies.
- [ ] Get Available Book Copies.
- [ ] Create a Loan.
- [ ] Get Loan Details.
- [ ] Get Member Loan History.
- [ ] Return a Book.
- [ ] Get Overdue Loans.
- [ ] Test Duplicate ISBN.
- [ ] Test Duplicate Barcode.
- [ ] Test Invalid Foreign Keys.
- [ ] Test Borrowing an Unavailable Copy.
- [ ] Test Borrowing the Same Copy Concurrently.
- [ ] Test Returning the Same Copy Twice.
- [ ] Test Unauthorized API Requests.

---

# 20. Important Database Concepts for Interviews

## Q1. Why do we need Database Normalization?

Normalization reduces data redundancy and improves data consistency by organizing data into related tables.

## Q2. What is the difference between 1NF, 2NF, and 3NF?

| Normal Form | Rule |
|---|---|
| 1NF | Atomic Values |
| 2NF | Remove Partial Dependency |
| 3NF | Remove Transitive Dependency |

## Q3. Why do we need a book_copies table?

A single book title can have multiple physical copies.

The `books` table stores book information, while `book_copies` tracks each physical copy separately.

## Q4. Why do we need book_authors?

Because a book can have multiple authors and an author can write multiple books.

This is a Many-to-Many relationship.

## Q5. Why do we need loan_details?

One borrowing transaction can contain multiple physical book copies.

The `loan_details` table stores individual borrowed copies for each loan.

## Q6. Why do we use a Composite Primary Key in loan_details?

The combination of `loan_id` and `copy_id` uniquely identifies a borrowed copy within a loan transaction.

## Q7. What is a Foreign Key?

A Foreign Key establishes a relationship between two tables and helps maintain referential integrity.

## Q8. Why do we use Database Transactions when borrowing books?

Because creating a loan, inserting loan details, and updating copy statuses must succeed together. Transactions prevent inconsistent data when one operation fails.

## Q9. What is the difference between PUT and PATCH?

- PUT generally replaces a resource.
- PATCH updates selected fields of a resource.

## Q10. Why do we use REST APIs?

REST APIs provide a standard way for frontend and backend applications to exchange data using HTTP methods and resource-based endpoints.

---

# 21. Final Learning Summary

## Database Normalization

| Normal Form | Main Concept |
|---|---|
| 1NF | Atomic Values |
| 2NF | Remove Partial Dependency |
| 3NF | Remove Transitive Dependency |

## Final Database Tables

| Table | Main Purpose |
|---|---|
| categories | Book categories |
| publishers | Publisher details |
| books | Book information |
| authors | Author information |
| book_authors | Book-author relationship |
| members | Library member information |
| book_copies | Physical book copies |
| book_loans | Borrowing transactions |
| loan_details | Individual borrowed copies |

## REST API Concepts

| Concept | Meaning |
|---|---|
| GET | Retrieve Data |
| POST | Create Data |
| PUT | Replace or Update Resource |
| PATCH | Partially Update Resource |
| DELETE | Delete Resource |
| Route | Defines API Endpoint |
| Controller | Handles HTTP Request |
| Service | Contains Business Logic |
| Middleware | Handles Request Processing |
| JWT | Authentication Token |
| JSON | API Data Exchange Format |

---

# 22. Conclusion

Database Normalization helps build a structured and consistent Library Management System by reducing duplicate data and removing unnecessary dependencies.

REST APIs provide a standard communication mechanism between frontend and backend applications.

By combining:

- Database Normalization (1NF, 2NF, 3NF)
- PostgreSQL Relationships
- Primary Keys and Foreign Keys
- One-to-Many Relationships
- Many-to-Many Relationships
- REST API Architecture
- CRUD Operations
- JWT Authentication
- Database Transactions
- Row-Level Locking

We can build a maintainable and reliable Library Management System.

### Recommended Development Order

1. Design and normalize the database.
2. Create PostgreSQL tables and relationships.
3. Insert sample data.
4. Configure the Express.js server.
5. Implement CRUD APIs.
6. Implement book borrowing and returning.
7. Add validation and error handling.
8. Implement authentication and authorization.
9. Test APIs using Postman.
10. Connect the React frontend.