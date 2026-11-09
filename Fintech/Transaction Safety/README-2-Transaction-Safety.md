# FinTech Engineering: Transaction Safety

A practical guide to keeping money movement correct when requests are repeated, concurrent, delayed, or interrupted by failures.

> **Scope:** This README expands ACID, locking, optimistic concurrency, idempotency, ledgers, webhooks, reconciliation, the Outbox Pattern, secure transfer/payment flows, and financial testing from the source material.

## 1. What transaction safety means

Transaction safety means ensuring that financial operations remain correct even when:

- A request fails halfway through.
- A client retries after a network timeout.
- Two withdrawals arrive at the same time.
- An external payment provider is unavailable.
- A server crashes.
- A webhook is delayed or delivered more than once.

A successful HTTP response is not enough. The system must preserve financial rules and leave enough reliable records to understand what happened.

## 2. ACID properties

ACID describes four important properties of database transactions.

### 2.1 Atomicity

Atomicity means **all operations in a logical transaction succeed, or none of them are committed**.

Example: Alice transfers ৳1,000 to Bob. The system must debit Alice and credit Bob as one logical database transaction. If the credit operation fails, the debit must be rolled back.

```text
BEGIN
  Debit Alice
  Credit Bob
COMMIT
```

If an operation fails before commit, the database transaction should roll back. This prevents a partial transfer where money leaves one account but never reaches the other.

### 2.2 Consistency

Consistency means every committed transaction preserves defined database constraints and business rules.

Examples:

- A wallet balance must not become negative if overdrafts are not allowed.
- A transfer amount must be positive.
- Sender and receiver currencies must be compatible.
- In a balanced double-entry ledger, total debit must equal total credit.

Consistency depends on both database constraints and application-level validation. Important invariants should be enforced as close to the data as practical.

### 2.3 Isolation

Isolation controls how concurrent transactions interact. Without adequate concurrency control, two requests may read the same old balance and both approve withdrawals.

Example:

```text
Starting balance = ৳10,000

Request A wants to withdraw ৳8,000
Request B wants to withdraw ৳8,000
```

Both requests must not independently spend the same ৳10,000. Isolation and locking/concurrency controls ensure the final state follows the business rules.

### 2.4 Durability

Durability means that once a transaction is committed, its result should survive a system crash according to the database's durability guarantees.

A client losing its network connection after commit does not mean the transaction was rolled back. The client may not know the outcome, which is one reason idempotency is important.

## 3. Locking and race conditions

A race condition occurs when the result depends on the timing or interleaving of concurrent operations.

Suppose a wallet contains ৳10,000. Two requests both read ৳10,000 before either updates it. Each request may conclude that an ৳8,000 withdrawal is affordable. Without appropriate concurrency control, both may be approved incorrectly.

### 3.1 Pessimistic locking

Pessimistic locking locks a row while a transaction works with it. Other transactions that need a conflicting lock may have to wait.

PostgreSQL example:

```sql
BEGIN;

SELECT balance
FROM wallets
WHERE user_id = 1
FOR UPDATE;

-- Validate available balance.
-- Apply the debit if the balance is sufficient.

COMMIT;
```

Conceptual sequence:

1. Begin a database transaction.
2. Lock the wallet row.
3. Read the current balance.
4. Validate the requested amount.
5. Update the balance and related records.
6. Commit and release the lock.

Keep transactions short. A long-held lock can reduce throughput and cause contention. Handle deadlocks and database errors safely.

### 3.2 Optimistic concurrency control

Optimistic concurrency assumes conflicts are relatively uncommon. A version column is used to detect whether another request changed the row after it was read.

Example wallet record:

```text
id | balance | version
1  | 10000   | 5
```

Two requests read version `5`. Request A updates the record and changes the version to `6`. Request B then attempts an update using version `5`; the update affects no row because the version is no longer current.

Example:

```sql
UPDATE wallets
SET balance = balance - 8000,
    version = version + 1
WHERE id = 1
  AND version = 5
  AND balance >= 8000;
```

The application must check the affected-row count. If no row was updated, it should treat the operation as a conflict or failed validation and respond appropriately. Do not silently overwrite newer data.

### 3.3 Choosing a strategy

- Pessimistic locking can be useful when conflicts are costly and a row must be protected while the transaction runs.
- Optimistic concurrency can be useful when conflicts are less frequent and retrying a failed update is practical.
- The correct approach depends on database behavior, traffic, transaction length, and business rules.

## 4. Idempotency

### 4.1 Definition

An operation is idempotent when repeating the same logical request does not create additional unintended effects.

This is especially important for payments. A user sends a payment request for ৳1,000. The server processes it, but the response is lost because the network times out. The client retries. Without idempotency, the server may process the payment twice and charge ৳2,000.

The user intended one payment of ৳1,000, not two.

### 4.2 Idempotency key

The client can attach a unique key to the logical operation:

```http
POST /api/payments
Idempotency-Key: payment-123
Content-Type: application/json
```

The server should associate the key with the request and its result.

First request:

1. Receive the key.
2. Check whether it has already been used.
3. If new, reserve/process it safely.
4. Store the outcome associated with the key.
5. Return the result.

Retry with the same key:

1. Find the existing key.
2. Confirm it represents the same logical request.
3. Do not repeat the financial effect.
4. Return the previously stored result or current operation status.

### 4.3 Important design details

- Enforce uniqueness of the key in persistent storage.
- Scope keys appropriately, for example by user/account and operation.
- Store a request hash or equivalent details so the same key cannot be reused with a different amount or recipient.
- Make the key claim and financial state change safe under concurrent duplicate requests.
- Define how long keys and results are retained.
- Decide how in-progress requests and failures are represented.
- Do not assume an HTTP retry is a new business operation.

**Core invariant:** One logical operation and one idempotency key should create at most one financial effect.

## 5. Ledger and double-entry accounting

A ledger records financial movements. Instead of relying only on a mutable `wallet.balance`, the system stores entries describing why and how money moved.

Example: Alice sends ৳1,000 to Bob.

```text
Transaction: TXN-1001

Alice account
  Debit   ৳1,000

Bob account
  Credit  ৳1,000
```

For a balanced double-entry ledger:

```text
Total Debit = Total Credit
```

### 5.1 Why a ledger matters

A ledger supports:

- Financial history.
- Auditability.
- Reconciliation.
- Dispute investigation.
- Financial integrity.
- Understanding how a current balance was produced.

It answers not only “What is the balance now?” but also “Which recorded movements caused the balance to change?”

### 5.2 Wallet balance vs ledger

| Wallet balance | Ledger |
|---|---|
| Stores or exposes a current balance | Stores financial entries and movements |
| Useful for fast balance reads | Useful for history, audit, reconciliation, and investigation |
| May be maintained as a derived or cached value | Provides the underlying movement records |

A production design may use both. If a balance is stored for fast reads, the system needs a reliable way to keep it consistent with the ledger and to detect discrepancies.

### 5.3 Example ledger-entry structure

```text
ledger_entries
--------------
id
transaction_id
account_id
entry_type       -- debit or credit
amount
currency
created_at
```

Use precise monetary representation, such as integer minor units or an appropriate fixed-precision decimal type. Avoid binary floating-point for money calculations.

## 6. Webhooks

A webhook is an HTTP event notification sent by an external system to your application.

Example:

```text
Payment Provider
      |
      | "Payment Completed" event
      v
Your API
      |
      v
Validate and process event
```

A payment provider may notify your system when a payment succeeds, fails, or changes state. Your application can then update the related transaction.

### 6.1 Never trust a webhook body by itself

A request containing:

```json
{ "status": "SUCCESS" }
```

does not prove that a real payment succeeded. An attacker could attempt to send a fabricated request.

A safer processing flow is:

1. Receive the webhook.
2. Verify its signature according to the provider's documented protocol.
3. Validate the event type and required fields.
4. Confirm the event relates to a known payment/order.
5. Check event idempotency.
6. Apply a valid state transition.
7. Record the result for audit and reconciliation.

### 6.2 Signature verification

A provider may send a payload and a signature. Your application verifies the signature using the provider's documented method and secret/public key.

- Valid signature: continue to event validation.
- Invalid signature: reject the request and record an appropriate security event.

Use the exact verification procedure required by the provider. Do not invent your own signature format or skip verification because a payload looks familiar.

### 6.3 Webhook idempotency

Providers may retry webhook delivery when your endpoint times out or does not respond as expected. The same event may arrive more than once.

Use a stable provider event identifier, such as `event_id`, when available. Persist processed event identifiers with a uniqueness constraint so duplicate deliveries do not create duplicate financial effects.

**Core rule:** One external event should produce one financial effect, even if delivery happens multiple times.

## 7. Reconciliation

Reconciliation means comparing financial records across systems, such as your database and a payment provider's records.

Example:

```text
Your database:       ৳100,000
Payment provider:     ৳99,000
                     ----------
Difference:            ৳1,000
```

The mismatch must be detected and investigated. Possible causes include:

- Failed or partially processed transactions.
- Duplicate transactions.
- Missing or delayed webhooks.
- Refunds.
- Provider failures.
- Different processing or settlement times.

Reconciliation should identify mismatches rather than silently changing records to make totals appear equal. Investigation and correction should be traceable.

## 8. Outbox Pattern

### 8.1 The dual-write problem

Suppose an application updates a database record and then publishes an event to a message broker:

```text
Database update
      |
      v
COMMIT
      |
      X
Event publishing failed
```

The database has changed, but the event was not published. Another service may never learn about the change.

### 8.2 How the Outbox Pattern helps

Write the business update and an outbox event in the same database transaction:

```sql
BEGIN;

-- Update the financial/business record.
-- Insert an event into the outbox table.

COMMIT;
```

A separate worker reads pending outbox rows and publishes them to the message broker. The worker marks or tracks events as published according to the design.

This makes the database change and the intent to publish the event atomic. The worker and consumers must still handle retries and duplicate delivery safely.

## 9. Secure money-transfer flow

A transfer endpoint might be:

```http
POST /api/transfers
```

A conceptual processing order:

1. Authenticate the caller.
2. Authorize access to the sender wallet.
3. Validate input, amount, currency, and recipient.
4. Validate sender and receiver accounts.
5. Check applicable transaction limits.
6. Claim/check the idempotency key.
7. Begin a database transaction.
8. Lock or safely version-check the sender wallet.
9. Check the available balance.
10. Debit the sender.
11. Credit the receiver.
12. Create balanced ledger entries.
13. Insert an outbox event if downstream processing is needed.
14. Commit.
15. Record the appropriate audit event and return the result.

The exact order and transaction boundaries depend on the architecture. The important requirement is that validation, idempotency, concurrency control, balance changes, and ledger records work together so duplicate or concurrent requests cannot create incorrect money movement.

## 10. Secure payment flow

A typical external payment lifecycle may look like this:

```text
Client
  |
API Gateway
  |
Authentication and Authorization
  |
Input Validation
  |
Create payment / transaction record
  |
Idempotency
  |
Database + Outbox
  |
Worker
  |
Payment Provider
  |
Provider Webhook
  |
Signature Verification
  |
Event Validation + Webhook Idempotency
  |
Transaction State Update
  |
Reconciliation
```

Do not mark a payment successful simply because the client says it succeeded. Use the trusted provider response/webhook and the provider's documented status model. Handle pending, failed, successful, refunded, and unknown states deliberately.

## 11. Common failure scenarios

| Failure | Risk | Main controls |
|---|---|---|
| Duplicate payment after timeout | Customer charged twice | Idempotency key and stored result |
| Concurrent withdrawals | Balance becomes incorrect | Database transaction, locking, concurrency control |
| Fake webhook | Forged payment status | Signature verification and event validation |
| Database crash | Partial or uncertain operation | ACID transaction, recovery, backups |
| Sensitive data leak | Private data exposed | Data minimization, masking, secure logging |

## 12. Financial invariants

An invariant is a condition that must remain true.

### Balance invariant

```text
Balance >= 0
```

This applies when the business does not permit negative balances.

### Ledger invariant

```text
Total Debit = Total Credit
```

This applies to a balanced double-entry ledger.

### Idempotency invariant

```text
One logical request
       |
       v
One financial effect
```

### Authorization invariant

```text
Unauthorized user
       |
       v
Cannot access protected financial data
```

These invariants should influence database design, API design, transaction boundaries, tests, and monitoring.

## 13. Testing strategy

FinTech systems need failure-path tests, not only happy-path tests.

| Test | Setup | Expected result |
|---|---|---|
| Normal transfer | Balance ৳10,000; transfer ৳1,000 | Correct debit and credit |
| Duplicate request | Submit the same logical request twice with the same key | One financial effect |
| Concurrent withdrawal | Two withdrawals arrive simultaneously | Correct final balance; no overspending |
| Insufficient balance | Balance ৳500; transfer ৳1,000 | Operation fails; no partial debit |
| Invalid webhook | Send an invalid signature | Request rejected |
| Replay webhook | Deliver the same event ID again | No duplicate effect |
| Database failure | Force transaction failure | Rollback or safely recover |
| Unauthorized access | User A requests User B's financial data | Access denied |

Also test uncertain outcomes: for example, simulate a server committing a transaction but losing the response before the client receives it. Retrying with the same idempotency key should not create a second payment.

## 14. Practical mini-project

Build a Mini FinTech Wallet System.

### Suggested stack

- Frontend: React or Next.js.
- Backend: Node.js and Express.js.
- Database: PostgreSQL.

### Core features

- User registration and login.
- Wallet creation and balance view.
- Deposit and withdrawal flows.
- Transfers between wallets.
- Transaction history.
- Ledger entries.
- Idempotency-key handling.
- Audit records.
- A simulated payment-provider webhook.

### Suggested tables

```text
users
-----
id (PK)
name
email
phone
created_at

wallets
-------
id (PK)
user_id (FK)
currency
balance
version
created_at

transactions
------------
id (PK)
reference
sender_wallet_id
receiver_wallet_id
amount
currency
status
idempotency_key
created_at

ledger_entries
--------------
id (PK)
transaction_id (FK)
wallet_id (FK)
entry_type
amount
created_at

idempotency_keys
----------------
id (PK)
key (UNIQUE)
request_hash
response
created_at

outbox_events
-------------
id (PK)
event_type
payload
status
created_at
```

The source material also identifies audit logs as a useful table. Add fields such as actor, action, resource type, resource ID, result, metadata, and timestamp. Apply appropriate access restrictions and avoid storing secrets or unnecessary personal data in metadata.

### Implementation roadmap

1. **Basic wallet:** CRUD, database design, validation, registration, login, wallet, deposit, and withdrawal.
2. **Transfer:** transfer between two wallets; learn ACID transactions and balance validation.
3. **Concurrency:** run two withdrawals at the same time; study race conditions, isolation, and locking.
4. **Idempotency:** submit the same transfer request multiple times; verify one financial effect.
5. **Ledger:** create debit/credit entries and transaction references.
6. **Audit:** record who performed what action, on which resource, when, and with what result.
7. **Webhook:** build a fake provider and implement signature verification, event validation, and webhook idempotency.
8. **Reliability/security:** add rate limiting, authorization, secret management, secure logging, and recovery tests.

## 15. Interview questions

1. What are the four ACID properties?
2. Explain atomicity with a money-transfer example.
3. What is a race condition?
4. How can two concurrent withdrawals cause an incorrect balance?
5. What is pessimistic locking?
6. What is optimistic concurrency control?
7. What is idempotency?
8. Why is idempotency important in payment systems?
9. How should an idempotency key be stored and validated?
10. What is a ledger?
11. Why use double-entry bookkeeping?
12. What is the difference between a wallet balance and ledger entries?
13. What is a webhook?
14. How do you verify a payment webhook?
15. Why must webhook processing be idempotent?
16. What is reconciliation?
17. What problem does the Outbox Pattern solve?
18. How would you design a secure money-transfer API?

## 16. Final mental model

When money moves, think in this order:

```text
Identify the caller
       |
Authorize the action
       |
Validate the request
       |
Protect against duplicate requests
       |
Control concurrent access
       |
Apply atomic database changes
       |
Record balanced ledger entries
       |
Publish reliable events
       |
Verify external events
       |
Reconcile financial records
       |
Test failure and recovery paths
```

**Takeaway:** A financial transaction is not safe merely because an API returned success. It must remain correct under retries, concurrency, external-service failures, and recovery.
