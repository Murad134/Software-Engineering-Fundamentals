# Edge Case Thinking and Design in Database Design
## A Practical Learning Guide

**Purpose:** Learn to identify, analyze, document, implement, and test edge cases in real-world database systems.

---

# Part 1 — English

## 1. What Is Edge Case Design?

In database design, **edge case design** means anticipating unusual, boundary, concurrent, or failure scenarios and designing the system so that data remains correct and consistent.

It is not only about listing unusual situations. It is about protecting the system from invalid states caused by incorrect input, unexpected user behavior, concurrent requests, retries, or partial failures.

> Start with business invariants and state transitions. Then design entities, relationships, constraints, transactions, and tests.

## 2. A Mental Model: Ask These Five Questions

1. **Who uses the system?** Passenger, driver, customer, merchant, receiver, admin, etc.
2. **What data must be stored?** User, booking, seat, payment, message, transaction, etc.
3. **What can go wrong?** Duplicate requests, invalid values, missing data, deletion, timeout, etc.
4. **What if two operations happen at the same time?** Two passengers reserve the same seat; two payment events arrive together.
5. **What must always remain true?** For example, a seat must not have conflicting active allocations for overlapping journeys.

## 3. Step-by-Step Edge Case Discovery

### Step 1: Write the Happy Path

Understand the normal business flow first.

`Search Train → Select Seat → Hold Seat → Payment → Confirm Booking → Ticket`

If the happy path is unclear, finding edge cases becomes difficult.

### Step 2: Inspect Every Step

| Normal operation | Questions | Possible edge cases |
|---|---|---|
| Register | Does the email already exist? | Duplicate account |
| Search | Is the station valid? | Invalid route or station |
| Select seat | Is the seat still available? | Seat already reserved |
| Hold seat | What if two users request it together? | Race condition |
| Payment | What if the response is lost? | Payment succeeds, but the app shows failure |
| Confirm booking | What if the request is repeated? | Duplicate booking or side effect |
| Cancel | Is the ticket already used? | Invalid cancellation |

Use this inspection pattern for each operation:

`Before → During → After → Retry → Concurrent → Failure`

**Payment example:**
- **Before:** Has the booking expired?
- **During:** What if the server crashes while payment is processing?
- **After:** What if payment succeeds but booking confirmation fails?
- **Retry:** What if the same webhook arrives again?
- **Concurrent:** What if two payment events arrive together?
- **Failure:** What if the payment provider times out?

### Step 3: Define Business Invariants

An **invariant** is a condition that must remain true in every valid system state.

Examples:
1. The same seat cannot have conflicting active bookings for overlapping journey segments.
2. A confirmed booking must satisfy the applicable payment policy.
3. A booking must have one canonical booking identity.
4. A refund must not exceed the refundable amount under business rules.

Write the invariants before deciding how to enforce them.

## 4. From Edge Case to Database Design

1. Identify the edge case.
2. Write the business rule or invariant.
3. Decide where it must be enforced.
4. Implement the protection.
5. Test normal, edge, concurrent, and failure scenarios.

**Database mechanisms**
- `PRIMARY KEY`
- `FOREIGN KEY`
- `UNIQUE`
- `NOT NULL`
- `CHECK`
- Exclusion constraints, where appropriate
- Transactions and appropriate locking strategies

**Application and workflow mechanisms**
- Authorization
- Business validation
- State-transition validation
- Retry handling
- Payment reconciliation
- Recovery and refund workflows

Not every business rule can be enforced using a simple database constraint. Production correctness often requires database constraints, transactional logic, and application workflows together.

## 5. Practical Example: Train Seat Booking

### Scenario
- Route: Dhaka → Jashore
- Seat: A1
- Passenger A and Passenger B
- Both attempt to reserve A1 at nearly the same time.

### Why a simple availability check is unsafe

A possible but insufficient approach:

```sql
SELECT *
FROM seat_bookings
WHERE seat_id = 1
  AND status IN ('HELD', 'CONFIRMED');
```

Then the application checks availability and inserts a booking.

**Problem:** Both transactions may read the seat as available before either creates its reservation. This can cause a race condition.

### Safer design direction

1. Begin a transaction.
2. Use a suitable locking or atomic reservation strategy.
3. Revalidate availability inside the protected operation.
4. Create the hold or allocation.
5. Commit the transaction.
6. Handle conflicts with a clear response or retry policy.

### Important journey-overlap detail

A unique constraint on `(seat_id, journey_id)` may not prevent every double-booking scenario.

For example, Dhaka → Jashore and Dhaka → Khulna may share journey segments. Protect **overlapping seat occupancy**, not merely duplicate journey IDs.

Possible approaches:
- Model seat occupancy at the segment level.
- Use PostgreSQL range and exclusion constraints where the data model and enforcement rules support them.
- Combine transactional allocation logic with suitable constraints.

Account for hold expiration and concurrent requests, too.

## 6. Edge Case Categories: Design Review Checklist

- [ ] **Data validity:** NULL, empty strings, invalid enum values, negative amounts, invalid dates.
- [ ] **Uniqueness:** Duplicate email, duplicate booking, repeated external transaction ID.
- [ ] **Relationships:** Parent deletion, orphan records, missing optional or mandatory relationship.
- [ ] **Lifecycle:** Expired hold, cancelled booking, editing a completed transaction.
- [ ] **Concurrency:** Double booking, lost update, simultaneous cancellation.
- [ ] **Retries:** Duplicate API request, duplicate payment webhook.
- [ ] **Failure:** Server crash, timeout, database unavailable, partial workflow completion.
- [ ] **Security:** Unauthorized modification, accessing another user's data.
- [ ] **Scale:** Large datasets, slow queries, hot rows, lock contention.
- [ ] **Time:** Timezone differences, midnight crossing, expiry boundary, daylight saving where relevant.

This is a brainstorming checklist, not a requirement that every category has equal importance in every system.

## 7. Document Every Edge Case

Use this template in your project's `README.md`.

```markdown
### Edge Case: Double Booking

**Scenario:**
Two passengers attempt to book the same seat
at the same time.

**Business Rule:**
A seat cannot have conflicting active
reservations for overlapping journeys.

**Risk:**
Two passengers receive the same seat.

**Database Design:**
Define seat allocation and reservation
constraints.

**Concurrency Strategy:**
Use a transaction with an appropriate
locking or atomic reservation mechanism.

**Recovery:**
One request succeeds; the conflicting
request receives a conflict response.

**Test:**
Run concurrent booking requests and verify
that only one valid allocation exists.
```

## 8. Practice Exercise: Payment Succeeds After Hold Expiry

**Problem:** A seat is held for 10 minutes. The passenger starts payment. The hold expires, and at nearly the same time a payment-success webhook arrives.

### Why this is an edge case

Payment state and seat-allocation state are related but distinct. A successful payment does not automatically guarantee that the seat is still available.

### Design considerations

1. Store and uniquely identify the payment provider's event ID to handle duplicate webhooks.
2. Validate payment state transitions.
3. Check whether the seat has already been allocated to another passenger.
4. Define a business policy for late payment success.
5. If the seat is no longer available, use a defined refund or reconciliation workflow.
6. Ensure that processing the same event repeatedly produces no duplicate financial effect.

**Avoid these assumptions:**
- “Webhook arrived, so always confirm the booking.”
- “Hold expired, so always ignore a successful payment.”

The correct behavior depends on the business policy and current allocation/payment state.

## 9. General Edge Case Documentation Template

```markdown
### Edge Case: [Name]

**Scenario:**
[What happened?]

**Business Rule / Invariant:**
[What must remain true?]

**Risk:**
[What incorrect result could occur?]

**Database Protection:**
[PK / FK / UNIQUE / CHECK / exclusion constraint / transaction]

**Application or Workflow Protection:**
[Validation / authorization / state transition / retry / recovery]

**Expected Behavior:**
[What should the system do?]

**Recovery:**
[How is the failure resolved?]

**Test:**
[How will you prove the behavior?]
```

## 10. Recommended Learning Workflow

For each entity or workflow in the Train Ticket Booking project:

1. **Identify entities:** Train, Trip, Seat, Booking, Payment, Passenger.
2. **List attributes:** Decide what data must be stored.
3. **Define constraints:** Identify invalid states to prevent.
4. **Define relationships:** Specify cardinality and optional/mandatory participation.
5. **Define lifecycle:** Specify valid status transitions.
6. **Discover edge cases:** Review failure, retry, concurrency, deletion, and time boundaries.
7. **Implement:** Build the PostgreSQL schema and transaction logic.
8. **Test:** Cover normal, boundary, concurrent, and failure scenarios.

### Final Principles

- Do not begin by creating tables for every imagined edge case.
- Begin with business rules, invariants, and state transitions.
- Use constraints for rules the database can reliably enforce.
- Use transactions and concurrency controls for competing operations.
- Make retryable operations idempotent where required.
- Define recovery paths for partial failures.
- Test the invariant, not only the happy path.

---

# Part 2 — বাংলা

## ১. Database Design-এ Edge Case Design কী?

Database Design-এ **Edge Case Design** বলতে অস্বাভাবিক, সীমান্তবর্তী, একই সময়ে ঘটা, অথবা failure scenario আগে থেকে চিন্তা করে system design করাকে বোঝায়, যাতে data সঠিক ও consistent থাকে।

এটি শুধু unusual situation-এর list তৈরি করা নয়। বরং ভুল input, unexpected user behavior, concurrent request, retry, অথবা partial failure হলেও database যেন invalid state-এ না যায়, সেটি নিশ্চিত করা।

> প্রথমে Business Invariant ও State Transition বোঝো। তারপর Entity, Relationship, Constraint, Transaction এবং Test design করো।

## ২. Edge Case চিন্তা করার জন্য ৫টি প্রশ্ন

১. **কারা system ব্যবহার করবে?**  
Passenger, Driver, Customer, Merchant, Receiver, Admin ইত্যাদি।

২. **কী কী data সংরক্ষণ করতে হবে?**  
User, Booking, Seat, Payment, Message, Transaction ইত্যাদি।

৩. **কী কী ভুল হতে পারে?**  
Duplicate request, invalid value, missing data, deletion, timeout ইত্যাদি।

৪. **দুটি operation একই সময়ে ঘটলে কী হবে?**  
দুইজন passenger একই seat reserve করতে চাইলে? দুটি payment event একসাথে এলে?

৫. **কোন বিষয়গুলো সবসময় সত্য থাকতে হবে?**  
যেমন, overlapping journey-তে একই seat-এর conflicting active allocation থাকা যাবে না।

## ৩. ধাপে ধাপে Edge Case খুঁজে বের করা

### Step 1: Happy Path লিখো

প্রথমে system-এর স্বাভাবিক business flow বোঝো।

`Search Train → Select Seat → Hold Seat → Payment → Confirm Booking → Ticket`

Happy path পরিষ্কার না হলে edge case খুঁজে বের করা কঠিন।

### Step 2: প্রতিটি Step বিশ্লেষণ করো

| স্বাভাবিক Operation | প্রশ্ন | সম্ভাব্য Edge Case |
|---|---|---|
| Register | Email আগে থেকেই আছে? | Duplicate account |
| Search | Station valid? | Invalid route/station |
| Select seat | Seat এখনও available? | Seat already reserved |
| Hold seat | দুইজন একসাথে request করলে? | Race condition |
| Payment | Response হারিয়ে গেলে? | Payment success, কিন্তু app failure দেখায় |
| Confirm booking | একই request আবার এলে? | Duplicate booking/side effect |
| Cancel | Ticket ইতোমধ্যে ব্যবহার হয়েছে? | Invalid cancellation |

প্রতিটি operation-এর জন্য এই pattern ব্যবহার করো:

`Before → During → After → Retry → Concurrent → Failure`

**Payment example:**

- **Before:** Booking expire হয়ে গেছে কি?
- **During:** Payment processing-এর সময় server crash করলে?
- **After:** Payment success, কিন্তু booking confirmation fail করলে?
- **Retry:** একই webhook আবার এলে?
- **Concurrent:** দুটি payment event একসাথে এলে?
- **Failure:** Payment provider timeout দিলে?

### Step 3: Business Invariant নির্ধারণ করো

**Invariant** হলো এমন একটি condition, যা প্রতিটি valid system state-এ সত্য থাকতে হবে।

উদাহরণ:

১. একই seat-এর overlapping journey segment-এ conflicting active booking থাকা যাবে না।  
২. Confirmed booking-কে applicable payment policy পূরণ করতে হবে।  
৩. একটি booking-এর একটি canonical booking identity থাকতে হবে।  
৪. Business rule অনুযায়ী refundable amount-এর বেশি refund করা যাবে না।

কীভাবে enforce করবে, সেটি ঠিক করার আগে invariant লিখে নাও।

## ৪. Edge Case থেকে Database Design

এই decision process অনুসরণ করো:

১. Edge case identify করো।  
২. Business rule বা invariant লেখো।  
৩. Rule কোথায় enforce করতে হবে নির্ধারণ করো।  
৪. Protection implement করো।  
৫. Normal, edge, concurrent এবং failure scenario test করো।

### Rule কোথায় enforce করবে?

**Database mechanisms**
- `PRIMARY KEY`
- `FOREIGN KEY`
- `UNIQUE`
- `NOT NULL`
- `CHECK`
- প্রয়োজন অনুযায়ী Exclusion Constraint
- Transaction এবং উপযুক্ত locking strategy

**Application ও Workflow mechanisms**
- Authorization
- Business validation
- State-transition validation
- Retry handling
- Payment reconciliation
- Recovery ও refund workflow

সব business rule শুধু সাধারণ database constraint দিয়ে enforce করা যায় না। Production correctness-এর জন্য Database Constraint, Transaction Logic এবং Application Workflow একসাথে লাগতে পারে।

## ৫. Practical Example: Train Seat Booking

### Scenario

- Route: Dhaka → Jashore
- Seat: A1
- Passenger A এবং Passenger B
- দুজন প্রায় একই সময়ে A1 reserve করতে চায়।

### শুধু Availability Check কেন যথেষ্ট নয়?

একটি সম্ভাব্য কিন্তু অপর্যাপ্ত query:

```sql
SELECT *
FROM seat_bookings
WHERE seat_id = 1
  AND status IN ('HELD', 'CONFIRMED');
```

এরপর application availability check করে booking insert করে।

**সমস্যা:** দুটি transaction-ই অন্যটির reservation তৈরির আগে seat available দেখতে পারে। এতে Race Condition হতে পারে।

### Better Design Direction

১. Transaction শুরু করো।  
২. উপযুক্ত locking অথবা atomic reservation strategy ব্যবহার করো।  
৩. Protected operation-এর ভেতরে availability আবার validate করো।  
৪. Hold অথবা allocation তৈরি করো।  
৫. Transaction commit করো।  
৬. Conflict হলে পরিষ্কার response অথবা retry policy follow করো।

### Journey Overlap-এর গুরুত্বপূর্ণ বিষয়

শুধু `(seat_id, journey_id)`-এর উপর unique constraint দিলেই সব double-booking scenario আটকানো যাবে না।

উদাহরণ: Dhaka → Jashore এবং Dhaka → Khulna-এর journey segment overlap করতে পারে। তাই শুধু duplicate journey ID নয়, **overlapping seat occupancy** protect করতে হবে।

সম্ভাব্য approach:

- Seat occupancy segment level-এ model করা।
- Data model ও enforcement rules উপযুক্ত হলে PostgreSQL Range এবং Exclusion Constraint ব্যবহার করা।
- Transactional allocation logic-এর সাথে উপযুক্ত constraint ব্যবহার করা।

Hold expiry এবং concurrent request-ও handle করতে হবে।

## ৬. Edge Case Category: Design Review Checklist

- [ ] **Data validity:** NULL, empty string, invalid enum, negative amount, invalid date।
- [ ] **Uniqueness:** Duplicate email, duplicate booking, repeated external transaction ID।
- [ ] **Relationships:** Parent delete, orphan records, missing optional/mandatory relationship।
- [ ] **Lifecycle:** Expired hold, cancelled booking, completed transaction edit করা।
- [ ] **Concurrency:** Double booking, lost update, simultaneous cancellation।
- [ ] **Retries:** Duplicate API request, duplicate payment webhook।
- [ ] **Failure:** Server crash, timeout, database unavailable, partial workflow completion।
- [ ] **Security:** Unauthorized modification, অন্য user-এর data access।
- [ ] **Scale:** Large dataset, slow query, hot rows, lock contention।
- [ ] **Time:** Timezone difference, midnight crossing, expiry boundary, প্রাসঙ্গিক ক্ষেত্রে daylight saving।

এটি brainstorming checklist। প্রতিটি project-এ সব category সমান গুরুত্বপূর্ণ নয়।

## ৭. প্রতিটি Edge Case Document করো

তোমার project-এর `README.md`-তে এই template ব্যবহার করতে পারো।

```markdown
### Edge Case: Double Booking

**Scenario:**
Two passengers attempt to book the same seat
at the same time.

**Business Rule:**
A seat cannot have conflicting active
reservations for overlapping journeys.

**Risk:**
Two passengers receive the same seat.

**Database Design:**
Define seat allocation and reservation
constraints.

**Concurrency Strategy:**
Use a transaction with an appropriate
locking or atomic reservation mechanism.

**Recovery:**
One request succeeds; the conflicting
request receives a conflict response.

**Test:**
Run concurrent booking requests and verify
that only one valid allocation exists.
```

## ৮. Practice Exercise: Hold Expire হওয়ার পর Payment Success

**Problem:** একটি seat ১০ মিনিটের জন্য HOLD করা হয়েছে। Passenger payment শুরু করেছে। Hold expire হয়ে গেল, আর প্রায় একই সময়ে payment-success webhook এলো।

### এটি Edge Case কেন?

Payment state এবং seat-allocation state পরস্পরের সাথে সম্পর্কিত, কিন্তু এক নয়। Payment success হলেই seat এখনও available আছে, তা নিশ্চিত নয়।

### Design Considerations

১. Duplicate webhook handle করার জন্য payment provider-এর event ID সংরক্ষণ ও unique করো।  
২. Payment state transition validate করো।  
৩. Seat অন্য passenger-কে assign হয়ে গেছে কি না যাচাই করো।  
৪. Late payment success-এর জন্য business policy define করো।  
৫. Seat আর available না থাকলে নির্ধারিত refund অথবা reconciliation workflow ব্যবহার করো।  
৬. একই event বারবার process হলেও যেন duplicate financial effect না হয়।

**এই দুটি assumption এড়িয়ে চলো:**

- “Webhook এসেছে, তাই সবসময় booking confirm করব।”
- “Hold expire হয়েছে, তাই successful payment সবসময় ignore করব।”

সঠিক behavior নির্ভর করবে business policy এবং বর্তমান seat-allocation/payment state-এর উপর।

## ৯. General Edge Case Documentation Template

```markdown
### Edge Case: [Name]

**Scenario:**
[What happened?]

**Business Rule / Invariant:**
[What must remain true?]

**Risk:**
[What incorrect result could occur?]

**Database Protection:**
[PK / FK / UNIQUE / CHECK / exclusion constraint / transaction]

**Application or Workflow Protection:**
[Validation / authorization / state transition / retry / recovery]

**Expected Behavior:**
[What should the system do?]

**Recovery:**
[How is the failure resolved?]

**Test:**
[How will you prove the behavior?]
```

## ১০. Recommended Learning Workflow

Train Ticket Booking project-এ প্রতিটি entity অথবা workflow-এর জন্য এইভাবে কাজ করো:

১. **Entity identify:** Train, Trip, Seat, Booking, Payment, Passenger।  
২. **Attributes:** কী data সংরক্ষণ করতে হবে নির্ধারণ করো।  
৩. **Constraints:** কোন invalid state আটকাতে হবে নির্ধারণ করো।  
৪. **Relationships:** Cardinality এবং optional/mandatory participation নির্ধারণ করো।  
৫. **Lifecycle:** Valid status transition নির্ধারণ করো।  
৬. **Edge cases:** Failure, retry, concurrency, deletion এবং time boundary review করো।  
৭. **Implement:** PostgreSQL schema এবং transaction logic তৈরি করো।  
৮. **Test:** Normal, boundary, concurrent এবং failure scenario test করো।

### Final Principles

- কল্পনা করা প্রতিটি edge case-এর জন্য আলাদা table তৈরি করা শুরু করবে না।
- Business rule, invariant এবং state transition দিয়ে শুরু করো।
- Database নির্ভরযোগ্যভাবে enforce করতে পারে এমন rule-এর জন্য constraint ব্যবহার করো।
- Concurrent operation-এর জন্য transaction ও concurrency control ব্যবহার করো।
- প্রয়োজন অনুযায়ী retryable operation-গুলো idempotent করো।
- Partial failure-এর জন্য recovery path define করো।
- শুধু happy path নয়, invariant test করো।

---

**Learning Goal:** Edge case identify করা থেকে শুরু করে business rule, ERD, schema, constraints, transaction এবং test পর্যন্ত সম্পূর্ণ design workflow অনুশীলন করা।
