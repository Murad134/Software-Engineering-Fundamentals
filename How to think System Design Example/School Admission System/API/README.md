# Technical Interview Preparation & REST API Design
## School Admission and Seat Reservation System

---

# Part 1: Operating System

## 1. Preemptive Scheduling

Preemptive Scheduling হলো CPU Scheduling-এর একটি পদ্ধতি, যেখানে একটি Process CPU ব্যবহার করার সময় Operating System চাইলে সেটিকে থামিয়ে অন্য Process-কে CPU দিতে পারে।

**Examples:**
- Round Robin (RR)
- Shortest Remaining Time First (SRTF)
- Preemptive Priority Scheduling

**Example Scenario:**

ধরো, Process P1 CPU ব্যবহার করছে। এই সময় P2-এর Priority বেশি হলে Operating System P1-কে Pause করে P2-কে CPU দিতে পারে।

## 2. Non-Preemptive Scheduling

Non-Preemptive Scheduling হলো CPU Scheduling-এর একটি পদ্ধতি, যেখানে একটি Process CPU পেলে সেটি সম্পূর্ণ হওয়া পর্যন্ত অথবা নিজে CPU ছেড়ে দেওয়া পর্যন্ত অন্য Process CPU পায় না।

**Examples:**
- First Come First Serve (FCFS)
- Shortest Job First (SJF)
- Non-Preemptive Priority Scheduling

**Example Scenario:**

ধরো, Process P1 CPU ব্যবহার করছে। P2-এর Priority বেশি হলেও P1 শেষ না হওয়া পর্যন্ত P2 CPU পাবে না।

## 3. Preemptive vs Non-Preemptive Scheduling

| Feature | Preemptive Scheduling | Non-Preemptive Scheduling |
|---|---|---|
| CPU Control | OS Process-কে থামাতে পারে | Process নিজে CPU না ছাড়া পর্যন্ত চলবে |
| Context Switching | তুলনামূলক বেশি | তুলনামূলক কম |
| Response Time | সাধারণত ভালো | তুলনামূলক বেশি হতে পারে |
| Complexity | তুলনামূলক বেশি | তুলনামূলক কম |
| Example | Round Robin, SRTF | FCFS, SJF |

## 4. Ready Queue কী?

Ready Queue হলো Operating System-এর একটি Queue, যেখানে CPU-তে Execute হওয়ার জন্য প্রস্তুত (Ready) Process-গুলো অপেক্ষা করে।

সহজ ভাষায়, কোনো Process Execute হওয়ার জন্য প্রয়োজনীয় resources পেয়ে গেলে কিন্তু CPU না পেলে সেটি Ready Queue-তে অপেক্ষা করে। CPU Scheduler এই Queue থেকে পরবর্তী Process নির্বাচন করে CPU-তে পাঠায়।

**Example:**

ধরো, Ready Queue-তে তিনটি Process আছে:

```text
Ready Queue

[P1] -> [P2] -> [P3]
          |
          v
     CPU Scheduler
          |
          v
         CPU
```

CPU Scheduler Queue থেকে Scheduling Algorithm অনুযায়ী পরবর্তী Process নির্বাচন করে।

---

# Part 2: Computer Networking

## 5. Coordinated Universal Time (UTC)

UTC-এর পূর্ণরূপ হলো Coordinated Universal Time। এটি পৃথিবীব্যাপী সময় নির্ধারণের একটি আন্তর্জাতিক মান।

**Example:**

```text
UTC Time: 2026-11-12T10:30:00Z
```

এখানে `Z` দ্বারা UTC বা Zero Offset বোঝানো হয়।

বাংলাদেশের সময় UTC+06:00।

```text
UTC:       10:30 AM
Bangladesh: 04:30 PM
```

**Software Development-এ UTC কেন গুরুত্বপূর্ণ?**

- Database-এ timestamp সংরক্ষণের জন্য UTC ব্যবহার করা যায়।
- বিভিন্ন Time Zone-এর User-এর সময় সঠিকভাবে পরিচালনা করা যায়।
- API response এবং distributed system-এর timestamp consistent রাখা যায়।
- Reservation expiry, payment deadline এবং scheduled job পরিচালনা সহজ হয়।

---

## 6. HTTP vs HTTPS

HTTP এবং HTTPS হলো Client ও Server-এর মধ্যে Data আদান-প্রদানের জন্য ব্যবহৃত Application Layer Protocol।

| Feature | HTTP | HTTPS |
|---|---|---|
| Full Name | HyperText Transfer Protocol | HyperText Transfer Protocol Secure |
| Security | Plain text communication | Encrypted communication |
| Default Port | 80 | 443 |
| Certificate | Required নয় | SSL/TLS Certificate প্রয়োজন |
| Browser Indicator | Not Secure দেখাতে পারে | Secure connection indicator দেখায় |
| Encryption | Built-in encryption নেই | TLS encryption ব্যবহার করে |

### 6.1 HTTP (HyperText Transfer Protocol)

HTTP হলো একটি protocol, যার মাধ্যমে Client ও Server-এর মধ্যে Data আদান-প্রদান হয়। তবে HTTP নিজে Data Encrypt করে না।

**Example:**

```text
Client  -------- HTTP Request -------->  Server
Client  <------- HTTP Response --------  Server
```

HTTP ব্যবহার করলে Network-এর মধ্যে Data Intercept করা হলে তা পড়া বা পরিবর্তন করা সম্ভব হতে পারে।

### 6.2 HTTPS (HyperText Transfer Protocol Secure)

HTTPS হলো HTTP-এর Secure Version, যেখানে TLS ব্যবহার করে Client ও Server-এর মধ্যে Data Encrypt করে নিরাপদে আদান-প্রদান করা হয়।

**Example:**

```text
Client  -------- HTTPS Request -------->  Server
Client  <------- HTTPS Response --------  Server
                 (Encrypted)
```

HTTPS মূলত তিনটি Security Property নিশ্চিত করতে সাহায্য করে:

1. **Confidentiality:** Data Encrypt করে রাখে, যাতে অননুমোদিত ব্যক্তি সহজে পড়তে না পারে।
2. **Authentication:** Certificate-এর মাধ্যমে Server-এর পরিচয় যাচাই করতে সাহায্য করে।
3. **Integrity:** Data আদান-প্রদানের সময় পরিবর্তন হয়েছে কি না তা শনাক্ত করতে সাহায্য করে।

## 7. SSL vs TLS

### 7.1 SSL (Secure Sockets Layer)

SSL হলো একটি পুরোনো Security Protocol, যা Client ও Server-এর মধ্যে Data Encryption এবং Secure Communication নিশ্চিত করার জন্য তৈরি করা হয়েছিল।

বর্তমানে SSL-এর Version-গুলো Deprecated এবং নিরাপদ Communication-এর জন্য ব্যবহার করা উচিত নয়।

### 7.2 TLS (Transport Layer Security)

TLS হলো SSL-এর উন্নত ও আধুনিক Version। এটি Data Encryption, Authentication এবং Data Integrity নিশ্চিত করে।

বর্তমানে HTTPS Connection-এর Security নিশ্চিত করার জন্য TLS ব্যবহার করা হয়।

### 7.3 SSL vs TLS Comparison

| Feature | SSL | TLS |
|---|---|---|
| Full Name | Secure Sockets Layer | Transport Layer Security |
| Status | Deprecated | Modern Standard |
| Security | পুরোনো ও দুর্বল | অধিক নিরাপদ |
| Usage | বর্তমানে ব্যবহার করা উচিত নয় | HTTPS-এ ব্যবহৃত হয় |

**Important:** বর্তমানে SSL Certificate বলা হলেও বাস্তবে অনেক ক্ষেত্রে TLS Certificate বোঝানো হয়। HTTPS-এর জন্য TLS ব্যবহার করা হয়।

---

# Part 3: REST API Design

# School Admission and Seat Reservation System

## 8. Project Overview

Actor & Action Table অনুযায়ী এটি একটি School Admission and Seat Reservation System হতে পারে।

এই System-এর মূল উদ্দেশ্য হলো Student-এর Admission Application, Seat Reservation, Payment এবং Admin-এর মাধ্যমে School Admission Management পরিচালনা করা।

API Design করার সময় RESTful Architecture Follow করা ভালো। API-গুলো Actor অনুযায়ী ভাগ করা হবে, যাতে Student, Admin এবং System-এর কাজগুলো আলাদা থাকে।

### 8.1 System Actors

| Actor | Responsibility |
|---|---|
| Student | School দেখা, Admission Application Submit, Seat Reserve এবং Payment |
| Admin | School, Session, Class, Shift, Seat Capacity এবং Application Management |
| System | Reservation Expiry, Payment Verification এবং Background Processing |

### 8.2 High-Level System Workflow

```mermaid
flowchart TD
    A[Student] --> B[View Available Offerings]
    B --> C[Submit Admission Application]
    C --> D[Reserve Seat]
    D --> E[Initiate Payment]
    E --> F[Payment Gateway]
    F --> G[Payment Webhook]
    G --> H{Payment Successful?}
    H -->|Yes| I[Confirm Reservation]
    H -->|No| J[Keep Pending or Mark Failed]
    K[Background Worker] --> L[Expire Unpaid Reservations]
    L --> M[Release Reserved Seat]
```

---

# 9. Student APIs

Student-এর Admission Application, Class Offerings, Seat Reservation, Payment এবং Application History পরিচালনার জন্য এই API-গুলো থাকবে।

## 9.1 View Available Class Offerings

Student কোন কোন School, Academic Session, Class এবং Shift-এ Admission নিতে পারবে, তা দেখতে পারবে।

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/schools` | Get all available schools |
| GET | `/api/v1/schools/{schoolId}/sessions` | Get academic sessions |
| GET | `/api/v1/offerings` | Get available class offerings |
| GET | `/api/v1/offerings/{offeringId}` | Get offering details |

**Query Parameters:**

```http
GET /api/v1/offerings?schoolId=1&sessionId=2&classId=5&shiftId=1
```

**Possible Response:**

```json
{
  "success": true,
  "data": [
    {
      "id": 101,
      "schoolName": "ABC School",
      "session": "2027",
      "className": "Class 6",
      "shift": "Morning",
      "availableSeats": 15
    }
  ]
}
```

## 9.2 Submit an Admission Application

Student Admission Application Submit করতে পারবে।

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/applications` | Submit admission application |
| GET | `/api/v1/applications/{applicationId}` | Get application details |

**Request Body:**

```json
{
  "offeringId": 101,
  "student": {
    "name": "Rahim Ahmed",
    "dateOfBirth": "2015-05-10",
    "gender": "Male"
  },
  "guardian": {
    "name": "Karim Ahmed",
    "phone": "017XXXXXXXX"
  }
}
```

## 9.3 Reserve a Seat

Student একটি Available Class Offering-এর জন্য Seat Reserve করতে পারবে।

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/reservations` | Create seat reservation |
| GET | `/api/v1/reservations/{reservationId}` | View reservation details |
| DELETE | `/api/v1/reservations/{reservationId}` | Cancel eligible reservation |

**Request Body:**

```json
{
  "applicationId": 501,
  "offeringId": 101
}
```

**Possible Response:**

```json
{
  "success": true,
  "data": {
    "reservationId": 801,
    "applicationId": 501,
    "status": "PENDING_PAYMENT",
    "expiresAt": "2026-11-12T10:30:00Z",
    "amount": 5000
  }
}
```

### Important: Seat Reservation Concurrency

Frontend থেকে `POST` request পাঠানোর সময় `Idempotency-Key` request header হিসেবে পাঠানো হবে।

#### 9.2 Submit an Admission Application

Student admission application submit করতে পারবে।

**Endpoint:**

```http
POST /api/v1/applications
```

**Frontend Example:**

```js
const submitApplication = async (formData) => {
  const idempotencyKey = crypto.randomUUID();

  const response = await fetch(
    `${API_BASE_URL}/api/v1/applications`,
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Idempotency-Key": idempotencyKey,
      },
      body: JSON.stringify({
        offeringId: formData.offeringId,
        student: {
          name: formData.student.name,
          dateOfBirth: formData.student.dateOfBirth,
          gender: formData.student.gender,
        },
        guardian: {
          name: formData.guardian.name,
          phone: formData.guardian.phone,
        },
      }),
    }
  );

  return response.json();
};
```

- fetch() → Backend API-তে HTTP request পাঠানোর জন্য ব্যবহার করা হয়। এখানে POST /api/v1/applications endpoint-এ admission data পাঠাচ্ছে।
- JSON.stringify() → JavaScript object-কে JSON string-এ convert করে, কারণ HTTP request-এর body সাধারণত JSON format-এ পাঠানো হয়।

#### 9.3 Reserve a Seat

Student একটি available class offering-এর জন্য seat reserve করতে পারবে।

**Endpoint:**

```http
POST /api/v1/reservations
```

**Frontend Example:**

```js
const reserveSeat = async (applicationId, offeringId) => {
  const idempotencyKey = crypto.randomUUID();

  const response = await fetch(
    `${API_BASE_URL}/api/v1/reservations`,
    {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Idempotency-Key": idempotencyKey,
      },
      body: JSON.stringify({
        applicationId,
        offeringId,
      }),
    }
  );

  return response.json();
};
```

#### Example Usage

```js
const handleReserveSeat = async () => {
  try {
    const result = await reserveSeat(501, 101);

    console.log(result);
  } catch (error) {
    console.error("Seat reservation failed:", error);
  }
};
```




Seat Reservation তৈরি করার সময় System-কে Atomicভাবে Available Seat Check এবং Seat Reserve করতে হবে।

একই Seat যেন একাধিক Student Reserve করতে না পারে, তা নিশ্চিত করতে হবে।

**Example:**

ধরো, একটি Offering-এ মাত্র একটি Seat Available আছে। একই সময়ে Student A এবং Student B Seat Reserve করার চেষ্টা করছে।

```text
Student A --------\
                   \
                    ---> Reservation API
                   /          |
Student B --------/           v
                         Database Transaction
                                |
                                v
                       Atomic Seat Allocation
                                |
                       One Reservation Succeeds
                       Another Reservation Fails
```

এক্ষেত্রে Database Transaction, Row-Level Locking অথবা Atomic Conditional Update ব্যবহার করা যেতে পারে।

## 9.4 Complete Payment

Student Reservation-এর Payment Complete করতে পারবে।

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/payments` | Initiate payment |
| GET | `/api/v1/payments/{paymentId}` | Get payment details |
| GET | `/api/v1/payments/{paymentId}/status` | Check payment status |

**Request Body:**

```json
{
  "reservationId": 801,
  "paymentMethod": "BKASH"
}
```

Payment Gateway Integration থাকলে Payment Gateway-এর মাধ্যমে Transaction Complete হবে।

## 9.5 View Application History

Student নিজের Previous Applications, Reservations এবং Payment History দেখতে পারবে।

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/me/applications` | View application history |
| GET | `/api/v1/me/reservations` | View reservation history |
| GET | `/api/v1/me/payments` | View payment history |

এখানে `/me` ব্যবহার করার মাধ্যমে Authenticated User-এর নিজের Data বোঝানো হয়েছে। Server Authentication Token থেকে User Identity নির্ধারণ করবে।

---

# 10. Admin APIs

Admin School, Academic Session, Class, Shift, Seat Capacity এবং Admission Application পরিচালনা করবে।

## 10.1 Manage Schools and Academic Sessions

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/admin/schools` | Create school |
| GET | `/api/v1/admin/schools` | Get all schools |
| GET | `/api/v1/admin/schools/{id}` | Get school details |
| PATCH | `/api/v1/admin/schools/{id}` | Update school |
| DELETE | `/api/v1/admin/schools/{id}` | Delete school |
| POST | `/api/v1/admin/sessions` | Create academic session |
| PATCH | `/api/v1/admin/sessions/{id}` | Update academic session |

## 10.2 Manage Classes and Shifts

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/admin/classes` | Create class |
| GET | `/api/v1/admin/classes` | Get all classes |
| PATCH | `/api/v1/admin/classes/{id}` | Update class |
| POST | `/api/v1/admin/shifts` | Create shift |
| GET | `/api/v1/admin/shifts` | Get all shifts |
| PATCH | `/api/v1/admin/shifts/{id}` | Update shift |

## 10.3 Configure Seat Capacity

একটি School-এর নির্দিষ্ট Academic Session, Class এবং Shift অনুযায়ী Seat Capacity Configure করতে হবে।

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/admin/offerings` | Create class offering |
| GET | `/api/v1/admin/offerings` | View all offerings |
| PATCH | `/api/v1/admin/offerings/{id}` | Update offering |
| PATCH | `/api/v1/admin/offerings/{id}/capacity` | Update seat capacity |

**Request Body:**

```json
{
  "totalSeats": 100
}
```

Capacity Update করার সময় System-কে নিশ্চিত করতে হবে যে নতুন Capacity ইতোমধ্যে Reserved বা Confirmed Seat-এর চেয়ে কম নয়।

## 10.4 Monitor Applications and Payments

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/admin/applications` | View all applications |
| GET | `/api/v1/admin/applications/{id}` | View application details |
| PATCH | `/api/v1/admin/applications/{id}/status` | Update application status |
| GET | `/api/v1/admin/reservations` | View all reservations |
| GET | `/api/v1/admin/payments` | View all payments |
| GET | `/api/v1/admin/dashboard` | View dashboard statistics |

**Example:**

```http
GET /api/v1/admin/applications?status=PENDING&page=1&limit=20
```

এখানে Pagination এবং Filtering ব্যবহার করা হয়েছে।

---

# 11. System APIs and Background Jobs

System-এর কিছু কাজ Automatically Execute হবে। এগুলোর জন্য সবসময় Public REST API প্রয়োজন হয় না। Background Worker, Scheduler এবং Payment Gateway Webhook ব্যবহার করা ভালো।

## 11.1 Expire Unpaid Reservations

নির্দিষ্ট সময়ের মধ্যে Payment না করলে Reservation Automatically Expire হবে।

| Type | Name | Description |
|---|---|---|
| Internal Job | `expire-unpaid-reservations` | Expire unpaid reservations |

### Workflow

1. System Pending Reservations খুঁজবে।
2. `expiresAt` সময় পার হয়েছে কি না Check করবে।
3. Reservation Status `EXPIRED` করবে।
4. Reserved Seat Release করবে।

**Example:**

```text
Reservation Created
        |
        v
PENDING_PAYMENT
        |
        v
Wait for Payment
        |
        v
Expiration Time Reached?
        |
       Yes
        |
        v
     EXPIRED
        |
        v
Release Reserved Seat
```

## 11.2 Verify Payment Events

Payment Gateway থেকে Payment Event আসলে System সেটি Verify করবে।

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/webhooks/payments/{provider}` | Receive payment gateway webhook |

### Workflow

1. Payment Gateway Webhook পাঠাবে।
2. System Webhook Signature Verify করবে।
3. Transaction ID এবং Payment Status Verify করবে।
4. Payment Status `SUCCESS` করবে।
5. Reservation Status `CONFIRMED` করবে।

### Important: Webhook Idempotency

Webhook Processing অবশ্যই Idempotent হতে হবে, যাতে একই Event একাধিকবার এলেও Duplicate Payment বা Reservation Confirmation না হয়।

**Example:**

```text
Payment Gateway
       |
       v
Webhook Received
       |
       v
Verify Signature
       |
       v
Check Event ID
       |
       v
Already Processed?
       |
   +---+---+
   |       |
  Yes      No
   |       |
   v       v
Ignore   Process Event
           |
           v
      Update Payment
           |
           v
   Confirm Reservation
```

একই Webhook Event একাধিকবার আসতে পারে। তাই Gateway Event ID Database-এ Unique রাখা এবং Transaction-এর মাধ্যমে Event Processing করা উচিত।

---

# 12. Complete API Summary

নিচে সব API একসঙ্গে দেওয়া হলো।

| Actor | Method | Endpoint | Action |
|---|---|---|---|
| Student | GET | `/api/v1/schools` | View schools |
| Student | GET | `/api/v1/schools/{schoolId}/sessions` | View academic sessions |
| Student | GET | `/api/v1/offerings` | View available offerings |
| Student | GET | `/api/v1/offerings/{id}` | View offering details |
| Student | POST | `/api/v1/applications` | Submit application |
| Student | GET | `/api/v1/applications/{id}` | View application |
| Student | POST | `/api/v1/reservations` | Reserve a seat |
| Student | GET | `/api/v1/reservations/{id}` | View reservation |
| Student | DELETE | `/api/v1/reservations/{id}` | Cancel reservation |
| Student | POST | `/api/v1/payments` | Initiate payment |
| Student | GET | `/api/v1/payments/{id}` | View payment |
| Student | GET | `/api/v1/payments/{id}/status` | Check payment status |
| Student | GET | `/api/v1/me/applications` | Application history |
| Student | GET | `/api/v1/me/reservations` | Reservation history |
| Student | GET | `/api/v1/me/payments` | Payment history |
| Admin | POST | `/api/v1/admin/schools` | Create school |
| Admin | GET | `/api/v1/admin/schools` | View schools |
| Admin | POST | `/api/v1/admin/sessions` | Create session |
| Admin | PATCH | `/api/v1/admin/sessions/{id}` | Update session |
| Admin | POST | `/api/v1/admin/classes` | Create class |
| Admin | PATCH | `/api/v1/admin/classes/{id}` | Update class |
| Admin | POST | `/api/v1/admin/shifts` | Create shift |
| Admin | PATCH | `/api/v1/admin/shifts/{id}` | Update shift |
| Admin | POST | `/api/v1/admin/offerings` | Create offering |
| Admin | PATCH | `/api/v1/admin/offerings/{id}/capacity` | Configure seat capacity |
| Admin | GET | `/api/v1/admin/applications` | Monitor applications |
| Admin | GET | `/api/v1/admin/applications/{id}` | View application details |
| Admin | PATCH | `/api/v1/admin/applications/{id}/status` | Update application status |
| Admin | GET | `/api/v1/admin/reservations` | Monitor reservations |
| Admin | GET | `/api/v1/admin/payments` | Monitor payments |
| Admin | GET | `/api/v1/admin/dashboard` | Dashboard statistics |
| System | Internal Job | `expire-unpaid-reservations` | Expire unpaid reservations |
| System | POST | `/api/v1/webhooks/payments/{provider}` | Verify payment events |

---

# 13. Important API Design Considerations

একটি বাস্তব School Admission and Seat Reservation System তৈরি করার সময় নিচের বিষয়গুলো বিবেচনা করতে হবে।

| Concept | Why It Is Important |
|---|---|
| Authentication | Student এবং Admin-এর Identity Verify করতে |
| Authorization | Role অনুযায়ী API Access Control করতে |
| Input Validation | Invalid Data গ্রহণ করা বন্ধ করতে |
| Database Transactions | Seat Reservation-এর সময় Data Consistency নিশ্চিত করতে |
| Row-Level Locking | Concurrent Seat Reservation পরিচালনা করতে |
| Idempotency | Duplicate Payment Request প্রতিরোধ করতে |
| Webhook Signature Verification | Payment Gateway-এর Event Authenticity যাচাই করতে |
| Pagination | বড় Data Set Efficiently Load করতে |
| Filtering | প্রয়োজন অনুযায়ী Data খুঁজতে |
| Rate Limiting | API Abuse এবং অতিরিক্ত Request নিয়ন্ত্রণ করতে |
| UTC Timestamp | বিভিন্ন Time Zone-এ সময় সঠিকভাবে পরিচালনা করতে |
| Error Handling | Consistent API Error Response দিতে |

## 13.1 Recommended HTTP Status Codes

| Status Code | Meaning | Example |
|---|---|---|
| 200 | OK | Data Successfully Retrieved |
| 201 | Created | Application Created |
| 204 | No Content | Reservation Successfully Cancelled |
| 400 | Bad Request | Invalid Request Body |
| 401 | Unauthorized | Authentication Required |
| 403 | Forbidden | Insufficient Permission |
| 404 | Not Found | Application Not Found |
| 409 | Conflict | No Available Seats |
| 422 | Unprocessable Content | Business Rule Validation Failed |
| 429 | Too Many Requests | Rate Limit Exceeded |
| 500 | Internal Server Error | Unexpected Server Error |

## 13.2 Example Error Response

```json
{
  "success": false,
  "message": "No available seats for this offering.",
  "error": {
    "code": "SEAT_NOT_AVAILABLE"
  }
}
```

---

# Part 4: Interview Preparation

## 14. Important Interview Questions

### Q1. What is the difference between Preemptive and Non-Preemptive Scheduling?

**Answer:** Preemptive Scheduling-এ Operating System চলমান Process-কে থামিয়ে অন্য Process-কে CPU দিতে পারে। Non-Preemptive Scheduling-এ Process নিজে CPU ছেড়ে না দেওয়া পর্যন্ত অন্য Process CPU পায় না।

### Q2. What is a Ready Queue?

**Answer:** Ready Queue হলো এমন একটি Queue যেখানে CPU Execution-এর জন্য প্রস্তুত Process-গুলো অপেক্ষা করে। CPU Scheduler এই Queue থেকে পরবর্তী Process নির্বাচন করে।

### Q3. What is the difference between HTTP and HTTPS?

**Answer:** HTTP Client এবং Server-এর মধ্যে Data আদান-প্রদান করে, কিন্তু নিজে Data Encrypt করে না। HTTPS হলো HTTP-এর Secure Version, যেখানে TLS ব্যবহার করে Data Encrypt করা হয়।

### Q4. What is the difference between SSL and TLS?

**Answer:** SSL একটি পুরোনো Security Protocol, যা বর্তমানে Deprecated। TLS হলো এর উন্নত ও আধুনিক Version, যা HTTPS Communication Secure করতে ব্যবহৃত হয়।

### Q5. What is UTC?

**Answer:** UTC হলো Coordinated Universal Time, যা পৃথিবীব্যাপী সময় নির্ধারণের আন্তর্জাতিক মান। বিভিন্ন Time Zone-এর মধ্যে Consistent Time Management-এর জন্য এটি ব্যবহৃত হয়।

### Q6. Why is Seat Reservation a Concurrency Problem?

**Answer:** একই সময়ে একাধিক Student যদি একটি Available Seat Reserve করতে চায়, তাহলে Race Condition তৈরি হতে পারে। Database Transaction এবং Row-Level Locking ব্যবহার করে একই Seat একাধিকবার Reserve হওয়া প্রতিরোধ করা যায়।

### Q7. Why should Payment Webhooks be Idempotent?

**Answer:** Payment Gateway একই Webhook একাধিকবার পাঠাতে পারে। Idempotency নিশ্চিত করে যে একই Event একাধিকবার Process হলেও Duplicate Payment বা Reservation Confirmation তৈরি হবে না।

### Q8. Why should Reservation Expiry use a Background Job?

**Answer:** Reservation Expiry একটি নির্দিষ্ট সময় পর Automatically Execute হওয়া কাজ। Background Worker বা Scheduler ব্যবহার করলে User-এর Request ছাড়াই Expired Reservation শনাক্ত করে Seat Release করা যায়।

### Q9. Why should timestamps use UTC?

**Answer:** UTC ব্যবহার করলে বিভিন্ন Time Zone-এর User-এর Timestamp Consistent থাকে। Reservation Expiry, Payment Deadline এবং Distributed System-এর Event পরিচালনা সহজ হয়।

### Q10. Why should APIs be separated by Actor?

**Answer:** Actor অনুযায়ী API ভাগ করলে Student, Admin এবং System-এর Responsibility পরিষ্কার থাকে। এতে Authorization, Maintainability এবং API Management সহজ হয়।

---