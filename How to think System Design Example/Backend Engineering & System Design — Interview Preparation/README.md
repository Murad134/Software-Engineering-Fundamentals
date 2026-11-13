# System Design – Complete Study Notes

> A practical collection of System Design concepts, database design, concurrency control, distributed systems, asynchronous processing, and real-world application architecture.

---

# Table of Contents

## Part 1: Train Ticket Booking System

1. [Booking Lifecycle](#1-booking-lifecycle)
2. [Booking Creation and Seat Hold](#2-booking-creation-and-seat-hold)
3. [Payment Initiation and Verification](#3-payment-initiation-and-verification)
4. [Booking Confirmation](#4-booking-confirmation)
5. [Ticket Generation and Notification](#5-ticket-generation-and-notification)
6. [Double Booking Prevention](#6-double-booking-prevention)
7. [10-Minute Hold and Expiry Mechanism](#7-10-minute-hold-and-expiry-mechanism)
8. [Late Payment and Delayed Webhook](#8-late-payment-and-delayed-webhook)
9. [Booking Cancellation and Refund](#9-booking-cancellation-and-refund)
10. [PostgreSQL Important Queries](#10-postgresql-important-queries)
11. [Database Constraints and Indexes](#11-database-constraints-and-indexes)

## Part 2: Concurrency and Database Concepts

12. [Concurrency and Race Condition](#12-concurrency-and-race-condition)
13. [Mutex – Mutual Exclusion](#13-mutex--mutual-exclusion)
14. [Database Transaction](#14-database-transaction)
15. [ACID Properties](#15-acid-properties)
16. [Row-Level Locking](#16-row-level-locking)
17. [Deadlock](#17-deadlock)
18. [Deadlock Prevention and Recovery](#18-deadlock-prevention-and-recovery)

## Part 3: Distributed System Components

19. [API Gateway](#19-api-gateway)
20. [Message Broker – Kafka / RabbitMQ](#20-message-broker--kafka--rabbitmq)
21. [Queue and Worker](#21-queue-and-worker)
22. [Asynchronous Processing](#22-asynchronous-processing)
23. [Idempotency](#23-idempotency)
24. [Transactional Outbox Pattern](#24-transactional-outbox-pattern)
25. [Outbox Publisher](#25-outbox-publisher)
26. [Event Processing Worker](#26-event-processing-worker)
27. [Atomic Job Claim](#27-atomic-job-claim)
28. [In-Processing Mutex](#28-in-processing-mutex)
29. [Dead Letter Queue](#29-dead-letter-queue)
30. [Retry and Failure Recovery](#30-retry-and-failure-recovery)

## Part 4: Ride Booking System (Pathao-like)

31. [Map and Location Requirements](#31-map-and-location-requirements)
32. [Map SDK](#32-map-sdk)
33. [Pickup and Destination Coordinates](#33-pickup-and-destination-coordinates)
34. [Nearby Driver Search – Redis GEO](#34-nearby-driver-search--redis-geo)
35. [Road Distance and ETA – Routing API](#35-road-distance-and-eta--routing-api)
36. [Driver Live Tracking – WebSocket](#36-driver-live-tracking--websocket)
37. [Ride Assignment Consistency](#37-ride-assignment-consistency)

## Part 5: File Storage System (Google Drive-like)

38. [Metadata](#38-metadata)
39. [Storage Quota](#39-storage-quota)
40. [Multipart Upload](#40-multipart-upload)
41. [Uploaded Object](#41-uploaded-object)
42. [Quota Finalization](#42-quota-finalization)
43. [Queue and Worker in File Storage](#43-queue-and-worker-in-file-storage)
44. [Failure Recovery](#44-failure-recovery)

## Part 6: Real-Time Messaging and Video Calling

45. [Kafka / RabbitMQ](#45-kafka--rabbitmq)
46. [Delivery Worker](#46-delivery-worker)
47. [Redis Presence and Connection Mapping](#47-redis-presence-and-connection-mapping)
48. [WebSocket](#48-websocket)
49. [Call Signaling Service](#49-call-signaling-service)
50. [SDP – Session Description Protocol](#50-sdp--session-description-protocol)
51. [ICE Candidates](#51-ice-candidates)
52. [WebRTC](#52-webrtc)
53. [STUN Server](#53-stun-server)
54. [TURN Server](#54-turn-server)

## Part 7: Video Streaming System

55. [CDN – Content Delivery Network](#55-cdn--content-delivery-network)
56. [Object Storage](#56-object-storage)
57. [Multipart Upload](#57-multipart-upload-1)
58. [Message Queue](#58-message-queue)
59. [FFmpeg Transcoding](#59-ffmpeg-transcoding)
60. [HLS / MPEG-DASH](#60-hls--mpeg-dash)
61. [Event Processing Worker](#61-event-processing-worker)
62. [Redis Cache](#62-redis-cache)

## Part 8: Interview Preparation

63. [Double Booking Prevention](#63-double-booking-prevention)
64. [ACID Properties](#64-acid-properties)
65. [Deadlock](#65-deadlock)
66. [Golden Rule of Payment Processing](#66-golden-rule-of-payment-processing)
67. [Cron Job](#67-cron-job)

---

# Part 1: Train Ticket Booking System

## 1. Booking Lifecycle

একটি Train Ticket Booking System-এ Booking এবং Booking Confirmation দুটি আলাদা বিষয়।

**Booking Creation:** Payment করার আগেই Passenger-এর জন্য নির্দিষ্ট Seat সাময়িকভাবে Hold করা হয়।

**Booking Confirmation:** Payment সফলভাবে Verify হওয়ার পর Booking Confirm করা হয় এবং Seat স্থায়ীভাবে BOOKED করা হয়।

ধরো, একজন Passenger ঢাকা থেকে যশোর যাওয়ার জন্য চারটি Seat বুক করতে চান।

System প্রথমে যাচাই করবে Seat-গুলো Available কি না। Available হলে সেগুলো ১০ মিনিটের জন্য Hold করবে। এরপর Passenger Payment করবেন।

Payment সফল হলে Booking Confirm হবে। আর Payment না করলে নির্ধারিত সময় শেষে Booking Expire হবে এবং Seat আবার Available হয়ে যাবে।

### Complete Booking Flow

```text
Passenger
    |
    v
Train Search
    |
    v
Select Seats
    |
    v
Booking Service
    |
    v
Check Seat Availability
    |
    v
Create PENDING_PAYMENT Booking
    |
    v
Hold Seats (10 Minutes)
    |
    v
Initiate Payment
    |
    v
Payment Gateway
    |
    v
Verify Payment
    |
    v
Booking Confirmation
    |
    v
Seat Status = BOOKED
    |
    v
Create Ticket Record
    |
    v
Outbox Event
    |
    v
Ticket Processing Worker
    |
    v
Generate PDF / QR Code
    |
    v
Send SMS / Email
```

### Main Booking Status

| Status | Meaning |
|---|---|
| PENDING_PAYMENT | Booking তৈরি হয়েছে, Payment অপেক্ষমাণ |
| CONFIRMED | Payment Verify হয়েছে এবং Booking Confirm |
| EXPIRED | Payment Deadline শেষ হয়েছে |
| CANCELLED | Booking বাতিল করা হয়েছে |
| REFUND_PENDING | Refund প্রক্রিয়া অপেক্ষমাণ |
| REFUNDED | Refund সফল হয়েছে |

### Main Seat Status

| Status | Meaning |
|---|---|
| AVAILABLE | Seat বুক করার জন্য খালি |
| HELD | Seat সাময়িকভাবে একজন Passenger-এর জন্য সংরক্ষিত |
| BOOKED | Seat Confirmed Booking-এর অধীনে রয়েছে |

মনে রাখবে: Booking Status এবং Seat Status আলাদা Entity-এর State। তাই দুটিকে একই Status হিসেবে বিবেচনা করা উচিত নয়।

---

## 2. Booking Creation and Seat Hold

Booking Creation হলো Payment-এর আগের ধাপ, যেখানে Passenger-এর জন্য Seat সাময়িকভাবে Reserve করা হয়।

ধরো, Passenger A1, A2, A3 এবং A4—এই চারটি Seat বুক করতে চান।

### How It Works

1. Passenger Seat নির্বাচন করে Booking API-তে Request পাঠাবেন।
2. Booking Service PostgreSQL Database-এ Transaction শুরু করবে।
3. নির্বাচিত Seat-এর Row Lock করা হবে।
4. যাচাই করা হবে সব Seat একই Trip-এর এবং AVAILABLE কি না।
5. Server-side Fare Calculation করা হবে।
6. একটি PENDING_PAYMENT Booking তৈরি করা হবে।
7. চারটি Seat-কে HELD করা হবে।
8. প্রতিটি Seat-এর Hold Expiry একই Deadline অনুযায়ী সেট করা হবে।
9. সব কাজ সফল হলে Transaction COMMIT হবে।

### Example Booking Data

```json
{
  "bookingId": "booking-123",
  "userId": "user-456",
  "tripId": "trip-101",
  "status": "PENDING_PAYMENT",
  "totalAmount": 1600,
  "expiresAt": "2026-11-13T10:10:00Z"
}
```

### Why Do We Use Seat Hold?

Payment সম্পন্ন করার জন্য Passenger-কে কিছু সময় দিতে হয়।

যদি Seat Hold না করা হয়, তাহলে একজন Passenger Payment করার সময় অন্য Passenger একই Seat বুক করে ফেলতে পারেন।

তাই Payment সম্পন্ন হওয়ার আগে Seat-কে সাময়িকভাবে HELD রাখা হয়।

**Important:** Payment Gateway-এর সঙ্গে যোগাযোগ করার আগে Seat Hold Transaction COMMIT করতে হবে। Payment শেষ হওয়া পর্যন্ত Database Transaction খোলা রাখা যাবে না।

---

## 3. Payment Initiation and Verification

Payment Initiation হলো এমন একটি প্রক্রিয়া, যেখানে Booking তৈরি হওয়ার পর Passenger-কে Payment করার সুযোগ দেওয়া হয়।

### How It Works

1. Booking Service Booking ID এবং Total Amount Payment Service-এ পাঠাবে।
2. Payment Service একটি Payment Record তৈরি করবে।
3. Payment Gateway-এর API ব্যবহার করে Payment Session বা Checkout URL তৈরি করা হবে।
4. Passenger Gateway-এর মাধ্যমে Payment সম্পন্ন করবেন।
5. Gateway Payment Result Backend-এ Webhook পাঠাবে।
6. Backend Webhook Signature যাচাই করবে।
7. Gateway API ব্যবহার করে প্রয়োজনে Payment Status পুনরায় Verify করবে।
8. Payment Amount, Currency, Booking Reference এবং Transaction ID মিলিয়ে দেখা হবে।

### Example Payment Record

```json
{
  "paymentId": "payment-123",
  "bookingId": "booking-123",
  "amount": 1600,
  "status": "SUCCEEDED",
  "gatewayTransactionId": "txn-789"
}
```

### Why Is Payment Verification Important?

Frontend থেকে Payment Successful বলে Request এলেই Booking Confirm করা যাবে না।

কারণ Client-side Request পরিবর্তন করা সম্ভব।

তাই Payment Gateway-এর Authentic Response এবং Transaction Reference Verify করার পরই Booking Confirmation শুরু করতে হবে।

মনে রাখবে: Payment Gateway-এর Redirect URL Payment Success-এর চূড়ান্ত প্রমাণ নয়। Server-to-server verification গুরুত্বপূর্ণ।

---

## 4. Booking Confirmation

Booking Confirmation হলো Payment সফলভাবে Verify হওয়ার পর Booking এবং Seat-এর State চূড়ান্ত করার প্রক্রিয়া।

### Confirmation Transaction

Booking Service PostgreSQL Transaction ব্যবহার করে নিচের কাজগুলো করবে:

1. BEGIN — Database Transaction শুরু।
2. সংশ্লিষ্ট Booking Row Lock করবে।
3. Booking Status PENDING_PAYMENT কি না যাচাই করবে।
4. Hold Expiry এখনো কার্যকর কি না যাচাই করবে।
5. Payment Reference, Amount এবং Status Verify করবে।
6. Seat Ownership এবং Seat Status যাচাই করবে।
7. Booking Status CONFIRMED করবে।
8. Seat Status BOOKED করবে।
9. Ticket Record তৈরি করবে।
10. একই Transaction-এ Outbox Event Insert করবে।
11. COMMIT করবে।

কোনো Database Operation ব্যর্থ হলে ROLLBACK করতে হবে।

### Expected Result

```text
Booking Status = CONFIRMED

Seat Status = BOOKED

Ticket Status = PENDING_ISSUANCE
```

### Why Do We Use One Transaction?

ধরো, Booking CONFIRMED হলো, কিন্তু Seat BOOKED হলো না।

এতে Database-এ Inconsistent State তৈরি হবে।

তাই Booking Update, Seat Update এবং Ticket Record Creation একই Database Transaction-এ করতে হবে।

**Important:** Ticket Record Database-এ তৈরি করা এবং PDF/QR Code Generate করা দুটি আলাদা কাজ।

Ticket Record একই Transaction-এ তৈরি হতে পারে। কিন্তু PDF Generation এবং SMS/Email Sending Background Processing-এর মাধ্যমে হবে।

---

## 5. Ticket Generation and Notification

Booking Confirm হওয়ার পর Passenger-এর জন্য Ticket তৈরি করতে হয়।

### How It Works

1. Booking Service Ticket Record তৈরি করে।
2. একই Transaction-এ `TICKET_PROCESSING_REQUESTED` Outbox Event Insert করে।
3. Outbox Publisher Event Message Broker-এ Publish করে।
4. Ticket Processing Worker Event Consume করে।
5. Worker Ticket Information সংগ্রহ করে।
6. PDF এবং QR Code Generate করে।
7. Ticket Status ISSUED করে।
8. Notification Worker Passenger-কে SMS বা Email পাঠায়।

### Why Use Asynchronous Processing?

PDF Generation এবং SMS/Email Sending-এর জন্য সময় লাগতে পারে।

এই কাজগুলো API Request-এর মধ্যে করলে Passenger-কে দীর্ঘ সময় অপেক্ষা করতে হবে।

তাই Background Worker ব্যবহার করে Ticket Generation এবং Notification আলাদাভাবে সম্পন্ন করা হয়।

---

## 6. Double Booking Prevention

Double Booking হলো এমন একটি সমস্যা, যেখানে একই Trip-এর একই Seat একাধিক Passenger-এর নামে বরাদ্দ হয়ে যায়।

ধরো, A1 Seat মাত্র একটি Available আছে।

ঠিক একই সময়ে User A এবং User B A1 Seat বুক করার Request পাঠালেন।

### Unsafe Implementation

```javascript
const seat = await findSeat(seatId);

if (seat.status === "AVAILABLE") {
    await updateSeat(seatId, "HELD");
}
```

### Why Is This Unsafe?

দুইটি Request একই সময়ে Database থেকে AVAILABLE Status পড়তে পারে।

এরপর দুইজনই Seat Update করার চেষ্টা করতে পারেন।

এতে Race Condition তৈরি হয়।

### Correct Solution

1. Database Transaction শুরু করতে হবে।
2. Requested Seat Row-গুলো Lock করতে হবে।
3. Seat Availability যাচাই করতে হবে।
4. একটি Booking Record তৈরি করতে হবে।
5. সব Requested Seat HELD করতে হবে।
6. প্রয়োজনীয় Booking-Seat Relationship তৈরি করতে হবে।
7. সব সফল হলে COMMIT করতে হবে।
8. কোনো Seat Unavailable হলে ROLLBACK করতে হবে।

### Example SQL

```sql
BEGIN;

SELECT id, status
FROM trip_seats
WHERE trip_id = 101
  AND id IN (101, 102, 103, 104)
ORDER BY id
FOR UPDATE;

-- Application verifies:
-- 1. Exactly four seats were found.
-- 2. All seats belong to the requested trip.
-- 3. All seats are AVAILABLE.

-- Create booking.
-- Update all seats to HELD.
-- Create booking-seat relationships.

COMMIT;
```

**Important:** `SELECT ... FOR UPDATE` ব্যবহার করলেই সম্পূর্ণ Double Booking Prevention নিশ্চিত হয় না। Application-level validation, conditional update এবং Database Constraints-ও প্রয়োজন।

---

## 7. 10-Minute Hold and Expiry Mechanism

Passenger Booking তৈরি করার পর Payment করার জন্য ১০ মিনিট সময় পাবেন।

### Example Timeline

| Time | Event |
|---|---|
| 10:00 AM | Booking Created |
| 10:00 AM | Four Seats HELD |
| 10:03 AM | Payment Initiated |
| 10:06 AM | Payment Successful |
| 10:06 AM | Booking CONFIRMED |
| 10:06 AM | Seats BOOKED |

Alternative scenario:

| Time | Event |
|---|---|
| 10:00 AM | Booking Created |
| 10:00 AM | Four Seats HELD |
| 10:10 AM | Payment Deadline Expired |
| 10:10 AM | Booking EXPIRED |
| 10:10 AM | Seats AVAILABLE |

### How It Works

Booking তৈরি হওয়ার সময় Database Time ব্যবহার করে Expiry নির্ধারণ করা হবে।

```sql
NOW() + INTERVAL '10 minutes'
```

Frontend Countdown দেখাতে পারে, কিন্তু Expiry-এর Authority থাকবে Backend এবং Database-এর হাতে।

### Expiry Worker

Expiry Worker নির্দিষ্ট সময় পরপর Expired Booking খুঁজে বের করে।

```sql
SELECT id
FROM bookings
WHERE status = 'PENDING_PAYMENT'
  AND expires_at <= NOW();
```

এই Query শুধু Candidate Booking খুঁজে দেয়। এটি একা নিরাপদভাবে Expiry সম্পন্ন করে না।

### Safe Expiry Process

1. Expired Booking Candidate খুঁজে বের করা।
2. প্রয়োজন হলে Database Transaction-এর বাইরে Payment Status Verify করা।
3. Transaction শুরু করে Booking Row Lock করা।
4. Booking এখনো PENDING_PAYMENT কি না যাচাই করা।
5. Expiry Deadline পার হয়েছে কি না যাচাই করা।
6. Payment Success হলে Reconciliation করা।
7. Unpaid Booking-কে EXPIRED করা।
8. সংশ্লিষ্ট HELD Seat-গুলো AVAILABLE করা।
9. Seat Ownership Clear করা।
10. Transaction COMMIT করা।

একাধিক Worker একই Booking Process করার চেষ্টা করলে Row Lock এবং Conditional State Transition ব্যবহার করতে হবে।

### Why Is Expiry Worker Important?

Passenger Payment না করেই Browser বন্ধ করে দিতে পারেন।

এতে Seat যদি চিরকাল HELD অবস্থায় থাকে, তাহলে অন্য Passenger সেটি বুক করতে পারবেন না।

এ ধরনের সমস্যাকে Stale Data বা Orphaned Lock বলা যায়।

Expiry Worker নির্ধারিত সময় শেষে Seat Release করে এই সমস্যা সমাধান করে।

---

## 8. Late Payment and Delayed Webhook

Late Payment হলো এমন একটি পরিস্থিতি, যেখানে Booking Expire হওয়ার পর Payment Gateway থেকে Payment Success Event আসে।

### Problem Scenario

ধরো:

| Time | Event |
|---|---|
| 10:00:00 | User A চারটি Seat Hold করলেন |
| 10:09:58 | User A Payment Successful করলেন |
| 10:10:00 | Expiry Worker Booking EXPIRED করল |
| 10:10:02 | User B একই Seat বুক করলেন |
| 10:10:05 | User A-এর Payment Success Webhook এল |

এখন User A-এর Payment সফল, কিন্তু Seat অন্য Passenger-এর কাছে বরাদ্দ হয়ে গেছে।

এ অবস্থায় Booking Service সরাসরি User A-এর Booking CONFIRMED করতে পারবে না।

### Solution: Payment and Booking Reconciliation

**Step 1: Payment Verification**

Webhook Signature Verify করতে হবে।

প্রয়োজনে Payment Gateway API থেকে Transaction Status Verify করতে হবে।

**Step 2: Database Locking**

Expiry Worker এবং Payment Processing একই Booking Update করতে চাইলে Row-Level Lock ব্যবহার করতে হবে।

**Step 3: Booking Eligibility Check**

Booking-এর বর্তমান Status, Expiry এবং Seat Ownership যাচাই করতে হবে।

**Step 4: Alternative Seat Allocation**

যদি Business Policy অনুমতি দেয় এবং একই Fare/Class-এর অন্য Seat Available থাকে, তাহলে নতুন Reservation Flow-এর মাধ্যমে Alternative Seat দেওয়া যেতে পারে।

**Step 5: Refund Workflow**

অন্য Seat না থাকলে Refund শুরু করতে হবে।

### Important Business Policy

Expired Booking স্বয়ংক্রিয়ভাবে Confirm করা উচিত নয়।

Seat এখনো Available থাকলেও নতুন Reservation Flow শুরু করা বেশি নিরাপদ।

Seat অন্য Passenger-এর কাছে বরাদ্দ হয়ে গেলে পুরোনো Booking Confirm করা যাবে না।

---

## 9. Booking Cancellation and Refund

Booking Cancellation এবং Refund দুটি আলাদা Process।

Booking Cancel হলেই টাকা স্বয়ংক্রিয়ভাবে ফেরত যায় না।

### Pending Booking Cancellation

1. Booking Row Lock করতে হবে।
2. User Ownership যাচাই করতে হবে।
3. Booking Status PENDING_PAYMENT কি না যাচাই করতে হবে।
4. Booking CANCELLED করতে হবে।
5. সংশ্লিষ্ট HELD Seat Release করতে হবে।
6. Transaction COMMIT করতে হবে।

### Confirmed Booking Cancellation

Confirmed Booking Cancel করলে Refund Policy অনুসরণ করতে হবে।

### Refund Workflow

```text
Payment Successful
       |
       v
Booking Cancellation / Late Payment
       |
       v
Refund Eligibility Check
       |
       v
REFUND_PENDING
       |
       v
Refund Request to Gateway
       |
       v
Gateway Refund Processing
       |
       v
Verify Refund Result
       |
       v
REFUNDED
```

### Refund Status

| Status | Meaning |
|---|---|
| REFUND_PENDING | Refund Request Process হওয়ার অপেক্ষায় |
| REFUND_PROCESSING | Gateway Refund Process করছে |
| REFUNDED | Refund সফল |
| REFUND_FAILED | Refund ব্যর্থ হয়েছে |

### Important Rules

- Refund করার আগে Payment সফল ছিল কি না যাচাই করতে হবে।
- Gateway Refund API ব্যবহার করতে হবে।
- প্রতিটি Refund-এর জন্য Unique Idempotency Key ব্যবহার করতে হবে।
- একই Refund Request বারবার এলে Duplicate Refund করা যাবে না।
- Refund Status আলাদাভাবে Track করতে হবে।

মনে রাখবে: Database-এ REFUNDED লিখলেই Passenger-এর টাকা ফেরত যায় না। Gateway থেকে Refund Confirmation পাওয়ার পরই Refund Successful হিসেবে Mark করতে হবে।

---

# Part 2: Concurrency and Database Concepts

## 12. Concurrency and Race Condition

Concurrency হলো এমন একটি অবস্থা, যেখানে একাধিক Task একই সময়ে বা Overlapping সময়ে Execute হয়।

ধরো, একটি Train Ticket Booking System-এ হাজার হাজার Passenger একই সময়ে Seat বুক করার Request পাঠাচ্ছেন।

এখানে একাধিক Request একই Database Row Access করতে পারে।

### Race Condition কী?

Race Condition হলো এমন একটি সমস্যা, যেখানে একাধিক Concurrent Operation-এর Execution Order-এর ওপর নির্ভর করে Final Result পরিবর্তিত হতে পারে।

### Example

একটি Seat Available আছে।

```text
User A                  User B
  |                       |
  v                       v
Read AVAILABLE        Read AVAILABLE
  |                       |
  v                       v
Update HELD           Update HELD
  |                       |
  v                       v
Booking Created       Booking Created
```

ফলে একই Seat একাধিক Passenger-এর নামে বরাদ্দ হতে পারে।

### Solution

- Database Transaction
- Row-Level Locking
- Atomic Conditional Update
- Unique Constraints
- Proper Isolation

---

## 13. Mutex – Mutual Exclusion

Mutex-এর পূর্ণরূপ Mutual Exclusion।

Mutex হলো Concurrent Programming-এর একটি গুরুত্বপূর্ণ Locking Mechanism।

সহজ কথায়, এটি একটি Digital Lock।

যখন একাধিক Thread বা Process একই Shared Resource Access বা Modify করতে চায়, তখন Race Condition প্রতিরোধ করতে Mutex ব্যবহার করা হয়।

### How Mutex Works

ধরো, A1 Seat মাত্র একটি Available আছে।

User Rahim এবং Karim একই সময়ে Seat বুক করার Request পাঠালেন।

**Step 1: Lock Acquire**

Rahim প্রথমে Mutex Lock পেলেন।

**Step 2: Critical Section**

Rahim Seat Availability যাচাই করলেন এবং Seat Hold করলেন।

**Step 3: Wait / Block**

Karim Lock নিতে চাইলেন, কিন্তু Lock ইতিমধ্যে Rahim-এর কাছে রয়েছে।

তাই Karim-কে অপেক্ষা করতে হবে।

**Step 4: Unlock**

Rahim-এর কাজ শেষ হলে Lock Release হবে।

**Step 5: Next Request**

Karim Lock পেয়ে Seat Status যাচাই করবেন।

তিনি দেখবেন Seat ইতিমধ্যে HELD হয়ে গেছে।

তাই তাঁর Booking Request প্রত্যাখ্যান করা হবে।

### Mutex vs Database Row Lock

| Mutex | Database Row Lock |
|---|---|
| Concurrent Access নিয়ন্ত্রণ করে | Database Row-এর Concurrent Modification নিয়ন্ত্রণ করে |
| সাধারণত Thread-level Lock | Database Transaction-level Lock |
| In-memory হতে পারে | Database দ্বারা পরিচালিত |
| একাধিক Server-এর মধ্যে Share নাও হতে পারে | Shared Database ব্যবহারকারী Server-গুলোর জন্য কার্যকর |

**Important:** Node.js বা অন্য Backend-এর In-Memory Mutex আলাদা Server Instance-এর মধ্যে Shared নয়। Distributed Application-এ Database Lock বা Distributed Lock প্রয়োজন হতে পারে।

মনে রাখবে: Train Booking System-এ শুধু Mutex নয়, Database Transaction এবং Row-Level Locking ব্যবহার করাই বেশি গুরুত্বপূর্ণ।

---

## 14. Database Transaction

Database Transaction হলো এক বা একাধিক Database Operation-এর একটি Logical Unit of Work।

Transaction নিশ্চিত করে যে নির্দিষ্ট Database Operation-গুলো একসঙ্গে সফল হবে অথবা ব্যর্থ হলে Rollback করা হবে।

### Example

ধরো, একজন Passenger চারটি Seat বুক করতে চান।

Transaction-এর মধ্যে:

1. চারটি Seat Lock করা।
2. Seat Availability যাচাই করা।
3. Booking তৈরি করা।
4. চারটি Seat HELD করা।
5. Booking-Seat Relationship তৈরি করা।

সব সফল হলে COMMIT করতে হবে।

কোনো Operation ব্যর্থ হলে ROLLBACK করতে হবে।

### SQL Example

```sql
BEGIN;

UPDATE bookings
SET status = 'CONFIRMED'
WHERE id = 1
  AND status = 'PENDING_PAYMENT';

-- Verify affected row count.

UPDATE trip_seats
SET status = 'BOOKED'
WHERE booking_id = 1
  AND status = 'HELD';

-- Verify expected seat count.

COMMIT;
```

কোনো Validation বা Update ব্যর্থ হলে:

```sql
ROLLBACK;
```

### Why Use Transactions?

- Data Consistency বজায় রাখতে।
- Partial Booking প্রতিরোধ করতে।
- Concurrent Update নিরাপদ করতে।
- একাধিক Related Operation Atomicভাবে সম্পন্ন করতে।

---

## 15. ACID Properties

ACID হলো Database Transaction-এর চারটি গুরুত্বপূর্ণ Property।

- A – Atomicity
- C – Consistency
- I – Isolation
- D – Durability

### 15.1 Atomicity – সব হবে, না হলে কিছুই হবে না

Atomicity নিশ্চিত করে একটি Transaction-এর সব Operation সফল হবে, অথবা কোনো Operation স্থায়ীভাবে Apply হবে না।

Example:

Passenger চারটি Seat বুক করতে চান।

A1, A2, A3 Available, কিন্তু A4 অন্য Passenger Hold করে রেখেছেন।

এক্ষেত্রে A1, A2, A3 Reserve করে রেখে দেওয়া যাবে না।

পুরো Transaction Rollback করতে হবে।

**Interview Answer:**

"Atomicity ensures that all four seats are reserved together, or none of them are reserved."

### 15.2 Consistency – Database Rules ঠিক রাখা

Consistency নিশ্চিত করে প্রতিটি Successful Transaction-এর পর Database Constraints এবং Business Rules বজায় থাকে।

Example:

- একই Trip-এর একই Seat একাধিক Active Booking-এ থাকবে না।
- Confirmed Booking-এর Valid Seat Allocation থাকতে হবে।
- Total Fare Server-side Calculate হতে হবে।
- Expired Booking-এর Seat সঠিকভাবে Release করতে হবে।

**Interview Answer:**

"Consistency ensures that every successful transaction preserves database constraints and business rules."

### 15.3 Isolation – Concurrent Request নিরাপদ রাখা

Isolation নিশ্চিত করে একাধিক Concurrent Transaction পরস্পরের কাজের কারণে অসামঞ্জস্যপূর্ণ ফলাফল তৈরি করতে পারবে না।

Example:

User A এবং User B একই সময়ে A1 Seat বুক করতে চান।

Row-Level Locking ব্যবহার করলে একজন প্রথমে Seat Lock করবেন।

অন্যজন অপেক্ষা করবেন এবং পরবর্তী সময়ে নতুন Status যাচাই করবেন।

ফলে একই Seat দুজনকে বরাদ্দ করা যাবে না।

**Interview Answer:**

"Isolation prevents concurrent users from successfully reserving the same seat. I would use row-level locking or atomic conditional updates inside a transaction."

### 15.4 Durability – Commit করা Data স্থায়ী থাকা

Durability নিশ্চিত করে Transaction সফলভাবে COMMIT হলে Data Database-এ স্থায়ীভাবে সংরক্ষিত থাকে।

Example:

Passenger-এর Booking Successfully Confirm হয়েছে।

এরপর Application Server Restart হলেও Committed Booking Data হারিয়ে যাওয়ার কথা নয়।

**Interview Answer:**

"Durability ensures that confirmed bookings and their committed database changes survive application crashes."

### Important Note

ACID একটি Database Transaction-এর সীমার মধ্যে কাজ করে।

Payment Gateway এবং আলাদা Microservice-এর Database-সহ সম্পূর্ণ Distributed Workflow একটি সাধারণ ACID Transaction নয়।

এর জন্য Saga Pattern, Outbox Pattern, Retry, Idempotency এবং Reconciliation ব্যবহার করা যেতে পারে।

---

## 16. Row-Level Locking

Row-Level Locking হলো Database-এর এমন একটি Mechanism, যা নির্দিষ্ট Row-এর Concurrent Modification নিয়ন্ত্রণ করে।

PostgreSQL-এ:

```sql
SELECT *
FROM trip_seats
WHERE id = 101
FOR UPDATE;
```

এই Query Transaction শেষ না হওয়া পর্যন্ত নির্বাচিত Row Lock করে রাখে।

### How It Works

1. Transaction A Seat 101 Lock করে।
2. Transaction B একই Seat Lock করতে চাইলে অপেক্ষা করে।
3. Transaction A কাজ শেষ করে COMMIT করে।
4. Transaction B Lock পায়।
5. Transaction B নতুন State যাচাই করে।

### Why Use Row-Level Locking?

- Concurrent Booking নিয়ন্ত্রণ করতে।
- Double Booking প্রতিরোধ করতে।
- একই Resource-এর Concurrent Update নিরাপদ করতে।
- Database Consistency বজায় রাখতে।

### Important Note

`FOR UPDATE` Transaction-এর মধ্যে ব্যবহার করতে হবে।

Payment Gateway Call-এর সময় Database Lock ধরে রাখা উচিত নয়।

---

## 17. Deadlock

Deadlock হলো এমন একটি অবস্থা, যেখানে দুই বা ততোধিক Transaction একে অপরের Lock করা Resource-এর জন্য অপেক্ষা করে এবং কেউই সামনে এগোতে পারে না।

### Example

ধরো, দুটি Passenger একই সময়ে Seat 1 এবং Seat 2 বুক করতে চান।

```text
Transaction A          Transaction B

Lock Seat 1             Lock Seat 2

Wait Seat 2             Wait Seat 1

       \                   /
        \                 /
         Circular Wait
              |
              v
           Deadlock
```

### Four Necessary Conditions of Deadlock

Deadlock তৈরি হওয়ার জন্য সাধারণত চারটি শর্ত একসঙ্গে পূরণ হতে হয়।

#### 1. Mutual Exclusion

একটি Resource একই সময়ে একজন ব্যবহার করতে পারবেন।

Example: একটি Seat একবারে একজন Passenger-কে বরাদ্দ করা যাবে।

#### 2. Hold and Wait

একটি Transaction ইতিমধ্যে একটি Resource Lock করে রেখেছে এবং অন্য Resource-এর জন্য অপেক্ষা করছে।

Example: Transaction A Seat 1 Lock করে Seat 2-এর জন্য অপেক্ষা করছে।

#### 3. No Preemption

কোনো Transaction-এর Lock করা Resource জোর করে সরিয়ে নেওয়া যায় না।

Resource সাধারণত Transaction নিজে Release করলে বা Database Transaction Abort করলে মুক্ত হয়।

#### 4. Circular Wait

দুই বা ততোধিক Transaction একে অপরের Resource-এর জন্য Circularভাবে অপেক্ষা করছে।

Example:

- A অপেক্ষা করছে B-এর Lock-এর জন্য।
- B অপেক্ষা করছে A-এর Lock-এর জন্য।

ফলে Deadlock তৈরি হয়।

---

## 18. Deadlock Prevention and Recovery

Deadlock সম্পূর্ণভাবে অসম্ভব করে দেওয়া সবসময় সহজ নয়। তবে সঠিক Design দিয়ে এর ঝুঁকি কমানো যায়।

### 1. Consistent Locking Order

সব Transaction-এ Resource একই Order-এ Lock করতে হবে।

Example:

```text
Passenger A Request: [DF, C3]

Passenger B Request: [C3, DF]
```

Backend Seat ID অনুযায়ী Sort করবে।

```text
Passenger A: C3 → DF

Passenger B: C3 → DF
```

এখন উভয় Transaction একই Locking Order অনুসরণ করছে।

এতে Circular Wait-এর ঝুঁকি কমে।

### 2. Keep Transactions Short

Transaction-এর মধ্যে অপ্রয়োজনীয় Operation রাখা যাবে না।

বিশেষ করে Payment Gateway বা External API Call-এর সময় Database Transaction খোলা রাখা যাবে না।

### 3. Deadlock Detection

PostgreSQL Deadlock শনাক্ত করতে পারে এবং সাধারণত একটি Transaction Abort করে।

Application-কে Deadlock Error Handle করতে হবে।

### 4. Retry with Exponential Backoff

Deadlock Error হলে সীমিত সংখ্যক Retry করা যেতে পারে।

প্রতিবার Retry-এর আগে কিছুটা বেশি সময় অপেক্ষা করা হয়।

Example:

```text
Attempt 1: Wait 100 ms

Attempt 2: Wait 200 ms

Attempt 3: Wait 400 ms
```

প্রতিটি Retry-তে পুরো Transaction নতুন করে শুরু করতে হবে।

**Interview Answer:**

"I would prevent deadlocks by acquiring database locks in a consistent order, keeping transactions short, and handling deadlock errors with limited retries and exponential backoff."

---

# Part 3: Distributed System Components

## 19. API Gateway

API Gateway হলো Client Application এবং Backend Services-এর মধ্যে একটি Entry Point।

এটি Client-এর Request গ্রহণ করে এবং প্রয়োজন অনুযায়ী সঠিক Backend Service-এ পাঠায়।

উদাহরণ:

- Amazon API Gateway
- Kong
- NGINX
- Spring Cloud Gateway

### How It Works

ধরো, একটি Train Ticket Booking Application-এ Passenger Login করতে চান।

1. Client API Gateway-তে Request পাঠায়।
2. Gateway Authentication Check করতে পারে।
3. Rate Limiting প্রয়োগ করতে পারে।
4. Request-এর Route অনুযায়ী নির্দিষ্ট Backend Service নির্বাচন করে।
5. Backend Service Request Process করে।
6. Response Gateway-এর মাধ্যমে Client-এর কাছে ফিরে আসে।

### Why Use API Gateway?

- Central Entry Point তৈরি করতে।
- Authentication এবং Authorization পরিচালনা করতে।
- Request Routing করতে।
- Rate Limiting করতে।
- Logging এবং Monitoring করতে।
- Client ও Internal Services-এর মধ্যে Coupling কমাতে।

### Important Note

API Gateway মূলত Client Request Routing এবং Cross-cutting Concern পরিচালনা করে।

Payment Gateway থেকে Webhook সাধারণত নির্দিষ্ট Backend Webhook Endpoint-এ আসে। API Gateway সেই Request Route করতে পারে, কিন্তু Payment Notification-এর Business Logic Booking বা Payment Service-এ থাকবে।

---

## 20. Message Broker – Kafka / RabbitMQ

Kafka এবং RabbitMQ হলো Message Broker Technology।

এগুলো এক Service থেকে অন্য Service-এ Message বা Event পাঠাতে এবং Asynchronous Communication পরিচালনা করতে সাহায্য করে।

### Examples

- Apache Kafka
- RabbitMQ
- Amazon SQS

### How It Works

ধরো, Passenger একটি Ticket বুক করলেন।

1. Booking Service Booking Confirm করে।
2. Booking Service Event Publish করে।
3. Message Broker Event গ্রহণ করে।
4. Ticket Worker Event Consume করে।
5. Ticket Generate করে।
6. Notification Worker Notification পাঠায়।

### Why Use Message Broker?

- Service-এর মধ্যে Coupling কমাতে।
- Asynchronous Communication করতে।
- High Traffic Handle করতে।
- Retry এবং Failure Handling করতে।
- Worker আলাদাভাবে Scale করতে।

### Kafka vs RabbitMQ

| Kafka | RabbitMQ |
|---|---|
| Distributed Event Streaming Platform | Message Broker |
| Topic এবং Partition ব্যবহার করে | Exchange এবং Queue ব্যবহার করে |
| Event Replay ও Stream Processing-এ উপযোগী | Task Queue ও Message Routing-এ উপযোগী |
| Consumer Group ব্যবহার করে | Consumer এবং Acknowledgement ব্যবহার করে |

মনে রাখবে: Kafka এবং RabbitMQ দুটিই Messaging-এর জন্য ব্যবহৃত হয়, কিন্তু তাদের Architecture এবং Delivery Model এক নয়।

---

## 21. Queue and Worker

### Queue কী?

Queue হলো এমন একটি ব্যবস্থা, যেখানে পরবর্তীতে Process করতে হবে এমন Job বা Message অপেক্ষমাণ থাকে।

Example:

একজন Passenger Ticket বুক করার পর নিচের কাজগুলো Queue-তে পাঠানো যেতে পারে:

- Ticket PDF Generation
- QR Code Generation
- SMS Sending
- Email Sending

### Worker কী?

Worker হলো একটি Background Process, যা Queue থেকে Job গ্রহণ করে এবং নির্দিষ্ট কাজ সম্পন্ন করে।

### How They Work Together

```text
Application
     |
     v
Create Job
     |
     v
Message Queue
     |
     v
Worker 1
Worker 2
Worker 3
     |
     v
Process Jobs
     |
     v
Update Result
```

### Why Use Queue and Worker?

- Main API Request দ্রুত সম্পন্ন করতে।
- Heavy Processing Background-এ করতে।
- Multiple Worker ব্যবহার করতে।
- Retry এবং Failure Handling করতে।
- Processing Load আলাদাভাবে Scale করতে।

**Important:** একাধিক Worker একই Job Process করার চেষ্টা করতে পারে। তাই Job Claim, Idempotency এবং Retry Policy প্রয়োজন।

---

## 22. Asynchronous Processing

Asynchronous Processing হলো এমন একটি পদ্ধতি, যেখানে Main Request-এর Response দেওয়ার আগে সব কাজ সম্পন্ন করার প্রয়োজন হয় না।

### Example

একজন Passenger Ticket বুক করলেন।

Booking Confirm হওয়ার পর Ticket PDF Generate এবং SMS পাঠাতে কয়েক সেকেন্ড সময় লাগতে পারে।

এই কাজগুলো API Request-এর মধ্যে না করে Background Worker-এর মাধ্যমে সম্পন্ন করা যায়।

### How It Works

1. API Main Business Operation সম্পন্ন করে।
2. প্রয়োজনীয় Event Queue-তে পাঠানো হয়।
3. Client-কে দ্রুত Response দেওয়া হয়।
4. Worker Background-এ Job Process করে।
5. Processing Result Database-এ Update হয়।

### Why Use Asynchronous Processing?

- API Response Time কমাতে।
- Heavy Processing আলাদা করতে।
- High Traffic Handle করতে।
- Worker Independently Scale করতে।
- Temporary Failure-এর ক্ষেত্রে Retry করতে।

---

## 23. Idempotency

Idempotency হলো এমন একটি বৈশিষ্ট্য, যেখানে একই Operation একাধিকবার Execute হলেও অনিচ্ছাকৃতভাবে Duplicate Effect তৈরি হয় না।

### Example

ধরো, Passenger Payment করার Request পাঠালেন।

Network Problem-এর কারণে Response Passenger-এর কাছে পৌঁছাল না।

Passenger একই Request আবার পাঠালেন।

Idempotency না থাকলে একাধিক Payment Record বা Duplicate Payment তৈরি হতে পারে।

### How It Works

1. Client একটি Unique Idempotency Key পাঠায়।
2. Backend Key Database-এ সংরক্ষণ করে।
3. Request আগে Process হয়েছে কি না যাচাই করে।
4. আগে Process হয়ে থাকলে আগের Result Return করে।
5. নতুন Request হলে Operation Process করে।

### Example

```http
POST /api/bookings
Idempotency-Key: booking-request-123
```

### Why Use Idempotency?

- Duplicate Booking প্রতিরোধ করতে।
- Duplicate Payment প্রতিরোধ করতে।
- Duplicate Refund প্রতিরোধ করতে।
- Webhook Retry নিরাপদ করতে।
- Background Job পুনরায় Process করা নিরাপদ করতে।

মনে রাখবে: Idempotency মানে Request একবারই আসবে এমন নয়। বরং একই Request বারবার এলেও System সঠিক Result বজায় রাখবে।

---

## 24. Transactional Outbox Pattern

Transactional Outbox Pattern হলো Database এবং Message Broker-এর মধ্যে Reliable Event Delivery নিশ্চিত করার একটি Design Pattern।

### Problem

ধরো, Booking Service একটি Booking Confirm করল।

এরপর Event Kafka-তে Publish করার চেষ্টা করল।

কিন্তু Database Commit সফল হলেও Kafka Publish ব্যর্থ হলো।

এখন Booking Confirm হয়েছে, কিন্তু Ticket Service কোনো Event পেল না।

### Solution

Outbox Pattern ব্যবহার করা।

### How It Works

1. Booking Service Database Transaction শুরু করে।
2. Booking CONFIRMED করে।
3. Seat BOOKED করে।
4. Outbox Table-এ Event Insert করে।
5. Transaction COMMIT করে।
6. Outbox Publisher Pending Event খুঁজে বের করে।
7. Message Broker-এ Publish করে।
8. সফল Publish হলে Outbox Event-এর Status Update করে।

### Example Outbox Table

| Column | Responsibility |
|---|---|
| id | Event ID |
| aggregate_id | Booking ID |
| event_type | Event Type |
| payload | Event Data |
| status | PENDING / PUBLISHED |
| created_at | Event Creation Time |
| published_at | Publish Time |

### Why Use Outbox Pattern?

- Database Commit এবং Event Creation Atomic করতে।
- Event হারিয়ে যাওয়ার ঝুঁকি কমাতে।
- Reliable Event Delivery করতে।
- Service-এর মধ্যে Loose Coupling রাখতে।

**Important:** Outbox Publisher একই Event একাধিকবার Publish করতে পারে। তাই Consumer-এর Idempotency প্রয়োজন।

---

## 25. Outbox Publisher

Outbox Publisher হলো একটি Background Component, যা Database-এর Outbox Table থেকে Event সংগ্রহ করে Message Broker-এ Publish করে।

### How It Works

1. Publisher Pending Event খুঁজে বের করে।
2. Event Claim করে।
3. Kafka বা RabbitMQ-তে Publish করে।
4. Publish সফল হলে Event Status PUBLISHED করে।
5. ব্যর্থ হলে Retry করে।

### Why Use Outbox Publisher?

- Database-এ তৈরি Event Message Broker-এ পৌঁছে দিতে।
- Failed Publish পুনরায় চেষ্টা করতে।
- Event Delivery Reliable করতে।
- Database এবং Message Broker-এর মধ্যে Coordination করতে।

### Important Note

Database Commit এবং Message Publish একসঙ্গে সাধারণ ACID Transaction নয়।

তাই Publisher Crash করলে একই Event আবার Publish হতে পারে। এজন্য Consumer-কে Idempotent হতে হবে।

---

## 26. Event Processing Worker

Event Processing Worker হলো একটি Background Component, যা Message Broker থেকে Event গ্রহণ করে এবং Event অনুযায়ী Business Logic Execute করে।

### How It Works

ধরো, একজন Passenger Ticket বুক করলেন।

1. Booking Service Booking Confirm করে।
2. Outbox Publisher Event Publish করে।
3. Message Broker Event সংরক্ষণ করে।
4. Event Processing Worker Event Consume করে।
5. Event Type এবং Payload যাচাই করে।
6. প্রয়োজন অনুযায়ী Ticket Processing Job তৈরি করে।
7. Ticket Worker Ticket Generate করে।
8. Processing Result Database-এ Save হয়।

### Why Use Event Processing Worker?

- Background Processing করতে।
- Main API থেকে Heavy Workload সরিয়ে নিতে।
- Multiple Service-এর মধ্যে Asynchronous Communication করতে।
- Worker Independently Scale করতে।
- Retry এবং Failure Handling করতে।

**Interview Answer:**

"Event Processing Workers consume events from a message broker and execute the required business logic asynchronously, helping services scale independently."

---

## 27. Atomic Job Claim

Atomic Job Claim হলো এমন একটি Mechanism, যেখানে একাধিক Worker একই Job Process করার চেষ্টা করলেও কেবল একজন Worker সফলভাবে Job Claim করতে পারে।

### Problem

ধরো, একটি Queue-তে 100টি Job রয়েছে এবং 10টি Worker কাজ করছে।

একাধিক Worker একই Job Select করলে Duplicate Processing হতে পারে।

### How It Works

1. Database-এ Job তৈরি হয়।
2. Job Status PENDING থাকে।
3. একাধিক Worker Pending Job খোঁজে।
4. Worker Atomic Operation-এর মাধ্যমে Job Claim করে।
5. Job Status PROCESSING হয়।
6. Worker Job Process করে।
7. কাজ শেষ হলে COMPLETED করে।

### PostgreSQL Example

```sql
WITH selected_job AS (
    SELECT id
    FROM jobs
    WHERE status = 'PENDING'
    ORDER BY created_at
    FOR UPDATE SKIP LOCKED
    LIMIT 1
)
UPDATE jobs
SET status = 'PROCESSING',
    locked_at = NOW()
WHERE id = (SELECT id FROM selected_job)
RETURNING *;
```

### Why Use Atomic Job Claim?

- Duplicate Processing কমাতে।
- Multiple Worker-এর মধ্যে Job Distribute করতে।
- Concurrent Job Claim নিরাপদ করতে।
- Worker Coordination করতে।

মনে রাখবে: শুধু SELECT করে পরে UPDATE করলে Race Condition হতে পারে। তাই Claim Operation Atomic হওয়া জরুরি।

---

## 28. In-Processing Mutex

In-Processing Mutex হলো এমন একটি Locking Mechanism, যা একই Resource বা Job একই সময়ে একাধিক Worker Process করা থেকে বিরত রাখতে সাহায্য করে।

### How It Works

1. Worker একটি Job গ্রহণ করে।
2. Job-এর জন্য Lock নেওয়ার চেষ্টা করে।
3. Lock পাওয়া গেলে Processing শুরু করে।
4. অন্য Worker একই Lock নিতে চাইলে অপেক্ষা করে বা ব্যর্থ হয়।
5. Processing শেষ হলে Lock Release করা হয়।

### Why Use It?

- Concurrent Processing নিয়ন্ত্রণ করতে।
- Duplicate Processing কমাতে।
- Shared Resource নিরাপদ রাখতে।
- Race Condition প্রতিরোধ করতে।

### Important Note

Distributed System-এ শুধু In-Memory Mutex যথেষ্ট নয়।

একাধিক Server থাকলে Redis Lock বা Database Lock ব্যবহার করা যেতে পারে।

Lock-এর ক্ষেত্রে Expiration, Ownership এবং Safe Release গুরুত্বপূর্ণ।

**Important:** Distributed Lock-এর Expiry ও Network Failure-এর কারণে Lock হারিয়ে যেতে পারে। Critical Resource-এর ক্ষেত্রে Fencing Token বা Database-Level Conditional Update-ও বিবেচনা করতে হবে।

---

## 29. Dead Letter Queue

Dead Letter Queue (DLQ) হলো এমন একটি Queue, যেখানে বারবার Processing Failure হওয়া Message বা Event সংরক্ষণ করা হয়।

### How It Works

1. Worker Message গ্রহণ করে।
2. Processing শুরু করে।
3. Failure হলে Retry Policy অনুযায়ী পুনরায় চেষ্টা করে।
4. নির্ধারিত Retry Limit শেষ হলে Message DLQ-তে পাঠানো হয়।
5. Developer বা Monitoring System Failure বিশ্লেষণ করে।
6. সমস্যা সমাধানের পর প্রয়োজন হলে Message পুনরায় Process করা হয়।

### Why Use DLQ?

- Failed Message আলাদা রাখতে।
- Main Queue পরিষ্কার রাখতে।
- Processing Failure Debug করতে।
- Retry Limit পরিচালনা করতে।
- Failed Event পুনরায় Process করতে।

### Important Note

সব Failure একই রকম নয়।

Temporary Network Failure হলে Retry করা যায়।

কিন্তু Invalid Payload হলে বারবার Retry করেও সফল হওয়ার সম্ভাবনা কম।

---

## 30. Retry and Failure Recovery

Failure Recovery হলো কোনো Operation ব্যর্থ হলে System-কে পুনরায় সঠিক অবস্থায় ফিরিয়ে আনার প্রক্রিয়া।

### Common Failure Scenarios

| Problem | Possible Solution |
|---|---|
| Network Failure | Retry |
| Duplicate Webhook | Idempotency |
| Worker Crash | Job Reclaim |
| Message Processing Failure | Retry / DLQ |
| Payment Status Unknown | Reconciliation |
| Refund Failure | Refund Retry |
| Database Commit Failure | Transaction Rollback |
| Event Publish Failure | Outbox Retry |

### Why Is Failure Recovery Important?

Distributed System-এ Network Failure, Server Crash, Timeout এবং External Service Failure স্বাভাবিক ঘটনা।

তাই শুধু Happy Path Design করলেই হবে না।

প্রতিটি গুরুত্বপূর্ণ Operation-এর জন্য Retry, Idempotency, Timeout এবং Recovery Strategy রাখতে হবে।

---

# Part 4: Ride Booking System (Pathao-like)

## 31. Map and Location Requirements

Pathao-এর মতো Ride Booking System-এ Passenger-এর Pickup ও Destination নির্বাচন, Nearby Driver Search, Route Calculation, Live Tracking এবং Ride Assignment পরিচালনা করতে বিভিন্ন Technology প্রয়োজন হয়।

### Requirement and Solution

| Requirement | Possible Solution |
|---|---|
| Map Display | Map SDK |
| Pickup Selection | Latitude / Longitude |
| Destination Selection | Latitude / Longitude |
| Nearby Driver Search | Redis GEO |
| Road Distance | Routing API |
| ETA Calculation | Routing API |
| Driver Live Tracking | Location Service + WebSocket |
| Ride Assignment | PostgreSQL Transaction / Atomic Update |

---

## 32. Map SDK

Map SDK হলো একটি Software Development Kit, যা Application-এর মধ্যে Map Display এবং Map Interaction তৈরি করতে সাহায্য করে।

### Examples

- Google Maps SDK
- Mapbox SDK

### How It Works

1. Frontend Application-এ Map SDK Integrate করা হয়।
2. Passenger Map দেখতে পান।
3. Pickup এবং Destination Marker দেখানো হয়।
4. প্রয়োজন অনুযায়ী Route এবং Driver Location দেখানো হয়।

### Why Use Map SDK?

- Map Display করতে।
- Location Marker দেখাতে।
- Pickup এবং Destination Select করতে।
- Driver Location Visualize করতে।

মনে রাখবে: Map SDK মূলত Frontend-এর Map Display ও Interaction পরিচালনা করে। Ride Booking বা Driver Assignment-এর Business Logic এটি পরিচালনা করে না।

---

## 33. Pickup and Destination Coordinates

Coordinates হলো Geographic Location নির্দিষ্ট করার জন্য ব্যবহৃত Latitude এবং Longitude-এর দুটি মান।

### Example

```json
{
  "pickup": {
    "latitude": 23.8103,
    "longitude": 90.4125
  },
  "destination": {
    "latitude": 23.8223,
    "longitude": 90.3654
  }
}
```

### How It Works

1. Passenger Map থেকে Pickup Select করেন।
2. Passenger Destination Select করেন।
3. Frontend Coordinates সংগ্রহ করে।
4. API Request-এর মাধ্যমে Backend-এ পাঠায়।
5. Backend এই Coordinates ব্যবহার করে Driver Search, Distance Calculation এবং Fare Estimation করতে পারে।

### Why Use Coordinates?

- নির্দিষ্ট Location শনাক্ত করতে।
- Nearby Driver Search করতে।
- Distance Calculate করতে।
- Routing API-তে Location পাঠাতে।

মনে রাখবে: Gulshan 2-এর মতো Location Name User Interface-এ দেখানো যায়। কিন্তু Location-based Calculation-এর জন্য Latitude এবং Longitude বেশি উপযোগী।

---

## 34. Nearby Driver Search – Redis GEO

Redis GEO হলো Redis-এর Geospatial Functionality, যা Geographic Coordinates সংরক্ষণ এবং নির্দিষ্ট Location-এর কাছাকাছি অন্য Location খুঁজে পেতে সাহায্য করে।

### How It Works

1. Driver App GPS থেকে Coordinates সংগ্রহ করে।
2. Driver Location Backend-এর Location Service-এ পাঠায়।
3. Location Service Redis GEO-তে Latest Location Update করে।
4. Passenger Ride Request করেন।
5. Pickup Coordinates অনুযায়ী Nearby Driver Search করা হয়।
6. Driver Availability এবং Vehicle Type যাচাই করা হয়।
7. উপযুক্ত Driver-কে Ride Assign করা হয়।

### Flow

```text
Passenger Pickup Coordinates
             |
             v
      Location Service
             |
             v
          Redis GEO
             |
             v
       Nearby Drivers
             |
             v
       Availability Check
             |
             v
       Driver Assignment
```

### Why Use Redis GEO?

- Geographic Radius-এর মধ্যে Driver খুঁজতে।
- Frequent Location Update Handle করতে।
- Nearby Driver Search দ্রুত করতে।
- Location Service-এর Load পরিচালনা করতে।

**Important:** কাছাকাছি থাকা মানেই Driver Available বা সবচেয়ে উপযুক্ত নয়। Driver Availability, Vehicle Type, Road Distance এবং ETA বিবেচনা করতে হবে।

---

## 35. Road Distance and ETA – Routing API

Routing API হলো এমন একটি API, যা Pickup এবং Destination Coordinates ব্যবহার করে Road Route, Road Distance এবং Estimated Travel Time প্রদান করে।

### Examples

- Google Maps Routes API
- Mapbox Directions API

### How It Works

1. Backend Pickup এবং Destination Coordinates গ্রহণ করে।
2. Routing API-তে Request পাঠায়।
3. API Route, Distance এবং ETA ফেরত দেয়।
4. Backend এই তথ্য Fare Estimation এবং Journey Information দেখানোর জন্য ব্যবহার করে।

### Example Response

```json
{
  "distanceMeters": 8500,
  "duration": "1200s"
}
```

এখানে:

- `distanceMeters`: ৮,৫০০ মিটার বা ৮.৫ কিলোমিটার।
- `duration`: ১,২০০ সেকেন্ড বা প্রায় ২০ মিনিট।

### Why Use Routing API?

- Road Distance নির্ণয় করতে।
- Estimated Travel Time বের করতে।
- Route দেখাতে।
- Fare Estimation করতে।

মনে রাখবে: দুটি Coordinates-এর সরল ভৌগোলিক দূরত্ব এবং Road Distance এক নয়। Haversine Formula সরল দূরত্ব আনুমানিক হিসাব করতে পারে, কিন্তু Road Distance ও ETA-এর জন্য Routing API ব্যবহার করা হয়।

---

## 36. Driver Live Tracking – Location Service + WebSocket

Location Service হলো Backend-এর এমন একটি Service, যা Driver-এর Location Update গ্রহণ, Process এবং প্রয়োজন অনুযায়ী সংরক্ষণ করে।

WebSocket হলো Client এবং Server-এর মধ্যে Persistent, Bidirectional Communication Channel তৈরি করার Technology।

### How It Works

1. Driver App GPS থেকে বর্তমান Coordinates সংগ্রহ করে।
2. Driver App Location Service-এ Location Update পাঠায়।
3. Location Service Latest Location সংরক্ষণ বা Cache করে।
4. Passenger-এর Active Ride থাকলে WebSocket-এর মাধ্যমে Location Update পাঠানো হয়।
5. Passenger App-এর Map-এ Driver Marker Update হয়।

### Why Use WebSocket?

- Real-time Location Update পাঠাতে।
- Repeated HTTP Polling কমাতে।
- Live Tracking Experience তৈরি করতে।
- Driver এবং Passenger-এর মধ্যে Real-time Communication করতে।

---

## 37. Ride Assignment Consistency

Ride Assignment হলো নির্দিষ্ট Ride-এর জন্য একজন Available Driver নির্বাচন এবং Assign করার প্রক্রিয়া।

### Problem

একই সময়ে দুটি Passenger একই Driver-কে Ride Assign করার চেষ্টা করতে পারেন।

যদি Driver Availability শুধু Read করে পরে Update করা হয়, তাহলে Race Condition তৈরি হতে পারে।

### Solution

Database Transaction এবং Atomic Conditional Update ব্যবহার করতে হবে।

Example:

```sql
UPDATE drivers
SET status = 'BUSY'
WHERE id = 101
  AND status = 'AVAILABLE'
RETURNING id;
```

যদি কোনো Row Return না হয়, তাহলে Driver আর Available নেই।

### Why Use Atomic Assignment?

- একই Driver-কে একাধিক Active Ride Assign হওয়া ঠেকাতে।
- Concurrent Ride Request Handle করতে।
- Driver Availability Consistent রাখতে।

---

# Part 5: File Storage System (Google Drive-like)

## 38. Metadata

Metadata হলো কোনো File-এর মূল Content ছাড়াও সেই File সম্পর্কে প্রয়োজনীয় তথ্য।

### Example

একটি `report.pdf` File-এর Metadata হতে পারে:

- File Name
- File Size
- File Type
- Owner ID
- Upload Time
- Folder ID
- Object Key
- File Version

### Where Is Metadata Stored?

সাধারণত PostgreSQL Database-এ Metadata রাখা হয়।

অন্যদিকে File-এর প্রকৃত Binary Content Object Storage-এ রাখা হয়।

### Why Use Metadata?

- File Search করতে।
- File Listing তৈরি করতে।
- Rename এবং Move করতে।
- Ownership যাচাই করতে।
- Sharing Permission পরিচালনা করতে।
- File Version Track করতে।

মনে রাখবে: Metadata হলো File সম্পর্কে তথ্য, File-এর প্রকৃত Content নয়।

---

## 39. Storage Quota

Storage Quota হলো একজন User সর্বোচ্চ কতটুকু Storage ব্যবহার করতে পারবেন তার নির্ধারিত সীমা।

### Example

ধরো, একজন User-এর Storage Limit ১৫ GB।

User ইতিমধ্যে ১০ GB ব্যবহার করেছেন।

তাহলে নতুন File Upload করার আগে System যাচাই করবে তাঁর পর্যাপ্ত Storage আছে কি না।

### Important Fields

| Field | Responsibility |
|---|---|
| storage_limit | Maximum Storage |
| used_bytes | Currently Used Storage |
| reserved_bytes | Ongoing Upload-এর জন্য Reserved Storage |

### How It Works

1. User Upload Request পাঠান।
2. Backend File Size যাচাই করে।
3. Database Transaction শুরু হয়।
4. Quota Available কি না যাচাই করা হয়।
5. প্রয়োজনীয় Storage `reserved_bytes`-এ যোগ করা হয়।
6. Transaction COMMIT হয়।
7. Upload সফল হলে Reserved Storage থেকে Used Storage-এ Transfer করা হয়।

### Why Use Storage Quota?

- User-এর Storage Limit বজায় রাখতে।
- অতিরিক্ত Storage ব্যবহার প্রতিরোধ করতে।
- Concurrent Upload নিরাপদ করতে।
- Storage Usage Track করতে।

**Important:** একাধিক Upload একই সময়ে শুরু হলেও যেন Quota অতিক্রম না হয়, সে জন্য Atomic Update বা Row-Level Lock ব্যবহার করতে হবে।

---

## 40. Multipart Upload

Multipart Upload হলো একটি বড় File-কে ছোট ছোট Part-এ ভাগ করে Object Storage-এ Upload করার পদ্ধতি।

### Example

ধরো, একটি Video-এর Size 100 GB।

একবারে পুরো File Upload করার পরিবর্তে একাধিক Part Upload করা যায়।

### How It Works

1. Backend Multipart Upload Session শুরু করে।
2. File-টি একাধিক Part-এ ভাগ করা হয়।
3. Part-গুলো আলাদাভাবে Upload করা হয়।
4. Failed Part পুনরায় Upload করা যায়।
5. সব Part Upload হলে Complete Multipart Upload Request পাঠানো হয়।
6. Object Storage Part-গুলো একত্র করে সম্পূর্ণ File তৈরি করে।

### Why Use Multipart Upload?

- বড় File Upload করতে।
- Parallel Upload করতে।
- Failed Part পুনরায় Upload করতে।
- Interrupted Upload Resume করতে।
- Upload Reliability বাড়াতে।

### Multipart Upload vs Video Segmentation

| Multipart Upload | Video Segmentation |
|---|---|
| File Upload-এর অংশ | Video Playback-এর অংশ |
| File Upload সহজ করে | Streaming সহজ করে |
| Part শেষে একটি Object তৈরি হয় | একাধিক Media Segment তৈরি হয় |
| Example: S3 Multipart Upload | Example: HLS Segment |

মনে রাখবে: Upload-এর জন্য File ভাগ করা এবং Streaming-এর জন্য Video ভাগ করা দুটি আলাদা কাজ।

---

## 41. Uploaded Object

Uploaded Object বলতে Object Storage-এ সংরক্ষিত File-এর প্রকৃত Binary Content-কে বোঝায়।

### Example

User `report.pdf` Upload করলে:

- PostgreSQL-এ File Name, Size, Owner ID এবং Object Key রাখা হবে।
- Object Storage-এ প্রকৃত PDF File সংরক্ষণ করা হবে।

### Example Storage Structure

```text
storage/
    |
    +--- user-123/
           |
           +--- report.pdf
           |
           +--- image.jpg
           |
           +--- video.mp4
```

### Why Use Object Storage?

- বড় File সংরক্ষণ করতে।
- Database থেকে File Content আলাদা রাখতে।
- বিপুল পরিমাণ File Scale করতে।
- File Access এবং Download পরিচালনা করতে।

Examples:

- Amazon S3
- Google Cloud Storage
- Azure Blob Storage

মনে রাখবে: PostgreSQL Metadata রাখে, আর Object Storage File Content রাখে।

---

## 42. Quota Finalization

Quota Finalization হলো File Upload সফল হওয়ার পর User-এর Storage Usage-এর হিসাব চূড়ান্ত করার প্রক্রিয়া।

### How It Works

ধরো, User 500 MB File Upload করছেন।

Upload শুরু হওয়ার সময়:

```text
reserved_bytes = reserved_bytes + 500 MB
```

Upload সফল হওয়ার পর:

```text
reserved_bytes = reserved_bytes - 500 MB

used_bytes = used_bytes + actual_file_size
```

এই পরিবর্তনগুলো একই Database Transaction-এ করতে হবে।

### Why Use Quota Finalization?

- Reserved Storage-এর হিসাব ঠিক রাখতে।
- Actual Storage Usage Update করতে।
- Failed Upload-এর Reserved Storage Release করতে।
- Concurrent Upload-এর সময় Quota Consistent রাখতে।

### Important Note

Upload ব্যর্থ হলে বা নির্ধারিত সময় শেষ হলে Reserved Storage Release করতে হবে।

---

## 43. Queue and Worker in File Storage

File Upload-এর পর কিছু কাজ Background-এ করা প্রয়োজন হতে পারে।

Example:

- Thumbnail Generation
- Image Compression
- Video Processing
- Notification Sending
- Temporary File Cleanup
- Storage Reconciliation

### Queue

Queue-তে Background Job সংরক্ষণ করা হয়।

### Worker

Worker Queue থেকে Job গ্রহণ করে Processing সম্পন্ন করে।

### Why Use Queue and Worker?

- API Response দ্রুত দিতে।
- Heavy Processing Background-এ করতে।
- Multiple Worker দিয়ে Processing Scale করতে।
- Failed Job Retry করতে।

---

## 44. Failure Recovery

Failure Recovery হলো Upload, Database Update বা Object Storage-এ সমস্যা হলে System-কে সঠিক অবস্থায় ফিরিয়ে আনার প্রক্রিয়া।

### Common Failure Scenarios

| Problem | Solution |
|---|---|
| Upload Failed | Retry |
| Object Uploaded, DB Failed | Reconciliation / Cleanup |
| DB Saved, Upload Failed | Reserved Quota Release |
| Multipart Upload Abandoned | Abort Incomplete Upload |
| Worker Failed | Job Retry |
| Quota Mismatch | Reconciliation |

### Reconciliation কী?

Reconciliation হলো PostgreSQL-এর Metadata এবং Object Storage-এর প্রকৃত অবস্থা তুলনা করে অসামঞ্জস্য শনাক্ত ও সংশোধন করার প্রক্রিয়া।

Example:

Database-এ একটি File-এর Metadata রয়েছে, কিন্তু Object Storage-এ File নেই।

Reconciliation Worker এই অসামঞ্জস্য শনাক্ত করতে পারে।

---

# Part 6: Real-Time Messaging and Video Calling

## 45. Kafka / RabbitMQ

Real-Time Messaging System-এ Kafka বা RabbitMQ Message Delivery-কে Asynchronous করতে ব্যবহার করা যেতে পারে।

### How It Works

1. User Message পাঠান।
2. Messaging Service Message Database-এ Save করে।
3. Delivery Event তৈরি হয়।
4. Event Message Broker-এ Publish হয়।
5. Delivery Worker Event Consume করে।
6. Recipient-এর কাছে Message পাঠানোর চেষ্টা করে।

### Why Use It?

- Message Delivery Asynchronous করতে।
- High Traffic Handle করতে।
- Multiple Worker ব্যবহার করতে।
- Retry এবং Failure Handling করতে।

ধরো, একই সময়ে ১,০০০ জন User Message পাঠালেন।

সব Delivery একটি API Request-এর মধ্যে সম্পন্ন না করে Queue এবং Multiple Worker ব্যবহার করা যায়।

---

## 46. Delivery Worker

Delivery Worker হলো Background Process, যা Message Broker থেকে Message Delivery Event Consume করে এবং Recipient-এর কাছে Message পাঠায়।

### How It Works

1. Worker Queue থেকে Event গ্রহণ করে।
2. Recipient ID সংগ্রহ করে।
3. Redis থেকে Recipient-এর Connection Information খুঁজে বের করে।
4. Recipient Online থাকলে WebSocket Gateway-এর মাধ্যমে Message পাঠায়।
5. প্রয়োজন অনুযায়ী Delivery Status Update করে।

### Why Use Delivery Worker?

- Main Messaging API-এর Load কমাতে।
- High Traffic Handle করতে।
- Parallel Delivery করতে।
- Retry এবং Failure Handling করতে।

**Interview Answer:**

"Delivery Workers process queued events in the background and help the system handle high traffic through parallel processing and retries."

---

## 47. Redis Presence and Connection Mapping

Redis হলো একটি Fast In-Memory Data Store।

Messaging System-এ Redis User Presence এবং Active WebSocket Connection Mapping সংরক্ষণ করতে ব্যবহার করা যেতে পারে।

### Example

ধরো, হাজার হাজার User Online রয়েছেন।

Delivery Worker-কে জানতে হবে:

- Recipient Online কি না?
- কোন WebSocket Gateway-তে তাঁর Connection রয়েছে?
- তাঁর Active Connection ID কী?

এই তথ্য Redis-এ রাখা যায়।

### Example Mapping

```text
user:123 -> gateway-1:connection-456

user:456 -> gateway-2:connection-789
```

### Why Use Redis?

- Fast Presence Lookup করতে।
- Active Connection খুঁজতে।
- PostgreSQL-এর Read Load কমাতে।
- Multiple WebSocket Gateway-এর মধ্যে Coordination করতে।

মনে রাখবে: Redis-এর Presence Data সাধারণত Temporary। Durable Message Data PostgreSQL-এর মতো Database-এ সংরক্ষণ করতে হবে।

---

## 48. WebSocket

WebSocket হলো এমন একটি Communication Technology, যার মাধ্যমে Client এবং Server-এর মধ্যে Persistent, Bidirectional Connection তৈরি হয়।

সহজভাবে বললে, একবার Connection তৈরি হলে প্রতিবার Message পাঠানোর জন্য নতুন HTTP Request করতে হয় না।

### How It Works

1. Client Server-এর সঙ্গে WebSocket Connection তৈরি করে।
2. Server Connection Maintain করে।
3. Client Message পাঠাতে পারে।
4. Server Real-time Message পাঠাতে পারে।
5. Connection বন্ধ না হওয়া পর্যন্ত Communication চলতে পারে।

### Why Use WebSocket?

- Real-time Message পাঠাতে।
- Delivery Receipt পাঠাতে।
- Read Receipt পাঠাতে।
- Online Status Update করতে।
- Incoming Call Notification পাঠাতে।
- Live Location Update করতে।

### WebSocket vs HTTP Polling

| WebSocket | HTTP Polling |
|---|---|
| Persistent Connection | Repeated HTTP Requests |
| Bidirectional Communication | সাধারণত Client Request করে |
| Real-time Push | Polling Interval-এর ওপর নির্ভরশীল |
| Frequent Updates-এর জন্য উপযোগী | Simple Periodic Updates-এর জন্য উপযোগী |

---

## 49. Call Signaling Service

Call Signaling Service হলো এমন একটি Service, যা Audio/Video Call শুরু করা, Accept/Reject করা এবং দুই User-এর মধ্যে Call Setup Coordinate করে।

### Main Responsibilities

- Call Initiation
- Call Acceptance
- Call Rejection
- SDP Offer Exchange
- SDP Answer Exchange
- ICE Candidate Exchange
- Call Termination

### How It Works

1. Caller Call Initiate করেন।
2. Signaling Service Receiver-কে Call Notification পাঠায়।
3. Receiver Call Accept করেন।
4. Caller এবং Receiver-এর মধ্যে SDP Offer ও Answer Exchange হয়।
5. ICE Candidates Exchange হয়।
6. WebRTC Connection তৈরি হয়।
7. Audio/Video Communication শুরু হয়।

### Why Use Call Signaling Service?

- Call Setup Coordinate করতে।
- SDP এবং ICE Information Exchange করতে।
- Call Accept/Reject পরিচালনা করতে।
- Call State Maintain করতে।

মনে রাখবে: Signaling Service Call Setup-এর Information আদান-প্রদান করে। এটি নিজে Actual Audio/Video Stream পাঠায় না।

---

## 50. SDP – Session Description Protocol

SDP হলো একটি Text-based Format, যা WebRTC Call-এর Media Capabilities এবং Configuration বর্ণনা করে।

### What Does SDP Contain?

- Audio Codec
- Video Codec
- Media Type
- Media Parameters
- Connection Information

### How It Works

1. Caller SDP Offer তৈরি করেন।
2. Receiver Offer গ্রহণ করেন।
3. Receiver Compatible Configuration অনুযায়ী SDP Answer তৈরি করেন।
4. Caller Answer গ্রহণ করেন।
5. দুই Device Media Configuration Negotiate করে।

### Why Use SDP?

- Audio/Video Capabilities জানাতে।
- Supported Codec নির্ধারণ করতে।
- Media Configuration Exchange করতে।
- WebRTC Connection Setup করতে।

মনে রাখবে: SDP নিজে Audio বা Video পাঠায় না। এটি Media Configuration Negotiation-এর জন্য ব্যবহৃত হয়।

---

## 51. ICE Candidates

ICE-এর পূর্ণরূপ Interactive Connectivity Establishment।

ICE Candidate হলো সম্ভাব্য Network Connection Path-এর তথ্য, যা WebRTC দুই Device-এর মধ্যে Connection তৈরি করতে ব্যবহার করে।

### Why Use ICE Candidates?

দুই User বিভিন্ন Network Environment-এ থাকতে পারেন।

যেমন:

- Wi-Fi
- Mobile Data
- NAT
- Firewall

এ অবস্থায় সরাসরি Connection তৈরি করা কঠিন হতে পারে।

ICE বিভিন্ন সম্ভাব্য Connection Path পরীক্ষা করতে সাহায্য করে।

### How It Works

1. Client সম্ভাব্য Network Address সংগ্রহ করে।
2. ICE Candidates Signaling Service-এর মাধ্যমে Exchange হয়।
3. দুই Device Candidate Connection পরীক্ষা করে।
4. উপযুক্ত Connection Path নির্বাচন করা হয়।
5. প্রয়োজন হলে TURN Relay ব্যবহার করা হয়।

---

## 52. WebRTC

WebRTC-এর পূর্ণরূপ Web Real-Time Communication।

WebRTC হলো এমন একটি Technology, যা Browser বা Mobile Application-এর মধ্যে Real-Time Audio এবং Video Communication Enable করে।

### How It Works

1. Signaling Service Call Setup Information Exchange করে।
2. SDP Offer এবং Answer Exchange হয়।
3. ICE Candidates Exchange হয়।
4. WebRTC Connection তৈরি হয়।
5. Audio/Video Stream আদান-প্রদান শুরু হয়।

### Why Use WebRTC?

- Real-Time Audio Call করতে।
- Video Call করতে।
- Peer-to-Peer Media Communication করতে।
- Low-Latency Media Communication করতে।

মনে রাখবে: Signaling Service Connection Setup করে, আর WebRTC Actual Audio/Video Communication পরিচালনা করে।

---

## 53. STUN Server

STUN-এর পূর্ণরূপ Session Traversal Utilities for NAT।

STUN Server Client-কে তার Public-Facing IP Address এবং Port সম্পর্কে জানতে সাহায্য করে।

### Why Use STUN?

দুই User বিভিন্ন Router বা NAT-এর পেছনে থাকতে পারেন।

STUN Network Address Discovery-তে সাহায্য করে এবং Direct Peer-to-Peer Connection তৈরির সম্ভাবনা বাড়ায়।

### How It Works

1. Client STUN Server-এ Request পাঠায়।
2. STUN Server Client-এর Public-Facing Address শনাক্ত করে।
3. Client সেই Information ICE Candidate হিসেবে ব্যবহার করতে পারে।
4. WebRTC সম্ভাব্য Direct Connection তৈরি করার চেষ্টা করে।

মনে রাখবে: STUN সব Network Problem সমাধান করতে পারে না। কিছু ক্ষেত্রে TURN প্রয়োজন হয়।

---

## 54. TURN Server

TURN-এর পূর্ণরূপ Traversal Using Relays around NAT।

TURN Server হলো একটি Relay Server, যা দুই User-এর মধ্যে Audio/Video Traffic Forward করে।

### Why Use TURN?

কিছু Restrictive NAT বা Firewall-এর কারণে Direct Peer-to-Peer Connection তৈরি করা সম্ভব হয় না।

তখন TURN Server-এর মাধ্যমে Media Traffic পাঠানো যায়।

### How It Works

1. দুই Device Direct Connection তৈরির চেষ্টা করে।
2. Direct Connection ব্যর্থ হলে TURN Relay ব্যবহার করা হয়।
3. Caller-এর Media TURN Server-এ যায়।
4. TURN Server Receiver-এর কাছে Media Forward করে।

### Why Use TURN?

- Restrictive Network-এ Call Connect করতে।
- Direct Connection Failure Handle করতে।
- Call Connectivity বাড়াতে।

**Important:** TURN ব্যবহার করলে Server Bandwidth এবং Infrastructure Cost বাড়ে।

---

# Part 7: Video Streaming System

## 55. CDN – Content Delivery Network

CDN হলো বিভিন্ন ভৌগোলিক অবস্থানে থাকা Server-এর একটি Network, যা User-এর কাছাকাছি Server থেকে Content সরবরাহ করে।

### Examples

- Amazon CloudFront
- Cloudflare CDN
- Akamai

### How CDN Works

ধরো, একটি জনপ্রিয় Video হাজার হাজার User দেখছেন।

1. User Video Play করেন।
2. Video Player CDN থেকে প্রয়োজনীয় Video Segment Request করে।
3. Segment CDN Cache-এ থাকলে সরাসরি সরবরাহ করা হয়।
4. একে Cache Hit বলে।
5. Segment Cache-এ না থাকলে CDN Origin থেকে সংগ্রহ করে।
6. একে Cache Miss বলে।
7. Cache Policy অনুযায়ী Segment সংরক্ষণ করা হতে পারে।

### Cache Hit vs Cache Miss

| Cache Hit | Cache Miss |
|---|---|
| Content CDN Cache-এ রয়েছে | Content CDN Cache-এ নেই |
| CDN সরাসরি Content দেয় | CDN Origin থেকে Content সংগ্রহ করে |
| দ্রুত Response পাওয়া যায় | প্রথম Request-এ বেশি সময় লাগতে পারে |

### Why Use CDN?

- Video Delivery Latency কমাতে।
- Buffering কমাতে সাহায্য করতে।
- Origin Server-এর Load কমাতে।
- একই Content অনেক User-কে সরবরাহ করতে।
- Geographically Distributed Content Delivery করতে।

মনে রাখবে: CDN হলো Content Delivery এবং Caching-এর ব্যবস্থা। এটি Primary Video Storage নয়।

Video Transcoding সাধারণত FFmpeg-চালিত Processing Worker করে।

---

## 56. Object Storage

Object Storage হলো এমন একটি Storage System, যেখানে Video, Image, Audio এবং অন্যান্য File Object হিসেবে সংরক্ষণ করা হয়।

### Examples

- Amazon S3
- Google Cloud Storage
- Azure Blob Storage

### How It Works

1. User Video Upload করেন।
2. Original Video Object Storage-এ সংরক্ষণ করা হয়।
3. Backend PostgreSQL-এ Video Metadata এবং Storage Key রাখে।
4. Processing Worker Object Storage থেকে Original Video সংগ্রহ করে।
5. Worker Transcoding এবং Segmentation করে।
6. Processed Video এবং Thumbnail Object Storage-এ Save করে।
7. CDN প্রয়োজন অনুযায়ী Content User-এর কাছে সরবরাহ করে।

### Example Storage Structure

```text
videos/
    |
    +--- original/
    |       |
    |       +--- video-123.mp4
    |
    +--- processed/
    |       |
    |       +--- video-123/
    |               |
    |               +--- 360p/
    |               +--- 720p/
    |               +--- 1080p/
    |
    +--- thumbnails/
            |
            +--- video-123.jpg
```

### Why Use Object Storage?

- বড় Video File সংরক্ষণ করতে।
- বিপুল পরিমাণ Media Scale করতে।
- Database থেকে Media File আলাদা রাখতে।
- Original এবং Processed Video সংরক্ষণ করতে।
- CDN এবং Processing Worker-কে একই Media Asset ব্যবহার করতে দিতে।

### Object Storage vs PostgreSQL

| Object Storage | PostgreSQL |
|---|---|
| File Content রাখে | Structured Data রাখে |
| Original Video | Video Title |
| Thumbnail | Owner ID |
| Processed Segment | Video Status |
| Object Key দিয়ে Access | SQL Query দিয়ে Access |

---

## 57. Multipart Upload

Multipart Upload হলো বড় File-কে একাধিক Part-এ ভাগ করে Upload করার পদ্ধতি।

ধরো, User 100 GB Video Upload করছেন।

পুরো File একবারে Upload না করে Part-গুলো আলাদাভাবে Upload করা যায়।

### How It Works

1. Multipart Upload শুরু হয়।
2. File ছোট ছোট Part-এ ভাগ করা হয়।
3. Part-গুলো আলাদাভাবে Upload হয়।
4. Failed Part পুনরায় Upload করা যায়।
5. সব Part সফল হলে Upload Complete করা হয়।
6. Object Storage সম্পূর্ণ File তৈরি করে।

### Why Use Multipart Upload?

- বড় File Upload করতে।
- Parallel Upload করতে।
- Failed Part Retry করতে।
- Interrupted Upload Resume করতে।

**Important:** Multipart Upload এবং HLS Video Segmentation এক জিনিস নয়।

---

## 58. Message Queue

Message Queue হলো এমন একটি ব্যবস্থা, যেখানে Job বা Message পরবর্তীতে Process করার জন্য সংরক্ষণ করা হয়।

### Examples

- RabbitMQ
- Amazon SQS
- Apache Kafka

### How It Works

ধরো, User একটি Video Upload করেছেন।

1. Backend Upload যাচাই করে।
2. Video Metadata Database-এ Save করে।
3. Transcoding Job Queue-তে Publish করে।
4. API User-কে Processing Status জানায়।
5. Processing Worker Queue থেকে Job গ্রহণ করে।
6. Worker FFmpeg ব্যবহার করে Video Transcoding করে।
7. Processing Status Update হয়।

### Example Job Message

```json
{
  "jobId": "job-789",
  "videoId": "video-123",
  "operation": "TRANSCODE"
}
```

### Why Use Message Queue?

- API-কে Transcoding শেষ হওয়া পর্যন্ত অপেক্ষা করাতে হয় না।
- Background Processing করা যায়।
- Worker Independently Scale করা যায়।
- Retry এবং Failure Handling সহজ হয়।
- Upload এবং Transcoding আলাদাভাবে Scale করা যায়।

মনে রাখবে: Message Queue Job বহন করে; Worker সেই Job Process করে।

---

## 59. FFmpeg Transcoding

FFmpeg হলো একটি Multimedia Processing Tool, যা Video এবং Audio Process, Transcode, Convert ও Segment করতে ব্যবহৃত হয়।

### Transcoding কী?

Transcoding হলো Video-কে ভিন্ন Resolution, Codec, Bitrate বা Format-এ রূপান্তর করা।

ধরো, User একটি 1080p Video Upload করেছেন।

সব User-এর Internet Speed সমান নয়।

তাই System একই Video-এর বিভিন্ন Quality Version তৈরি করতে পারে।

### How It Works

1. Processing Worker Transcoding Job গ্রহণ করে।
2. Object Storage থেকে Original Video সংগ্রহ করে।
3. FFmpeg Video Process করে।
4. 360p, 720p এবং 1080p Version তৈরি করে।
5. প্রয়োজন অনুযায়ী HLS বা DASH Segment তৈরি করে।
6. Output Object Storage-এ Save করে।
7. Database-এ Processing Status Update করে।

### Processing Flow

```text
Original Video
      |
      v
Processing Worker
      |
      v
    FFmpeg
      |
      +----> 360p Video
      |
      +----> 720p Video
      |
      +----> 1080p Video
      |
      +----> HLS / DASH Segments
                     |
                     v
                Object Storage
```

### Why Use FFmpeg?

- বিভিন্ন Resolution তৈরি করতে।
- বিভিন্ন Codec Support করতে।
- Video Compress করতে।
- Streaming Segment তৈরি করতে।
- Thumbnail এবং Preview তৈরি করতে।

মনে রাখবে: FFmpeg হলো Processing Tool। Queue Job সরবরাহ করে, Worker FFmpeg চালায় এবং Object Storage Output সংরক্ষণ করে।

---

## 60. HLS / MPEG-DASH

HLS এবং MPEG-DASH হলো Adaptive Streaming Technology, যা Video-কে ছোট ছোট Media Segment আকারে সরবরাহ করতে সাহায্য করে।

### Examples

- HLS – HTTP Live Streaming
- MPEG-DASH – Dynamic Adaptive Streaming over HTTP

### How It Works

1. FFmpeg বিভিন্ন Video Representation তৈরি করে।
2. Video ছোট ছোট Segment-এ ভাগ করা হয়।
3. একটি Manifest তৈরি হয়।
4. Video Player Manifest পড়ে।
5. Player প্রয়োজনীয় Segment CDN থেকে Request করে।
6. Network Condition অনুযায়ী Player উপযুক্ত Quality নির্বাচন করতে পারে।

### HLS vs MPEG-DASH

| HLS | MPEG-DASH |
|---|---|
| HTTP Live Streaming | Dynamic Adaptive Streaming over HTTP |
| সাধারণত M3U8 Manifest | সাধারণত MPD Manifest |
| Adaptive Streaming | Adaptive Streaming |
| HTTP-based Delivery | HTTP-based Delivery |

### Why Use HLS / MPEG-DASH?

- বড় Video ছোট Segment-এ সরবরাহ করতে।
- Adaptive Bitrate Streaming করতে।
- Network Condition অনুযায়ী Quality পরিবর্তন করতে।
- Playback Buffering কমাতে সাহায্য করতে।

মনে রাখবে: FFmpeg Segment এবং Manifest তৈরি করতে পারে। HLS এবং MPEG-DASH Playback-এর Streaming Format ও নিয়ম নির্ধারণ করে।

---

## 61. Event Processing Worker

Event Processing Worker হলো একটি Background Worker, যা User Activity বা System Event Process করে।

### Event Examples

- Video View
- Playback Progress
- Like / Unlike
- Comment Creation
- Watch-Time Update

### How It Works

1. Frontend User Action-এর Event Backend-এ পাঠায়।
2. Backend Event Validate করে।
3. Event Queue-তে Publish করা হয়।
4. Event Processing Worker Event গ্রহণ করে।
5. Worker Duplicate Event শনাক্ত করে।
6. প্রয়োজনীয় Business Logic Execute করে।
7. Database অথবা Analytics System Update করে।

### Example Event

```json
{
  "eventId": "evt-123",
  "eventType": "VIDEO_VIEW",
  "videoId": "video-123",
  "userId": "user-456",
  "timestamp": "2026-11-13T10:00:00Z"
}
```

### Why Use Event Processing Worker?

- API থেকে Heavy Analytics Processing সরাতে।
- বিপুল Event Asynchronously Process করতে।
- Worker Independently Scale করতে।
- Metrics এবং Engagement Data Update করতে।
- Retry এবং Failure Handling করতে।

### Important Design Consideration

সব Event একইভাবে Handle করা উচিত নয়।

| Event | Important Consideration |
|---|---|
| Like / Unlike | User-এর সর্বশেষ Action সংরক্ষণ |
| Comment | Duplicate Comment প্রতিরোধ |
| Video View | View Counting Policy |
| Watch Time | Duplicate Progress Event নিয়ন্ত্রণ |

মনে রাখবে: Video Transcoding এবং Analytics Event Processing দুটি আলাদা কাজ। প্রয়োজনে আলাদা Worker ব্যবহার করা যায়।

---

## 62. Redis Cache

Redis হলো একটি In-Memory Data Store, যা Frequently Accessed Data দ্রুত সরবরাহ করতে Cache হিসেবে ব্যবহার করা হয়।

### Example

হাজার হাজার User একই Video-এর Title, Thumbnail এবং Metadata দেখতে চাইছেন।

প্রতিটি Request-এ PostgreSQL Query না চালিয়ে Redis থেকে Cached Data সরবরাহ করা যায়।

### How It Works

1. API Redis-এ Data খোঁজে।
2. Data পাওয়া গেলে Redis থেকে Return করে।
3. একে Cache Hit বলে।
4. Data না পাওয়া গেলে PostgreSQL থেকে Data আনা হয়।
5. একে Cache Miss বলে।
6. পাওয়া Data Redis-এ Cache করা হয়।
7. পরবর্তী Request-এ Cache থেকে দ্রুত Data পাওয়া যায়।

### Example Cache Entry

```text
Key: video:video-123:metadata

Value:
{
  "title": "System Design Tutorial",
  "status": "READY",
  "thumbnailUrl": "..."
}

TTL: 300 seconds
```

TTL 300 Seconds অর্থাৎ ৫ মিনিট।

### Why Use Redis Cache?

- Frequently Accessed Metadata দ্রুত সরবরাহ করতে।
- PostgreSQL-এর Read Load কমাতে।
- Rate Limiting বাস্তবায়ন করতে।
- Hot Data দ্রুত Access করতে।
- Temporary Data সংরক্ষণ করতে।

### Important Notes

- Cache Expiration Policy নির্ধারণ করতে হবে।
- Data পরিবর্তিত হলে Cache Invalidation বা Refresh করতে হবে।
- Cache-এ পুরোনো Data থাকতে পারে।
- PostgreSQL-এর মতো Primary Database-এ Authoritative Data রাখতে হবে।

মনে রাখবে: Redis Cache দ্রুত Data Access-এর ব্যবস্থা। এটি Object Storage-এর বিকল্প নয় এবং নিজে Video Streaming করে না।

---

# Part 8: Interview Preparation

## 63. Double Booking Prevention

**Question: কনকারেন্ট সিস্টেমে Double Booking কীভাবে প্রতিরোধ করবেন?**

**Answer:**

একটি High-Concurrency Train Ticket Booking System-এ একই Seat একাধিক Passenger বুক করার চেষ্টা করতে পারেন।

যদি আমরা প্রথমে Seat Availability Check করি এবং পরে Update করি, তাহলে Race Condition তৈরি হতে পারে।

এ সমস্যা সমাধানের জন্য Database Level-এ ACID Transaction, Row-Level Locking এবং Conditional Update ব্যবহার করব।

### Step-by-Step Answer

**1. Transaction Start**

প্রথমে Database Transaction শুরু করব।

**2. Row-Level Locking**

`SELECT ... FOR UPDATE` ব্যবহার করে Requested Seat Row-গুলো Lock করব।

**3. Consistent Locking Order**

একাধিক Seat Lock করার সময় সব Transaction-এ একই Order অনুসরণ করব।

**4. Availability Check**

প্রতিটি Seat একই Trip-এর কি না এবং AVAILABLE কি না যাচাই করব।

**5. Booking and Seat Hold**

সব Seat Available হলে একটি Booking তৈরি করে Seat-গুলো HELD করব।

**6. Commit or Rollback**

সব Operation সফল হলে COMMIT করব। কোনো Validation ব্যর্থ হলে ROLLBACK করব।

**7. Database Constraints**

প্রয়োজন অনুযায়ী Unique Constraint এবং Conditional Update ব্যবহার করব।

**Interview Answer:**

"I would prevent double booking using database transactions, row-level locking with SELECT FOR UPDATE, consistent lock ordering, and database constraints. This ensures that only one concurrent request can successfully reserve a particular seat."

---

## 64. ACID Properties

**Question: ACID Properties কী এবং Train Ticket Booking System-এ এগুলো কীভাবে কাজ করে?**

**Answer:**

ACID হলো Database Transaction-এর চারটি গুরুত্বপূর্ণ Property, যা Transaction-এর Reliability এবং Data Consistency নিশ্চিত করে।

### Atomicity

চারটি Seat বুক করতে গেলে চারটি Seat একসঙ্গে Reserve হবে অথবা কোনো Seat-ই Reserve হবে না।

**Interview Answer:**

"Atomicity ensures that all requested seats are reserved together, or none of them are reserved."

### Consistency

প্রতিটি Transaction-এর পর Database Constraints এবং Business Rules বজায় থাকতে হবে।

**Interview Answer:**

"Consistency ensures that every successful transaction preserves database constraints and business rules."

### Isolation

একাধিক User একই সময়ে একই Seat বুক করতে চাইলেও কেবল একজন সফলভাবে Reserve করতে পারবেন।

**Interview Answer:**

"Isolation prevents concurrent transactions from creating conflicting seat allocations."

### Durability

Transaction COMMIT হলে Application Crash বা Restart হলেও Committed Data সংরক্ষিত থাকবে।

**Interview Answer:**

"Durability ensures that committed booking data remains stored even after application crashes."

---

## 65. Deadlock

**Question: Deadlock কী এবং কীভাবে Prevent করবেন?**

**Answer:**

Deadlock হলো এমন একটি অবস্থা, যেখানে একাধিক Transaction একে অপরের Lock করা Resource-এর জন্য অপেক্ষা করে এবং কোনো Transaction সামনে এগোতে পারে না।

ধরো:

- Transaction A Seat 1 Lock করেছে এবং Seat 2-এর জন্য অপেক্ষা করছে।
- Transaction B Seat 2 Lock করেছে এবং Seat 1-এর জন্য অপেক্ষা করছে।

এখানে Circular Wait তৈরি হয়েছে।

### Prevention

1. সব Transaction-এ একই Locking Order অনুসরণ করা।
2. Transaction Short রাখা।
3. অপ্রয়োজনীয় Lock Avoid করা।
4. Database Deadlock Detection ব্যবহার করা।
5. Deadlock Error হলে সীমিত Retry এবং Exponential Backoff ব্যবহার করা।

**Interview Answer:**

"I would reduce deadlocks by acquiring locks in a consistent order, keeping transactions short, and implementing retry mechanisms with exponential backoff."

---

## 66. Golden Rule of Payment Processing

**Question: এই Design-এ Payment Processing-এর ক্ষেত্রে সবচেয়ে গুরুত্বপূর্ণ Golden Rule কী?**

**Answer:**

সবচেয়ে গুরুত্বপূর্ণ Golden Rule হলো:

**Payment সম্পন্ন হওয়া পর্যন্ত Database Transaction খোলা রাখা যাবে না।**

### Why?

Payment Gateway-এর সঙ্গে Communication করতে Network Delay হতে পারে।

যদি Payment শেষ হওয়া পর্যন্ত Database Transaction এবং Row Lock ধরে রাখা হয়, তাহলে:

- Database Connection দীর্ঘ সময় Busy থাকবে।
- Row Lock ধরে রাখা হবে।
- অন্য Request অপেক্ষা করবে।
- Connection Pool Exhaust হতে পারে।
- System Performance কমে যেতে পারে।

### Correct Approach

**Step 1:** দ্রুত Database Transaction-এর মাধ্যমে Seat ১০ মিনিটের জন্য HELD করব।

**Step 2:** Transaction COMMIT করব।

**Step 3:** Database Transaction শেষ হওয়ার পর Payment Gateway-এর সঙ্গে যোগাযোগ করব।

**Step 4:** Payment Successful হলে নতুন Transaction-এ Booking Confirmation করব।

**Step 5:** Payment না হলে Expiry Worker Seat Release করবে।

**Interview Answer:**

"Never keep a database transaction open while waiting for an external payment gateway. I would first commit the seat hold, process payment outside the transaction, and then use another transaction to confirm the booking."

---

## 67. Cron Job

Cron Job হলো একটি Scheduled Task, যা নির্দিষ্ট সময় পরপর স্বয়ংক্রিয়ভাবে Execute হয়।

### Example

একটি Train Ticket Booking System-এ Passenger-কে Payment করার জন্য ১০ মিনিট সময় দেওয়া হয়।

কিন্তু Passenger Payment না করে Browser বন্ধ করে দিতে পারেন।

তখন Seat HELD অবস্থায় থেকে যেতে পারে।

এ সমস্যার সমাধানে Cron Job বা Background Expiry Worker ব্যবহার করা হয়।

### How It Works

**1. Schedule Trigger**

ধরো, Worker প্রতি ১ মিনিট পরপর Execute হয়।

**2. Database Scanning**

Worker Expired Booking খুঁজে বের করে।

```sql
SELECT id
FROM bookings
WHERE status = 'PENDING_PAYMENT'
  AND expires_at <= NOW();
```

**3. Status Update**

Booking-এর Status EXPIRED করা হয়।

**4. Seat Release**

সংশ্লিষ্ট Seat-গুলো AVAILABLE করা হয়।

**5. Commit**

Booking Expiry এবং Seat Release একই Transaction-এ সম্পন্ন করা হয়।

### Why Use Cron Job?

- Expired Booking খুঁজতে।
- Stale Seat Hold Release করতে।
- Abandoned Booking পরিষ্কার করতে।
- Scheduled Background Task চালাতে।
- System Resource সঠিকভাবে ব্যবহার করতে।

### Important Note

Cron Job এবং Worker একই জিনিস নয়।

Cron Job নির্দিষ্ট সময় অনুযায়ী Task Trigger করতে পারে। Worker সেই Task-এর Business Logic Execute করে।

একটি বড় System-এ Scheduled Job-এর পাশাপাশি Queue-Based Expiry Worker ব্যবহার করাও সম্ভব।

---

# Final Summary: Important System Design Concepts

| Concept | Main Responsibility |
|---|---|
| Mutex | Concurrent Access নিয়ন্ত্রণ |
| Race Condition | Concurrent Operation-এর কারণে Inconsistent Result |
| Transaction | একাধিক Database Operation Atomicভাবে সম্পন্ন করা |
| ACID | Transaction Reliability নিশ্চিত করা |
| Row-Level Lock | নির্দিষ্ট Database Row-এর Concurrent Modification নিয়ন্ত্রণ |
| Deadlock | Circular Resource Waiting |
| API Gateway | Client Request Routing |
| Message Broker | Service-এর মধ্যে Message Delivery |
| Queue | Pending Job সংরক্ষণ |
| Worker | Background Job Execute করা |
| Async Processing | Main Request-এর বাইরে কাজ সম্পন্ন করা |
| Idempotency | Duplicate Request-এর Effect প্রতিরোধ |
| Outbox Pattern | Reliable Event Creation এবং Delivery |
| Outbox Publisher | Outbox Event Message Broker-এ Publish করা |
| Event Processing Worker | Event Consume করে Business Logic Execute করা |
| Atomic Job Claim | একটি Job একজন Worker-এর কাছে নিরাপদে Assign করা |
| In-Processing Mutex | একই Resource-এর Concurrent Processing নিয়ন্ত্রণ |
| DLQ | Repeatedly Failed Message সংরক্ষণ |
| Retry | Failed Operation পুনরায় চেষ্টা করা |
| Reconciliation | বিভিন্ন System-এর State মিলিয়ে দেখা |
| Redis GEO | Nearby Location Search |
| WebSocket | Real-Time Bidirectional Communication |
| WebRTC | Real-Time Audio/Video Communication |
| STUN | Public-Facing Network Address Discovery |
| TURN | Media Traffic Relay |
| Object Storage | File Content সংরক্ষণ |
| Metadata | File সম্পর্কে তথ্য সংরক্ষণ |
| Multipart Upload | বড় File Part-by-Part Upload |
| Storage Quota | User-এর Storage Limit নিয়ন্ত্রণ |
| CDN | Content দ্রুত Delivery |
| FFmpeg | Video Processing এবং Transcoding |
| HLS / DASH | Adaptive Video Streaming |
| Redis Cache | Frequently Accessed Data দ্রুত সরবরাহ |

---

# Important Learning Notes

System Design শেখার সময় প্রতিটি Component-এর শুধু Definition জানলেই হবে না। নিচের বিষয়গুলোও বুঝতে হবে:

1. Component-টি কী Problem Solve করে?
2. এটি কীভাবে কাজ করে?
3. এটি ব্যবহার না করলে কী সমস্যা হবে?
4. অন্য Component-এর সঙ্গে কীভাবে Communicate করে?
5. Failure হলে কীভাবে Recover করবে?
6. High Concurrency হলে কীভাবে কাজ করবে?
7. Data Consistency কীভাবে Maintain করবে?
8. Duplicate Request বা Event কীভাবে Handle করবে?
9. কোন Data Database-এ এবং কোন Data Cache বা Object Storage-এ থাকবে?
10. System Scale করলে কোন Component Bottleneck তৈরি করতে পারে?

**Final Advice:** একটি ভালো System Design শুধু Happy Path-এর ওপর নির্ভর করে না। বরং Concurrent Requests, Network Failure, Duplicate Events, Delayed Webhooks, Database Failure এবং Worker Crash—এসব পরিস্থিতিও সঠিকভাবে Handle করতে পারে।