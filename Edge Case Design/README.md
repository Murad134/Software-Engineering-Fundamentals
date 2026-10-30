# How to Design a Real-World Problem by Identifying Edge Cases

## 1. Introduction

Real-world software development শুধু Happy Path implement করার মধ্যে সীমাবদ্ধ নয়।

একটি reliable software system তৈরি করতে হলে normal scenarios-এর পাশাপাশি unexpected situations, invalid inputs, failures, concurrency এবং security-related problems handle করতে হয়।

এই unexpected বা boundary situations-গুলোকে **Edge Cases** বলা হয়।

### What is an Edge Case?

An edge case is an unusual, unexpected, or boundary condition that may cause a software system to behave incorrectly if it is not handled properly.

**Example:**

ধরো, একটি Train Ticket Booking System-এ একটি seat available রয়েছে।

- Passenger A seat select করল।
- একই সময়ে Passenger B-ও একই seat select করল।

এখন system কীভাবে নিশ্চিত করবে যে একই seat দুইজন Passenger book করতে পারবে না?

এটি একটি real-world edge case।

---

# 2. Understand the Problem Before Designing

কোনো real-world problem design করার আগে প্রথমে problem-টি ভালোভাবে বুঝতে হবে।

সরাসরি coding শুরু করা উচিত নয়।

নিচের ধাপগুলো অনুসরণ করো।

## Step 1: Understand the Business Requirements

প্রথমে system কী করবে এবং user কী কী কাজ করতে পারবে, তা নির্ধারণ করতে হবে।

### Example: Train Ticket Booking System

**Business Requirements:**

1. Passenger train search করতে পারবে।
2. Passenger available seats দেখতে পারবে।
3. Passenger একটি বা একাধিক seat select করতে পারবে।
4. Passenger ticket booking করতে পারবে।
5. Passenger payment করতে পারবে।
6. Payment successful হলে booking confirmation পাবে।
7. Passenger ticket cancel করতে পারবে।

এগুলো হলো system-এর functional requirements।

## Step 2: Identify the Actors

System-এর সঙ্গে কারা interact করবে, তা নির্ধারণ করতে হবে।

| Actor | Responsibility |
|---|---|
| Passenger | Search, book and cancel tickets |
| Admin | Manage trains and schedules |
| Payment Gateway | Process payments |
| Notification Service | Send booking notifications |

## Step 3: Identify the Main Entities

System-এর গুরুত্বপূর্ণ data objects বা entities নির্ধারণ করতে হবে।

| Entity | Responsibility |
|---|---|
| User | User information |
| Train | Train information |
| Trip | Specific train journey |
| Seat | Seat information |
| Booking | Booking information |
| Payment | Payment information |
| Ticket | Confirmed ticket information |

## Step 4: Define the Main Workflow

প্রথমে normal scenario বা Happy Path define করতে হবে।

### Happy Path

```text
Passenger
    |
    v
Search Train
    |
    v
Select Available Seat
    |
    v
Create Booking
    |
    v
Hold Seat
    |
    v
Initiate Payment
    |
    v
Payment Successful
    |
    v
Confirm Booking
    |
    v
Generate Ticket
```

এটি হলো system-এর expected normal workflow।

কিন্তু real-world system design এখানেই শেষ নয়।

এখন প্রতিটি step-এর সম্ভাব্য failure এবং unexpected situation identify করতে হবে।

---

# 3. Learn to Identify Edge Cases

Edge case খুঁজে বের করার জন্য একটি systematic approach অনুসরণ করতে হবে।

## Category 1: Input Validation Edge Cases

প্রথমে চিন্তা করতে হবে user কী ধরনের invalid বা unexpected input দিতে পারে।

### Example: Train Booking

| Scenario | Expected Behavior |
|---|---|
| Passenger name is empty | Reject request |
| Invalid phone number | Return validation error |
| Seat ID does not exist | Return 404 Not Found |
| Passenger selects zero seats | Reject request |
| Passenger selects negative seat quantity | Reject request |
| Passenger selects more seats than allowed | Reject request |
| Journey date is in the past | Reject request |

### Important Questions

- Input empty হলে কী হবে?
- Invalid data দিলে কী হবে?
- Maximum limit অতিক্রম করলে কী হবে?
- Required field missing থাকলে কী হবে?
- একই data একাধিকবার পাঠালে কী হবে?

**Learning Point:** Input validation শুধু frontend-এ নয়, backend-এও করতে হবে।

---

## Category 2: Boundary Value Edge Cases

Boundary Value হলো কোনো input-এর minimum, maximum এবং boundary condition পরীক্ষা করা।

### Example: Seat Booking

ধরো, একজন Passenger সর্বোচ্চ ৪টি seat book করতে পারবে।

| Input | Expected Result |
|---|---|
| 0 seats | Reject |
| 1 seat | Accept |
| 4 seats | Accept |
| 5 seats | Reject |
| -1 seat | Reject |

### Important Questions

- Minimum value কত?
- Maximum value কত?
- Limit-এর ঠিক নিচে কী হবে?
- Limit-এর সমান হলে কী হবে?
- Limit-এর বেশি হলে কী হবে?

**Learning Point:** Boundary Value Analysis software testing-এর একটি গুরুত্বপূর্ণ technique।

---

## Category 3: Duplicate Request Edge Cases

একই request একাধিকবার পাঠানো হলে কী হবে, তা চিন্তা করতে হবে।

### Example: Duplicate Booking Request

ধরো, Passenger একটি booking request পাঠাল।

কিন্তু network slow হওয়ায় Passenger আবার একই button click করল।

এখন দুটি request server-এ পৌঁছাতে পারে।

```text
Passenger
    |
    |---- Request 1 ----|
    |                   |
    |---- Request 2 ----|
                        |
                        v
                  Booking API
                        |
                        v
                 Create Booking
```

এতে duplicate booking তৈরি হতে পারে।

### Solution: Idempotency

একই logical request একাধিকবার পাঠালেও system যেন duplicate operation execute না করে।

এজন্য `Idempotency-Key` ব্যবহার করা যায়।

Example:

```http
POST /api/bookings
Idempotency-Key: booking-12345
```

Backend একই key-এর request আগে process হয়েছে কি না যাচাই করবে।

- আগে process না হলে booking তৈরি করবে।
- আগে process হয়ে থাকলে আগের result return করবে।

**Learning Point:** Idempotency duplicate requests এবং retry handling-এর জন্য গুরুত্বপূর্ণ।

---

## Category 4: Concurrency Edge Cases

একই সময়ে একাধিক user একই resource ব্যবহার করতে চাইলে কী হবে, তা চিন্তা করতে হবে।

### Example: Double Seat Booking

ধরো, Train-এর A1 seat available রয়েছে।

একই সময়ে Passenger A এবং Passenger B seat-টি book করতে চায়।

```text
Passenger A             Passenger B
     |                       |
     |                       |
     v                       v
 Check A1 Seat          Check A1 Seat
     |                       |
     v                       v
 Available               Available
     |                       |
     v                       v
 Booking Request         Booking Request
          \                 /
           \               /
            v             v
             Database
```

Proper concurrency control না থাকলে দুইজনই একই seat book করতে পারে।

এটিকে **Race Condition** বলা হয়।

### Solution

Database transaction এবং row-level locking ব্যবহার করা যায়।

Example:

```sql
BEGIN;

SELECT *
FROM trip_seats
WHERE trip_id = 101
  AND seat_id = 'A1'
FOR UPDATE;

-- Check seat availability

-- Hold the seat if available

COMMIT;
```

`SELECT ... FOR UPDATE` একই database row-এর conflicting concurrent updates serialize করতে সাহায্য করে।

এছাড়া database-level constraint এবং atomic update ব্যবহার করে booking correctness নিশ্চিত করতে হবে।

**Learning Point:** শুধু application-level validation যথেষ্ট নয়। Database-level concurrency control প্রয়োজন।

---

## Category 5: Payment Edge Cases

Real-world booking system-এ Payment একটি critical component।

শুধু payment successful scenario চিন্তা করলে হবে না।

### Possible Edge Cases

| Scenario | Expected Behavior |
|---|---|
| Payment successful | Confirm booking |
| Payment failed | Keep booking unconfirmed |
| Payment timeout | Check payment status |
| Duplicate payment webhook | Do not process twice |
| Payment successful but response lost | Verify payment status |
| Payment amount mismatch | Reject confirmation |
| Invalid webhook signature | Reject webhook |
| Payment arrives after seat hold expires | Apply late-payment recovery policy |

### Example: Payment Successful but Booking Not Confirmed

ধরো:

1. Passenger payment করল।
2. Payment Gateway payment successful করল।
3. Gateway webhook পাঠাল।
4. কিন্তু আমাদের server সাময়িকভাবে unavailable ছিল।

এখন Passenger-এর টাকা কেটে গেছে, কিন্তু booking confirm হয়নি।

এটি একটি গুরুত্বপূর্ণ distributed system problem।

### Possible Solution

- Payment Gateway-এর verified webhook গ্রহণ করতে হবে।
- Webhook signature verify করতে হবে।
- Duplicate webhook idempotently process করতে হবে।
- Payment status database-এ persist করতে হবে।
- Booking confirmation এবং payment state consistent রাখতে হবে।
- প্রয়োজনে reconciliation process চালাতে হবে।

**Learning Point:** Payment success এবং booking confirmation দুটি আলাদা operation। তাদের consistency নিশ্চিত করতে হবে।

---

## Category 6: Time-Based Edge Cases

অনেক real-world system-এ সময়ের সঙ্গে সম্পর্কিত business rules থাকে।

### Example: Temporary Seat Hold

ধরো, Passenger seat select করার পর system ১০ মিনিটের জন্য seat hold করে রাখবে।

এই সময়ের মধ্যে payment complete না হলে seat release হবে।

### Possible Edge Cases

| Scenario | Expected Behavior |
|---|---|
| Payment within 10 minutes | Confirm booking |
| Payment after 10 minutes | Apply late-payment policy |
| Passenger closes browser | Hold expires automatically |
| Expiry worker runs late | Recheck expiry before confirmation |
| Two workers release same seat | Handle idempotently |
| Server restarts | Hold state remains recoverable |

### Possible Solution

Booking record-এ `expires_at` রাখা যায়।

```sql
UPDATE bookings
SET status = 'EXPIRED'
WHERE status = 'PENDING_PAYMENT'
  AND expires_at <= CURRENT_TIMESTAMP;
```

একটি background worker নির্দিষ্ট interval-এ expired booking খুঁজে বের করবে।

Seat release করার সময়ও transaction এবং current booking state যাচাই করতে হবে।

**Learning Point:** Expiration শুধু frontend timer দিয়ে handle করা যাবে না। Server-side time এবং database state authoritative হতে হবে।

---

## Category 7: Database Edge Cases

Database design করার সময়ও unexpected situation চিন্তা করতে হবে।

### Possible Edge Cases

| Scenario | Expected Behavior |
|---|---|
| Database connection lost | Fail safely and retry appropriately |
| Duplicate booking code | Unique constraint rejects duplicate |
| Required field is NULL | NOT NULL constraint rejects it |
| Foreign key record missing | Foreign key constraint prevents invalid reference |
| Transaction fails | Rollback |
| Partial update occurs | Maintain consistency using transaction |
| Database deadlock | Retry safely when appropriate |

### Important Database Concepts

- Primary Key
- Foreign Key
- Unique Constraint
- NOT NULL Constraint
- CHECK Constraint
- ACID Transaction
- Row-Level Locking
- Isolation Levels
- Indexing

**Learning Point:** Business rules-এর গুরুত্বপূর্ণ অংশ database constraint দিয়েও enforce করতে হবে।

---

## Category 8: Network and External Service Failure

একটি real-world application সাধারণত একাধিক external service-এর সঙ্গে communicate করে।

যেমন:

- Payment Gateway
- Email Service
- SMS Gateway
- Third-party APIs

### Possible Edge Cases

| Scenario | Expected Behavior |
|---|---|
| Payment Gateway unavailable | Do not assume payment failed or succeeded |
| API request timeout | Check operation status before retry |
| Email service unavailable | Retry notification separately |
| Network disconnected | Return appropriate error |
| External API returns 500 | Handle failure safely |
| Slow response | Apply timeout policy |

### Useful Techniques

1. Timeout
2. Retry with exponential backoff
3. Circuit Breaker
4. Fallback
5. Idempotency
6. Outbox Pattern

**Learning Point:** External service সবসময় available থাকবে, এমন ধরে নেওয়া যাবে না।

---

## Category 9: Security Edge Cases

একটি system শুধু functional হলেই হবে না, secure-ও হতে হবে।

### Possible Edge Cases

| Scenario | Expected Behavior |
|---|---|
| Unauthenticated user books ticket | Return 401 Unauthorized |
| Passenger accesses another user's booking | Return 403 Forbidden |
| Invalid JWT | Reject request |
| Expired JWT | Require re-authentication |
| SQL injection attempt | Use parameterized queries |
| Excessive booking requests | Apply rate limiting |
| Invalid payment webhook | Reject request |
| Sensitive data exposed | Prevent through proper authorization and response design |

### Important Concepts

- Authentication
- Authorization
- JWT
- Role-Based Access Control (RBAC)
- Input Validation
- Rate Limiting
- HTTPS
- Secure Webhook Verification

**Learning Point:** Authentication এবং Authorization এক বিষয় নয়।

---

# 4. Use the What If Technique

Edge case identify করার সবচেয়ে practical approach হলো প্রতিটি workflow step-এর জন্য What If questions করা।

### Example: Seat Booking

| What If Question | Problem |
|---|---|
| What if the seat is already booked? | Duplicate booking |
| What if two users select the same seat? | Race condition |
| What if payment fails? | Incomplete booking |
| What if the server crashes? | Interrupted operation |
| What if the request is repeated? | Duplicate processing |
| What if payment arrives late? | Payment-booking inconsistency |
| What if the user cancels? | Seat release and refund |
| What if the train is cancelled? | Bulk cancellation and refund |

এই পদ্ধতিতে একটি simple workflow-এর মধ্যেও অনেক গুরুত্বপূর্ণ edge case পাওয়া যায়।

---

# 5. Prioritize Edge Cases

সব edge case সমান গুরুত্বপূর্ণ নয়।

প্রথমে high-impact এবং high-probability problem handle করতে হবে।

একটি সহজ prioritization approach:

| Priority | Meaning | Example |
|---|---|---|
| Critical | Financial loss or data corruption | Double payment or double booking |
| High | Main business operation fails | Booking confirmation failure |
| Medium | Partial functionality affected | Notification failure |
| Low | Minor usability issue | Unusual display formatting |

এটি একটি practical prioritization model, কোনো universal standard নয়।

প্রতিটি project-এর business impact অনুযায়ী priority নির্ধারণ করতে হবে।

---

# 6. Convert Edge Cases into System Design Decisions

শুধু edge case identify করলেই হবে না। প্রতিটি problem-এর জন্য design decision নিতে হবে।

| Problem | Design Decision |
|---|---|
| Duplicate request | Idempotency Key |
| Double seat booking | Database transaction and row lock |
| Payment webhook duplicated | Idempotent webhook processing |
| Payment timeout | Payment status verification |
| Temporary seat hold | Server-side expiration |
| Database failure | Transaction rollback and safe retry |
| Email service failure | Background notification retry |
| Unauthorized booking access | Authorization and ownership check |

এখানেই problem-solving এবং system design-এর মধ্যে সম্পর্ক তৈরি হয়।

---

# 7. Design the Complete Booking Lifecycle

একটি booking system-এর state আগে define করতে হবে।

### Booking States

```text
PENDING_PAYMENT
       |
       | Payment successful
       v
   CONFIRMED
       |
       | Cancellation accepted
       v
   CANCELLED

PENDING_PAYMENT
       |
       | Hold expires
       v
    EXPIRED
```

### Payment States

```text
PENDING
   |
   +------> SUCCEEDED
   |
   +------> FAILED
```

Payment এবং Booking-এর state আলাদা রাখতে হবে, কারণ payment successful হলেই সব ক্ষেত্রে booking automatically confirm করা সম্ভব নাও হতে পারে।

### Important Questions

- কোন state থেকে কোন state-এ যাওয়া যাবে?
- কোন state transition নিষিদ্ধ?
- একই event একাধিকবার এলে কী হবে?
- Payment successful হওয়ার পরে cancellation হলে কী হবে?
- Booking expire হওয়ার পরে payment এলে কী হবে?

State transition rules define করলে unexpected behavior handle করা সহজ হয়।

---

# 8. Testing Edge Cases

Design করার পর প্রতিটি edge case test করতে হবে।

### Example: Seat Booking Test Cases

| Test Case | Expected Result |
|---|---|
| Book available seat | Booking created |
| Book unavailable seat | Request rejected |
| Book same seat concurrently | Only one booking succeeds |
| Submit duplicate request | No duplicate booking |
| Payment fails | Booking not confirmed |
| Duplicate webhook arrives | Payment processed once |
| Hold expires | Seat released safely |
| Unauthorized user books | Request rejected |

### Testing Techniques

1. Unit Testing
2. Integration Testing
3. Boundary Value Testing
4. Negative Testing
5. Concurrency Testing
6. Failure Injection Testing
7. End-to-End Testing

**Remember:** Test not only what should happen, but also what must never happen.

---

# 9. Practical Problem-Solving Framework

যেকোনো real-world software problem design করার সময় এই sequence অনুসরণ করতে পারো।

```text
1. Understand Business Requirements
             |
             v
2. Identify Actors and Entities
             |
             v
3. Define Happy Path
             |
             v
4. Identify Possible Edge Cases
             |
             v
5. Categorize Edge Cases
             |
             v
6. Prioritize by Risk and Impact
             |
             v
7. Define Business Rules and States
             |
             v
8. Select Technical Solutions
             |
             v
9. Design APIs and Database
             |
             v
10. Implement Error Handling
             |
             v
11. Write Edge Case Tests
             |
             v
12. Review and Improve the Design
```

---

# 10. Practice Assignments

Train Ticket Booking System দিয়ে শুরু করে ধীরে ধীরে অন্য real-world problem-এ এই approach প্রয়োগ করো।

## Beginner Level

### Problem 1: User Registration

Identify edge cases for:

- Empty name
- Invalid email
- Duplicate email
- Weak password
- Password mismatch
- Invalid phone number
- Duplicate registration request

### Problem 2: Product Ordering

Identify edge cases for:

- Product out of stock
- Quantity is zero
- Quantity exceeds available stock
- Duplicate order request
- Payment failure
- Product price changes during checkout

## Intermediate Level

### Problem 3: Train Ticket Booking

Identify edge cases for:

- Double seat booking
- Duplicate booking requests
- Payment timeout
- Duplicate webhook
- Seat hold expiration
- Late payment
- Cancellation and refund
- Train schedule changes

### Problem 4: Digital Wallet

Identify edge cases for:

- Insufficient balance
- Duplicate transfer request
- Concurrent withdrawals
- Failed transaction
- Debit successful but credit failed
- Invalid transaction amount
- Duplicate payment callback

### Problem 5: Parcel Delivery System

Identify edge cases for:

- Duplicate parcel creation
- Invalid delivery address
- Rider unavailable
- Parcel status updated out of order
- Payment failure
- Delivery confirmation repeated
- Parcel lost or damaged

---


# Conclusion

Real-world software engineering is not only about implementing the expected behavior. It is also about identifying what can go wrong and designing the system to handle those situations safely.

একজন ভালো Software Engineer শুধু এই প্রশ্ন করে না:

**"How can I make this feature work?"**

সে আরও চিন্তা করে:

**"What can go wrong, why can it happen, and how should the system recover?"**

এই mindset তৈরি করাই হলো real-world problem-solving এবং reliable system design শেখার অন্যতম গুরুত্বপূর্ণ অংশ.