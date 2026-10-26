# Database Design Learning Guide — Real-World Problem Statements

**Topics:** Functional Requirements, Business Rules, Entities and Attributes, Relationships and Cardinality, Optional and Mandatory Relationships, Assumptions, and Edge Cases.

**Case Studies**
1. Train Ticket Booking System
2. WhatsApp-like Chat System
3. Mobile Banking System (MFS)

**Goal:** Learn how to translate real-world problem statements into a reliable database design.

---

# Part 1: English Version

# 1. Database Design Workflow

Follow these steps for every real-world database design problem:

1. Understand the problem statement.
2. Identify functional requirements.
3. Define business rules.
4. Identify entities and attributes.
5. Determine relationships and cardinality.
6. Identify optional and mandatory participation.
7. Document assumptions.
8. Identify edge cases.
9. Draw the ER diagram.
10. Validate the design and constraints.

## 1.1 Core Concepts

| Concept | Meaning |
|---|---|
| Functional Requirements | What the system must do. |
| Business Rules | Policies and conditions that govern system behavior. |
| Entity | A distinct real-world object or business concept being modeled. |
| Attribute | A property of an entity. |
| Relationship | An association between entities. |
| Cardinality | How many instances of one entity can be associated with another. |
| Participation | Whether participation in a relationship is optional or mandatory. |
| Assumptions | Decisions made when requirements are incomplete. |
| Edge Cases | Boundary or unusual scenarios that may break the design. |

---

# Case Study 1: Train Ticket Booking System

## 1.1 Problem Statement

Design a Train Ticket Booking System where:

- Passengers can register and log in.
- Passengers can search trains and scheduled journeys by route and date.
- Passengers can view available seats.
- Passengers can select seats and create bookings.
- Selected seats can be held for 10 minutes while payment is pending.
- A booking is confirmed after successful payment and final validation.
- Expired or cancelled bookings release seat allocations according to policy.
- Passengers can view booking history.
- A seat cannot have conflicting active allocations for overlapping journey segments.

## 1.2 Functional Requirements (FR)

| ID | Requirement |
|---|---|
| FR-01 | Register and authenticate users. |
| FR-02 | Search trains and scheduled journeys. |
| FR-03 | View seat availability. |
| FR-04 | Select seats and create a booking. |
| FR-05 | Initiate payment. |
| FR-06 | Confirm a booking after payment success and allocation validation. |
| FR-07 | View booking history. |
| FR-08 | Request cancellation according to cancellation policy. |

## 1.3 Business Rules (BR)

| ID | Business Rule |
|---|---|
| BR-01 | Every booking belongs to exactly one passenger. |
| BR-02 | A successfully created booking contains one or more seats. |
| BR-03 | The same seat cannot have conflicting active allocations on overlapping journey segments. |
| BR-04 | A seat hold expires after 10 minutes, subject to the defined policy. |
| BR-05 | A booking is confirmed only after successful payment and final allocation validation. |
| BR-06 | Booking statuses may include `PENDING_PAYMENT`, `CONFIRMED`, `EXPIRED`, and `CANCELLED`. |
| BR-07 | The same seat may be booked for a different, non-conflicting journey. |

## 1.4 Entities and Attributes

| Entity | Important Attributes |
|---|---|
| User | `id (PK)`, `name`, `phone (UNIQUE)`, `email` |
| Train | `id (PK)`, `train_number (UNIQUE)`, `name` |
| Station | `id (PK)`, `name`, `code (UNIQUE)` |
| TrainJourney | `id (PK)`, `train_id (FK)`, `journey_date`, `status` |
| JourneyStop | `id (PK)`, `journey_id (FK)`, `station_id (FK)`, `sequence_no`, `arrival_time`, `departure_time` |
| Seat | `id (PK)`, `train_id (FK)`, `seat_number` |
| Booking | `id (PK)`, `user_id (FK)`, `journey_id (FK)`, `status`, `expires_at`, `created_at` |
| BookingSeat | `id (PK)`, `booking_id (FK)`, `seat_id (FK)`, `fare` |
| Payment | `id (PK)`, `booking_id (FK)`, `amount`, `status`, `provider_reference` |

### Why These Entities?

- **User:** Identifies the passenger.
- **Train:** Stores train information.
- **Station:** Stores station information.
- **TrainJourney:** Represents a specific scheduled trip.
- **JourneyStop:** Stores the ordered stops of a journey.
- **Seat:** Represents a physical seat on a train.
- **Booking:** Represents a reservation operation.
- **BookingSeat:** Connects bookings and seats.
- **Payment:** Tracks payment attempts and outcomes.

## 1.5 Relationships and Cardinality

| Relationship | Cardinality |
|---|---|
| User → Booking | 1:N |
| Train → TrainJourney | 1:N |
| Train → Seat | 1:N |
| Station → JourneyStop | 1:N |
| TrainJourney → JourneyStop | 1:N |
| TrainJourney → Booking | 1:N |
| Booking → BookingSeat | 1:N |
| Seat → BookingSeat | 1:N over time |
| Booking → Payment | 1:N if payment retries are stored |

### Important Relationship

Booking and Seat have a logical **many-to-many (M:N)** relationship:

- A booking can contain multiple seats.
- A seat can appear in multiple historical bookings over time.

Use `BookingSeat` as a junction entity.

For the MVP, assume each booking is for one journey and each selected seat belongs to that train.

If seats can be sold for separate route segments of one journey, the allocation model must include the booked segment (for example, origin and destination stop sequence).

## 1.6 Optional and Mandatory Relationships

| Relationship / Participation | Rule |
|---|---|
| Booking → User | Mandatory: each booking references one user. |
| User → Booking | Optional: a user may have no bookings. |
| TrainJourney → Train | Mandatory: each journey belongs to one train. |
| Booking → BookingSeat | A successfully created booking must contain at least one seat. |
| Booking → Payment | Optional: a booking can exist before a payment attempt. |
| Booking → Payment | 1:N if multiple payment attempts are allowed. |

> Note: Some participation rules (such as requiring at least one child row) cannot be guaranteed by a simple foreign key alone. Enforce them through a transaction, workflow, trigger, or suitable schema design.

## 1.7 Assumptions

1. `TrainJourney` represents one scheduled trip.
2. A train can have multiple journeys on different dates.
3. Seats belong to a train.
4. Each booking is for one journey.
5. The MVP reserves seats for the full journey.
6. The seat-hold duration is 10 minutes.
7. Payment processing may be asynchronous.
8. Booking and payment history must be retained.

## 1.8 Edge Cases

1. Two passengers try to book the same seat simultaneously.
2. Payment succeeds after the seat hold expires.
3. Payment succeeds, but the client receives a timeout.
4. A passenger submits the same booking request multiple times.
5. One seat in a multi-seat booking becomes unavailable.
6. A booking expires while a payment webhook is being processed.
7. A passenger requests cancellation after the allowed period.
8. A train journey is cancelled.

### Design Considerations

- Use database transactions for seat allocation.
- Use concurrency control and database-enforced allocation constraints.
- Use idempotency keys for booking/payment requests.
- Process payment webhooks idempotently.
- Define deterministic rules for payment success versus hold expiration.
- Do not rely only on an application-side availability check.

For full-journey reservations, allocation uniqueness can be based on journey and seat.

For segment-based reservations, overlapping intervals must be handled. A simple `UNIQUE(journey_id, seat_id)` constraint would be too restrictive if non-overlapping segments may be booked separately.

---

# Case Study 2: WhatsApp-like Chat System

## 2.1 Problem Statement

Design a one-to-one messaging system where:

- Users can register and log in.
- Users can start conversations with other users.
- Users can send and receive text messages.
- Users can view chat history.
- Messages support Sent, Delivered, and Read states.
- Users can react to messages.
- Users can edit or delete their own messages according to policy.
- Users can view their conversation list.

## 2.2 Functional Requirements (FR)

| ID | Requirement |
|---|---|
| FR-01 | Register and authenticate users. |
| FR-02 | Create or retrieve a one-to-one conversation. |
| FR-03 | Send and receive messages. |
| FR-04 | View paginated message history. |
| FR-05 | Track delivery and read status. |
| FR-06 | React to messages. |
| FR-07 | Edit or delete own messages. |
| FR-08 | View the conversation list. |

## 2.3 Business Rules (BR)

| ID | Business Rule |
|---|---|
| BR-01 | A one-to-one conversation has exactly two distinct participants after creation. |
| BR-02 | Only conversation participants may access its messages. |
| BR-03 | A message sender must be a participant in the conversation. |
| BR-04 | Sent, Delivered, and Read must have clearly defined meanings. |
| BR-05 | In this MVP, a user may have at most one active reaction per message. |
| BR-06 | Only authorized users may edit or delete their own messages. |
| BR-07 | Retrying a send request must not create duplicate messages. |
| BR-08 | If the product requires one active chat per participant pair, duplicate conversations must be prevented. |

## 2.4 Entities and Attributes

| Entity | Important Attributes |
|---|---|
| User | `id (PK)`, `name`, `phone (UNIQUE)`, `created_at` |
| Conversation | `id (PK)`, `type`, `created_at` |
| ConversationParticipant | `conversation_id (FK)`, `user_id (FK)`, `joined_at` |
| Message | `id (PK)`, `conversation_id (FK)`, `sender_id (FK)`, `body`, `created_at`, `edited_at`, `deleted_at` |
| MessageReceipt | `message_id (FK)`, `user_id (FK)`, `delivered_at`, `read_at` |
| MessageReaction | `message_id (FK)`, `user_id (FK)`, `emoji`, `created_at` |

### Why These Entities?

- **User:** Represents an account.
- **Conversation:** Represents a chat.
- **ConversationParticipant:** Connects users to conversations.
- **Message:** Stores message content and metadata.
- **MessageReceipt:** Tracks recipient-level delivery and read state.
- **MessageReaction:** Stores reactions independently.

## 2.5 Relationships and Cardinality

| Relationship | Cardinality |
|---|---|
| User → ConversationParticipant | 1:N |
| Conversation → ConversationParticipant | 1:N |
| User ↔ Conversation | M:N |
| Conversation → Message | 1:N |
| User → Message (sender) | 1:N |
| Message → MessageReceipt | 1:N |
| Message → MessageReaction | 1:N |

### Important Relationships

- User and Conversation form an M:N relationship through `ConversationParticipant`.
- A conversation may initially contain zero messages.
- Every message has exactly one sender.
- A message may have multiple reactions and recipient receipts.
- Enforce exactly two distinct participants for one-to-one conversations through the creation workflow and suitable database/application safeguards.

## 2.6 Optional and Mandatory Relationships

| Relationship / Participation | Rule |
|---|---|
| Message → Conversation | Mandatory |
| Message → Sender | Mandatory |
| Conversation → Message | Optional |
| Conversation → Participants | Exactly two distinct participants required after creation |
| Message → MessageReaction | Optional |
| Message → MessageReceipt | Depends on recipient and receipt policy |

## 2.7 Assumptions

1. The MVP supports one-to-one conversations only.
2. Each conversation has two distinct participants.
3. Message content is text-only.
4. Messages are persisted before delivery attempts.
5. Message IDs are unique.
6. Read receipts are supported.
7. A user may have many conversations.
8. Message deletion follows a defined retention policy.

## 2.8 Edge Cases

1. A user is offline when a message is sent.
2. The client retries a message after a timeout.
3. Duplicate delivery events arrive.
4. A user repeatedly reacts to the same message.
5. Both participants edit messages concurrently.
6. A user attempts to access another conversation.
7. A sender is removed or blocked.
8. A message is deleted after the recipient has read it.
9. Duplicate conversations are created for the same participant pair.

### Design Considerations

- Use a client-generated idempotency key or client message ID.
- Use unique constraints for receipt and reaction identities.
- Enforce sender membership and access authorization.
- Use recipient-level receipts.
- Consider optimistic concurrency control for message edits.
- Consider soft deletion or tombstones.
- Use a canonical participant pair or dedicated pair key to prevent duplicate one-to-one conversations.

`UNIQUE(user_id, conversation_id)` prevents duplicate memberships, not duplicate conversations.

---

# Case Study 3: Mobile Banking System (MFS)

## 3.1 Problem Statement

Design a mobile financial service system where:

- Customers can register and open wallet accounts.
- Customers can view wallet balances.
- Customers can transfer money to another wallet.
- Customers can perform Cash In and Cash Out.
- Customers can view transaction history.
- The system tracks transaction status.
- Duplicate requests must not cause duplicate financial effects.
- Financial transactions must have auditable accounting records.

## 3.2 Functional Requirements (FR)

| ID | Requirement |
|---|---|
| FR-01 | Register and authenticate customers. |
| FR-02 | Create wallet accounts. |
| FR-03 | View wallet balance and transaction history. |
| FR-04 | Send money. |
| FR-05 | Perform Cash In and Cash Out. |
| FR-06 | View transaction status. |
| FR-07 | Generate transaction receipts. |
| FR-08 | Support audit and reconciliation. |

## 3.3 Business Rules (BR)

| ID | Business Rule |
|---|---|
| BR-01 | Every wallet belongs to an account holder. |
| BR-02 | Wallet balance must not become negative unless overdraft is supported. |
| BR-03 | The sender must have sufficient available balance. |
| BR-04 | Transfer amount must be positive. |
| BR-05 | An idempotency key must prevent duplicate financial effects. |
| BR-06 | Posted transfers must have balanced accounting entries. |
| BR-07 | Posted ledger entries must not be directly edited or deleted. |
| BR-08 | Fees and transfer limits follow applicable policies. |
| BR-09 | Currency must be specified for each wallet and financial operation. |

## 3.4 Entities and Attributes

| Entity | Important Attributes |
|---|---|
| User | `id (PK)`, `name`, `phone (UNIQUE)`, `created_at` |
| Wallet | `id (PK)`, `user_id (FK)`, `currency`, `status` |
| MoneyTransfer | `id (PK)`, `sender_wallet_id (FK)`, `receiver_wallet_id (FK)`, `amount`, `fee`, `status`, `idempotency_key` |
| LedgerTransaction | `id (PK)`, `transfer_id (FK)`, `status`, `posted_at` |
| LedgerEntry | `id (PK)`, `ledger_transaction_id (FK)`, `wallet_id (FK)`, `direction`, `amount` |
| CashOperation | `id (PK)`, `wallet_id (FK)`, `type`, `amount`, `status`, `reference` |

Possible additional entities, depending on scope:

- Agent
- ExternalPayment
- Reversal
- Settlement
- AuditLog
- KYCRecord
- FeePolicy

## 3.5 Relationships and Cardinality

| Relationship | Cardinality |
|---|---|
| User → Wallet | 1:N in this example |
| Wallet → MoneyTransfer (sender) | 1:N |
| Wallet → MoneyTransfer (receiver) | 1:N |
| MoneyTransfer → LedgerTransaction | 1:0..1 or 1:N, depending on the posting model |
| LedgerTransaction → LedgerEntry | 1:N |
| Wallet → LedgerEntry | 1:N |

### Important Financial Relationships

- `MoneyTransfer` represents the business operation.
- `LedgerTransaction` represents accounting posting.
- `LedgerEntry` represents an individual debit or credit.

For a simple internal wallet transfer, one successful transfer may create one posted ledger transaction with two or more entries.

Additional entries may be required for fees, settlement, or other accounting requirements.

## 3.6 Optional and Mandatory Relationships

| Relationship / Participation | Rule |
|---|---|
| Wallet → Owner | Mandatory |
| User → Wallet | Optional |
| MoneyTransfer → Sender | Mandatory |
| MoneyTransfer → Receiver | Mandatory for wallet-to-wallet transfers |
| MoneyTransfer → LedgerTransaction | Optional before posting |
| LedgerTransaction → LedgerEntry | A posted transaction must have balanced accounting entries |

## 3.7 Assumptions

1. The MVP supports wallet-to-wallet transfers.
2. Each wallet uses one currency.
3. Amount and fee are stored separately.
4. `MoneyTransfer` and `LedgerTransaction` have distinct responsibilities.
5. The ledger is the authoritative financial record.
6. Balance may be maintained as a cached or transactionally updated value.
7. Financial posting must be atomic.
8. External cash operations may require separate settlement workflows.

## 3.8 Edge Cases

1. Two simultaneous transfers attempt to spend the same balance.
2. A transfer succeeds, but the client receives a timeout.
3. A debit is recorded but the credit is missing.
4. A provider sends the same webhook multiple times.
5. A successful transfer requires a refund.
6. Concurrent cash-in operations update the same wallet.
7. An accounting entry contains an incorrect amount.
8. Fee policy changes after a transfer is initiated.
9. A wallet becomes suspended during transfer processing.
10. Reconciliation detects a mismatch with an external provider.

### Design Considerations

- Use atomic database transactions for internal transfers.
- Use row-level locking or conditional updates for concurrency safety.
- Use idempotency keys and unique constraints.
- Validate available balance within the transaction.
- Keep posted ledger entries immutable.
- Use reversal or adjustment entries for corrections.
- Use reconciliation for external financial integrations.
- Make business and accounting lifecycles explicit.

For financial amounts, use integer minor units or exact `NUMERIC`/`DECIMAL` types. Define currency precision and rounding policies.

---

# 4. Comparison of the Three Systems

| Concept | Train Ticket | Chat System | Mobile Banking |
|---|---|---|---|
| Main Entity | Booking | Message | MoneyTransfer |
| Junction / Supporting Entity | BookingSeat | ConversationParticipant | LedgerEntry* |
| Main Relationship | User 1:N Booking | Conversation 1:N Message | Wallet 1:N LedgerEntry |
| Main Challenge | Double booking | Duplicate messages and receipts | Double spending |
| Consistency Concern | Seat allocation | Message state | Financial atomicity |
| Important Constraint | Allocation uniqueness | Membership and receipt uniqueness | Idempotency and ledger integrity |
| History | Booking history | Message history | Financial ledger |

*`LedgerEntry` is an accounting entity, not merely a conventional junction table.*

---

# 5. Important Database Design Rules

## Rule 1: Identify Entities from Requirements

Example:

"A passenger books a seat on a train journey and pays for it."

Potential entities:

- User
- Train
- TrainJourney
- Seat
- Booking
- BookingSeat
- Payment

Not every noun should become a table. Evaluate identity, lifecycle, attributes, and relationships.

## Rule 2: Map Relationships to Foreign Keys

| Relationship | Typical Design |
|---|---|
| 1:1 | Foreign key with `UNIQUE` |
| 1:N | Foreign key on the N side |
| M:N | Junction table |
| Optional parent | Nullable FK when the relationship is optional |
| Mandatory parent | `NOT NULL` FK |

Example: `Booking.user_id → User.id`

A `NOT NULL` foreign key ensures each booking references a user.

## Rule 3: Cardinality and Participation Are Different

Example: `User 1 — 0..N Booking`

- A user may have zero or many bookings.
- Every booking must have exactly one user.

Therefore:

- User participation: Optional
- Booking participation: Mandatory

## Rule 4: Not Every Business Rule Can Be Enforced by a Foreign Key

Examples:

- Prevent train seat double booking.
- Prevent duplicate one-to-one conversations.
- Prevent negative wallet balances.
- Enforce payment idempotency.
- Ensure message sender membership.

Use appropriate combinations of:

- `PRIMARY KEY`
- `FOREIGN KEY`
- `UNIQUE`
- `CHECK`
- `NOT NULL`
- Database transactions
- Concurrency control
- Application authorization
- Carefully designed triggers where appropriate

---

# 6. Practice Exercises

## Train Ticket Booking System

1. A TrainJourney has 500 seats. Which entity should represent the seats?
2. What is the relationship between Booking and Seat?
3. How should a seat become available after cancellation?
4. How can overlapping active seat allocations be prevented?

## WhatsApp-like Chat System

1. How should users be associated with conversations?
2. Why is `sender_id` necessary in Message?
3. Why should MessageReceipt be a separate entity?
4. How can duplicate conversations for the same participant pair be prevented?

## Mobile Banking System

1. What is the cardinality between Wallet and User?
2. Why should MoneyTransfer and LedgerTransaction be separate?
3. How should debit and credit entries be validated?
4. What should happen when the same idempotency key is reused with a different amount?

---

# 7. Recommended Learning Workflow

For each new problem statement:

1. Write the problem statement.
2. Identify functional requirements.
3. Define business rules.
4. Identify entities and attributes.
5. Determine primary keys and foreign keys.
6. Define relationships and cardinality.
7. Identify optional and mandatory participation.
8. Document assumptions.
9. Identify edge cases.
10. Draw the ER diagram.
11. Normalize the schema.
12. Implement the schema in PostgreSQL.
13. Add constraints and indexes.
14. Test integrity and concurrency scenarios.

## Suggested Next Learning Topics

1. Database Keys and Constraints
2. Functional Dependencies
3. Normalization: 1NF, 2NF, 3NF
4. ER Diagram to Relational Schema
5. PostgreSQL Implementation
6. Database Indexing
7. Transactions and ACID
8. Concurrency Control
9. Query Optimization

---

# Part 2: বাংলা সংস্করণ

# Database Design শেখার গাইড — বাস্তব Problem Statement

**বিষয়সমূহ:** Functional Requirements, Business Rules, Entities ও Attributes, Relationships ও Cardinality, Optional ও Mandatory Relationships, Assumptions এবং Edge Cases।

**Case Studies:**
1. Train Ticket Booking System
2. WhatsApp-এর মতো Chat System
3. Mobile Banking System (MFS)

**উদ্দেশ্য:** বাস্তব Problem Statement থেকে কীভাবে নির্ভরযোগ্য Database Design তৈরি করতে হয়, তা শেখা।

---

# ১. Database Design করার ধাপ

যেকোনো বাস্তব System-এর Database Design করার সময় নিচের ধাপগুলো অনুসরণ করবে:

1. Problem Statement বোঝা।
2. Functional Requirements শনাক্ত করা।
3. Business Rules নির্ধারণ করা।
4. Entities ও Attributes শনাক্ত করা।
5. Relationships ও Cardinality নির্ধারণ করা।
6. Optional ও Mandatory Participation চিহ্নিত করা।
7. Assumptions লিখে রাখা।
8. Edge Cases শনাক্ত করা।
9. ER Diagram আঁকা।
10. Design ও Constraints যাচাই করা।

## ১.১ গুরুত্বপূর্ণ Concept

| Concept | অর্থ |
|---|---|
| Functional Requirements | System কী কী কাজ করবে। |
| Business Rules | কোন নিয়ম ও শর্তে System কাজ করবে। |
| Entity | বাস্তব কোনো বস্তু বা Business Concept, যেটিকে Model করা হবে। |
| Attribute | Entity-এর বৈশিষ্ট্য। |
| Relationship | Entity-গুলোর মধ্যকার সম্পর্ক। |
| Cardinality | একটি Entity-এর কতটি Instance অন্য Entity-এর সঙ্গে যুক্ত হতে পারে। |
| Participation | Relationship Optional নাকি Mandatory। |
| Assumptions | Requirement অসম্পূর্ণ হলে নেওয়া যুক্তিসংগত সিদ্ধান্ত। |
| Edge Cases | অস্বাভাবিক বা Boundary পরিস্থিতি, যা Design-এ সমস্যা তৈরি করতে পারে। |

---

# Case Study 1: Train Ticket Booking System

## ১.১ Problem Statement

একটি Train Ticket Booking System তৈরি করতে হবে, যেখানে:

- Passenger Registration ও Login করতে পারবে।
- Route ও Date অনুযায়ী Train এবং Scheduled Journey খুঁজতে পারবে।
- Available Seat দেখতে পারবে।
- Seat Select করে Booking তৈরি করতে পারবে।
- Payment Pending থাকলে নির্বাচিত Seat ১০ মিনিটের জন্য Hold থাকবে।
- Payment সফল ও Final Validation সম্পন্ন হলে Booking Confirm হবে।
- Hold Expire বা Booking Cancel হলে নিয়ম অনুযায়ী Seat Allocation Release হবে।
- Passenger Booking History দেখতে পারবে।
- একই Seat-এর overlapping Journey Segment-এ conflicting Active Allocation থাকতে পারবে না।

## ১.২ Functional Requirements (FR)

| ID | Requirement |
|---|---|
| FR-01 | User Registration ও Authentication |
| FR-02 | Train ও Scheduled Journey Search |
| FR-03 | Seat Availability দেখা |
| FR-04 | Seat Select করে Booking তৈরি |
| FR-05 | Payment Initiate করা |
| FR-06 | Payment Success ও Allocation Validation-এর পর Booking Confirm করা |
| FR-07 | Booking History দেখা |
| FR-08 | Cancellation Policy অনুযায়ী Cancellation Request |

## ১.৩ Business Rules (BR)

| ID | Business Rule |
|---|---|
| BR-01 | প্রতিটি Booking ঠিক একজন Passenger-এর হবে। |
| BR-02 | সফলভাবে তৈরি হওয়া Booking-এ এক বা একাধিক Seat থাকবে। |
| BR-03 | একই Seat-এর overlapping Journey Segment-এ conflicting Active Allocation থাকতে পারবে না। |
| BR-04 | নির্ধারিত Policy অনুযায়ী ১০ মিনিট পর Seat Hold Expire হবে। |
| BR-05 | Payment Success ও Final Allocation Validation-এর পর Booking Confirm হবে। |
| BR-06 | Booking Status হতে পারে `PENDING_PAYMENT`, `CONFIRMED`, `EXPIRED`, `CANCELLED` ইত্যাদি। |
| BR-07 | ভিন্ন ও Non-conflicting Journey-তে একই Seat আবার Book করা যাবে। |

## ১.৪ Entities এবং Attributes

| Entity | গুরুত্বপূর্ণ Attributes |
|---|---|
| User | `id (PK)`, `name`, `phone (UNIQUE)`, `email` |
| Train | `id (PK)`, `train_number (UNIQUE)`, `name` |
| Station | `id (PK)`, `name`, `code (UNIQUE)` |
| TrainJourney | `id (PK)`, `train_id (FK)`, `journey_date`, `status` |
| JourneyStop | `id (PK)`, `journey_id (FK)`, `station_id (FK)`, `sequence_no`, `arrival_time`, `departure_time` |
| Seat | `id (PK)`, `train_id (FK)`, `seat_number` |
| Booking | `id (PK)`, `user_id (FK)`, `journey_id (FK)`, `status`, `expires_at`, `created_at` |
| BookingSeat | `id (PK)`, `booking_id (FK)`, `seat_id (FK)`, `fare` |
| Payment | `id (PK)`, `booking_id (FK)`, `amount`, `status`, `provider_reference` |

### কেন এই Entity-গুলো প্রয়োজন?

- **User:** Passenger শনাক্ত করার জন্য।
- **Train:** Train-এর তথ্য রাখার জন্য।
- **Station:** Station-এর তথ্য রাখার জন্য।
- **TrainJourney:** নির্দিষ্ট Scheduled Trip সংরক্ষণ করার জন্য।
- **JourneyStop:** Journey-তে Station-গুলোর ক্রম সংরক্ষণ করার জন্য।
- **Seat:** Train-এর Physical Seat উপস্থাপন করার জন্য।
- **Booking:** Reservation Operation সংরক্ষণ করার জন্য।
- **BookingSeat:** Booking ও Seat-এর সম্পর্ক রাখার জন্য।
- **Payment:** Payment Attempt ও Outcome Track করার জন্য।

## ১.৫ Relationships এবং Cardinality

| Relationship | Cardinality |
|---|---|
| User → Booking | 1:N |
| Train → TrainJourney | 1:N |
| Train → Seat | 1:N |
| Station → JourneyStop | 1:N |
| TrainJourney → JourneyStop | 1:N |
| TrainJourney → Booking | 1:N |
| Booking → BookingSeat | 1:N |
| Seat → BookingSeat | সময়ের সঙ্গে 1:N |
| Booking → Payment | একাধিক Payment Attempt থাকলে 1:N |

### গুরুত্বপূর্ণ Relationship

Booking এবং Seat-এর মধ্যে Logical **Many-to-Many (M:N)** Relationship রয়েছে।

- একটি Booking-এ একাধিক Seat থাকতে পারে।
- একটি Seat সময়ের সঙ্গে বিভিন্ন Historical Booking-এ থাকতে পারে।

এই সম্পর্ক বাস্তবায়নের জন্য `BookingSeat` Junction Entity ব্যবহার করবে।

MVP-তে ধরে নিচ্ছি, প্রতিটি Booking একটি Journey-এর জন্য হবে এবং নির্বাচিত Seat সেই Train-এর হবে।

যদি একই Journey-এর আলাদা Route Segment-এ Seat বিক্রি করা যায়, তাহলে Allocation Model-এ Book করা Segment (যেমন Origin ও Destination Stop Sequence) রাখতে হবে।

## ১.৬ Optional এবং Mandatory Relationships

| Relationship / Participation | নিয়ম |
|---|---|
| Booking → User | Mandatory: প্রতিটি Booking-এ একজন User থাকতে হবে। |
| User → Booking | Optional: User-এর কোনো Booking নাও থাকতে পারে। |
| TrainJourney → Train | Mandatory: প্রতিটি Journey একটি Train-এর হবে। |
| Booking → BookingSeat | সফলভাবে তৈরি Booking-এ অন্তত একটি Seat থাকতে হবে। |
| Booking → Payment | Optional: Payment Attempt-এর আগেই Booking থাকতে পারে। |
| Booking → Payment | একাধিক Payment Attempt অনুমোদিত হলে 1:N। |

> Note: অন্তত একটি Child Row থাকার মতো Participation Rule শুধু সাধারণ Foreign Key দিয়ে নিশ্চিত করা যায় না। Transaction, Workflow, Trigger বা উপযুক্ত Schema Design দিয়ে Enforce করতে হবে।

## ১.৭ Assumptions

১. `TrainJourney` একটি নির্দিষ্ট Scheduled Trip নির্দেশ করে।

২. একটি Train বিভিন্ন তারিখে একাধিক Journey পরিচালনা করতে পারে।

৩. Seat একটি Train-এর অন্তর্ভুক্ত হবে।

৪. প্রতিটি Booking একটি Journey-এর জন্য হবে।

৫. MVP-তে সম্পূর্ণ Journey-এর Seat Reservation হবে।

৬. Seat Hold-এর সময় ১০ মিনিট।

৭. Payment Processing Asynchronous হতে পারে।

৮. Booking ও Payment History সংরক্ষণ করতে হবে।

## ১.৮ Edge Cases

১. একই সময়ে দুইজন Passenger একই Seat Book করতে চাইলে কী হবে?

২. Seat Hold Expire হওয়ার পরে Payment Success হলে কী হবে?

৩. Payment Success হয়েছে, কিন্তু Client Timeout পেয়েছে — কী হবে?

৪. Passenger একই Booking Request একাধিকবার পাঠালে কী হবে?

৫. Multi-seat Booking-এর একটি Seat Unavailable হয়ে গেলে কী হবে?

৬. Booking Expire হওয়ার সময় Payment Webhook Process হলে কী হবে?

৭. Cancellation Period শেষ হওয়ার পর Passenger Cancel করতে চাইলে কী হবে?

৮. Train Journey Cancel হয়ে গেলে কী হবে?

### Design Considerations

- Seat Allocation-এর জন্য Database Transaction ব্যবহার করবে।
- Concurrency Control ও Database-enforced Allocation Constraint ব্যবহার করবে।
- Booking ও Payment Request-এ Idempotency Key ব্যবহার করবে।
- Payment Webhook Idempotently Process করবে।
- Payment Success ও Hold Expiration-এর Conflict সমাধানের নির্দিষ্ট নিয়ম রাখবে।
- শুধু Application-side Availability Check-এর ওপর নির্ভর করবে না।

Full-journey Reservation-এর ক্ষেত্রে Journey ও Seat অনুযায়ী Allocation Uniqueness নির্ধারণ করা যেতে পারে।

Segment-based Reservation হলে overlapping interval Handle করতে হবে। কারণ `UNIQUE(journey_id, seat_id)` ব্যবহার করলে আলাদা Non-overlapping Segment-এ Seat Book করার সুযোগও বন্ধ হয়ে যেতে পারে।

---

# Case Study 2: WhatsApp-এর মতো Chat System

## ২.১ Problem Statement

একটি One-to-One Messaging System তৈরি করতে হবে, যেখানে:

- User Registration ও Login করতে পারবে।
- অন্য User-এর সঙ্গে Conversation শুরু করতে পারবে।
- Text Message Send ও Receive করতে পারবে।
- Chat History দেখতে পারবে।
- Message-এর Sent, Delivered এবং Read Status দেখতে পারবে।
- Message-এ Reaction দিতে পারবে।
- নিজের Message Edit বা Delete করতে পারবে।
- Conversation List দেখতে পারবে।

## ২.২ Functional Requirements (FR)

| ID | Requirement |
|---|---|
| FR-01 | User Registration ও Authentication |
| FR-02 | One-to-One Conversation তৈরি বা Retrieve করা |
| FR-03 | Message Send ও Receive |
| FR-04 | Pagination-সহ Message History দেখা |
| FR-05 | Delivery ও Read Status Track করা |
| FR-06 | Message-এ Reaction দেওয়া |
| FR-07 | নিজের Message Edit বা Delete করা |
| FR-08 | Conversation List দেখা |

## ২.৩ Business Rules (BR)

| ID | Business Rule |
|---|---|
| BR-01 | One-to-One Conversation-এ Creation-এর পর ঠিক দুইজন Distinct Participant থাকবে। |
| BR-02 | শুধু Conversation Participant-রা Message Access করতে পারবে। |
| BR-03 | Message Sender অবশ্যই Conversation-এর Participant হবে। |
| BR-04 | Sent, Delivered ও Read-এর অর্থ স্পষ্টভাবে নির্ধারিত থাকবে। |
| BR-05 | MVP-তে একজন User একটি Message-এ সর্বোচ্চ একটি Active Reaction দিতে পারবে। |
| BR-06 | শুধু Authorized User নিজের Message Edit বা Delete করতে পারবে। |
| BR-07 | Send Request Retry করলে Duplicate Message তৈরি হবে না। |
| BR-08 | একই Participant Pair-এর জন্য একটি Active Chat রাখার Policy থাকলে Duplicate Conversation আটকাতে হবে। |

## ২.৪ Entities এবং Attributes

| Entity | গুরুত্বপূর্ণ Attributes |
|---|---|
| User | `id (PK)`, `name`, `phone (UNIQUE)`, `created_at` |
| Conversation | `id (PK)`, `type`, `created_at` |
| ConversationParticipant | `conversation_id (FK)`, `user_id (FK)`, `joined_at` |
| Message | `id (PK)`, `conversation_id (FK)`, `sender_id (FK)`, `body`, `created_at`, `edited_at`, `deleted_at` |
| MessageReceipt | `message_id (FK)`, `user_id (FK)`, `delivered_at`, `read_at` |
| MessageReaction | `message_id (FK)`, `user_id (FK)`, `emoji`, `created_at` |

### কেন এই Entity-গুলো প্রয়োজন?

- **User:** Account উপস্থাপন করার জন্য।
- **Conversation:** Chat সংরক্ষণ করার জন্য।
- **ConversationParticipant:** Conversation-এর সঙ্গে User যুক্ত করার জন্য।
- **Message:** Message Content ও Metadata রাখার জন্য।
- **MessageReceipt:** Recipient অনুযায়ী Delivery ও Read Status রাখার জন্য।
- **MessageReaction:** Reaction আলাদাভাবে সংরক্ষণ করার জন্য।

## ২.৫ Relationships এবং Cardinality

| Relationship | Cardinality |
|---|---|
| User → ConversationParticipant | 1:N |
| Conversation → ConversationParticipant | 1:N |
| User ↔ Conversation | M:N |
| Conversation → Message | 1:N |
| User → Message (Sender) | 1:N |
| Message → MessageReceipt | 1:N |
| Message → MessageReaction | 1:N |

### গুরুত্বপূর্ণ Relationships

- `ConversationParticipant`-এর মাধ্যমে User ও Conversation-এর M:N Relationship তৈরি হবে।
- Conversation শুরুতে কোনো Message নাও থাকতে পারে।
- প্রতিটি Message-এর ঠিক একজন Sender থাকবে।
- একটি Message-এ একাধিক Reaction ও Recipient Receipt থাকতে পারে।
- One-to-One Conversation-এর ক্ষেত্রে Creation Workflow এবং উপযুক্ত Database/Application Safeguard দিয়ে ঠিক দুইজন Distinct Participant নিশ্চিত করতে হবে।

## ২.৬ Optional এবং Mandatory Relationships

| Relationship / Participation | নিয়ম |
|---|---|
| Message → Conversation | Mandatory |
| Message → Sender | Mandatory |
| Conversation → Message | Optional |
| Conversation → Participants | Creation-এর পর ঠিক দুইজন Distinct Participant প্রয়োজন |
| Message → MessageReaction | Optional |
| Message → MessageReceipt | Recipient ও Receipt Policy অনুযায়ী নির্ধারিত |

## ২.৭ Assumptions

১. MVP-তে শুধু One-to-One Conversation থাকবে।

২. প্রতিটি Conversation-এ দুইজন Distinct Participant থাকবে।

৩. Message Content হবে Text-only।

৪. Delivery Attempt-এর আগে Message Persist করা হবে।

৫. Message ID Unique হবে।

৬. Read Receipt Support থাকবে।

৭. একজন User একাধিক Conversation-এ থাকতে পারবে।

৮. Message Deletion-এর জন্য নির্দিষ্ট Retention Policy থাকবে।

## ২.৮ Edge Cases

১. Message পাঠানোর সময় User Offline থাকলে কী হবে?

২. Client Timeout-এর পরে Message Retry করলে কী হবে?

৩. Duplicate Delivery Event এলে কী হবে?

৪. একই User বারবার একই Message-এ Reaction দিলে কী হবে?

৫. দুইজন একই সময়ে Message Edit করলে কী হবে?

৬. User অন্য Conversation Access করার চেষ্টা করলে কী হবে?

৭. Sender Remove বা Block হলে কী হবে?

৮. Recipient Message Read করার পরে Sender Message Delete করলে কী হবে?

৯. একই Participant Pair-এর Duplicate Conversation তৈরি হলে কী হবে?

### Design Considerations

- Client-generated Idempotency Key বা Client Message ID ব্যবহার করবে।
- Receipt ও Reaction-এর জন্য Unique Constraint ব্যবহার করবে।
- Sender Membership ও Access Authorization নিশ্চিত করবে।
- Recipient-level Receipt ব্যবহার করবে।
- Message Edit-এর জন্য Optimistic Concurrency Control বিবেচনা করবে।
- Soft Delete বা Tombstone ব্যবহার করতে পারে।
- Duplicate One-to-One Conversation আটকাতে Canonical Participant Pair বা Dedicated Pair Key ব্যবহার করবে।

`UNIQUE(user_id, conversation_id)` শুধু Duplicate Membership আটকায়; Duplicate Conversation আটকায় না।

---

# Case Study 3: Mobile Banking System (MFS)

## ৩.১ Problem Statement

একটি Mobile Financial Service System তৈরি করতে হবে, যেখানে:

- Customer Registration করে Wallet Account খুলতে পারবে।
- Wallet Balance দেখতে পারবে।
- অন্য Wallet-এ Money Transfer করতে পারবে।
- Cash In ও Cash Out করতে পারবে।
- Transaction History দেখতে পারবে।
- Transaction Status Track করতে পারবে।
- Duplicate Request থেকে Duplicate Financial Effect তৈরি হওয়া আটকাতে হবে।
- প্রতিটি Financial Transaction-এর Auditable Accounting Record থাকতে হবে।

## ৩.২ Functional Requirements (FR)

| ID | Requirement |
|---|---|
| FR-01 | Customer Registration ও Authentication |
| FR-02 | Wallet Account তৈরি |
| FR-03 | Wallet Balance ও Transaction History দেখা |
| FR-04 | Send Money |
| FR-05 | Cash In ও Cash Out |
| FR-06 | Transaction Status দেখা |
| FR-07 | Transaction Receipt তৈরি |
| FR-08 | Audit ও Reconciliation Support |

## ৩.৩ Business Rules (BR)

| ID | Business Rule |
|---|---|
| BR-01 | প্রতিটি Wallet একজন Account Holder-এর হবে। |
| BR-02 | Overdraft Support না থাকলে Wallet Balance Negative হতে পারবে না। |
| BR-03 | Sender-এর পর্যাপ্ত Available Balance থাকতে হবে। |
| BR-04 | Transfer Amount অবশ্যই Positive হতে হবে। |
| BR-05 | Idempotency Key Duplicate Financial Effect প্রতিরোধ করবে। |
| BR-06 | Posted Transfer-এর Accounting Entries Balanced হতে হবে। |
| BR-07 | Posted Ledger Entry সরাসরি Edit বা Delete করা যাবে না। |
| BR-08 | Fee ও Transfer Limit নির্ধারিত Policy অনুযায়ী হবে। |
| BR-09 | প্রতিটি Wallet ও Financial Operation-এর Currency নির্দিষ্ট থাকতে হবে। |

## ৩.৪ Entities এবং Attributes

| Entity | গুরুত্বপূর্ণ Attributes |
|---|---|
| User | `id (PK)`, `name`, `phone (UNIQUE)`, `created_at` |
| Wallet | `id (PK)`, `user_id (FK)`, `currency`, `status` |
| MoneyTransfer | `id (PK)`, `sender_wallet_id (FK)`, `receiver_wallet_id (FK)`, `amount`, `fee`, `status`, `idempotency_key` |
| LedgerTransaction | `id (PK)`, `transfer_id (FK)`, `status`, `posted_at` |
| LedgerEntry | `id (PK)`, `ledger_transaction_id (FK)`, `wallet_id (FK)`, `direction`, `amount` |
| CashOperation | `id (PK)`, `wallet_id (FK)`, `type`, `amount`, `status`, `reference` |

Business Scope অনুযায়ী অতিরিক্ত Entity লাগতে পারে:

- Agent
- ExternalPayment
- Reversal
- Settlement
- AuditLog
- KYCRecord
- FeePolicy

## ৩.৫ Relationships এবং Cardinality

| Relationship | Cardinality |
|---|---|
| User → Wallet | এই উদাহরণে 1:N |
| Wallet → MoneyTransfer (Sender) | 1:N |
| Wallet → MoneyTransfer (Receiver) | 1:N |
| MoneyTransfer → LedgerTransaction | 1:0..1 অথবা 1:N |
| LedgerTransaction → LedgerEntry | 1:N |
| Wallet → LedgerEntry | 1:N |

### গুরুত্বপূর্ণ Financial Relationships

- `MoneyTransfer` হলো Business Operation।
- `LedgerTransaction` হলো Accounting Posting।
- `LedgerEntry` হলো Individual Debit বা Credit Entry।

একটি সাধারণ Internal Wallet Transfer-এর ক্ষেত্রে একটি Successful Transfer থেকে একটি Posted LedgerTransaction এবং দুই বা তার বেশি LedgerEntry তৈরি হতে পারে।

Fee, Settlement বা অন্যান্য Accounting Requirement থাকলে অতিরিক্ত Entry লাগতে পারে।

## ৩.৬ Optional এবং Mandatory Relationships

| Relationship / Participation | নিয়ম |
|---|---|
| Wallet → Owner | Mandatory |
| User → Wallet | Optional |
| MoneyTransfer → Sender | Mandatory |
| MoneyTransfer → Receiver | Wallet-to-Wallet Transfer-এর জন্য Mandatory |
| MoneyTransfer → LedgerTransaction | Posting-এর আগে Optional |
| LedgerTransaction → LedgerEntry | Posted Transaction-এর Balanced Accounting Entries থাকতে হবে |

## ৩.৭ Assumptions

১. MVP-তে Wallet-to-Wallet Transfer থাকবে।

২. প্রতিটি Wallet একটি Currency ব্যবহার করবে।

৩. Amount ও Fee আলাদাভাবে সংরক্ষণ করা হবে।

৪. `MoneyTransfer` ও `LedgerTransaction`-এর দায়িত্ব আলাদা হবে।

৫. Ledger হবে Authoritative Financial Record।

৬. Balance Cached বা Transactionally Updated হতে পারে।

৭. Financial Posting Atomic হতে হবে।

৮. External Cash Operation-এর জন্য আলাদা Settlement Workflow প্রয়োজন হতে পারে।

## ৩.৮ Edge Cases

১. একই সময়ে দুটি Transfer Sender-এর একই Balance Spend করার চেষ্টা করলে কী হবে?

২. Transfer Success হয়েছে, কিন্তু Client Timeout পেয়েছে — কী হবে?

৩. Debit Record হয়েছে, কিন্তু Credit হয়নি — কী হবে?

৪. Provider একই Webhook একাধিকবার পাঠালে কী হবে?

৫. Successful Transfer Refund করতে হলে কী হবে?

৬. একই Wallet-এ Concurrent Cash In Operation হলে কী হবে?

৭. Accounting Entry-তে ভুল Amount থাকলে কী হবে?

৮. Transfer Initiate হওয়ার পরে Fee Policy পরিবর্তন হলে কী হবে?

৯. Transfer Processing চলাকালে Wallet Suspend হলে কী হবে?

১০. External Provider-এর সঙ্গে Reconciliation Mismatch হলে কী হবে?

### Design Considerations

- Internal Transfer-এর জন্য Atomic Database Transaction ব্যবহার করবে।
- Concurrency Safety-এর জন্য Row-level Locking বা Conditional Update ব্যবহার করবে।
- Idempotency Key ও Unique Constraint ব্যবহার করবে।
- Transaction-এর ভেতরে Available Balance Validate করবে।
- Posted Ledger Entry Immutable রাখবে।
- Correction-এর জন্য Reversal বা Adjustment Entry ব্যবহার করবে।
- External Financial Integration-এর জন্য Reconciliation রাখবে।
- Business ও Accounting Transaction-এর Lifecycle স্পষ্ট রাখবে।

Financial Amount-এর জন্য Integer Minor Units অথবা Exact `NUMERIC`/`DECIMAL` ব্যবহার করবে। Currency Precision ও Rounding Policy নির্ধারণ করতে হবে।

---

# ৪. তিনটি System-এর তুলনা

| Concept | Train Ticket | Chat System | Mobile Banking |
|---|---|---|---|
| Main Entity | Booking | Message | MoneyTransfer |
| Junction / Supporting Entity | BookingSeat | ConversationParticipant | LedgerEntry* |
| Main Relationship | User 1:N Booking | Conversation 1:N Message | Wallet 1:N LedgerEntry |
| Main Challenge | Double Booking | Duplicate Message ও Receipt | Double Spending |
| Consistency Concern | Seat Allocation | Message State | Financial Atomicity |
| Important Constraint | Allocation Uniqueness | Membership ও Receipt Uniqueness | Idempotency ও Ledger Integrity |
| History | Booking History | Message History | Financial Ledger |

*`LedgerEntry` একটি Accounting Entity; এটি শুধু সাধারণ Junction Table নয়।*

---

# ৫. গুরুত্বপূর্ণ Database Design Rules

## Rule 1: Requirement থেকে Entity শনাক্ত করবে

উদাহরণ:

"একজন Passenger একটি Train Journey-এর Seat Book করবে এবং Payment করবে।"

সম্ভাব্য Entity:

- User
- Train
- TrainJourney
- Seat
- Booking
- BookingSeat
- Payment

প্রতিটি Noun-কে Table বানাতে হবে না। Entity-এর Identity, Lifecycle, Attributes ও Relationships যাচাই করে সিদ্ধান্ত নিতে হবে।

## Rule 2: Relationship থেকে Foreign Key নির্ধারণ করবে

| Relationship | সাধারণ Design |
|---|---|
| 1:1 | Foreign Key + `UNIQUE` |
| 1:N | N Side-এ Foreign Key |
| M:N | Junction Table |
| Optional Parent | সম্পর্ক Optional হলে Nullable FK |
| Mandatory Parent | `NOT NULL` FK |

উদাহরণ: `Booking.user_id → User.id`

`NOT NULL` Foreign Key নিশ্চিত করবে যে প্রতিটি Booking একটি User-কে Reference করবে।

## Rule 3: Cardinality ও Participation এক নয়

উদাহরণ: `User 1 — 0..N Booking`

- একজন User-এর শূন্য বা অনেক Booking থাকতে পারে।
- প্রতিটি Booking-এর ঠিক একজন User থাকতে হবে।

অতএব:

- User Participation: Optional
- Booking Participation: Mandatory

## Rule 4: সব Business Rule শুধু Foreign Key দিয়ে Enforce করা যায় না

উদাহরণ:

- Train Seat Double Booking প্রতিরোধ
- Duplicate One-to-One Conversation প্রতিরোধ
- Negative Wallet Balance প্রতিরোধ
- Payment Idempotency নিশ্চিত করা
- Message Sender Membership নিশ্চিত করা

প্রয়োজন অনুযায়ী ব্যবহার করবে:

- `PRIMARY KEY`
- `FOREIGN KEY`
- `UNIQUE`
- `CHECK`
- `NOT NULL`
- Database Transactions
- Concurrency Control
- Application Authorization
- প্রয়োজন অনুযায়ী সঠিকভাবে Design করা Trigger

---

# ৬. Practice Exercises

## Train Ticket Booking System

১. একটি TrainJourney-তে ৫০০টি Seat আছে। Seat উপস্থাপন করার জন্য কোন Entity ব্যবহার করবে?

২. Booking ও Seat-এর Relationship কী হবে?

৩. Booking Cancel হলে Seat কীভাবে আবার Available হবে?

৪. Overlapping Active Seat Allocation কীভাবে Prevent করবে?

## WhatsApp-এর মতো Chat System

১. Conversation-এর সঙ্গে User-দের কীভাবে যুক্ত করবে?

২. Message-এ `sender_id` কেন প্রয়োজন?

৩. MessageReceipt কেন আলাদা Entity হবে?

৪. একই Participant Pair-এর Duplicate Conversation কীভাবে আটকাবে?

## Mobile Banking System

১. Wallet ও User-এর Cardinality কী হবে?

২. MoneyTransfer ও LedgerTransaction আলাদা কেন?

৩. Debit ও Credit Entry কীভাবে Validate করবে?

৪. একই Idempotency Key দিয়ে ভিন্ন Amount এলে কী করবে?

---

# ৭. Recommended Learning Workflow

প্রতিটি নতুন Problem Statement-এর জন্য নিচের Workflow অনুসরণ করবে:

১. Problem Statement লিখবে।

২. Functional Requirements শনাক্ত করবে।

৩. Business Rules নির্ধারণ করবে।

৪. Entities ও Attributes শনাক্ত করবে।

৫. Primary Key ও Foreign Key নির্ধারণ করবে।

৬. Relationships ও Cardinality নির্ধারণ করবে।

৭. Optional ও Mandatory Participation চিহ্নিত করবে।

৮. Assumptions লিখবে।

৯. Edge Cases শনাক্ত করবে।

১০. ER Diagram আঁকবে।

১১. Schema Normalize করবে।

১২. PostgreSQL-এ Schema Implement করবে।

১৩. Constraints ও Indexes যোগ করবে।

১৪. Data Integrity ও Concurrency Test করবে।

## পরবর্তী শেখার বিষয়

১. Database Keys ও Constraints

২. Functional Dependencies

৩. Normalization: 1NF, 2NF, 3NF

৪. ER Diagram থেকে Relational Schema

৫. PostgreSQL Implementation

৬. Database Indexing

৭. Transactions ও ACID

৮. Concurrency Control

৯. Query Optimization

---

**Learning Goal:** বাস্তব Problem Statement থেকে Requirements → Business Rules → Entities → Relationships → ER Diagram → PostgreSQL Schema পর্যন্ত নিজে Design করতে পারা।
