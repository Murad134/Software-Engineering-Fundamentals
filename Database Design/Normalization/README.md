# Database Normalization — Step-by-Step Learning Guide

**Project:** Train Ticket Booking System  
**Database:** PostgreSQL  
**Level:** Beginner to Intermediate  
**Learning Approach:** Concept → Sample Data → Table Transformation → SQL Implementation → Practice

---

# why need 

- Database Normalization reduces unnecessary data redundancy by organizing data into well-structured tables.
- It prevents insertion, update, and deletion anomalies.
- It helps maintain data consistency and integrity.
- It makes the database easier to maintain and modify.
- It organizes data based on relationships and functional dependencies

# Part 1: English Version

## 1. Learning Objectives

By completing this guide, you will be able to:

- Understand Unnormalized Form (UNF), 1NF, 2NF, and 3NF.
- Identify candidate keys, primary keys, and functional dependencies.
- Understand partial and transitive dependencies.
- Identify update, insert, and delete anomalies.
- Normalize relations using functional dependencies.
- Understand lossless decomposition and dependency preservation.
- Implement normalized schemas using PostgreSQL.
- Evaluate when denormalization is justified.

---

## 2. Business Scenario

We are designing a simplified **Train Ticket Booking System**.

### Business Rules

1. A passenger can create multiple bookings.
2. Each booking is associated with one train and one travel date.
3. Each booking can contain multiple seats.
4. Each seat is uniquely identified within a booking in our initial learning model.
5. Each ticket has a charged fare.
6. Passenger and train information should be maintained independently.

**Sample data is illustrative and does not represent live railway data.**

---

# 3. Stage 0 — Unnormalized Form (UNF)

## 3.1 Initial Table

Suppose we initially store all booking information in a single table.

### Table: `Booking_UNF`

| BookingID | Passenger | TrainInfo | Seats |
|---|---|---|---|
| B101 | Rahim, 01710000001 | 725, Sundarban Express, Dhaka-Jashore | A1, A2 |
| B102 | Karim, 01710000002 | 725, Sundarban Express, Dhaka-Jashore | A3 |

## 3.2 Problems

- Multiple values exist within a single field.
- Passenger and train information are grouped together.
- Seat-level queries and updates are difficult.
- Repeated information increases inconsistency risks.
- Database constraints are difficult to enforce properly.

## 3.3 Learning Task

Identify the entities and attributes hidden in the initial table.

Expected entities:

- Passenger
- Train
- Booking
- Ticket / Seat Allocation

**Key concept:** UNF is our conceptual starting point, not a standardized mandatory schema.

---

# 4. Stage 1 — First Normal Form (1NF)

## 4.1 Definition

A relation is in First Normal Form (1NF) when:

- Every attribute contains a single value according to its defined domain.
- Repeating groups are eliminated.
- Each row can be uniquely identified.

Atomicity depends on the intended data model.

## 4.2 Transformation: UNF → 1NF

We will create one row for each seat within a booking.

### Table: `BookingDetails`

| BookingID | PassengerName | Phone | TrainNo | TrainName | Origin | Destination | TravelDate | SeatNo | Fare |
|---|---|---|---|---|---|---|---|---|---:|
| B101 | Rahim | 01710000001 | 725 | Sundarban Express | Dhaka | Jashore | 2026-10-25 | A1 | 500 |
| B101 | Rahim | 01710000001 | 725 | Sundarban Express | Dhaka | Jashore | 2026-10-25 | A2 | 500 |
| B102 | Karim | 01710000002 | 725 | Sundarban Express | Dhaka | Jashore | 2026-10-25 | A3 | 500 |

### Assumptions

- One booking has one passenger.
- One booking is associated with one train and travel date.
- A seat cannot appear more than once in the same booking.
- Fare represents the charged fare for that seat.

## 4.3 Primary Key

For this learning model:

`PRIMARY KEY (BookingID, SeatNo)`

This is a composite candidate key, assuming no alternative candidate key exists.

Examples:

- `(B101, A1)`
- `(B101, A2)`
- `(B102, A3)`

Each pair uniquely identifies one row.

## 4.4 Comparison: UNF vs 1NF

| Concern | UNF | 1NF |
|---|---|---|
| Seat values | Multiple values in one field | One seat per row |
| Attributes | Grouped information | Separate attributes |
| Row identification | Unclear | Composite key |
| Seat-level query | Difficult | Straightforward |

## 4.5 Limitations of 1NF

1NF does not eliminate repeated passenger or train information.

For example, passenger information is repeated for every seat in the same booking.

### Checkpoint

1. Why is BookingID alone not a primary key?
2. Why do we need a composite key?
3. What redundancy remains after 1NF?

---

# 5. Stage 2 — Functional Dependencies (FD)

## 5.1 Definition

A functional dependency:

`X → Y`

means that X uniquely determines Y under the applicable business rules.

In other words, the same X value cannot be associated with different Y values within the relation.

## 5.2 Functional Dependencies in Our Model

Assume:

- Each booking has one passenger.
- Each booking has one train and travel date.
- Each TrainNo identifies one train definition and fixed route.
- Each booking contains at most one occurrence of a given SeatNo.

Functional dependencies:

`BookingID → PassengerID`

`BookingID → TrainNo`

`BookingID → TravelDate`

`PassengerID → PassengerName, Phone`

`TrainNo → TrainName, Origin, Destination`

`(BookingID, SeatNo) → Fare`

These dependencies describe our simplified business rules.

## 5.3 Important Terminology

**Superkey:** An attribute set that uniquely identifies every row.

**Candidate Key:** A minimal superkey.

**Primary Key:** The candidate key selected as the primary identifier.

**Prime Attribute:** An attribute that belongs to at least one candidate key.

**Non-prime Attribute:** An attribute that does not belong to any candidate key.

## 5.4 Functional Dependency vs Sample Data

A functional dependency cannot be proven simply by observing a few sample rows.

For example:

`PassengerName → PassengerID`

This is not a valid assumption because different passengers may have the same name.

Functional dependencies must be derived from business rules.

---

# 6. Stage 3 — Second Normal Form (2NF)

## 6.1 Definition

A relation is in Second Normal Form (2NF) if:

1. It is in 1NF.
2. Every non-prime attribute is fully functionally dependent on every candidate key.

2NF eliminates partial dependencies.

## 6.2 What Is Partial Dependency?

A partial dependency occurs when a non-prime attribute depends on a proper subset of a candidate key.

Our candidate key:

`(BookingID, SeatNo)`

However:

`BookingID → PassengerName, Phone, TrainNo, TravelDate`

Passenger and booking information depends only on BookingID, not on the complete composite key.

Also:

`TrainNo → TrainName, Origin, Destination`

Therefore, train-related information is repeated unnecessarily.

## 6.3 Transformation: 1NF → 2NF

We decompose the original relation into two relations.

### Table 1: `Bookings_2NF`

| BookingID (PK) | PassengerID | PassengerName | Phone | TrainNo | TrainName | Origin | Destination | TravelDate |
|---|---|---|---|---|---|---|---|---|
| B101 | P01 | Rahim | 01710000001 | 725 | Sundarban Express | Dhaka | Jashore | 2026-10-25 |
| B102 | P02 | Karim | 01710000002 | 725 | Sundarban Express | Dhaka | Jashore | 2026-10-25 |

### Table 2: `BookingSeats`

| BookingID (PK, FK) | SeatNo (PK) | Fare |
|---|---|---:|
| B101 | A1 | 500 |
| B101 | A2 | 500 |
| B102 | A3 | 500 |

### Relationships

`Bookings 1 ─── N BookingSeats`

- `Bookings.BookingID`: Primary Key
- `BookingSeats.BookingID`: Foreign Key
- `BookingSeats.(BookingID, SeatNo)`: Composite Primary Key

## 6.4 Comparison: 1NF vs 2NF

| Concern | 1NF | 2NF |
|---|---|---|
| Booking information | Repeated per seat | Stored once per booking |
| Seat information | Same relation | Separate relation |
| Partial dependency | Present | Removed |
| Redundancy | Higher | Reduced |

## 6.5 What Remains?

`Bookings_2NF` still contains:

`BookingID → PassengerID → PassengerName, Phone`

`BookingID → TrainNo → TrainName, Origin, Destination`

Therefore, transitive dependencies may still exist.

**Important:** 2NF removes partial dependencies; it does not automatically remove all redundancy.

### Checkpoint

1. Why does PassengerName depend on BookingID rather than the complete composite key?
2. Why is Fare stored in BookingSeats?
3. Why is Bookings_2NF not necessarily in 3NF?

---

# 7. Stage 4 — Third Normal Form (3NF)

## 7.1 Definition

A relation is in Third Normal Form (3NF) if, for every non-trivial functional dependency:

`X → A`

at least one condition holds:

1. X is a superkey, or
2. A is a prime attribute.

In simple single-key examples, 3NF is commonly introduced by explaining how to eliminate transitive dependencies.

## 7.2 What Is Transitive Dependency?

Consider:

`BookingID → PassengerID`

`PassengerID → PassengerName, Phone`

Therefore:

`BookingID → PassengerName, Phone`

Similarly:

`BookingID → TrainNo`

`TrainNo → TrainName, Origin, Destination`

Therefore:

`BookingID → TrainName, Origin, Destination`

Passenger and train information can be determined through intermediate attributes.

## 7.3 Transformation: 2NF → 3NF

We separate the entities into four relations.

### Table 1: `Passengers`

| PassengerID (PK) | PassengerName | Phone |
|---|---|---|
| P01 | Rahim | 01710000001 |
| P02 | Karim | 01710000002 |

### Table 2: `Trains`

| TrainNo (PK) | TrainName | Origin | Destination |
|---|---|---|---|
| 725 | Sundarban Express | Dhaka | Jashore |

### Table 3: `Bookings`

| BookingID (PK) | PassengerID (FK) | TrainNo (FK) | TravelDate |
|---|---|---|---|
| B101 | P01 | 725 | 2026-10-25 |
| B102 | P02 | 725 | 2026-10-25 |

### Table 4: `BookingSeats`

| BookingID (PK, FK) | SeatNo (PK) | Fare |
|---|---|---:|
| B101 | A1 | 500 |
| B101 | A2 | 500 |
| B102 | A3 | 500 |

## 7.4 Relationships

- Passengers 1:N Bookings
- Trains 1:N Bookings
- Bookings 1:N BookingSeats

## 7.5 Comparison: 2NF vs 3NF

| Concern | 2NF | 3NF |
|---|---|---|
| Passenger details | Stored in Bookings | Stored in Passengers |
| Train details | Stored in Bookings | Stored in Trains |
| Transitive dependencies | May remain | Removed in this decomposition |
| Entity updates | Repeated updates may be needed | Centralized updates |
| Insert anomalies | Some may remain | Reduced |
| Delete anomalies | Some may remain | Reduced |

## 7.6 Functional Dependencies After Decomposition

`PassengerID → PassengerName, Phone`

`TrainNo → TrainName, Origin, Destination`

`BookingID → PassengerID, TrainNo, TravelDate`

`(BookingID, SeatNo) → Fare`

Under our assumptions, these relations are in 3NF and satisfy BCNF for the listed dependencies.

---

# 8. Decomposition Validation

Professional database design requires more than simply splitting tables.

## 8.1 Lossless Decomposition

A decomposition is lossless when joining the decomposed relations reconstructs the original relation without introducing spurious rows.

Our decomposition follows the relevant keys:

- Bookings joins Passengers through PassengerID.
- Bookings joins Trains through TrainNo.
- Bookings joins BookingSeats through BookingID.

Under the stated functional dependencies, the decomposition is lossless.

## 8.2 Dependency Preservation

A decomposition is dependency-preserving when the original functional dependencies can be enforced on the decomposed relations without requiring joins.

Our listed dependencies are preserved in the final design.

## 8.3 Validation Checklist

- [ ] Define the meaning of one row (grain).
- [ ] Identify candidate keys.
- [ ] Document functional dependencies.
- [ ] Select primary keys.
- [ ] Define foreign keys.
- [ ] Evaluate unique constraints.
- [ ] Validate lossless decomposition.
- [ ] Validate dependency preservation.

---

# 9. Update, Insert, and Delete Anomalies

## 9.1 Update Anomaly

In the original 1NF relation, the train name is repeated across multiple rows.

If the train name changes and only some rows are updated, inconsistent data may occur.

**Solution:** Maintain train information in one place using the Trains relation.

## 9.2 Insert Anomaly

Suppose a new train is introduced, but no passenger has booked it yet.

A booking-centered table may require unrelated booking information to insert the train.

**Solution:** Insert the train independently into Trains.

## 9.3 Delete Anomaly

Suppose B102 is the only booking associated with a particular train.

Deleting B102 from a combined table could accidentally remove the only stored train information.

**Solution:** Store train definitions independently of bookings.

## 9.4 Comparison

| Anomaly | Before Decomposition | After Decomposition |
|---|---|---|
| Update | Repeated data updates | Centralized entity updates |
| Insert | Unrelated attributes required | Independent insertion |
| Delete | Risk of losing unrelated data | Independent data retention |

Normalization reduces these anomalies but does not replace constraints, validation, or transaction management.

---

# 10. PostgreSQL Implementation

## 10.1 Create Tables

```sql
CREATE TABLE passengers (
    passenger_id VARCHAR(10) PRIMARY KEY,
    passenger_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20) NOT NULL UNIQUE
);

CREATE TABLE trains (
    train_no INT PRIMARY KEY,
    train_name VARCHAR(100) NOT NULL,
    origin VARCHAR(100) NOT NULL,
    destination VARCHAR(100) NOT NULL
);

CREATE TABLE bookings (
    booking_id VARCHAR(20) PRIMARY KEY,
    passenger_id VARCHAR(10) NOT NULL
        REFERENCES passengers(passenger_id),
    train_no INT NOT NULL
        REFERENCES trains(train_no),
    travel_date DATE NOT NULL
);

CREATE TABLE booking_seats (
    booking_id VARCHAR(20) NOT NULL
        REFERENCES bookings(booking_id),
    seat_no VARCHAR(10) NOT NULL,
    fare NUMERIC(10,2) NOT NULL
        CHECK (fare >= 0),
    PRIMARY KEY (booking_id, seat_no)
);
```

## 10.2 Insert Sample Data

```sql
INSERT INTO passengers VALUES
('P01', 'Rahim', '01710000001'),
('P02', 'Karim', '01710000002');

INSERT INTO trains VALUES
(725, 'Sundarban Express', 'Dhaka', 'Jashore');

INSERT INTO bookings VALUES
('B101', 'P01', 725, '2026-10-25'),
('B102', 'P02', 725, '2026-10-25');

INSERT INTO booking_seats VALUES
('B101', 'A1', 500),
('B101', 'A2', 500),
('B102', 'A3', 500);
```

## 10.3 Query Booking Details

```sql
SELECT
    b.booking_id,
    p.passenger_name,
    t.train_name,
    t.origin,
    t.destination,
    b.travel_date,
    bs.seat_no,
    bs.fare
FROM bookings b
JOIN passengers p
    ON p.passenger_id = b.passenger_id
JOIN trains t
    ON t.train_no = b.train_no
JOIN booking_seats bs
    ON bs.booking_id = b.booking_id
WHERE b.booking_id = 'B101';
```

Expected result:

| BookingID | Passenger | Train | Seat | Fare |
|---|---|---|---|---:|
| B101 | Rahim | Sundarban Express | A1 | 500 |
| B101 | Rahim | Sundarban Express | A2 | 500 |

---

# 11. When Is Denormalization Justified?

Denormalization intentionally introduces controlled redundancy or precomputed data to meet a specific requirement.

## 11.1 Common Use Cases

| Requirement | Strategy |
|---|---|
| Dashboard performance | Precomputed aggregates |
| Reporting | Materialized views |
| Historical ticket accuracy | Immutable ticket snapshots |
| Expensive read queries | Read models / projections |
| CQRS architecture | Dedicated read models |

## 11.2 Example: Ticket Snapshot

| TicketID | PassengerName | TrainName | SeatNo | ChargedFare |
|---|---|---|---|---:|
| T001 | Rahim | Sundarban Express | A1 | 500 |
| T002 | Rahim | Sundarban Express | A2 | 500 |

A ticket snapshot can preserve information displayed or charged when a ticket was issued.

This redundancy may be intentional for historical accuracy rather than query performance alone.

## 11.3 Denormalization Checklist

Before denormalizing:

1. Measure actual query bottlenecks.
2. Inspect query plans using EXPLAIN ANALYZE.
3. Evaluate indexes and query design first.
4. Identify the authoritative source of truth.
5. Define synchronization and recovery rules.
6. Measure read improvement and write overhead.

**Rule:** Normalize for correctness first. Denormalize only for a justified requirement.

---

# 12. Real-World Design Considerations

This is a simplified learning schema, not a complete railway production database.

A production system may require:

- Train
- TrainRun / TrainSchedule
- Stations
- Route segments and stopping sequences
- Seat inventory
- Booking holds and expiration
- Ticket issuance
- Payment attempts and transactions
- Refunds
- Booking and ticket status history

## Important Distinctions

### Train vs TrainRun

A train definition is not the same as a specific journey.

A TrainRun represents a particular operational journey.

### Booking vs Ticket

One booking can contain multiple ticket or seat allocations.

### Seat Uniqueness

Seat allocation must be enforced for the relevant TrainRun, not globally by SeatNo.

### Fare

Fare may depend on:

- Travel date
- Route segment
- Seat class
- Discount
- Fare rules

The charged fare may need to be preserved as a ticket snapshot.

### Concurrency

Preventing double booking requires:

- Appropriate database constraints
- Transaction design
- Concurrency control
- Booking hold expiration rules

---

# 13. Recommended Learning Workflow

Follow this sequence for every database design exercise:

1. Read the business requirements.
2. Identify entities and attributes.
3. Define the row meaning (grain).
4. Identify candidate keys.
5. Document functional dependencies.
6. Identify partial dependencies.
7. Decompose into 2NF.
8. Identify transitive dependencies.
9. Decompose into 3NF.
10. Validate lossless decomposition.
11. Validate dependency preservation.
12. Add constraints and implement SQL.
13. Test anomalies and edge cases.
14. Evaluate denormalization only when justified.

---

# 14. Practice Exercises

## Beginner

1. Why is BookingID alone not a candidate key in BookingDetails?
2. Why is PassengerName not a reliable identifier?
3. Which attributes violate the initial atomic-value requirement?
4. What is a composite key?

## Intermediate

5. Identify the partial dependencies.
6. Identify the transitive dependencies in Bookings_2NF.
7. Explain why Fare belongs in BookingSeats under our assumptions.
8. Demonstrate an update anomaly before decomposition.
9. Explain the difference between a candidate key and a primary key.

## Advanced

10. Design TrainRun and SeatInventory tables.
11. Prevent duplicate seat allocation for the same TrainRun.
12. Design a booking hold with expiration.
13. Explain historical fare snapshots versus current fare rules.
14. Propose a denormalized dashboard model and its consistency strategy.
15. Explain why 3NF and BCNF are not always equivalent.

---

# 15. Final Learning Summary

Remember:

1. **UNF → 1NF:** Eliminate repeating groups and establish atomic values.
2. **1NF → 2NF:** Eliminate partial dependencies.
3. **2NF → 3NF:** Resolve transitive dependencies through correct decomposition.
4. **Functional Dependencies:** Derive attribute relationships from business rules.
5. **Denormalization:** Introduce controlled redundancy only for justified requirements.

The core database design workflow:

**Business Rules → Grain → Functional Dependencies → Candidate Keys → Normalization → Constraints → SQL Implementation → Testing**

---

# Part 2: বাংলা সংস্করণ

## ১. শেখার লক্ষ্য

এই গাইড সম্পন্ন করার পর তুমি পারবে:

- UNF, 1NF, 2NF ও 3NF বুঝতে ও ব্যাখ্যা করতে।
- Candidate Key, Primary Key ও Functional Dependency শনাক্ত করতে।
- Partial ও Transitive Dependency আলাদা করতে।
- Update, Insert ও Delete Anomaly শনাক্ত করতে।
- Functional Dependency ব্যবহার করে Table Decomposition করতে।
- Lossless Decomposition ও Dependency Preservation বুঝতে।
- PostgreSQL দিয়ে Normalized Schema Implement করতে।
- কখন Denormalization যুক্তিযুক্ত তা নির্ধারণ করতে।

---

## ২. Business Scenario

আমরা একটি Simplified **Train Ticket Booking System** ডিজাইন করব।

### Business Rules

1. একজন Passenger একাধিক Booking করতে পারে।
2. প্রতিটি Booking একটি Train ও একটি Travel Date-এর সঙ্গে সম্পর্কিত।
3. একটি Booking-এ একাধিক Seat থাকতে পারে।
4. প্রাথমিক Learning Model-এ একটি Booking-এর মধ্যে Seat শনাক্ত করা হবে।
5. প্রতিটি Ticket-এর একটি Charged Fare থাকবে।
6. Final Design-এ Passenger ও Train-এর তথ্য আলাদাভাবে সংরক্ষণ করা হবে।

**Sample Data শিক্ষামূলক উদাহরণ; এটি বাস্তব Railway Data নয়।**

---

# ৩. Stage 0 — Unnormalized Form (UNF)


### 1NF (First Normal Form)
- প্রতিটি cell-এ একটাই value রাখতে হবে।
- একই cell-এ একাধিক value রাখা যাবে না।
- প্রতিটি row আলাদা হতে হবে।
### 2NF (Second Normal Form)
- আগে 1NF হতে হবে।
- কোনো column যেন Primary Key এর শুধু একটা অংশের ওপর depend না করে।
- সব column পুরো Primary Key-এর ওপর depend করতে হবে।
### 3NF (Third Normal Form)
- আগে 2NF হতে হবে।
- একটি সাধারণ column অন্য সাধারণ column-এর ওপর depend করতে পারবে না।
- Non-key column সরাসরি Primary Key-এর ওপর depend করবে।
## 1. First Normal Form (1NF) কী?

1NF হলো Database Normalization-এর প্রথম ধাপ। এখানে প্রতিটি Cell-এ শুধুমাত্র একটি Value রাখতে হয় এবং একই Cell-এ একাধিক Value রাখা যায় না।

এর মূল নিয়ম:

1. প্রতিটি Cell-এ একটি Value রাখতে হবে।
2. একই Column-এ একাধিক Value রাখা যাবে না।
3. প্রতিটি Row আলাদাভাবে Identify করা যেতে হবে।
4. Repeating Groups রাখা যাবে না।

**Example: E-commerce Marketplace**

ধরো, একজন Customer একসাথে একাধিক Product Order করেছে।

##### Before 1NF

**orders Table**

| order_id | customer_name | products |
|---|---|---|
| 101 | Murad | Laptop, Mouse |
| 102 | Rahim | Keyboard, Monitor |

এখানে `products` Column-এ একাধিক Product রাখা হয়েছে।

এটি 1NF-এর নিয়ম Follow করছে না।

##### After 1NF

প্রতিটি Product-এর জন্য আলাদা Row তৈরি করব।

**order_items Table**

| order_id | customer_name | product_name |
|---|---|---|
| 101 | Murad | Laptop |
| 101 | Murad | Mouse |
| 102 | Rahim | Keyboard |
| 102 | Rahim | Monitor |

এখন প্রতিটি Cell-এ একটি করে Value রয়েছে।

**Learning Point:** 1NF-এর মাধ্যমে একটি Cell-এ একাধিক Value রাখার সমস্যা দূর করা যায়।

---

## 2. Second Normal Form (2NF) কী?

2NF হলো Normalization-এর দ্বিতীয় ধাপ। এখানে প্রথমে 1NF-এর সব নিয়ম Follow করতে হবে। এরপর Partial Dependency দূর করতে হবে।

এর মূল নিয়ম:

1. Table অবশ্যই 1NF হতে হবে।
2. কোনো Column যেন Composite Primary Key-এর শুধু একটি অংশের ওপর Depend না করে।
3. প্রতিটি Non-key Column সম্পূর্ণ Primary Key-এর ওপর Depend করতে হবে।

**Partial Dependency কী?**

যখন কোনো Column Composite Primary Key-এর সম্পূর্ণ অংশের পরিবর্তে শুধু একটি অংশের ওপর Depend করে, তখন তাকে Partial Dependency বলে।

**Example: E-commerce Marketplace**

ধরো, একজন Customer একাধিক Product Order করতে পারে।

##### Before 2NF

**order_items Table**

Composite Primary Key: `(order_id, product_id)`

| order_id (PK) | product_id (PK) | customer_name | product_name | quantity |
|---|---|---|---|---|
| 101 | P01 | Murad | Laptop | 1 |
| 101 | P02 | Murad | Mouse | 2 |
| 102 | P01 | Rahim | Laptop | 1 |

এখানে:

- `customer_name` শুধু `order_id`-এর ওপর Depend করছে।
- `product_name` শুধু `product_id`-এর ওপর Depend করছে।
- কিন্তু Primary Key হলো `(order_id, product_id)`।

অর্থাৎ, এখানে Partial Dependency রয়েছে।

##### After 2NF

এখন Data-কে আলাদা Table-এ ভাগ করব।

**orders Table**

| order_id (PK) | customer_name |
|---|---|
| 101 | Murad |
| 102 | Rahim |

**products Table**

| product_id (PK) | product_name |
|---|---|
| P01 | Laptop |
| P02 | Mouse |

**order_items Table**

| order_id (PK, FK) | product_id (PK, FK) | quantity |
|---|---|---|
| 101 | P01 | 1 |
| 101 | P02 | 2 |
| 102 | P01 | 1 |

এখন Customer-এর তথ্য `orders` Table-এ এবং Product-এর তথ্য `products` Table-এ রাখা হয়েছে।

`order_items` Table-এ শুধু Order ও Product-এর সম্পর্ক এবং Quantity রাখা হয়েছে।

**Learning Point:** 2NF-এর মাধ্যমে Partial Dependency দূর করা যায় এবং অপ্রয়োজনীয় Data Repeat হওয়া কমানো যায়।

---

## 3. Third Normal Form (3NF) কী?

3NF হলো Normalization-এর তৃতীয় ধাপ। এখানে প্রথমে 2NF-এর সব নিয়ম Follow করতে হবে। এরপর Transitive Dependency দূর করতে হবে।

এর মূল নিয়ম:

1. Table অবশ্যই 2NF হতে হবে।
2. কোনো Non-key Column অন্য Non-key Column-এর ওপর Depend করতে পারবে না।
3. Non-key Column সরাসরি Primary Key-এর ওপর Depend করতে হবে।

**Transitive Dependency কী?**

যখন একটি Non-key Column অন্য একটি Non-key Column-এর ওপর Depend করে, তখন তাকে Transitive Dependency বলে।

**Example: E-commerce Marketplace**

ধরো, আমাদের Customer-এর Information সংরক্ষণ করতে হবে।

##### Before 3NF

**customers Table**

| customer_id (PK) | customer_name | city_id | city_name |
|---|---|---|---|
| C01 | Murad | CT01 | Dhaka |
| C02 | Rahim | CT02 | Khulna |
| C03 | Karim | CT01 | Dhaka |

এখানে:

- `customer_id` → `city_id`
- `city_id` → `city_name`

অর্থাৎ, `city_name` সরাসরি `customer_id`-এর ওপর Depend করছে না। এটি `city_id`-এর ওপর Depend করছে।

তাই এখানে Transitive Dependency রয়েছে।

##### After 3NF

এখন Customer এবং City-এর তথ্য আলাদা Table-এ রাখব।

**customers Table**

| customer_id (PK) | customer_name | city_id (FK) |
|---|---|---|
| C01 | Murad | CT01 |
| C02 | Rahim | CT02 |
| C03 | Karim | CT01 |

**cities Table**

| city_id (PK) | city_name |
|---|---|
| CT01 | Dhaka |
| CT02 | Khulna |

এখন City-এর তথ্য এক জায়গায় Store হচ্ছে।

যদি Dhaka-এর নাম Update করতে হয়, তাহলে শুধু `cities` Table Update করলেই হবে।

**Learning Point:** 3NF-এর মাধ্যমে Transitive Dependency দূর করা যায় এবং Data Update করা সহজ হয়।

---

## Quick Revision: 1NF vs 2NF vs 3NF

| Normal Form | কী করতে হবে? |
|---|---|
| 1NF | প্রতিটি Cell-এ একটি Value রাখতে হবে। |
| 2NF | Partial Dependency Remove করতে হবে। |
| 3NF | Transitive Dependency Remove করতে হবে। |

**সহজে মনে রাখার উপায়:**

- 1NF = One Cell, One Value
- 2NF = Depend on the Whole Key
- 3NF = Depend on Nothing But the Key

**Overall Learning Point:** Normalization-এর মাধ্যমে Database-এর Duplicate Data কমানো যায়, Update সহজ হয় এবং Data Consistency বজায় রাখা যায়।
---

# ৫. Stage 2 — Functional Dependencies (FD)

## ৫.১ সংজ্ঞা

Functional Dependency:

`X → Y`

অর্থ হলো, নির্ধারিত Business Rules অনুযায়ী X, Y-কে Uniqueভাবে নির্ধারণ করে।

অর্থাৎ, একই X Value-এর সঙ্গে ভিন্ন Y Value থাকতে পারবে না।

## ৫.২ আমাদের Model-এর Functional Dependencies

ধরে নিচ্ছি:

- প্রতিটি Booking-এ একজন Passenger রয়েছে।
- প্রতিটি Booking একটি Train ও Travel Date-এর জন্য।
- প্রতিটি TrainNo একটি Train Definition ও Fixed Route শনাক্ত করে।
- একই Booking-এ একটি SeatNo সর্বোচ্চ একবার থাকবে।

Functional Dependencies:

`BookingID → PassengerID`

`BookingID → TrainNo`

`BookingID → TravelDate`

`PassengerID → PassengerName, Phone`

`TrainNo → TrainName, Origin, Destination`

`(BookingID, SeatNo) → Fare`

এই Dependencies আমাদের Simplified Business Rules নির্দেশ করে।

## ৫.৩ গুরুত্বপূর্ণ Terminology

**Superkey:** যে Attribute Set একটি Row-কে Uniqueভাবে শনাক্ত করে।

**Candidate Key:** Minimal Superkey।

**Primary Key:** নির্বাচিত Candidate Key।

**Prime Attribute:** অন্তত একটি Candidate Key-এর অংশ।

**Non-prime Attribute:** কোনো Candidate Key-এর অংশ নয়।

## ৫.৪ Functional Dependency বনাম Sample Data

শুধু কয়েকটি Sample Row দেখে Functional Dependency প্রমাণ করা যায় না।

যেমন:

`PassengerName → PassengerID`

এটি নির্ভরযোগ্য Dependency নয়, কারণ একই নামের একাধিক Passenger থাকতে পারে।

Functional Dependency অবশ্যই Business Rules থেকে নির্ধারণ করতে হবে।

---

# ৬. Stage 3 — Second Normal Form (2NF)

## ৬.১ সংজ্ঞা

একটি Relation 2NF-এ থাকতে হলে:

1. Relation-টি 1NF-এ থাকতে হবে।
2. প্রতিটি Non-prime Attribute প্রতিটি Candidate Key-এর উপর Fully Functionally Dependent হতে হবে।

2NF-এর উদ্দেশ্য Partial Dependency দূর করা।

## ৬.২ Partial Dependency কী?

কোনো Non-prime Attribute যদি Candidate Key-এর Proper Subset-এর উপর নির্ভর করে, তাহলে সেটি Partial Dependency।

আমাদের Candidate Key:

`(BookingID, SeatNo)`

কিন্তু:

`BookingID → PassengerName, Phone, TrainNo, TravelDate`

Passenger ও Booking-এর তথ্য শুধু BookingID-এর উপর নির্ভর করছে, সম্পূর্ণ Composite Key-এর উপর নয়।

আবার:

`TrainNo → TrainName, Origin, Destination`

তাই Train-এর তথ্যও অপ্রয়োজনীয়ভাবে পুনরাবৃত্তি হচ্ছে।

## ৬.৩ Transformation: 1NF → 2NF

Original Relation-কে দুটি Relation-এ ভাগ করব।

### Table 1: `Bookings_2NF`

| BookingID (PK) | PassengerID | PassengerName | Phone | TrainNo | TrainName | Origin | Destination | TravelDate |
|---|---|---|---|---|---|---|---|---|
| B101 | P01 | Rahim | 01710000001 | 725 | Sundarban Express | Dhaka | Jashore | 2026-10-25 |
| B102 | P02 | Karim | 01710000002 | 725 | Sundarban Express | Dhaka | Jashore | 2026-10-25 |

### Table 2: `BookingSeats`

| BookingID (PK, FK) | SeatNo (PK) | Fare |
|---|---|---:|
| B101 | A1 | 500 |
| B101 | A2 | 500 |
| B102 | A3 | 500 |

### Relationship

`Bookings 1 ─── N BookingSeats`

- `Bookings.BookingID`: Primary Key
- `BookingSeats.BookingID`: Foreign Key
- `BookingSeats.(BookingID, SeatNo)`: Composite Primary Key

## ৬.৪ তুলনা: 1NF বনাম 2NF

| বিষয় | 1NF | 2NF |
|---|---|---|
| Booking Information | প্রতি Seat-এ পুনরাবৃত্তি | প্রতি Booking-এ একবার |
| Seat Information | একই Relation | আলাদা Relation |
| Partial Dependency | রয়েছে | দূর করা হয়েছে |
| Redundancy | বেশি | কম |

## ৬.৫ এখনো কী সমস্যা রয়েছে?

`Bookings_2NF`-এ এখনো রয়েছে:

`BookingID → PassengerID → PassengerName, Phone`

`BookingID → TrainNo → TrainName, Origin, Destination`

তাই Transitive Dependency থাকতে পারে।

**গুরুত্বপূর্ণ:** 2NF Partial Dependency দূর করে; সব Redundancy স্বয়ংক্রিয়ভাবে দূর করে না।

### Checkpoint

১. PassengerName কেন সম্পূর্ণ Composite Key-এর পরিবর্তে BookingID-এর উপর নির্ভর করছে?  
২. Fare কেন BookingSeats-এ রাখা হয়েছে?  
৩. Bookings_2NF কেন এখনো 3NF নাও হতে পারে?

---

# ৭. Stage 4 — Third Normal Form (3NF)

## ৭.১ সংজ্ঞা

একটি Relation 3NF-এ থাকতে হলে প্রতিটি Non-trivial Functional Dependency:

`X → A`

এর জন্য নিচের অন্তত একটি শর্ত পূরণ হতে হবে:

১. X একটি Superkey, অথবা  
২. A একটি Prime Attribute।

Single-key-এর সহজ উদাহরণে 3NF-কে Transitive Dependency দূর করার মাধ্যমে বোঝানো হয়।

## ৭.২ Transitive Dependency কী?

ধরা যাক:

`BookingID → PassengerID`

`PassengerID → PassengerName, Phone`

তাই:

`BookingID → PassengerName, Phone`

একইভাবে:

`BookingID → TrainNo`

`TrainNo → TrainName, Origin, Destination`

তাই:

`BookingID → TrainName, Origin, Destination`

এখানে Intermediate Attribute-এর মাধ্যমে Passenger ও Train-এর তথ্য নির্ধারিত হচ্ছে।

## ৭.৩ Transformation: 2NF → 3NF

এখন Entity অনুযায়ী চারটি Relation তৈরি করব।

### Table 1: `Passengers`

| PassengerID (PK) | PassengerName | Phone |
|---|---|---|
| P01 | Rahim | 01710000001 |
| P02 | Karim | 01710000002 |

### Table 2: `Trains`

| TrainNo (PK) | TrainName | Origin | Destination |
|---|---|---|---|
| 725 | Sundarban Express | Dhaka | Jashore |

### Table 3: `Bookings`

| BookingID (PK) | PassengerID (FK) | TrainNo (FK) | TravelDate |
|---|---|---|---|
| B101 | P01 | 725 | 2026-10-25 |
| B102 | P02 | 725 | 2026-10-25 |

### Table 4: `BookingSeats`

| BookingID (PK, FK) | SeatNo (PK) | Fare |
|---|---|---:|
| B101 | A1 | 500 |
| B101 | A2 | 500 |
| B102 | A3 | 500 |

## ৭.৪ Relationships

- Passengers 1:N Bookings
- Trains 1:N Bookings
- Bookings 1:N BookingSeats

## ৭.৫ তুলনা: 2NF বনাম 3NF

| বিষয় | 2NF | 3NF |
|---|---|---|
| Passenger তথ্য | Bookings-এ | Passengers-এ |
| Train তথ্য | Bookings-এ | Trains-এ |
| Transitive Dependency | থাকতে পারে | এই Decomposition-এ দূর |
| Entity Update | একাধিক Row Update প্রয়োজন হতে পারে | কেন্দ্রীয়ভাবে Update |
| Insert Anomaly | থাকতে পারে | কমে |
| Delete Anomaly | থাকতে পারে | কমে |

## ৭.৬ Decomposition-এর পর Functional Dependencies

`PassengerID → PassengerName, Phone`

`TrainNo → TrainName, Origin, Destination`

`BookingID → PassengerID, TrainNo, TravelDate`

`(BookingID, SeatNo) → Fare`

আমাদের Assumptions অনুযায়ী Relation-গুলো 3NF-এ রয়েছে এবং তালিকাভুক্ত Dependencies-এর জন্য BCNF-ও পূরণ করে।

---

# ৮. Decomposition Validation

Professional Database Design-এ শুধু Table ভাগ করলেই কাজ শেষ নয়।

## ৮.১ Lossless Decomposition

Decomposition Lossless হলে ভাগ করা Relation-গুলো Join করে Original Relation পুনরুদ্ধার করা যায়, কোনো Spurious Row তৈরি না করে।

আমাদের Decomposition:

- Bookings + Passengers → PassengerID
- Bookings + Trains → TrainNo
- Bookings + BookingSeats → BookingID

উল্লিখিত Functional Dependencies অনুযায়ী Decomposition-টি Lossless।

## ৮.২ Dependency Preservation

Dependency-preserving Decomposition হলে Original Functional Dependencies-গুলো Join ছাড়াই Decomposed Relation-এর মধ্যে Enforce করা যায়।

আমাদের তালিকাভুক্ত Dependencies Final Design-এ Preserved।

## ৮.৩ Validation Checklist

- [ ] Row Meaning বা Grain নির্ধারণ
- [ ] Candidate Key শনাক্ত
- [ ] Functional Dependencies লেখা
- [ ] Primary Key নির্বাচন
- [ ] Foreign Key নির্ধারণ
- [ ] Unique Constraint যাচাই
- [ ] Lossless Decomposition যাচাই
- [ ] Dependency Preservation যাচাই

---

# ৯. Update, Insert ও Delete Anomalies

## ৯.১ Update Anomaly

Original 1NF Relation-এ একই Train-এর নাম একাধিক Row-তে রয়েছে।

Train-এর নাম পরিবর্তন করার সময় শুধু কিছু Row Update করলে Inconsistent Data হতে পারে।

**সমাধান:** Trains Relation-এ Train-এর তথ্য এক জায়গায় Update করা।

## ৯.২ Insert Anomaly

ধরা যাক, নতুন একটি Train চালু হলো, কিন্তু এখনো কেউ Ticket বুক করেনি।

Booking-কেন্দ্রিক Table-এ Train Insert করতে গেলে অপ্রাসঙ্গিক Booking Information প্রয়োজন হতে পারে।

**সমাধান:** Trains Table-এ স্বাধীনভাবে Train Insert করা।

## ৯.৩ Delete Anomaly

ধরা যাক, B102 একটি Train-এর একমাত্র Booking।

B102 Delete করলে Combined Table থেকে Train-এর তথ্যও হারিয়ে যেতে পারে।

**সমাধান:** Booking এবং Train Definition আলাদাভাবে সংরক্ষণ করা।

## ৯.৪ তুলনা

| Anomaly | Decomposition-এর আগে | Decomposition-এর পরে |
|---|---|---|
| Update | Repeated Data Update | Centralized Entity Update |
| Insert | Unrelated Attribute প্রয়োজন | Independent Insert |
| Delete | প্রয়োজনীয় তথ্য হারানোর ঝুঁকি | Independent Data Retention |

Normalization Anomaly কমায়, কিন্তু Constraints, Validation ও Transaction Management-এর বিকল্প নয়।

---

# ১০. PostgreSQL Implementation

## ১০.১ Table তৈরি

```sql
CREATE TABLE passengers (
    passenger_id VARCHAR(10) PRIMARY KEY,
    passenger_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20) NOT NULL UNIQUE
);

CREATE TABLE trains (
    train_no INT PRIMARY KEY,
    train_name VARCHAR(100) NOT NULL,
    origin VARCHAR(100) NOT NULL,
    destination VARCHAR(100) NOT NULL
);

CREATE TABLE bookings (
    booking_id VARCHAR(20) PRIMARY KEY,
    passenger_id VARCHAR(10) NOT NULL
        REFERENCES passengers(passenger_id),
    train_no INT NOT NULL
        REFERENCES trains(train_no),
    travel_date DATE NOT NULL
);

CREATE TABLE booking_seats (
    booking_id VARCHAR(20) NOT NULL
        REFERENCES bookings(booking_id),
    seat_no VARCHAR(10) NOT NULL,
    fare NUMERIC(10,2) NOT NULL
        CHECK (fare >= 0),
    PRIMARY KEY (booking_id, seat_no)
);
```

## ১০.২ Sample Data Insert

```sql
INSERT INTO passengers VALUES
('P01', 'Rahim', '01710000001'),
('P02', 'Karim', '01710000002');

INSERT INTO trains VALUES
(725, 'Sundarban Express', 'Dhaka', 'Jashore');

INSERT INTO bookings VALUES
('B101', 'P01', 725, '2026-10-25'),
('B102', 'P02', 725, '2026-10-25');

INSERT INTO booking_seats VALUES
('B101', 'A1', 500),
('B101', 'A2', 500),
('B102', 'A3', 500);
```

## ১০.৩ Booking Details Query

```sql
SELECT
    b.booking_id,
    p.passenger_name,
    t.train_name,
    t.origin,
    t.destination,
    b.travel_date,
    bs.seat_no,
    bs.fare
FROM bookings b
JOIN passengers p
    ON p.passenger_id = b.passenger_id
JOIN trains t
    ON t.train_no = b.train_no
JOIN booking_seats bs
    ON bs.booking_id = b.booking_id
WHERE b.booking_id = 'B101';
```

Expected Result:

| BookingID | Passenger | Train | Seat | Fare |
|---|---|---|---|---:|
| B101 | Rahim | Sundarban Express | A1 | 500 |
| B101 | Rahim | Sundarban Express | A2 | 500 |

---

# ১১. কখন Denormalization যুক্তিযুক্ত?

Denormalization হলো নির্দিষ্ট Requirement পূরণের জন্য ইচ্ছাকৃতভাবে Controlled Redundancy বা Precomputed Data রাখা।

## ১১.১ সাধারণ ব্যবহার

| Requirement | Strategy |
|---|---|
| Dashboard Performance | Precomputed Aggregates |
| Reporting | Materialized Views |
| Historical Ticket Accuracy | Immutable Ticket Snapshots |
| Expensive Read Query | Read Models / Projections |
| CQRS Architecture | Dedicated Read Models |

## ১১.২ Example: Ticket Snapshot

| TicketID | PassengerName | TrainName | SeatNo | ChargedFare |
|---|---|---|---|---:|
| T001 | Rahim | Sundarban Express | A1 | 500 |
| T002 | Rahim | Sundarban Express | A2 | 500 |

Ticket Issue করার সময় প্রদর্শিত বা Charged তথ্য Snapshot হিসেবে সংরক্ষণ করা যেতে পারে।

এটি Historical Accuracy-এর জন্য ইচ্ছাকৃত Redundancy হতে পারে।

## ১১.৩ Denormalization Checklist

Denormalize করার আগে:

১. প্রকৃত Query Bottleneck Measure করো।  
২. EXPLAIN ANALYZE দিয়ে Query Plan দেখো।  
৩. প্রথমে Index ও Query Design যাচাই করো।  
৪. Authoritative Source of Truth নির্ধারণ করো।  
৫. Synchronization ও Recovery Rules নির্ধারণ করো।  
৬. Read Improvement ও Write Overhead Measure করো।

**Rule:** প্রথমে Correctness-এর জন্য Normalize করো। যুক্তিযুক্ত Requirement থাকলেই Denormalize করো।

---

# ১২. Real-World Database Design Considerations

এই Schema একটি Simplified Learning Model, পূর্ণাঙ্গ Railway Production Database নয়।

Production System-এ প্রয়োজন হতে পারে:

- Train
- TrainRun / TrainSchedule
- Stations
- Route Segments ও Stopping Sequences
- Seat Inventory
- Booking Holds ও Expiration
- Ticket Issuance
- Payment Attempts ও Transactions
- Refunds
- Booking ও Ticket Status History

## গুরুত্বপূর্ণ পার্থক্য

### Train বনাম TrainRun

Train Definition এবং নির্দিষ্ট Journey এক নয়।

TrainRun একটি নির্দিষ্ট Operational Journey নির্দেশ করে।

### Booking বনাম Ticket

একটি Booking-এ একাধিক Ticket বা Seat Allocation থাকতে পারে।

### Seat Uniqueness

Seat Allocation-কে TrainRun অনুযায়ী Enforce করতে হবে, শুধু SeatNo দিয়ে Global Uniqueness নয়।

### Fare

Fare নির্ভর করতে পারে:

- Travel Date
- Route Segment
- Seat Class
- Discount
- Fare Rules

Charged Fare Ticket Snapshot হিসেবে সংরক্ষণ করা লাগতে পারে।

### Concurrency

Double Booking প্রতিরোধ করতে প্রয়োজন:

- উপযুক্ত Database Constraints
- Transaction Design
- Concurrency Control
- Booking Hold Expiration Rules

---

# ১৩. Recommended Learning Workflow

প্রতিটি Database Design Exercise-এ এই Sequence অনুসরণ করো:

১. Business Requirements পড়ো।  
২. Entity ও Attribute শনাক্ত করো।  
৩. Row Meaning বা Grain নির্ধারণ করো।  
৪. Candidate Key শনাক্ত করো।  
৫. Functional Dependencies লেখো।  
৬. Partial Dependency শনাক্ত করো।  
৭. 2NF-এ Decompose করো।  
৮. Transitive Dependency শনাক্ত করো।  
৯. 3NF-এ Decompose করো।  
১০. Lossless Decomposition যাচাই করো।  
১১. Dependency Preservation যাচাই করো।  
১২. Constraints যোগ করে SQL Implement করো।  
১৩. Anomaly ও Edge Case Test করো।  
১৪. প্রয়োজন থাকলেই Denormalization Evaluate করো।

---

# ১৪. Practice Exercises

## Beginner

১. BookingDetails-এ BookingID একা Candidate Key নয় কেন?  
২. PassengerName নির্ভরযোগ্য Identifier নয় কেন?  
৩. Initial Atomic Value Requirement কোন Attributes ভঙ্গ করছে?  
৪. Composite Key কী?

## Intermediate

৫. Partial Dependencies শনাক্ত করো।  
৬. Bookings_2NF-এর Transitive Dependencies লেখো।  
৭. আমাদের Assumptions অনুযায়ী Fare কেন BookingSeats-এ রাখা হয়েছে?  
৮. Decomposition-এর আগে একটি Update Anomaly দেখাও।  
৯. Candidate Key ও Primary Key-এর পার্থক্য ব্যাখ্যা করো।

## Advanced

১০. TrainRun ও SeatInventory Table ডিজাইন করো।  
১১. একই TrainRun-এর Seat Duplicate Allocation প্রতিরোধ করো।  
১২. Expiration-সহ Booking Hold ডিজাইন করো।  
১৩. Historical Fare Snapshot ও Current Fare Rule-এর পার্থক্য ব্যাখ্যা করো।  
১৪. একটি Denormalized Dashboard Model ও তার Consistency Strategy প্রস্তাব করো।  
১৫. 3NF ও BCNF কেন সবসময় একই নয়, ব্যাখ্যা করো।

---

# ১৫. Final Learning Summary

এই পাঁচটি বিষয় মনে রাখবে:

১. **UNF → 1NF:** Repeating Groups দূর করে Atomic Value নিশ্চিত করো।  
২. **1NF → 2NF:** Partial Dependency দূর করো।  
৩. **2NF → 3NF:** সঠিক Decomposition-এর মাধ্যমে Transitive Dependency সমাধান করো।  
৪. **Functional Dependencies:** Business Rules থেকে Attribute Relationships নির্ধারণ করো।  
৫. **Denormalization:** যুক্তিযুক্ত Requirement থাকলেই Controlled Redundancy ব্যবহার করো।

Database Design-এর মূল Workflow:

**Business Rules → Grain → Functional Dependencies → Candidate Keys → Normalization → Constraints → SQL Implementation → Testing**