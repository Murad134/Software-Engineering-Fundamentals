# 1. Database Design

Database design is the process of organizing application data into tables, defining relationships between entities, selecting appropriate data types, and enforcing business rules through constraints.

For a Train Ticket Booking System, database design is particularly important because multiple passengers may attempt to reserve the same seat at the same time. The database must maintain data consistency even when payment notifications arrive late, booking requests are retried, or background workers process expired reservations.

This design uses **PostgreSQL** as the primary transactional database.

The main objectives are:

- Maintain accurate passenger, train, trip, and seat information.
- Prevent double booking of seats.
- Support temporary seat reservations with a 10-minute payment deadline.
- Track payment attempts, webhook events, ticket issuance, and refunds.
- Preserve historical booking and payment information.
- Maintain data integrity through foreign keys, unique constraints, and transactions.
- Support reliable asynchronous processing through the Transactional Outbox Pattern.

## 1.1 Understanding the Requirements

Before creating database tables, we must understand the business problem.

A database schema should be derived from the requirements rather than created by guessing which tables might be needed.

### 1.1.1 Understanding the Problem

Suppose a passenger wants to travel from Dhaka to Jashore on Train 725 and reserve four seats together: `A1`, `A2`, `A3`, and `A4`.

The system must perform several operations:

1. Identify the passenger making the booking.
2. Find trains and scheduled trips that match the requested route and date.
3. Check whether the requested seats are available on the selected trip.
4. Reserve all four seats together.
5. Create a booking with a payment deadline of 10 minutes.
6. Initiate payment through a supported payment gateway.
7. Verify the payment result before confirming the booking.
8. Release the seats if the booking expires without a valid payment.
9. Prevent another passenger from reserving the same seats concurrently.
10. Generate a ticket after the booking is successfully confirmed.
11. Support cancellation and refund processing.
12. Handle duplicate requests, duplicate webhooks, delayed notifications, and failed background jobs.

These requirements determine the entities, attributes, relationships, constraints, and transaction boundaries of the database.

### 1.1.2 Functional Requirements

Functional requirements describe what the system must do.

| Requirement | Database Responsibility |
|---|---|
| Passenger registration | Store passenger accounts in `users`. |
| Train management | Store train information in `trains`. |
| Station management | Store reusable railway stations in `stations`. |
| Trip scheduling | Store individual journeys in `trips`. |
| Route management | Store ordered intermediate stops in `trip_stops`. |
| Seat availability | Maintain trip-specific seats in `trip_seats`. |
| Booking creation | Store reservations in `bookings`. |
| Multiple seat selection | Associate selected seats with a booking through `booking_seats`. |
| Payment processing | Track payment attempts in `payments`. |
| Webhook processing | Track gateway notifications in `payment_events`. |
| Ticket generation | Store issued tickets in `tickets`. |
| Refund processing | Track refund attempts in `refunds`. |
| Event publishing | Store pending events in `outbox_events`. |

### 1.1.3 Non-Functional Requirements

Non-functional requirements describe how reliably and efficiently the system should operate.

| Requirement | Database Design Approach |
|---|---|
| Consistency | Use transactions, constraints, and row-level locking. |
| Concurrency safety | Lock and validate the relevant seat rows before allocation. |
| Reliability | Use durable payment records and transactional outbox events. |
| Idempotency | Use unique idempotency keys and gateway event identifiers. |
| Performance | Index frequently filtered and joined columns. |
| Auditability | Preserve booking, payment, and refund records. |
| Scalability | Keep entities focused and optimize queries based on measured workloads. |

**Key principle:** Database design must protect business invariants, not merely store application data.

## 1.2 Identifying Business Rules

Business rules define the conditions that must remain true throughout the system's lifecycle.

| Business Rule | Database Design Implication |
|---|---|
| A user can make multiple bookings. | `bookings.user_id` references `users.id`. |
| A train can operate multiple trips. | `trips.train_id` references `trains.id`. |
| A trip can contain multiple seats. | `trip_seats.trip_id` references `trips.id`. |
| The same seat number can exist on different trips. | Use `UNIQUE (trip_id, seat_number)`. |
| A booking can contain multiple seats. | Use the junction table `booking_seats`. |
| A seat cannot be allocated to two active bookings simultaneously. | Use transactional allocation and authoritative seat ownership. |
| A booking has a payment deadline. | Store `expires_at` in `bookings`. |
| One booking can have multiple payment attempts. | Use `payments.booking_id` as a foreign key. |
| A webhook event must not be processed twice. | Enforce uniqueness on the gateway event identifier. |
| A ticket belongs to a booking. | `tickets.booking_id` references `bookings.id`. |
| A ticket can be issued only after confirmation. | Validate the booking status within the ticket issuance workflow. |
| A refund cannot exceed the refundable amount. | Enforce financial validation within transactional refund processing. |
| Repeated booking requests should not create duplicate bookings. | Use a scoped idempotency key and a unique constraint. |

Some rules can be expressed directly through database constraints. Others require transactions and application-level workflows because they depend on the current state of several records.

## 1.3 Understanding the Core Booking Scenario

Consider a booking request for four seats.

Assume each seat costs BDT 800.

| Item | Value |
|---|---:|
| Passenger | U101 |
| Trip | TR101 |
| Selected seats | A1, A2, A3, A4 |
| Number of seats | 4 |
| Price per seat | BDT 800 |
| Total booking amount | BDT 3,200 |
| Payment deadline | 10 minutes |

The booking initially has the status `PENDING_PAYMENT`, while the selected seats are temporarily held.

The system must then handle two possible outcomes:

**Successful payment**

1. Verify the payment result.
2. Check that the booking remains eligible for confirmation.
3. Verify that the booking still owns the required seats.
4. Confirm the booking.
5. Mark the seats as `BOOKED`.
6. Issue the ticket.
7. Publish any required notification events.

**Expired booking**

1. Verify that the booking is still eligible for expiration.
2. Mark it as `EXPIRED`.
3. Release the seats owned by that booking.
4. Preserve the booking and payment history.

The database design must support both workflows without losing historical records or allocating the same seat twice.

# 2. Identifying Entities

An entity represents a distinct business object for which the application needs to store information.

Before defining columns, we identify the entities required by the booking workflow.

## 2.1 Entity Identification

| Entity | Responsibility |
|---|---|
| `users` | Passenger account information. |
| `stations` | Reusable railway station information. |
| `trains` | Stable information about railway trains. |
| `trips` | Individual scheduled journeys. |
| `trip_stops` | Ordered stations and their arrival/departure times for a trip. |
| `trip_seats` | Seat inventory and current seat allocation for a trip. |
| `bookings` | Passenger reservations and booking lifecycle. |
| `booking_seats` | Selected seats and their historical fare snapshots. |
| `payments` | Payment attempts and their outcomes. |
| `payment_events` | Incoming payment gateway events and processing status. |
| `tickets` | Issued travel tickets. |
| `refunds` | Refund attempts and outcomes. |
| `outbox_events` | Events awaiting reliable publication after a transaction commits. |

Each table has a specific responsibility. This makes the schema easier to understand, maintain, test, and extend.

## 2.2 Why Do We Need Both `trains` and `trips`?

A train and a trip represent different business concepts.

For example:

- Train: Train 725, Sundarban Express.
- Trip 1: Train 725 departing on October 27, 2026.
- Trip 2: Train 725 departing on October 28, 2026.

The train's identity remains the same, but its scheduled journeys occur at different times.

Therefore:

- `trains` stores relatively stable train information.
- `trips` stores individual scheduled journeys.
- `trip_seats` stores the inventory for each journey.

If we stored all journey dates and seat availability directly in `trains`, the table would mix stable train information with trip-specific data.

Separating these entities avoids unnecessary duplication and makes trip-level seat allocation possible.

## 2.3 Why Do We Need Both `stations` and `trip_stops`?

A station is a reusable railway location, such as Dhaka or Jashore.

A trip stop represents a particular station's position and schedule within a specific journey.

For example, a trip may visit:

| Trip | Sequence | Station |
|---|---:|---|
| TR101 | 1 | Dhaka |
| TR101 | 2 | Biman Bandar |
| TR101 | 3 | Ishwardi |
| TR101 | 4 | Jashore |

The `stations` table stores each station once, while `trip_stops` stores its position for each trip.

This structure supports intermediate stops, stop ordering, and trip-specific arrival/departure times.

## 2.4 Why Do We Need `trip_seats`?

A physical seat such as `A1` can be booked on different trips.

Its availability on one trip must not affect its availability on another trip.

For example:

| Trip | Seat | Status |
|---|---|---|
| TR101 | A1 | BOOKED |
| TR102 | A1 | AVAILABLE |

Therefore, the logical identity of a bookable seat is:

`(trip_id, seat_number)`

A unique constraint on these columns prevents duplicate seat definitions within the same trip.

```sql
UNIQUE (trip_id, seat_number)
```

The `trip_seats` table also acts as the authoritative source for the seat's current allocation state.

## 2.5 Why Do We Need Both `bookings` and `booking_seats`?

A booking represents the overall reservation. A booking-seat association represents one selected seat within that reservation.

For example, booking `B101` may contain four seats.

`bookings`

| id | user_id | status |
|---|---|---|
| B101 | U101 | PENDING_PAYMENT |

`booking_seats`

| booking_id | trip_seat_id | fare |
|---|---|---:|
| B101 | TS101 | 800.00 |
| B101 | TS102 | 800.00 |
| B101 | TS103 | 800.00 |
| B101 | TS104 | 800.00 |

This design lets the system store one booking with multiple selected seats.

It also keeps booking-level information separate from seat-level information.

## 2.6 Why Do We Need Both `payments` and `payment_events`?

A payment is a financial attempt. A payment event is a notification from the payment gateway about an event related to that attempt.

For example:

- A passenger initiates a payment.
- The gateway returns a pending result.
- A webhook reports payment success.
- The same webhook is delivered again.

The `payments` table stores the financial attempt and its current status. The `payment_events` table records incoming webhook events and their processing state.

A unique gateway event identifier helps prevent the same event from being applied repeatedly.

## 2.7 Why Do We Need `outbox_events`?

Suppose the database successfully confirms a booking, but the application crashes before publishing a ticket-generation event.

Without a reliable event-publishing mechanism, the booking could remain confirmed without triggering ticket generation.

The Transactional Outbox Pattern addresses this problem.

The booking confirmation and its outbox event are inserted in the same database transaction. A background worker later publishes the event and records its publication status.

This improves reliability, although downstream consumers must still be idempotent because an event can be published more than once.

# 3. Database Normalization and Denormalization

Normalization organizes data to reduce unnecessary duplication and prevent insertion, update, and deletion anomalies.

For a transactional system such as train booking, we should start with a normalized relational schema and introduce intentional duplication only when the business requirement justifies it.

## 3.1 First Normal Form (1NF)

**Rule:** Each column should store a single logical value, and repeating groups should be represented as separate rows.

Consider an unnormalized design:

| booking_id | user_id | seats |
|---|---|---|
| B101 | U101 | A1, A2, A3, A4 |

Storing multiple seat identifiers in one column makes it difficult to validate individual seats, join seat records, or enforce seat-level constraints.

A normalized design separates the booking from its selected seats.

`bookings`

| id | user_id | status |
|---|---|---|
| B101 | U101 | PENDING_PAYMENT |

`booking_seats`

| booking_id | trip_seat_id |
|---|---|
| B101 | TS101 |
| B101 | TS102 |
| B101 | TS103 |
| B101 | TS104 |

Each row in `booking_seats` represents one booking-seat association.

## 3.2 Second Normal Form (2NF)

**Rule:** The table must satisfy 1NF, and every non-key attribute must depend on the entire candidate key rather than only part of a composite key.

Consider:

`booking_seats(booking_id, trip_seat_id, train_name)`

Suppose the primary key is `(booking_id, trip_seat_id)`.

If `train_name` depends on the train associated with the trip, storing it repeatedly in every booking-seat row creates unnecessary duplication.

Instead:

- Store train information in `trains`.
- Store journey information in `trips`.
- Store booking-seat associations in `booking_seats`.

In the proposed design, `booking_seats` uses `(booking_id, trip_seat_id)` as its composite primary key and stores the fare snapshot applicable to that particular seat association.

## 3.3 Third Normal Form (3NF)

**Rule:** The table must satisfy 2NF, and non-key attributes should not depend transitively on other non-key attributes.

Consider:

| trip_id | train_id | train_name |
|---|---|---|
| TR101 | T101 | Sundarban Express |

If `train_name` depends on `train_id`, storing the name in every trip creates duplication.

Instead:

`trains`

| id | train_name |
|---|---|
| T101 | Sundarban Express |

`trips`

| id | train_id |
|---|---|
| TR101 | T101 |

The foreign key `trips.train_id` connects the trip to its train.

This avoids inconsistencies when train information changes.

## 3.4 Why Should We Store the Fare in Both `trip_seats` and `booking_seats`?

These columns represent different business meanings.

- `trip_seats.fare`: The current fare configured for a seat on a particular trip.
- `booking_seats.fare`: A snapshot of the fare accepted when the booking was created.

Suppose seat `A1` costs BDT 800 when a passenger books it. Later, the operator changes the fare to BDT 900.

The existing booking should still use the accepted fare of BDT 800.

Therefore, storing the fare in `booking_seats` is intentional historical duplication, not an accidental normalization error.

## 3.5 When Should We Use Denormalization?

Denormalization intentionally duplicates or precomputes data to improve read performance.

Potential examples include:

- Cached counts of available seats.
- Precomputed trip-search results.
- Reporting tables containing daily booking totals.

However, the authoritative seat inventory must remain consistent with the booking system.

For this project:

1. Use normalized PostgreSQL tables for transactional data.
2. Add indexes for frequently executed queries.
3. Introduce caching or read models only when measurements justify them.
4. Never treat an independently updated availability cache as the final authority for seat allocation.

# 4. Defining Attributes

Attributes describe the properties of an entity.

For each attribute, determine:

1. What information does it represent?
2. Which data type should store it?
3. Can it be `NULL`?
4. Does it need a unique constraint?
5. Does it reference another entity?
6. Does it require a default value or validation constraint?

The following schema uses PostgreSQL-oriented data types. UUID generation, enum definitions, defaults, and additional constraints must be specified in the actual SQL migrations.

## 4.1 `users`

**Purpose:** Stores passenger account information.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `name` | VARCHAR(100) | Required |
| `email` | VARCHAR(255) | Unique, required |
| `created_at` | TIMESTAMPTZ | Required, defaults to the current time |

**Design note:** Password fields are omitted from this example. If the application manages passwords directly, it should store a secure password hash, never a plaintext password. If an external identity provider handles authentication, store the appropriate unique provider identifier instead.

## 4.2 `stations`

**Purpose:** Stores reusable railway station information.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `code` | VARCHAR(20) | Unique station code |
| `name` | VARCHAR(150) | Required station name |

A station should be represented once and referenced by foreign keys wherever needed.

## 4.3 `trains`

**Purpose:** Stores relatively stable train information.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `train_number` | VARCHAR(30) | Unique train number |
| `train_name` | VARCHAR(150) | Required |

Train-specific information should not be repeated in every booking or seat record.

## 4.4 `trips`

**Purpose:** Stores individual scheduled journeys.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `train_id` | UUID | Foreign key to `trains.id` |
| `departure_station_id` | UUID | Foreign key to `stations.id` |
| `arrival_station_id` | UUID | Foreign key to `stations.id` |
| `departure_time` | TIMESTAMPTZ | Required |
| `arrival_time` | TIMESTAMPTZ | Required |
| `status` | VARCHAR(30) | Scheduled, cancelled, completed, etc. |

**Important constraints:**

- Departure and arrival stations should not be identical unless explicitly allowed.
- Arrival time should be later than departure time.
- The trip's status should use a defined set of permitted values.

Example:

```sql
CHECK (arrival_time > departure_time)
```

This constraint assumes that each trip is represented by one overall departure and arrival timestamp.

## 4.5 `trip_stops`

**Purpose:** Stores the ordered stations visited during a trip.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `trip_id` | UUID | Part of composite primary key; foreign key |
| `station_id` | UUID | Foreign key to `stations.id` |
| `stop_sequence` | INTEGER | Part of composite primary key |
| `arrival_time` | TIMESTAMPTZ | Nullable for the initial stop |
| `departure_time` | TIMESTAMPTZ | Nullable for the final stop |

Composite primary key:

`PRIMARY KEY (trip_id, stop_sequence)`

An optional unique constraint on `(trip_id, station_id)` can prevent a station from appearing more than once on the same trip, if that matches the railway's business rules.

## 4.6 `trip_seats`

**Purpose:** Stores seat inventory and current allocation state for each trip.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `trip_id` | UUID | Foreign key to `trips.id` |
| `seat_number` | VARCHAR(20) | Required |
| `fare` | NUMERIC(12,2) | Non-negative fare |
| `status` | VARCHAR(30) | `AVAILABLE`, `HELD`, `BOOKED`, `BLOCKED` |
| `booking_id` | UUID | Nullable foreign key to `bookings.id` |
| `hold_expires_at` | TIMESTAMPTZ | Nullable hold deadline |

Required uniqueness constraint:

`UNIQUE (trip_id, seat_number)`

Possible consistency rules include:

- `AVAILABLE`: No current booking owns the seat.
- `HELD`: A current booking temporarily owns the seat.
- `BOOKED`: A confirmed booking owns the seat.
- `BLOCKED`: The operator has made the seat unavailable.

The exact rules should be reflected in database constraints and transactional updates.

## 4.7 `bookings`

**Purpose:** Stores the overall passenger reservation and its lifecycle.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `user_id` | UUID | Foreign key to `users.id` |
| `trip_id` | UUID | Foreign key to `trips.id` |
| `status` | VARCHAR(30) | Booking lifecycle status |
| `total_amount` | NUMERIC(12,2) | Non-negative total |
| `expires_at` | TIMESTAMPTZ | Payment deadline |
| `idempotency_key` | VARCHAR(100) | Identifies a retried booking request |
| `created_at` | TIMESTAMPTZ | Creation timestamp |
| `updated_at` | TIMESTAMPTZ | Last update timestamp |

A suitable unique constraint on `(user_id, idempotency_key)` can prevent the same user from creating duplicate bookings using the same idempotency key.

If idempotency keys can be omitted, PostgreSQL's handling of `NULL` in unique constraints must be considered. Prefer requiring a key for requests that need idempotency or defining the intended uniqueness semantics explicitly.

## 4.8 `booking_seats`

**Purpose:** Connects a booking with its selected seats and preserves the accepted fare.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `booking_id` | UUID | Foreign key and part of composite primary key |
| `trip_seat_id` | UUID | Foreign key and part of composite primary key |
| `fare` | NUMERIC(12,2) | Fare snapshot at booking time |

Composite primary key:

`PRIMARY KEY (booking_id, trip_seat_id)`

Do not make `trip_seat_id` unique in this historical association table if expired or cancelled bookings must retain their previous seat associations.

Instead, current seat ownership is controlled through `trip_seats.booking_id`, seat status, row locking, and transactional validation.

## 4.9 `payments`

**Purpose:** Stores payment attempts and their financial outcomes.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `booking_id` | UUID | Foreign key to `bookings.id` |
| `gateway_transaction_id` | VARCHAR(150) | Unique when provided |
| `idempotency_key` | VARCHAR(100) | Prevents duplicate payment-attempt creation |
| `amount` | NUMERIC(12,2) | Non-negative amount |
| `currency` | CHAR(3) | Currency code, e.g. `BDT` |
| `status` | VARCHAR(30) | Payment lifecycle status |
| `created_at` | TIMESTAMPTZ | Creation timestamp |
| `updated_at` | TIMESTAMPTZ | Last update timestamp |

One booking may have multiple payment attempts.

A production implementation should scope idempotency keys appropriately and enforce uniqueness using a constraint that matches that scope.

It must also prevent duplicate collection and reconcile multiple successful payment attempts before deciding whether to capture, reject, or refund excess funds.

## 4.10 `payment_events`

**Purpose:** Stores payment gateway webhook events and their processing status.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `gateway_event_id` | VARCHAR(200) | Unique gateway event identifier |
| `payment_id` | UUID | Foreign key to `payments.id` |
| `event_type` | VARCHAR(100) | Event category |
| `processing_status` | VARCHAR(30) | `RECEIVED`, `PROCESSED`, `FAILED` |
| `received_at` | TIMESTAMPTZ | Receipt timestamp |
| `processed_at` | TIMESTAMPTZ | Nullable processing timestamp |

The unique gateway event identifier prevents the same gateway event from creating multiple independent processing records.

A production system should verify the webhook signature and provider reference before applying financial changes.

## 4.11 `tickets`

**Purpose:** Stores issued travel tickets.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `booking_id` | UUID | Foreign key to `bookings.id` |
| `ticket_number` | VARCHAR(100) | Unique ticket number |
| `status` | VARCHAR(30) | `ISSUED`, `USED`, `CANCELLED` |
| `issued_at` | TIMESTAMPTZ | Ticket issue timestamp |

For this design, one ticket record represents one booking's ticket document.

A unique constraint on `tickets.booking_id` enforces at most one ticket record per booking.

Ticket issuance must verify that the booking is confirmed. This rule generally belongs in a transactional workflow; a foreign key alone cannot enforce it.

If the business requires one separate ticket per passenger or seat, the ticket schema should instead associate each ticket with the relevant booking-seat or passenger record.

## 4.12 `refunds`

**Purpose:** Tracks refund attempts and their outcomes.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `payment_id` | UUID | Foreign key to `payments.id` |
| `gateway_refund_id` | VARCHAR(150) | Unique when provided |
| `amount` | NUMERIC(12,2) | Positive refund amount |
| `status` | VARCHAR(30) | `PENDING`, `SUCCEEDED`, `FAILED` |
| `created_at` | TIMESTAMPTZ | Creation timestamp |

Refund processing should verify the refundable amount, prevent duplicate refund operations, and reconcile gateway outcomes.

A simple positive-amount constraint can be expressed as:

```sql
CHECK (amount > 0)
```

The total successful refunds must not exceed the amount eligible for refund.

## 4.13 `outbox_events`

**Purpose:** Stores events that must be published after a database transaction commits.

| Attribute | Data Type | Constraint / Purpose |
|---|---|---|
| `id` | UUID | Primary key |
| `event_type` | VARCHAR(100) | Event category |
| `aggregate_id` | UUID | Identifier of the related business entity |
| `payload` | JSONB | Event data |
| `created_at` | TIMESTAMPTZ | Creation timestamp |
| `published_at` | TIMESTAMPTZ | Nullable publication timestamp |

The outbox event should be inserted in the same transaction as the business operation that creates it.

A background worker can then publish pending events and update their publication state.

In a production implementation, consider adding retry count, next-attempt time, lease information, and error details.

**Design note:** `aggregate_id` is a generic identifier, not automatically a foreign key to `bookings.id`. If events can belong to different entity types, store an aggregate type as well, or use a more explicit schema.

# 5. Defining Relationships

A relationship describes how records in one table are associated with records in another table.

## 5.1 Relationship Types

### One-to-One (1:1)

One record is associated with at most one record in another table.

Example: One booking has at most one ticket in this design.

This can be enforced using a unique constraint on `tickets.booking_id`.

### One-to-Many (1:N)

One record can be associated with multiple records in another table.

Example: One user can make many bookings.

This is implemented through a foreign key in the many-side table:

`bookings.user_id → users.id`

### Many-to-Many (M:N)

Multiple records on either side can be associated with multiple records on the other side.

Example: A booking can contain multiple trip seats, and a trip seat can appear in historical booking associations over time.

This relationship is represented using the junction table `booking_seats`.

## 5.2 Relationships in the Train Booking System

| Relationship | Type | Implementation |
|---|---|---|
| User → Bookings | 1:N | `bookings.user_id` |
| Train → Trips | 1:N | `trips.train_id` |
| Station → Departure Trips | 1:N | `trips.departure_station_id` |
| Station → Arrival Trips | 1:N | `trips.arrival_station_id` |
| Trip → Trip Stops | 1:N | `trip_stops.trip_id` |
| Station → Trip Stops | 1:N | `trip_stops.station_id` |
| Trip → Trip Seats | 1:N | `trip_seats.trip_id` |
| Trip → Bookings | 1:N | `bookings.trip_id` |
| Booking → Booking Seats | 1:N | `booking_seats.booking_id` |
| Trip Seat → Booking Seat History | 1:N over time | `booking_seats.trip_seat_id` |
| Booking → Payments | 1:N | `payments.booking_id` |
| Payment → Payment Events | 1:N | `payment_events.payment_id` |
| Booking → Ticket | 1:0..1 | Unique `tickets.booking_id` |
| Payment → Refunds | 1:N | `refunds.payment_id` |

## 5.3 Why Do We Need a Junction Table?

Suppose booking `B101` contains seats `A1`, `A2`, `A3`, and `A4`.

The booking should be stored once, while each selected seat should have its own association row.

`bookings`

| id | user_id | status |
|---|---|---|
| B101 | U101 | PENDING_PAYMENT |

`booking_seats`

| booking_id | trip_seat_id | fare |
|---|---|---:|
| B101 | TS101 | 800.00 |
| B101 | TS102 | 800.00 |
| B101 | TS103 | 800.00 |
| B101 | TS104 | 800.00 |

The total is BDT 3,200.

There are four booking-seat associations, but only one booking.

This design allows the system to preserve seat-level history without duplicating the overall booking information.

# 6. Status Management

The status of a booking, seat, payment, and ticket must be managed separately because each represents a different lifecycle.

A payment may succeed while the booking remains ineligible for confirmation. A ticket may be issued only after confirmation, and a refund may still be pending after cancellation.

## 6.1 Booking Status

| Status | Meaning |
|---|---|
| `PENDING_PAYMENT` | Booking created; payment has not been verified successfully. |
| `CONFIRMED` | Booking has been confirmed after validating payment and reservation eligibility. |
| `EXPIRED` | Payment deadline passed and the reservation expired. |
| `FAILED` | Booking process failed according to the defined policy. |
| `CANCELLED` | Booking has been cancelled. |
| `REFUND_PENDING` | Refund processing is ongoing. |
| `REFUNDED` | Refund has been completed. |

The allowed transitions must be explicitly defined. For example, an expired booking should not be automatically confirmed merely because a late webhook reports successful payment.

## 6.2 Seat Status

| Status | Meaning |
|---|---|
| `AVAILABLE` | Seat is available for reservation. |
| `HELD` | Seat is temporarily held for a booking. |
| `BOOKED` | Seat is allocated to a confirmed booking. |
| `BLOCKED` | Seat has been disabled by the operator or administrator. |

The seat status and current `booking_id` must remain consistent.

For example:

- `AVAILABLE`: `booking_id` and `hold_expires_at` should be `NULL`.
- `HELD`: `booking_id` identifies the owning booking and `hold_expires_at` identifies the deadline.
- `BOOKED`: `booking_id` identifies the confirmed booking.
- `BLOCKED`: the seat must not be allocated to a new booking.

These invariants can be implemented through suitable check constraints and transactional updates.

## 6.3 Payment Status

| Status | Meaning |
|---|---|
| `PENDING` | Payment initiated or awaiting the final result. |
| `SUCCEEDED` | Gateway has confirmed successful payment. |
| `FAILED` | Payment failed. |
| `CANCELLED` | Payment attempt was cancelled. |
| `REFUND_PENDING` | Refund processing is ongoing. |
| `REFUNDED` | Refund has completed. |

A payment status should reflect verified gateway information, not merely the result of a browser redirect.

## 6.4 Ticket Status

| Status | Meaning |
|---|---|
| `NOT_ISSUED` | Ticket has not yet been issued. |
| `ISSUED` | Ticket has been issued. |
| `USED` | Ticket has been used for the journey. |
| `CANCELLED` | Ticket has been cancelled. |

`NOT_ISSUED` may be represented as an application state rather than a stored ticket status, because a ticket row may not exist before issuance.

## 6.5 Status Flow Diagram

```mermaid
flowchart TD
    A["Seat AVAILABLE"] --> B["Create booking and hold seats"]
    B --> C["Booking PENDING_PAYMENT"]
    C --> D{"Verified payment and valid reservation?"}

    D -->|Yes| E["Booking CONFIRMED"]
    E --> F["Seat BOOKED"]
    F --> G["Ticket ISSUED"]
    G --> H["Ticket USED"]

    D -->|No, deadline expired| I["Booking EXPIRED"]
    I --> J["Release seats owned by booking"]
    J --> A

    E --> K["Cancellation requested"]
    K --> L["Apply cancellation policy"]
    L --> M["Refund PENDING"]
    M --> N["Refund SUCCEEDED or FAILED"]
```

**Important:** Payment success alone does not guarantee booking confirmation. The backend must validate the booking's current status, reservation eligibility, expiry policy, and seat ownership before committing the transition.

# 7. Data Integrity and Constraints

Data integrity means that stored data remains valid and consistent with the application's business rules.

Constraints help the database reject invalid data even if a bug exists in the application.

## 7.1 Primary Keys

A primary key uniquely identifies each record.

Example:

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);
```

The `id` identifies a user, while the unique email constraint prevents duplicate email values.

## 7.2 Foreign Keys

A foreign key ensures that a referenced record exists.

Example:

```sql
ALTER TABLE bookings
ADD CONSTRAINT fk_bookings_user
FOREIGN KEY (user_id)
REFERENCES users(id);
```

This prevents a booking from referencing a nonexistent user.

Foreign-key delete behavior should be chosen carefully. Financial and booking history should generally be retained rather than deleted through cascading operations.

## 7.3 Unique Constraints

Unique constraints prevent duplicate values or duplicate combinations of values.

Examples:

```sql
UNIQUE (trip_id, seat_number)
```

This prevents duplicate seat definitions for the same trip.

```sql
UNIQUE (trip_id, stop_sequence)
```

This prevents two stops from occupying the same sequence number on one trip.

```sql
UNIQUE (gateway_event_id)
```

This prevents the same gateway event identifier from being recorded as multiple independent events.

Unique constraints should represent real business invariants, not merely convenient indexing choices.

## 7.4 Check Constraints

Check constraints enforce conditions on column values or combinations of columns within a row.

Examples:

```sql
CHECK (fare >= 0)
```

```sql
CHECK (total_amount >= 0)
```

```sql
CHECK (arrival_time > departure_time)
```

Check constraints cannot, by themselves, enforce rules that depend on arbitrary queries across multiple rows, such as total seat capacity or the total amount refunded across several refund records.

Those rules require transactional logic, additional schema design, or other appropriate database mechanisms.

## 7.5 Indexes

Indexes improve query performance by reducing the amount of data PostgreSQL must scan.

Potential indexes include:

| Table | Index | Purpose |
|---|---|---|
| `trips` | `(departure_station_id, arrival_station_id, departure_time)` | Supports common trip-search filters. |
| `trip_stops` | `(trip_id, stop_sequence)` | Supports ordered stop retrieval; also enforced by the composite primary key. |
| `trip_seats` | `(trip_id, status)` | Helps filter seats by trip and status. |
| `bookings` | `(user_id, created_at)` | Supports passenger booking history. |
| `bookings` | `(status, expires_at)` | Helps identify bookings eligible for expiration. |
| `booking_seats` | `(trip_seat_id)` | Helps retrieve historical associations for a seat. |
| `payments` | `(booking_id, created_at)` | Supports payment history for a booking. |
| `payment_events` | `(processing_status, received_at)` | Helps identify webhook events awaiting processing. |
| `outbox_events` | `(published_at, created_at)` | Helps workers find unpublished events. |

The primary key and unique constraints already create supporting indexes in PostgreSQL. Avoid creating redundant indexes without a measured need.

The best index design depends on actual query patterns, selectivity, table size, and query plans.

# 8. Transactions and Concurrency Control

A transaction groups related database operations into one logical unit of work.

In PostgreSQL, a transaction can commit all its changes or roll them back if an operation fails.

The ACID properties are:

- **Atomicity:** All operations in the transaction succeed together or are rolled back.
- **Consistency:** Constraints and business invariants remain valid.
- **Isolation:** Concurrent transactions are controlled according to the chosen isolation level.
- **Durability:** Committed changes survive according to the database's durability guarantees.

## 8.1 Why Are Transactions Necessary?

Suppose a passenger selects four seats.

The system needs to:

1. Validate that all requested seats belong to the selected trip.
2. Lock or otherwise safely claim those seats.
3. Confirm that all seats are available.
4. Create the booking.
5. Create the booking-seat associations.
6. Update the current seat allocation.
7. Commit the changes.

If one of these operations fails, the transaction should roll back the entire reservation attempt.

Otherwise, the database could contain a booking with only some of the selected seats allocated.

## 8.2 Preventing Double Booking

Suppose two passengers attempt to reserve seat `A1` at nearly the same time.

Without concurrency control, both requests might read `AVAILABLE` before either request updates the seat.

A correct implementation must serialize or otherwise safely coordinate the competing allocations.

One approach is to lock the relevant seat rows using `SELECT ... FOR UPDATE` inside a transaction.

Conceptually:

```sql
BEGIN;

SELECT id, status, booking_id
FROM trip_seats
WHERE trip_id = $1
  AND seat_number = ANY($2)
ORDER BY id
FOR UPDATE;

-- Validate that every requested seat is available.
-- Create the booking and booking-seat associations.
-- Update all selected seats to HELD and assign the booking.

COMMIT;
```

This is illustrative pseudocode, not a complete production query. The implementation must verify that every requested seat exists, belongs to the intended trip, and remains eligible for allocation.

Competing transactions attempting to lock the same rows must wait or fail according to the selected transaction strategy. After obtaining the locks, the application must validate the current state before making changes.

If any requested seat is unavailable, roll back the transaction rather than partially reserving the seats.

## 8.3 The Ten-Minute Hold

A booking may hold seats temporarily while the passenger completes payment.

The system stores:

- Booking status in `bookings.status`.
- Booking deadline in `bookings.expires_at`.
- Current seat owner in `trip_seats.booking_id`.
- Current seat status in `trip_seats.status`.
- Seat hold deadline in `trip_seats.hold_expires_at`.

The booking and seat hold must be created in the same transaction.

A background worker can periodically identify expired bookings, but it must recheck the current booking status and seat ownership before releasing seats.

An expiration worker must never release seats belonging to a different booking.

## 8.4 Handling Late Payment Webhooks

Consider this sequence:

1. A booking holds seat `A1`.
2. The payment deadline expires.
3. The expiration worker releases `A1`.
4. Another passenger reserves `A1`.
5. A delayed webhook reports that the original payment succeeded.

The original booking must not automatically be confirmed.

The payment handler must verify the booking's current status, the applicable expiry policy, and whether the booking still owns the required seats.

If the original booking is no longer eligible for confirmation, the system must follow a defined compensation policy, such as initiating a refund or placing the payment into reconciliation.

This decision must be handled safely within the relevant transactional workflow.

## 8.5 Why Is a Unique Constraint Not Enough?

A unique constraint such as:

`UNIQUE (trip_id, seat_number)`

prevents duplicate seat definitions. It does not prevent two bookings from competing for the same existing seat.

Similarly, a unique constraint on `(booking_id, trip_seat_id)` prevents duplicate seat associations within a booking but does not, by itself, prevent two active bookings from claiming the same seat.

Therefore, the system needs both:

- Structural constraints to protect data integrity.
- Transactional allocation logic to protect current seat ownership.

## 8.6 Idempotency

Idempotency means that repeating the same logical request does not produce duplicate business effects.

For example, a passenger's booking request may be retried because the network times out after the server commits the booking.

The client should submit an idempotency key, and the server should use a suitable unique constraint to identify repeated requests.

The same principle applies to payment creation, webhook processing, ticket issuance, and refund operations.

A retry must return or reconcile the existing operation rather than blindly creating another financial or booking record.

# 9. ER Diagram

The following Entity Relationship Diagram includes the main entities, their important attributes, primary keys, foreign keys, and relationships.

The diagram is intended to document the logical schema. Exact nullability, check constraints, composite uniqueness, and transaction-level rules must also be implemented in the database.

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : creates
    TRAINS ||--o{ TRIPS : operates

    STATIONS ||--o{ TRIPS : departure
    STATIONS ||--o{ TRIPS : arrival

    TRIPS ||--o{ TRIP_STOPS : contains
    STATIONS ||--o{ TRIP_STOPS : visited_at

    TRIPS ||--o{ TRIP_SEATS : contains
    TRIPS ||--o{ BOOKINGS : receives

    BOOKINGS ||--o{ BOOKING_SEATS : includes
    TRIP_SEATS ||--o{ BOOKING_SEATS : history

    BOOKINGS ||--o{ PAYMENTS : has
    PAYMENTS ||--o{ PAYMENT_EVENTS : receives
    BOOKINGS ||--o| TICKETS : issues
    PAYMENTS ||--o{ REFUNDS : may_have

    USERS {
        uuid id PK
        varchar name
        varchar email UK
        timestamptz created_at
    }

    TRAINS {
        uuid id PK
        varchar train_number UK
        varchar train_name
    }

    STATIONS {
        uuid id PK
        varchar code UK
        varchar name
    }

    TRIPS {
        uuid id PK
        uuid train_id FK
        uuid departure_station_id FK
        uuid arrival_station_id FK
        timestamptz departure_time
        timestamptz arrival_time
        varchar status
    }

    TRIP_STOPS {
        uuid trip_id PK, FK
        integer stop_sequence PK
        uuid station_id FK
        timestamptz arrival_time
        timestamptz departure_time
    }

    TRIP_SEATS {
        uuid id PK
        uuid trip_id FK
        varchar seat_number
        decimal fare
        varchar status
        uuid booking_id FK
        timestamptz hold_expires_at
    }

    BOOKINGS {
        uuid id PK
        uuid user_id FK
        uuid trip_id FK
        varchar status
        decimal total_amount
        timestamptz expires_at
        varchar idempotency_key
        timestamptz created_at
        timestamptz updated_at
    }

    BOOKING_SEATS {
        uuid booking_id PK, FK
        uuid trip_seat_id PK, FK
        decimal fare
    }

    PAYMENTS {
        uuid id PK
        uuid booking_id FK
        varchar gateway_transaction_id UK
        varchar idempotency_key
        decimal amount
        char currency
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

    PAYMENT_EVENTS {
        uuid id PK
        varchar gateway_event_id UK
        uuid payment_id FK
        varchar event_type
        varchar processing_status
        timestamptz received_at
        timestamptz processed_at
    }

    TICKETS {
        uuid id PK
        uuid booking_id FK, UK
        varchar ticket_number UK
        varchar status
        timestamptz issued_at
    }

    REFUNDS {
        uuid id PK
        uuid payment_id FK
        varchar gateway_refund_id UK
        decimal amount
        varchar status
        timestamptz created_at
    }

    OUTBOX_EVENTS {
        uuid id PK
        varchar event_type
        uuid aggregate_id
        jsonb payload
        timestamptz created_at
        timestamptz published_at
    }
```

## 9.1 Understanding the Diagram

- A user can create multiple bookings.
- A train can operate multiple scheduled trips.
- Each trip references its departure and arrival stations.
- A trip contains multiple stops and trip-specific seats.
- A booking can include multiple seats through `booking_seats`.
- A booking can have multiple payment attempts.
- A payment can receive multiple gateway events and have multiple refund records.
- A booking can have at most one ticket under the current design.
- Outbox events represent reliable asynchronous work, but their `aggregate_id` is not necessarily a direct foreign key to a booking.

**Important schema detail:** `trip_seats.booking_id` represents current seat ownership, while `booking_seats` preserves historical associations. The two must be updated consistently. Releasing a seat clears its current owner without deleting the historical booking-seat records.

# 10. Key Database Design Decisions

| Decision | Reason |
|---|---|
| Separate `trains` from `trips` | Train identity and scheduled journeys have different lifecycles. |
| Separate `stations` from `trip_stops` | Reuse station records and preserve trip-specific stop order. |
| Use `trip_seats` | Track seat availability independently for every trip. |
| Use `booking_seats` | Represent multi-seat bookings and preserve accepted fares. |
| Use PostgreSQL transactions | Keep booking creation and seat allocation atomic. |
| Lock seats during allocation | Prevent concurrent requests from claiming the same seat. |
| Store payment attempts separately | Preserve retries and financial outcomes. |
| Store webhook events separately | Track event processing and prevent duplicate effects. |
| Use idempotency keys | Prevent duplicate business operations caused by retries. |
| Use the Transactional Outbox Pattern | Reliably publish events after database transactions commit. |
| Preserve booking and payment history | Support auditing, reconciliation, and customer support. |
| Add indexes based on query patterns | Improve performance without unnecessary indexing overhead. |

## Final Principle

A reliable Train Ticket Booking System requires more than a collection of related tables.

The schema must represent the business entities correctly, while constraints, transactions, concurrency control, idempotency, and asynchronous processing preserve the system's critical invariants.

The most important invariant is that **a trip seat must never be allocated to two active bookings simultaneously**. The database schema and booking workflow must work together to enforce that rule, even when multiple requests, payment callbacks, and expiration workers execute concurrently.