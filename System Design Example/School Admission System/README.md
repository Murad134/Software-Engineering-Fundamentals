# School Admission System — System Design & Implementation

> **Assignment:** Assistant Software Engineer — Take-Home Assignment  
> **Organization:** ONNOROKOM PROJUKTI LIMITED  
> **Backend:** C# / .NET 8+ / ASP.NET Core Web API  
> **Frontend:** React 18+ / TypeScript / Vite  
> **Database:** PostgreSQL  
> **ORM:** Entity Framework Core  
> **Deployment:** Docker / Docker Compose  
> **Architecture:** Layered Architecture (Modular Monolith)

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Requirements Analysis](#2-requirements-analysis)
3. [Assumptions & Business Rules](#3-assumptions--business-rules)
4. [High-Level Architecture](#4-high-level-architecture)
5. [Complete Admission Workflow](#5-complete-admission-workflow)
6. [Database Design](#6-database-design)
7. [ER Diagram](#7-er-diagram)
8. [Status Management](#8-status-management)
9. [REST API Design](#9-rest-api-design)
10. [Concurrency Control & Double Admission Prevention](#10-concurrency-control--double-admission-prevention)
11. [10-Minute Seat Hold & Automatic Expiry](#11-10-minute-seat-hold--automatic-expiry)
12. [Database Transactions & ACID Properties](#12-database-transactions--acid-properties)
13. [Edge Case Handling](#13-edge-case-handling)
14. [Frontend Architecture](#14-frontend-architecture)
15. [Security & Reliability](#15-security--reliability)
16. [Docker & Deployment Architecture](#16-docker--deployment-architecture)
17. [Automated Testing Strategy](#17-automated-testing-strategy)
18. [Project Folder Structure](#18-project-folder-structure)
19. [Environment Variables](#19-environment-variables)
20. [How to Run the Project](#20-how-to-run-the-project)
21. [Interview Discussion Points](#21-interview-discussion-points)

---

# 1. Problem Statement

একটি private school নতুন শিক্ষাবর্ষে online admission system চালু করতে চায়।

প্রতিটি class এবং shift-এর জন্য নির্দিষ্ট সংখ্যক seat থাকবে।

উদাহরণ:

| Class | Total Seats |
|---|---:|
| Class 6 - Morning Shift | 120 |
| Class 6 - Day Shift | 100 |
| Class 7 - Morning Shift | 100 |
| Class 7 - Day Shift | 80 |

Admission process হবে **First Come, First Served (FIFO)** ভিত্তিতে। অর্থাৎ, আগে যে শিক্ষার্থী সফলভাবে আবেদন করবে, সে আগে seat hold করার সুযোগ পাবে।

### Real-world Scenario

ধরা যাক, Class 6 - Morning Shift-এ মোট 120টি seat রয়েছে।

একজন অভিভাবক শিক্ষার্থীর ১৭ অঙ্কের জন্ম নিবন্ধন নম্বর ব্যবহার করে আবেদন করলেন।

System তখন:

1. Seat availability যাচাই করবে।
2. Seat পাওয়া গেলে একটি admission hold তৈরি করবে।
3. Seat-টি ১০ মিনিটের জন্য ওই শিক্ষার্থীর নামে reserve করবে।
4. এই সময়ের মধ্যে ভর্তি ফি জমা দিলে admission confirm হবে।
5. ১০ মিনিটের মধ্যে confirm না হলে hold expire হবে।
6. Expired seat আবার অন্য শিক্ষার্থীদের জন্য available হবে।

### Core Challenge

এটি সাধারণ CRUD application নয়।

একই সময়ে হাজার হাজার অভিভাবক আবেদন করলেও নিচের invariant বজায় রাখতে হবে:

\[
HeldSeats + ConfirmedSeats \le TotalSeats
\]

অর্থাৎ, কোনো অবস্থাতেই একটি class-এর মোট seat সংখ্যার বেশি active reservation এবং confirmed admission তৈরি করা যাবে না।

---

# 2. Requirements Analysis

## 2.1 Functional Requirements

| Feature | Description |
|---|---|
| Create Class | Admin class/shift এবং total seats তৈরি করতে পারবে |
| List Classes | সব class এবং seat availability দেখতে পারবে |
| Class Details | নির্দিষ্ট class-এর seat information দেখতে পারবে |
| Apply for Admission | শিক্ষার্থী seat hold করার জন্য আবেদন করতে পারবে |
| Seat Reservation | সফল আবেদনে ১০ মিনিটের জন্য seat reserve হবে |
| Confirm Admission | Simulated payment সফল হলে admission confirm হবে |
| Cancel Application | শিক্ষার্থী নিজের active hold বাতিল করতে পারবে |
| My Applications | শিক্ষার্থী নিজের সব application দেখতে পারবে |
| Automatic Expiry | Hold-এর মেয়াদ শেষ হলে seat স্বয়ংক্রিয়ভাবে release হবে |
| Live Availability | কয়েক সেকেন্ড পরপর seat count update হবে |

## 2.2 Non-Functional Requirements

| Requirement | Implementation |
|---|---|
| Consistency | PostgreSQL transaction এবং row-level locking |
| Concurrency | Atomic seat allocation |
| Reliability | Database constraints এবং safe state transitions |
| Persistence | PostgreSQL Docker volume |
| Scalability | Multiple backend instances support করার মতো database locking |
| Performance | Proper indexing এবং optimized queries |
| Maintainability | Layered Architecture |
| Testability | Unit এবং Integration Tests |
| Deployment | Docker Compose |
| User Experience | Polling, countdown এবং readable error messages |

---

# 3. Assumptions & Business Rules

Assignment-এর কিছু বিষয় বিস্তারিতভাবে উল্লেখ করা হয়নি। তাই নিচের assumptions নেওয়া হয়েছে।

| Topic | Assumption | Reason |
|---|---|---|
| Student Identity | ১৭ অঙ্কের Birth Registration Number | Assignment-এর নির্দেশনা |
| Authentication | Login প্রয়োজন নেই | Header-based identity ব্যবহার করা হবে |
| Admin Access | Class creation endpoint public থাকবে | Authentication system চাওয়া হয়নি |
| Hold Duration | Default 600 seconds | Environment variable configurable |
| Payment | Simulated successful payment | Real payment gateway প্রয়োজন নেই |
| Multiple Shifts | প্রতিটি shift আলাদা class entity | Independent seat inventory |
| Duplicate Application | একই শিক্ষার্থী একই class-এ একাধিক active hold করতে পারবে না | Duplicate admission prevention |
| Confirmed Admission | একই class-এ একজন শিক্ষার্থীর একটি confirmed admission থাকবে | Business consistency |
| Expired Hold | Expiry time পার হলে seat available হিসেবে গণনা হবে | Automatic seat release |
| Cancellation | শুধু নিজের active HELD application cancel করা যাবে | Ownership protection |
| Admission Priority | Successful database reservation-এর order-ই admission priority নির্ধারণ করবে | Concurrent requests-এর ক্ষেত্রে deterministic allocation |

**Important:** FIFO বলতে request পাঠানোর exact network arrival time guarantee করা হচ্ছে না। Concurrent request-এর ক্ষেত্রে PostgreSQL transaction যে order-এ reservation serialize করবে, সেই order-ই কার্যকর হবে।

সম্পূর্ণ assumptions `ASSUMPTIONS.md` ফাইলে থাকবে।

---

# 4. High-Level Architecture

## 4.1 System Architecture

```mermaid
flowchart TB

    P["Parents / Guardians"]
    A["School Admin"]

    subgraph Frontend["Frontend Layer"]
        R["React 18 + TypeScript"]
        UI["Admission UI"]
        POLL["Polling + Countdown"]
    end

    subgraph Backend["Backend Layer - .NET 8"]
        API["ASP.NET Core Web API"]
        VALID["Validation Layer"]
        SERVICE["Business Services"]
        HOLD["Admission / Hold Service"]
        EXP["Background Expiry Worker"]
    end

    subgraph Database["Database Layer"]
        PG[("PostgreSQL")]
        CL["Classes"]
        ST["Students"]
        HD["Admission Holds"]
    end

    P --> R
    A --> R

    R --> UI
    UI --> API
    UI --> POLL

    API --> VALID
    VALID --> SERVICE
    SERVICE --> HOLD

    HOLD --> PG
    EXP --> PG

    PG --> CL
    PG --> ST
    PG --> HD
```

## 4.2 Technology Responsibilities

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | React + TypeScript | Admission UI |
| API | ASP.NET Core Web API | HTTP request handling |
| Business Logic | C# Services | Admission rules |
| ORM | Entity Framework Core | Database access |
| Database | PostgreSQL | Persistent storage |
| Concurrency | PostgreSQL Row Locks | Prevent overselling |
| Background Worker | .NET BackgroundService | Expired hold processing |
| Testing | xUnit | Automated backend tests |
| Frontend Testing | Vitest + React Testing Library | UI tests |
| Containerization | Docker | Application deployment |
| Orchestration | Docker Compose | Run all services |

## 4.3 Why Modular Monolith?

এই assignment-এর জন্য Microservices প্রয়োজন নেই।

একটি .NET Web API application-এর মধ্যে আলাদা আলাদা business module থাকবে:

- Class Management
- Student Management
- Admission Management
- Seat Reservation
- Expiry Processing

এতে deployment সহজ হবে, transaction management সহজ হবে এবং development complexity কমবে।

ভবিষ্যতে প্রয়োজন হলে module-গুলো আলাদা service-এ নেওয়া যাবে।

---

# 5. Complete Admission Workflow

## 5.1 End-to-End Flow

```mermaid
flowchart TD

    A["Parent Opens Website"]
    B["Enter 17-digit Birth Registration Number"]
    C["View Available Classes"]
    D["Select Class"]
    E["Submit Admission Application"]
    F["Backend Checks Seat Availability"]
    G{"Seat Available?"}

    H["Return 409 Conflict"]
    I["Create HELD Application"]
    J["Start 10-Minute Timer"]
    K{"Payment Confirmed Before Expiry?"}

    L["Mark CONFIRMED"]
    M["Mark EXPIRED"]
    N["Release Seat"]
    O["Admission Completed"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G

    G -->|No| H
    G -->|Yes| I

    I --> J
    J --> K

    K -->|Yes| L
    K -->|No| M

    L --> O
    M --> N
```

## 5.2 Step-by-Step Workflow

### Step 1: Parent → React Application

অভিভাবক website-এ প্রবেশ করবেন।

প্রথমে শিক্ষার্থীর ১৭ অঙ্কের জন্ম নিবন্ধন নম্বর input করবেন।

Frontend এই নম্বরটি application-এর প্রতিটি প্রয়োজনীয় API request-এ পাঠাবে।

### Step 2: React → ASP.NET Core API

Frontend class list পাওয়ার জন্য request পাঠাবে।

```http
GET /classes
```

Response-এ প্রতিটি class-এর:

- Total Seats
- Held Seats
- Confirmed Seats
- Available Seats

দেখানো হবে।

### Step 3: Parent Selects a Class

অভিভাবক পছন্দের class select করে Apply button চাপবেন।

```http
POST /classes/{classId}/holds
X-Student-Id: 20152691234567890
```

### Step 4: Backend → Admission Service → PostgreSQL

Backend:

1. Student ID validate করবে।
2. Class exist করে কি না যাচাই করবে।
3. Database transaction শুরু করবে।
4. সংশ্লিষ্ট class row lock করবে।
5. Expired holds process করবে।
6. Active hold এবং confirmed admission count করবে।
7. Seat available থাকলে নতুন hold তৈরি করবে।
8. Expiry time নির্ধারণ করবে।
9. Transaction commit করবে।

Seat না থাকলে:

```http
409 Conflict
```

### Step 5: Hold Created

উদাহরণ:

```json
{
  "holdId": "h_789",
  "classId": "c_123",
  "studentId": "20152691234567890",
  "status": "HELD",
  "expiresAt": "2026-11-09T17:10:00Z"
}
```

এখন শিক্ষার্থীর seat ১০ মিনিটের জন্য reserve থাকবে।

### Step 6: Payment Simulation

অভিভাবক `ভর্তি ফি দিন` button চাপবেন।

Frontend request পাঠাবে:

```http
POST /holds/h_789/confirm
X-Student-Id: 20152691234567890
```

Backend hold ownership, status এবং expiry যাচাই করবে।

সব ঠিক থাকলে:

```json
{
  "holdId": "h_789",
  "status": "CONFIRMED"
}
```

### Step 7: Automatic Expiry

১০ মিনিটের মধ্যে confirm না হলে Background Worker expired hold শনাক্ত করবে।

তারপর:

- Hold status হবে `EXPIRED`।
- Seat আবার available হবে।
- অন্য শিক্ষার্থী আবেদন করতে পারবে।

এখানে কোনো manual API call প্রয়োজন হবে না।

---

# 6. Database Design

## 6.1 Database Selection

**PostgreSQL** ব্যবহার করা হবে।

কারণ:

- ACID transaction support।
- Row-level locking।
- Unique constraints।
- Partial indexes।
- Reliable concurrent write handling।
- Persistent storage।

ORM হিসেবে Entity Framework Core এবং PostgreSQL provider হিসেবে Npgsql ব্যবহার করা হবে।

## 6.2 Identify Entities

এই application-এর মূল Entity:

| Entity | Responsibility |
|---|---|
| `classes` | School-এর class এবং shift-এর তথ্য |
| `students` | শিক্ষার্থীর জন্ম নিবন্ধন নম্বর |
| `admission_holds` | Admission application এবং seat reservation |

এছাড়া optional audit/history table যোগ করা যেতে পারে।

## 6.3 Table: classes

প্রতিটি class/shift-এর seat inventory সংরক্ষণ করবে।

| Column | Data Type | Constraint |
|---|---|---|
| id | UUID | Primary Key |
| name | VARCHAR(150) | NOT NULL, UNIQUE |
| total_seats | INTEGER | NOT NULL, CHECK > 0 |
| created_at | TIMESTAMPTZ | NOT NULL |

Example:

| id | name | total_seats |
|---|---|---:|
| c_123 | Class 6 - Morning Shift | 120 |
| c_124 | Class 6 - Day Shift | 100 |

একটি shift-কে আলাদা class হিসেবে বিবেচনা করা হবে।

## 6.4 Table: students

শিক্ষার্থীর পরিচয় সংরক্ষণ করবে।

| Column | Data Type | Constraint |
|---|---|---|
| id | UUID | Primary Key |
| birth_registration_number | VARCHAR(17) | UNIQUE, NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

Birth Registration Number অবশ্যই ১৭ অঙ্কের হতে হবে।

এটি numeric হিসেবে নয়, string হিসেবে সংরক্ষণ করা হবে। এতে leading zero হারানোর সমস্যা হবে না।

## 6.5 Table: admission_holds

সব admission application এবং hold lifecycle সংরক্ষণ করবে।

| Column | Data Type | Constraint |
|---|---|---|
| id | UUID | Primary Key |
| class_id | UUID | Foreign Key |
| student_id | UUID | Foreign Key |
| status | VARCHAR(20) | NOT NULL |
| expires_at | TIMESTAMPTZ | Nullable |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

Example:

| id | class_id | student_id | status |
|---|---|---|---|
| h_001 | c_123 | s_001 | HELD |
| h_002 | c_123 | s_002 | CONFIRMED |
| h_003 | c_124 | s_003 | EXPIRED |

## 6.6 Database Constraints

```sql
ALTER TABLE classes
ADD CONSTRAINT chk_total_seats_positive
CHECK (total_seats > 0);
```

Student registration number:

```sql
ALTER TABLE students
ADD CONSTRAINT uq_birth_registration_number
UNIQUE (birth_registration_number);
```

একই class-এ একজন student-এর একটির বেশি active application আটকানোর জন্য:

```sql
CREATE UNIQUE INDEX uq_active_student_class
ON admission_holds (class_id, student_id)
WHERE status IN ('HELD', 'CONFIRMED');
```

এই index-এর জন্য expired HELD records-কে transaction-এর মধ্যে EXPIRED করতে হবে। Expiry worker-ও একই state transition করবে।

## 6.7 Useful Indexes

```sql
CREATE INDEX idx_holds_class_status
ON admission_holds (class_id, status);

CREATE INDEX idx_holds_expiry
ON admission_holds (expires_at)
WHERE status = 'HELD';

CREATE INDEX idx_holds_student
ON admission_holds (student_id, created_at DESC);
```

Index ব্যবহার করলে seat availability, expiry processing এবং student application history দ্রুত query করা যাবে।

## 6.8 Seat Availability Calculation

Seat count database-এর admission records থেকে calculate করা হবে।

```sql
SELECT
    c.id,
    c.name,
    c.total_seats,

    COUNT(h.id) FILTER (
        WHERE h.status = 'HELD'
          AND h.expires_at > NOW()
    ) AS held_seats,

    COUNT(h.id) FILTER (
        WHERE h.status = 'CONFIRMED'
    ) AS confirmed_seats,

    c.total_seats
      - COUNT(h.id) FILTER (
          WHERE h.status = 'HELD'
            AND h.expires_at > NOW()
        )
      - COUNT(h.id) FILTER (
          WHERE h.status = 'CONFIRMED'
        ) AS available_seats

FROM classes c

LEFT JOIN admission_holds h
    ON h.class_id = c.id

GROUP BY c.id;
```

এখানে expired HELD application-কে available seat calculation-এর মধ্যে গণনা করা হবে না।

Final admission decision অবশ্যই transaction-এর মধ্যে পুনরায় যাচাই করতে হবে।

---

# 7. ER Diagram

```mermaid
erDiagram

    CLASSES ||--o{ ADMISSION_HOLDS : has

    STUDENTS ||--o{ ADMISSION_HOLDS : submits

    CLASSES {
        uuid id PK
        varchar name
        int total_seats
        timestamptz created_at
    }

    STUDENTS {
        uuid id PK
        varchar birth_registration_number UK
        timestamptz created_at
    }

    ADMISSION_HOLDS {
        uuid id PK
        uuid class_id FK
        uuid student_id FK
        varchar status
        timestamptz expires_at
        timestamptz created_at
        timestamptz updated_at
    }
```

### Relationships

- One Class → Many Admission Holds
- One Student → Many Admission Holds
- One Student → Maximum One Active Hold or Confirmed Admission per Class

একই student বিভিন্ন class-এ আবেদন করতে পারবে। তবে একই class-এ তার একাধিক active hold বা confirmed admission থাকবে না।

---

# 8. Status Management

## 8.1 Admission Status

Application-এর lifecycle:

```mermaid
stateDiagram-v2

    [*] --> HELD

    HELD --> CONFIRMED: Payment Successful
    HELD --> EXPIRED: Hold Timeout
    HELD --> CANCELLED: Student Cancels

    CONFIRMED --> [*]
    EXPIRED --> [*]
    CANCELLED --> [*]
```

| Status | Meaning | Seat Occupied |
|---|---|---|
| HELD | Temporary reservation | Yes, before expiry |
| CONFIRMED | Admission completed | Yes |
| EXPIRED | Hold time finished | No |
| CANCELLED | Application cancelled | No |

## 8.2 Valid State Transitions

| Current Status | Action | New Status |
|---|---|---|
| HELD | Confirm before expiry | CONFIRMED |
| HELD | Expiry reached | EXPIRED |
| HELD | Cancel | CANCELLED |
| CONFIRMED | Confirm again | CONFIRMED |
| EXPIRED | Confirm | Rejected |
| CANCELLED | Confirm | Rejected |

Terminal states থেকে নতুন admission state transition অনুমোদিত হবে না।

---

# 9. REST API Design

**Base URL:** `http://localhost:8080`

সব request এবং response JSON format-এ হবে।

Student identity পাঠাতে হবে:

```http
X-Student-Id: 20152691234567890
```

## 9.1 Class Management APIs

### 1. Create Class

```http
POST /classes
```

Request:

```json
{
  "name": "Class 6 - Morning Shift",
  "totalSeats": 120
}
```

Response: `201 Created`

```json
{
  "id": "c_123",
  "name": "Class 6 - Morning Shift",
  "totalSeats": 120
}
```

Validation:

- Name required।
- Total seats অবশ্যই positive integer।
- Duplicate class name গ্রহণ করা হবে না।

### 2. Get All Classes

```http
GET /classes
```

Response: `200 OK`

```json
[
  {
    "id": "c_123",
    "name": "Class 6 - Morning Shift",
    "totalSeats": 120,
    "heldSeats": 15,
    "confirmedSeats": 80,
    "availableSeats": 25
  }
]
```

### 3. Get Class Details

```http
GET /classes/{classId}
```

Response: `200 OK`

```json
{
  "id": "c_123",
  "name": "Class 6 - Morning Shift",
  "totalSeats": 120,
  "heldSeats": 15,
  "confirmedSeats": 80,
  "availableSeats": 25
}
```

Unknown class হলে `404 Not Found`।

## 9.2 Admission APIs

### 4. Apply for Admission

```http
POST /classes/{classId}/holds
```

Header:

```http
X-Student-Id: 20152691234567890
```

Request body প্রয়োজন নেই।

Response: `201 Created`

```json
{
  "holdId": "h_789",
  "classId": "c_123",
  "studentId": "20152691234567890",
  "status": "HELD",
  "expiresAt": "2026-11-09T17:10:00Z"
}
```

Seat unavailable:

```http
409 Conflict
```

### 5. Get Hold Details

```http
GET /holds/{holdId}
```

Response: `200 OK`

```json
{
  "holdId": "h_789",
  "classId": "c_123",
  "status": "HELD",
  "expiresAt": "2026-11-09T17:10:00Z"
}
```

Status হতে পারে:

- HELD
- CONFIRMED
- EXPIRED
- CANCELLED

### 6. Confirm Admission

```http
POST /holds/{holdId}/confirm
```

Header:

```http
X-Student-Id: 20152691234567890
```

Response: `200 OK`

```json
{
  "holdId": "h_789",
  "status": "CONFIRMED"
}
```

এই endpoint simulated payment success হিসেবে কাজ করবে।

### 7. Cancel Application

```http
DELETE /holds/{holdId}
```

Header:

```http
X-Student-Id: 20152691234567890
```

Response:

```http
204 No Content
```

শুধু নিজের active HELD application cancel করা যাবে।

### 8. Get My Applications

```http
GET /me/holds
```

Header:

```http
X-Student-Id: 20152691234567890
```

Response: `200 OK`

```json
[
  {
    "holdId": "h_789",
    "classId": "c_123",
    "className": "Class 6 - Morning Shift",
    "status": "HELD",
    "expiresAt": "2026-11-09T17:10:00Z"
  }
]
```

এখানে শিক্ষার্থীর সব application দেখানো হবে।

## 9.3 HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Resource created |
| 204 | Successful deletion |
| 400 | Invalid request |
| 404 | Resource not found |
| 409 | Seat unavailable / Business conflict |
| 422 | Invalid student identity or validation error |
| 500 | Internal server error |
| 503 | Service temporarily unavailable |

---

# 10. Concurrency Control & Double Admission Prevention

এটি পুরো assignment-এর সবচেয়ে গুরুত্বপূর্ণ technical challenge।

## 10.1 Problem: Race Condition

ধরা যাক:

Class 6 - Morning Shift-এ মাত্র ১টি seat available আছে।

একই সময়ে Rahim এবং Karim আবেদন করলেন।

```text
Time 1: Rahim checks available seats = 1
Time 2: Karim checks available seats = 1

Time 3: Rahim creates a hold
Time 4: Karim creates another hold
```

যদি application শুধু সাধারণ SELECT query দিয়ে availability check করে, তাহলে দুইজনই একই seat allocation-এর অনুমতি পেতে পারে।

এটি Race Condition।

## 10.2 Solution: PostgreSQL Row-Level Locking

এই assignment-এ class row-কে serialization point হিসেবে ব্যবহার করা হবে।

Seat reservation-এর সময়:

```sql
SELECT id, total_seats
FROM classes
WHERE id = @classId
FOR UPDATE;
```

`FOR UPDATE` সংশ্লিষ্ট class row-কে transaction শেষ না হওয়া পর্যন্ত lock করে রাখবে।

একই class-এর জন্য অন্য transaction-কে অপেক্ষা করতে হবে।

## 10.3 Complete Seat Hold Transaction

```sql
BEGIN;

-- Step 1: Lock the class row
SELECT id, total_seats
FROM classes
WHERE id = @classId
FOR UPDATE;

-- Step 2: Expire old holds for this class
UPDATE admission_holds
SET status = 'EXPIRED',
    updated_at = NOW()
WHERE class_id = @classId
  AND status = 'HELD'
  AND expires_at <= NOW();

-- Step 3: Check duplicate active application
SELECT EXISTS (
    SELECT 1
    FROM admission_holds
    WHERE class_id = @classId
      AND student_id = @studentId
      AND status IN ('HELD', 'CONFIRMED')
);

-- Step 4: Count occupied seats
SELECT COUNT(*)
FROM admission_holds
WHERE class_id = @classId
  AND (
      status = 'CONFIRMED'
      OR (
          status = 'HELD'
          AND expires_at > NOW()
      )
  );

-- Step 5: If capacity is available, create hold
INSERT INTO admission_holds (
    id,
    class_id,
    student_id,
    status,
    expires_at,
    created_at,
    updated_at
)
VALUES (
    @holdId,
    @classId,
    @studentId,
    'HELD',
    NOW() + INTERVAL '10 minutes',
    NOW(),
    NOW()
);

COMMIT;
```

**Important:** এটি conceptual SQL workflow। Application-এ duplicate check, seat count এবং conditional insert-এর result যাচাই করে transaction commit বা rollback করতে হবে।

## 10.4 Why Does This Work?

ধরা যাক, একটি class-এ ১২০টি seat রয়েছে।

একই সময়ে ৫০০টি request এসেছে।

1. প্রথম transaction class row lock করবে।
2. প্রথম transaction seat availability check করবে।
3. Seat থাকলে hold create করবে।
4. Transaction commit হলে lock release হবে।
5. দ্বিতীয় transaction lock পাবে এবং নতুন seat count দেখবে।
6. এভাবে request-গুলো serially process হবে।

ফলে কোনো দুটি transaction একই stale seat count-এর ওপর নির্ভর করে অতিরিক্ত reservation তৈরি করতে পারবে না।

## 10.5 Why Not Use C# lock or Mutex?

C#-এর `lock` বা `SemaphoreSlim` একটি নির্দিষ্ট process-এর মধ্যে concurrency control করতে পারে।

কিন্তু যদি একই application-এর দুটি backend instance চলে:

```text
Backend Instance 1
Backend Instance 2
```

তাহলে তাদের in-memory lock আলাদা হবে।

তাই distributed application-এর ক্ষেত্রে PostgreSQL row-level locking ব্যবহার করা অধিক নির্ভরযোগ্য।

**Bonus requirement:** একই PostgreSQL database ব্যবহার করে একাধিক backend process চালালেও class row lock একই database-এ কার্যকর থাকবে।

---

# 11. 10-Minute Seat Hold & Automatic Expiry

## 11.1 Hold Creation

Hold duration environment variable থেকে আসবে।

```env
HOLD_DURATION_SECONDS=600
```

Database time ব্যবহার করে expiry নির্ধারণ করা হবে।

```sql
expires_at = NOW() + INTERVAL '600 seconds'
```

Application server-এর local clock-এর ওপর নির্ভর করা হবে না।

## 11.2 Background Expiry Worker

.NET-এর `BackgroundService` ব্যবহার করে একটি background worker তৈরি করা হবে।

Worker নিয়মিত expired HELD records খুঁজবে।

```sql
UPDATE admission_holds
SET status = 'EXPIRED',
    updated_at = NOW()
WHERE status = 'HELD'
  AND expires_at <= NOW();
```

বাস্তব implementation-এ worker-এর update একই class row lock এবং consistent transaction protocol অনুসরণ করবে।

## 11.3 Why Background Worker?

ধরা যাক:

- Total seats: 120
- Confirmed: 80
- Held: 40

একটি hold-এর মেয়াদ শেষ হলো।

তখন:

- Confirmed: 80
- Active Held: 39
- Available: 1

Worker seat release করবে।

কিন্তু worker চালানোর আগেই GET API-তে expiry time পার হয়ে গেলে availability query-তে সেই hold আর active হিসেবে গণনা হবে না।

অর্থাৎ, background worker cleanup করবে; seat availability-এর correctness শুধু worker-এর execution-এর ওপর নির্ভর করবে না।

## 11.4 Race Between Expiry and Confirmation

ধরা যাক, hold expire হওয়ার ঠিক একই সময়ে confirm request এসেছে।

দুটি operation একই hold এবং class lock protocol ব্যবহার করবে।

- Confirm transaction আগে valid অবস্থায় commit করলে status `CONFIRMED` হবে।
- Expiry transaction আগে expired state commit করলে confirmation reject হবে।

একই hold দুইটি terminal outcome পেতে পারবে না।

---

# 12. Database Transactions & ACID Properties

## 12.1 Why Transactions?

Seat hold, confirmation এবং cancellation-এর সময় একাধিক database operation একসঙ্গে সফল হওয়া জরুরি।

উদাহরণ:

Admission confirm করার সময়:

1. Hold status validate।
2. Expiry validate।
3. Student ownership validate।
4. Hold status update।
5. Commit।

কোনো operation ব্যর্থ হলে transaction rollback হবে।

## 12.2 ACID Properties

### Atomicity

সব operation সফল হবে, অন্যথায় কোনো পরিবর্তন commit হবে না।

### Consistency

Database-এর business rules বজায় থাকবে।

```text
Held Seats + Confirmed Seats <= Total Seats
```

### Isolation

একাধিক parent একই সময়ে আবেদন করলেও row-level locking conflict প্রতিরোধ করবে।

### Durability

একবার transaction commit হলে server restart হলেও data হারাবে না।

PostgreSQL Docker volume ব্যবহার করে persistent storage নিশ্চিত করা হবে।

## 12.3 Confirmation Transaction

```sql
BEGIN;

-- Lock the class first, following the common lock order.
SELECT id
FROM classes
WHERE id = @classId
FOR UPDATE;

-- Lock the hold.
SELECT *
FROM admission_holds
WHERE id = @holdId
FOR UPDATE;

-- Validate:
-- student ownership
-- status = HELD
-- expires_at > NOW()

UPDATE admission_holds
SET status = 'CONFIRMED',
    expires_at = NULL,
    updated_at = NOW()
WHERE id = @holdId
  AND student_id = @studentId
  AND status = 'HELD'
  AND expires_at > NOW();

-- Check affected row count.

COMMIT;
```

একই hold-এ confirm request একাধিকবার এলে দ্বিতীয় request `CONFIRMED` status দেখতে পাবে এবং আবার seat count বাড়ানোর কোনো operation হবে না।

---

# 13. Edge Case Handling

Real-world admission system-এ শুধু successful flow implement করলেই যথেষ্ট নয়।

নিচের edge cases handle করতে হবে।

| # | Scenario | Expected Behaviour |
|---|---|---|
| 1 | No available seats | 409 Conflict |
| 2 | Invalid registration number | Validation error |
| 3 | Student applies twice | Existing active application / conflict |
| 4 | Hold expires before confirmation | EXPIRED, confirmation rejected |
| 5 | Student cancels hold | CANCELLED, seat released |
| 6 | Student confirms same hold twice | Idempotent confirmation |
| 7 | Another student tries to confirm hold | Reject ownership violation |
| 8 | Unknown class ID | 404 Not Found |
| 9 | Unknown hold ID | 404 Not Found |
| 10 | Backend restarts | Data remains in PostgreSQL |
| 11 | Database unavailable | User-friendly service error |
| 12 | Multiple requests for last seat | Only one succeeds |
| 13 | Expiry worker runs multiple times | No duplicate state transition |
| 14 | Confirm and expiry happen together | Only one valid transition |
| 15 | Browser refresh | Student can recover application history |

## 13.1 Idempotency

Confirm endpoint অবশ্যই idempotent হবে।

Example:

```text
First Request:
HELD -> CONFIRMED

Second Request:
CONFIRMED -> CONFIRMED
```

দ্বিতীয় request-এর কারণে নতুন admission record বা additional seat allocation তৈরি হবে না।

## 13.2 Error Response Format

Example:

```json
{
  "type": "https://httpstatuses.com/409",
  "title": "Admission Conflict",
  "status": 409,
  "detail": "No seats are currently available for this class."
}
```

ASP.NET Core-এর Problem Details ব্যবহার করা যেতে পারে।

---

# 14. Frontend Architecture

## 14.1 Main Screens

### Screen 1: Student Identity

- ১৭ অঙ্কের Birth Registration Number input।
- Input validation।
- Student identity browser storage-এ সংরক্ষণ।

### Screen 2: Class List

প্রতিটি class-এর জন্য:

| Field | Example |
|---|---|
| Class Name | Class 6 - Morning Shift |
| Total Seats | 120 |
| Held Seats | 15 |
| Confirmed Seats | 80 |
| Available Seats | 25 |

একটি `Apply for Admission` button থাকবে।

### Screen 3: Application / Hold Details

দেখাবে:

- Application ID
- Class Name
- Application Status
- Expiry Time
- Remaining Time
- Pay Admission Fee
- Cancel Application

### Screen 4: My Applications

শিক্ষার্থীর সব admission application দেখাবে।

| Class | Status | Action |
|---|---|---|
| Class 6 - Morning | HELD | Pay / Cancel |
| Class 7 - Day | CONFIRMED | View Status |
| Class 8 - Morning | EXPIRED | Expired |

## 14.2 Frontend Data Flow

```mermaid
flowchart TD

    U["Student"]
    UI["React UI"]

    ID["Student ID Context"]
    API["API Service Layer"]

    C["Class List"]
    H["Hold Details"]
    M["My Applications"]

    POLL["Polling Every Few Seconds"]
    TIMER["Countdown Timer"]

    U --> UI
    UI --> ID
    ID --> API

    API --> C
    API --> H
    API --> M

    POLL --> API
    H --> TIMER
    TIMER --> UI
```

## 14.3 Polling Strategy

Class seat availability কয়েক সেকেন্ড পরপর refresh হবে।

```javascript
useEffect(() => {
  const interval = setInterval(() => {
    fetchClasses();
  }, 3000);

  return () => clearInterval(interval);
}, []);
```

Hold status-ও periodic polling-এর মাধ্যমে update হবে।

## 14.4 Countdown Timer

Remaining time:

```javascript
const remainingSeconds = Math.max(
  0,
  Math.floor(
    (new Date(expiresAt).getTime() - Date.now()) / 1000
  )
);
```

যখন remaining time zero হবে:

- Pay button disabled হবে।
- UI-তে EXPIRED status দেখানো হবে।
- Backend থেকে hold status refresh করা হবে।

**Important:** Frontend countdown শুধু display-এর জন্য। Backend এবং database-ই expiry-এর final authority।

## 14.5 Browser Persistence

Student ID browser-এর localStorage-এ রাখা হবে।

```javascript
localStorage.setItem(
  "studentId",
  registrationNumber
);
```

Page reload বা browser reopen হলে Student ID পুনরুদ্ধার করে:

```http
GET /me/holds
```

call করা হবে।

Student ID header-এ পাঠানো identity mechanism, secure authentication নয়। Production system-এ proper authentication প্রয়োজন।

## 14.6 Error Handling

Frontend-এ readable error দেখাতে হবে।

Example:

```text
No seats available.
Please select another class.

Your application has expired.
You can apply again if seats are available.

Unable to connect to the server.
Please try again later.
```

Loading, empty, success এবং error state-এর জন্য আলাদা UI থাকবে।

---

# 15. Security & Reliability

এই assignment-এ login নেই। তবুও কিছু গুরুত্বপূর্ণ protection implement করা হবে।

1. Birth Registration Number format validation।
2. Student ownership verification।
3. DTO validation।
4. EF Core parameterized database queries।
5. PostgreSQL constraints।
6. CORS configuration।
7. Global exception handling।
8. Structured logging।
9. Rate limiting where appropriate।
10. Database connection configuration through environment variables।

**Production consideration:** Public admin class-creation endpoint বাস্তবে authentication এবং role-based authorization দিয়ে protect করতে হবে।

---

# 16. Docker & Deployment Architecture

## 16.1 Docker Services

তিনটি main service থাকবে:

```mermaid
flowchart TD

    DC["Docker Compose"]

    FE["Frontend Container"]
    BE["Backend Container"]
    DB["PostgreSQL Container"]

    FE -->|"HTTP API Requests"| BE
    BE -->|"Database Connection"| DB

    DB --> VOL[("PostgreSQL Persistent Volume")]

    DC --> FE
    DC --> BE
    DC --> DB
```

## 16.2 Service Ports

| Service | Host Port |
|---|---|
| Frontend | 5173 |
| Backend | 8080 |
| PostgreSQL | 5432 |

## 16.3 Docker Compose Requirements

Root directory-তে `docker-compose.yml` থাকবে।

এতে:

- PostgreSQL service।
- Backend service।
- Frontend service।
- Persistent database volume।
- Health checks।
- Environment variables।
- Service dependency configuration।

থাকবে।

Application চালানোর জন্য শুধু:

```bash
docker compose up --build
```

চালালেই হবে।

Database data persistent রাখতে named volume ব্যবহার করা হবে।

`docker compose down` করলে data থাকবে।

`docker compose down -v` করলে volume delete হবে এবং database data হারাবে।

---

# 17. Automated Testing Strategy

Backend-এ অন্তত তিনটি automated test থাকবে।

Framework: xUnit + ASP.NET Core Integration Testing + Testcontainers (PostgreSQL)।

## 17.1 Test 1: Successful Admission Hold

Scenario:

- একটি class তৈরি করা হবে।
- Total seats = 10।
- একজন student আবেদন করবে।

Expected:

```text
HTTP 201 Created
Status = HELD
```

## 17.2 Test 2: Hold Expiry

Scenario:

- Hold duration অল্প সময়ের জন্য configure করা হবে।
- একজন student application তৈরি করবে।
- Expiry time পার হবে।

Expected:

```text
Status = EXPIRED
Available Seats = Increased
```

Test-এ deterministic verification-এর জন্য clock abstraction ব্যবহার করা যেতে পারে।

## 17.3 Test 3: Concurrent Seat Allocation

এটি mandatory concurrency test।

Scenario:

```text
Total Seats = 10

Concurrent Requests = 100

Expected Successful Holds = 10

Expected Rejected Requests = 90
```

Test pseudocode:

```csharp
var tasks = Enumerable.Range(0, 100)
    .Select(async i =>
    {
        var response = await client.PostAsync(
            $"/classes/{classId}/holds",
            null
        );

        return response.StatusCode;
    });

var results = await Task.WhenAll(tasks);
```

Assertions:

```csharp
Assert.Equal(
    10,
    results.Count(x => x == HttpStatusCode.Created)
);
```

এর পাশাপাশি database থেকে verify করতে হবে:

```text
Held Seats + Confirmed Seats <= Total Seats
```

এই test বাস্তব PostgreSQL database-এর বিরুদ্ধে চালানো উচিত; EF Core InMemory provider দিয়ে database locking test করা যাবে না।

## 17.4 Additional Recommended Tests

- Duplicate student application।
- Confirm successful hold।
- Confirm expired hold।
- Confirm another student's hold।
- Cancel application।
- Confirm same hold multiple times।
- Multiple backend instances concurrency।
- Invalid student ID।
- Unknown class ID।

## 17.5 Frontend Tests

Vitest + React Testing Library ব্যবহার করে:

- Student ID validation।
- Class list rendering।
- Apply button behaviour।
- Countdown expiry।
- Payment button disabled state।
- Error message rendering।

---

# 18. Project Folder Structure

```text
school-admission-system/
│
├── backend/
│   │
│   ├── src/
│   │   ├── SchoolAdmission.API/
│   │   │   ├── Controllers/
│   │   │   │   ├── ClassesController.cs
│   │   │   │   ├── HoldsController.cs
│   │   │   │   └── MyApplicationsController.cs
│   │   │   │
│   │   │   ├── Middleware/
│   │   │   │   └── GlobalExceptionMiddleware.cs
│   │   │   │
│   │   │   ├── Extensions/
│   │   │   ├── Program.cs
│   │   │   └── appsettings.json
│   │   │
│   │   ├── SchoolAdmission.Application/
│   │   │   ├── Interfaces/
│   │   │   ├── Services/
│   │   │   ├── DTOs/
│   │   │   └── Validators/
│   │   │
│   │   ├── SchoolAdmission.Domain/
│   │   │   ├── Entities/
│   │   │   ├── Enums/
│   │   │   └── Exceptions/
│   │   │
│   │   └── SchoolAdmission.Infrastructure/
│   │       ├── Persistence/
│   │       ├── Configurations/
│   │       ├── Repositories/
│   │       ├── BackgroundServices/
│   │       └── Migrations/
│   │
│   ├── tests/
│   │   └── SchoolAdmission.Tests/
│   │       ├── Integration/
│   │       ├── Concurrency/
│   │       └── Unit/
│   │
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── context/
│   │   ├── types/
│   │   ├── utils/
│   │   ├── App.tsx
│   │   └── main.tsx
│   │
│   ├── public/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
│
├── docker-compose.yml
├── .env.example
├── .gitignore
├── README.md
├── ASSUMPTIONS.md
└── AI_USAGE.md
```

---

# 19. Environment Variables

Root `.env.example`:

```env
# PostgreSQL
POSTGRES_DB=school_admission
POSTGRES_USER=postgres
POSTGRES_PASSWORD=change_me
POSTGRES_PORT=5432

# Backend
ASPNETCORE_ENVIRONMENT=Development
ASPNETCORE_URLS=http://+:8080
ConnectionStrings__DefaultConnection=Host=db;Port=5432;Database=school_admission;Username=postgres;Password=change_me

# Admission
HOLD_DURATION_SECONDS=600

# Frontend
VITE_API_BASE_URL=http://localhost:8080
```

Production deployment-এ actual secrets source control-এ commit করা হবে না।

---

# 20. How to Run the Project

## 20.1 Prerequisites

- Docker
- Docker Compose

Local machine-এ .NET SDK, Node.js বা PostgreSQL install করার প্রয়োজন হবে না।

## 20.2 Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/school-admission-system.git

cd school-admission-system
```

## 20.3 Configure Environment

```bash
cp .env.example .env
```

প্রয়োজন অনুযায়ী environment variables configure করুন।

## 20.4 Start All Services

```bash
docker compose up --build
```

এতে PostgreSQL, backend এবং frontend চালু হবে।

## 20.5 Access Application

| Application | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:8080 |
| PostgreSQL | localhost:5432 |

## 20.6 Stop Application

```bash
docker compose down
```

Database volume অক্ষত থাকবে।

## 20.7 Run Backend Tests

Docker-based test execution:

```bash
docker compose run --rm backend-tests
```

অথবা local .NET SDK থাকলে:

```bash
cd backend

dotnet test
```

## 20.8 Run Frontend Tests

```bash
cd frontend

npm install

npm test
```

---

# 21. Interview Discussion Points

এই project-এর মাধ্যমে নিচের Software Engineering এবং System Design concepts demonstrate করা হবে।

| Topic | Implementation |
|---|---|
| Database Design | Normalized relational schema |
| REST API | Resource-based endpoints |
| Concurrency | PostgreSQL row-level locking |
| Race Condition | Atomic seat allocation |
| ACID | Transaction-based state changes |
| Idempotency | Duplicate confirmation prevention |
| Background Processing | .NET BackgroundService |
| Expiry Mechanism | Database timestamp-based expiry |
| Database Indexing | Partial এবং composite indexes |
| Data Persistence | Docker named volume |
| Containerization | Dockerfile এবং Docker Compose |
| Testing | xUnit এবং concurrency integration tests |
| Frontend State | React hooks |
| Real-time-like Updates | Periodic polling |
| Error Handling | Problem Details |

## Important Interview Questions

**Q1. How will you prevent overselling seats?**

PostgreSQL row-level locking ব্যবহার করব। Seat reservation-এর আগে class row-তে `SELECT FOR UPDATE` চালাব। একই class-এর concurrent request serialize হবে। ফলে available seat-এর বেশি hold তৈরি হবে না।

**Q2. Why use database locking instead of C# Mutex?**

C# Mutex বা SemaphoreSlim process-level synchronization দিতে পারে। কিন্তু multiple backend instance-এর মধ্যে shared lock নিশ্চিত করে না। PostgreSQL row lock সব instance-এর জন্য common coordination point হিসেবে কাজ করবে।

**Q3. How will expired seats become available automatically?**

.NET BackgroundService periodically expired HELD records process করবে। পাশাপাশি availability query-তে `expires_at > NOW()` condition ব্যবহার করব, যাতে worker-এর পরবর্তী execution পর্যন্ত expired seat unavailable না থাকে।

**Q4. What happens if the application server restarts?**

সব application data PostgreSQL-এ persist করা হয়। Docker named volume ব্যবহার করায় container restart হলেও data হারাবে না।

**Q5. How will you prevent duplicate admission?**

একই class এবং student-এর active HELD বা CONFIRMED record-এর ওপর partial unique index ব্যবহার করব। পাশাপাশি transaction-এর মধ্যে duplicate application check করব।

**Q6. What if two parents request the last seat simultaneously?**

Class row lock-এর কারণে একটি transaction আগে reservation করবে। পরবর্তী transaction updated seat count দেখে 409 Conflict return করবে।

**Q7. What if payment confirmation and expiry happen at the same time?**

দুটি operation-ই consistent locking protocol এবং conditional state transition ব্যবহার করবে। Database transaction-এর মাধ্যমে শুধুমাত্র একটি valid transition commit হবে।

**Q8. Why use PostgreSQL?**

PostgreSQL ACID transactions, row-level locking, partial unique indexes এবং reliable concurrent transaction processing support করে।

---

## Final Design Principles

এই application-এর প্রধান design priorities:

1. **Correctness over speed:** Seat availability কখনো ভুল দেখানো বা overselling গ্রহণযোগ্য নয়।
2. **Database as source of truth:** Frontend-এর availability বা countdown final decision নেবে না।
3. **Atomic operations:** Hold, confirmation এবং cancellation transaction-এর মাধ্যমে হবে।
4. **Idempotent state transitions:** একই request repeat হলেও duplicate admission হবে না।
5. **Automatic recovery:** Expired hold নিজে থেকেই available seat হিসেবে বিবেচিত হবে।
6. **Maintainable architecture:** Controller, Business Logic এবং Database Access আলাদা থাকবে।
7. **Reproducible deployment:** Docker Compose দিয়ে সম্পূর্ণ application চালানো যাবে।

**Goal:** Build a reliable, concurrency-safe, persistent and user-friendly School Admission System using .NET 8, PostgreSQL, React and Docker.

---
