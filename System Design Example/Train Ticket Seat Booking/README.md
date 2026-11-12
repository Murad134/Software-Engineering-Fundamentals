# Database Normalization: 1NF → 2NF → 3NF

## Train Ticket Booking Management System

# 1. Database Normalization কী?

Database Normalization হলো Database-এর Data-কে সঠিকভাবে একাধিক সম্পর্কযুক্ত Table-এ সাজানোর একটি প্রক্রিয়া।

এর প্রধান উদ্দেশ্য:

1. Duplicate Data কমানো।
2. Data Inconsistency প্রতিরোধ করা।
3. Insert, Update এবং Delete Anomaly প্রতিরোধ করা।
4. Data Integrity বজায় রাখা।
5. Database Structure পরিষ্কার ও Maintainable করা।

এই Document-এ আমরা Train Ticket Booking Management System-এর প্রাথমিক ৬টি Table Normalize করব।

## 1.1 Normalization করার নিয়ম

প্রতিটি Table-এর ক্ষেত্রে নিচের ধারাবাহিকতা অনুসরণ করব:

```text
Initial Table
     |
     v
Check 1NF
     |
     v
1NF Pass?
     |
     v
Check 2NF
     |
     +--------------------+
     |                    |
   Pass                 Fail
     |                    |
     v                    v
Check 3NF           Remove Partial
     |              Dependency
     |                    |
     |                    v
     |                   2NF
     |                    |
     +--------------------+
              |
              v
         Check 3NF
              |
         +----+----+
         |         |
       Pass      Fail
         |         |
         |         v
         |    Remove Transitive
         |      Dependency
         |         |
         |         v
         |        3NF
         |         |
         +----+----+
              |
              v
       Final Normalized Table
```

**মনে রাখবে:** 2NF পাস করার আগে 3NF Check করা যাবে না। কারণ 3NF মেনে চলার পূর্বশর্ত হলো Table-কে 2NF মেনে চলতে হবে।

---

# 2. প্রয়োজনীয় কিছু ধারণা

## 2.1 Functional Dependency কী?

একটি Attribute-এর Value দিয়ে অন্য Attribute-এর Value নির্ধারণ করা গেলে তাকে Functional Dependency বলে।

Example:

```text
user_id → user_name, email
```

এখানে `user_id` দিয়ে একজন User-এর `user_name` এবং `email` নির্ধারণ করা যায়।

## 2.2 Candidate Key কী?

যে Minimal Attribute বা Attribute-এর Combination দিয়ে একটি Table-এর প্রতিটি Row Uniqueভাবে শনাক্ত করা যায়, তাকে Candidate Key বলে।

Example:

```text
user_id
email
```

যদি দুটিই Unique হয়, তাহলে দুটিই Candidate Key হতে পারে।

## 2.3 Partial Dependency কী?

যখন কোনো Non-key Attribute একটি Composite Candidate Key-এর সম্পূর্ণ অংশের পরিবর্তে শুধু একটি অংশের ওপর নির্ভর করে, তখন তাকে Partial Dependency বলে।

Example:

```text
Composite Key = (trip_id, stop_sequence)

trip_id → train_id, train_name
```

এখানে `train_name` সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল নয়।

শুধু `trip_id`-এর ওপর নির্ভরশীল।

এটি Partial Dependency।

**2NF-এর জন্য Partial Dependency দূর করতে হবে।**

## 2.4 Transitive Dependency কী?

যখন কোনো Non-key Attribute অন্য একটি Non-key Attribute-এর মাধ্যমে Primary Key-এর ওপর নির্ভরশীল হয়, তখন তাকে Transitive Dependency বলে।

Example:

```text
trip_id → train_id

train_id → train_name
```

তাহলে:

```text
trip_id → train_id → train_name
```

এটি Transitive Dependency।

**3NF-এর জন্য Transitive Dependency দূর করতে হবে।**

---

# 3. Initial Database: ৬টি Table

আমাদের Train Ticket Booking System-এর প্রাথমিক Database-এ নিচের ৬টি Table বিবেচনা করব:

1. `users`
2. `trains`
3. `trips`
4. `trip_stops`
5. `bookings`
6. `payments`

এই Table-গুলোতে কিছু প্রয়োজনীয় Business Information এবং কিছু Duplicate Data রয়েছে।

এখন এগুলোকে 1NF, 2NF এবং 3NF অনুযায়ী Normalize করব।

---

# 4. Table 1: users

এই Table-এ Train Ticket Booking System-এর যাত্রীদের ব্যক্তিগত তথ্য সংরক্ষণ করা হবে।

## Initial Table

| User ID | User Name | Email | Phone | City |
|---|---|---|---|---|
| U001 | Murad Hosen | murad@gmail.com | 01711111111 | Jashore |
| U002 | Rahim Ahmed | rahim@gmail.com | 01722222222 | Dhaka |
| U003 | Karim Hasan | karim@gmail.com | 01733333333 | Khulna |

## Step 1: 1NF Check

**1NF-এর নিয়ম:**

- প্রতিটি Cell-এ Atomic Value থাকতে হবে।
- একটি Cell-এর মধ্যে একাধিক Value রাখা যাবে না।
- প্রতিটি Row-কে Uniqueভাবে শনাক্ত করতে হবে।

**যাচাই:**

- User ID একটি Single Value।
- User Name একটি Single Value।
- Email এবং Phone প্রতিটি Cell-এ একটি করে Value রয়েছে।
- প্রতিটি User-এর Unique ID রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
user_id
```

**Candidate Keys:**

```text
user_id
email
```

ধরে নিচ্ছি প্রতিটি Email Unique।

**Functional Dependencies:**

```text
user_id → user_name, email, phone, city

email → user_id, user_name, phone, city
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- Candidate Key-ও Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency হওয়ার সুযোগ নেই।

<badge color="success">2NF Pass</badge>

এই Table 2NF মেনে চলে।

## Step 3: 3NF Check

**Functional Dependency:**

```text
user_id → user_name, email, phone, city
```

এখানে সব Non-key Attribute সরাসরি Candidate Key-এর ওপর নির্ভরশীল।

অন্য কোনো Non-key Attribute-এর মাধ্যমে নির্ভরশীল নয়।

<badge color="success">3NF Pass</badge>

**Final Decision:**

`users` Table ইতিমধ্যে 1NF, 2NF এবং 3NF মেনে চলে।

তাই এই Table ভাঙার প্রয়োজন নেই।

---

# 5. Table 2: trains

এই Table-এ Train-এর স্থায়ী পরিচিতি এবং সাধারণ তথ্য সংরক্ষণ করা হবে।

## Initial Table

| Train ID | Train Number | Train Name | Train Type | Total Coaches |
|---|---|---|---|---|
| T001 | 725 | Sundarban Express | Intercity | 12 |
| T002 | 759 | Chitra Express | Intercity | 10 |
| T003 | 763 | Chitra Express | Intercity | 10 |

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ Atomic Value রয়েছে।
- Train Number একটি Single Value।
- Train Name একটি Single Value।
- প্রতিটি Train-এর Unique ID রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
train_id
```

**Candidate Keys:**

```text
train_id
train_number
```

ধরে নিচ্ছি Train Number Unique।

**Functional Dependencies:**

```text
train_id → train_number, train_name,
           train_type, total_coaches

train_number → train_id, train_name,
               train_type, total_coaches
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- Candidate Key-ও Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এই Table 2NF মেনে চলে।

## Step 3: 3NF Check

**Functional Dependency:**

```text
train_id → train_number, train_name,
           train_type, total_coaches
```

এখানে সব Non-key Attribute সরাসরি Candidate Key-এর ওপর নির্ভরশীল।

কোনো Non-key Attribute অন্য Non-key Attribute-এর মাধ্যমে নির্ভরশীল নয়।

<badge color="success">3NF Pass</badge>

**Final Decision:**

`trains` Table ইতিমধ্যে 1NF, 2NF এবং 3NF মেনে চলে।

তাই এই Table ভাঙার প্রয়োজন নেই।

---

# 6. Table 3: trips

এই Table-এ নির্দিষ্ট তারিখে Train-এর Schedule এবং Route Information সংরক্ষণ করা হবে।

একটি Train প্রতিদিন একাধিক নির্ধারিত যাত্রা পরিচালনা করতে পারে।

## Initial Table

| Trip ID | Train ID | Train Name | Train Number | Departure Station | Arrival Station | Departure Time | Arrival Time |
|---|---|---|---|---|---|---|---|
| TR001 | T001 | Sundarban Express | 725 | Dhaka | Jashore | 2026-10-27 08:15 | 2026-10-27 15:00 |
| TR002 | T001 | Sundarban Express | 725 | Dhaka | Khulna | 2026-10-28 08:15 | 2026-10-28 16:00 |
| TR003 | T002 | Chitra Express | 759 | Dhaka | Jashore | 2026-10-27 19:00 | 2026-10-28 02:00 |

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ Atomic Value রয়েছে।
- Departure এবং Arrival Station আলাদা Column-এ রয়েছে।
- Departure এবং Arrival Time আলাদা Column-এ রয়েছে।
- প্রতিটি Trip-এর Unique ID রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
trip_id
```

**Candidate Key:**

```text
trip_id
```

ধরে নিচ্ছি প্রতিটি Trip-এর জন্য একটি Unique Trip ID রয়েছে।

**Functional Dependencies:**

```text
trip_id → train_id, train_name, train_number,
          departure_station, arrival_station,
          departure_time, arrival_time

train_id → train_name, train_number
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এই Table 2NF মেনে চলে।

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে একটি সমস্যা রয়েছে।

Train-এর তথ্য `trips` Table-এর মধ্যে পুনরায় রাখা হয়েছে।

**Functional Dependencies:**

```text
trip_id → train_id

train_id → train_name, train_number
```

তাহলে:

```text
trip_id
   |
   v
train_id
   |
   v
train_name, train_number
```

এখানে `train_name` এবং `train_number` সরাসরি Trip-এর Key-এর ওপর নির্ভরশীল নয়।

এগুলো `train_id`-এর মাধ্যমে নির্ভরশীল।

এটি Transitive Dependency।

<badge color="danger">3NF Fail</badge>

তাই Transitive Dependency দূর করে Table-কে 3NF-এ Convert করতে হবে।

## Step 3.1: 3NF-এ Convert করা

**ধাপ ১: Train Information আলাদা করা**

Train-এর তথ্য ইতিমধ্যে `trains` Table-এ রয়েছে।

তাই `trips` Table-এ Train Name এবং Train Number পুনরায় সংরক্ষণ করার প্রয়োজন নেই।

**ধাপ ২: Foreign Key ব্যবহার করা**

`trips` Table-এ শুধু `train_id` Foreign Key রাখব।

### Final Table: trips

| Trip ID | Train ID | Departure Station ID | Arrival Station ID | Departure Time | Arrival Time |
|---|---|---|---|---|---|
| TR001 | T001 | ST001 | ST002 | 2026-10-27 08:15 | 2026-10-27 15:00 |
| TR002 | T001 | ST001 | ST003 | 2026-10-28 08:15 | 2026-10-28 16:00 |
| TR003 | T002 | ST001 | ST002 | 2026-10-27 19:00 | 2026-10-28 02:00 |

এখানে Station ID-এর জন্য নতুন `stations` Table প্রয়োজন হবে।

### New Table: stations

| Station ID | Station Code | Station Name |
|---|---|---|
| ST001 | DHA | Dhaka |
| ST002 | JES | Jashore |
| ST003 | KHU | Khulna |

**Functional Dependencies:**

```text
station_id → station_code, station_name
```

এখন Train এবং Station-এর তথ্য আলাদা Table-এ সংরক্ষিত হচ্ছে।

**Final Decision:**

`trips` এবং `stations` Table 3NF মেনে চলে।

**Relationship:**

```text
trains
   |
   | train_id
   |
   v
 trips
   |
   +----------------------+
   |                      |
   v                      v
departure_station_id  arrival_station_id
   |                      |
   +----------+-----------+
              |
              v
           stations
```

---

# 7. Table 4: trip_stops

এই Table-এ একটি Trip-এর Intermediate Railway Station, Stop Sequence এবং Arrival/Departure Time সংরক্ষণ করা হবে।

একটি Train ঢাকা থেকে যশোর যাওয়ার সময় কয়েকটি Station-এ থামতে পারে।

## Initial Table

| Trip ID | Stop Sequence | Train ID | Train Name | Station ID | Station Name | Arrival Time | Departure Time |
|---|---|---|---|---|---|---|---|
| TR001 | 1 | T001 | Sundarban Express | ST001 | Dhaka | NULL | 08:15 |
| TR001 | 2 | T001 | Sundarban Express | ST004 | Biman Bandar | 08:40 | 08:45 |
| TR001 | 3 | T001 | Sundarban Express | ST002 | Jashore | 15:00 | NULL |
| TR002 | 1 | T001 | Sundarban Express | ST001 | Dhaka | NULL | 08:15 |
| TR002 | 2 | T001 | Sundarban Express | ST003 | Khulna | 16:00 | NULL |

## Step 1: 1NF Check

**1NF-এর নিয়ম:**

- প্রতিটি Cell-এ Atomic Value থাকতে হবে।
- প্রতিটি Row-তে একটি Station-এর তথ্য থাকতে হবে।
- প্রতিটি Stop-এর Position আলাদাভাবে সংরক্ষণ করতে হবে।

**যাচাই:**

- একটি Row-তে একটি Station রয়েছে।
- Stop Sequence আলাদা Attribute হিসেবে রয়েছে।
- Arrival এবং Departure Time আলাদা।
- কোনো Cell-এ একাধিক Station রাখা হয়নি।

**Composite Primary Key:**

```text
(trip_id, stop_sequence)
```

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
(trip_id, stop_sequence)
```

এটি একটি Composite Primary Key।

**Functional Dependencies:**

```text
(trip_id, stop_sequence)
    → station_id, station_name,
      arrival_time, departure_time

trip_id → train_id, train_name

station_id → station_name
```

**এখন সমস্যাটি বুঝি:**

Composite Primary Key:

```text
(trip_id, stop_sequence)
```

কিন্তু:

```text
trip_id → train_id, train_name
```

অর্থাৎ `train_id` এবং `train_name` নির্ধারণ করার জন্য সম্পূর্ণ Composite Key প্রয়োজন হচ্ছে না।

শুধু `trip_id` দিয়েই এগুলো নির্ধারণ করা যাচ্ছে।

এটি Partial Dependency।

<badge color="danger">2NF Fail</badge>

তাই প্রথমে Partial Dependency দূর করে Table-কে 2NF-এ Convert করতে হবে।

## Step 2.1: 2NF-এ Convert করা

**ধাপ ১: Trip Information আলাদা করা**

Train-এর তথ্য `trips` Table-এর মাধ্যমে পাওয়া যাবে।

তাই `trip_stops` Table থেকে নিচের Column সরিয়ে দেব:

```text
train_id
train_name
```

### Remaining Table: trip_stops_2nf

| Trip ID | Stop Sequence | Station ID | Station Name | Arrival Time | Departure Time |
|---|---|---|---|---|---|
| TR001 | 1 | ST001 | Dhaka | NULL | 08:15 |
| TR001 | 2 | ST004 | Biman Bandar | 08:40 | 08:45 |
| TR001 | 3 | ST002 | Jashore | 15:00 | NULL |
| TR002 | 1 | ST001 | Dhaka | NULL | 08:15 |
| TR002 | 2 | ST003 | Khulna | 16:00 | NULL |

**Composite Primary Key:**

```text
(trip_id, stop_sequence)
```

**Functional Dependency:**

```text
(trip_id, stop_sequence)
    → station_id, station_name,
      arrival_time, departure_time
```

এখন `train_id` এবং `train_name`-এর Partial Dependency দূর করা হয়েছে।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে আরও একটি সমস্যা রয়েছে।

**Functional Dependency:**

```text
(trip_id, stop_sequence) → station_id

station_id → station_name
```

তাহলে:

```text
(trip_id, stop_sequence)
              |
              v
          station_id
              |
              v
         station_name
```

এখানে `station_name` Composite Primary Key-এর ওপর সরাসরি নির্ভরশীল নয়।

এটি `station_id`-এর মাধ্যমে নির্ভরশীল।

এটি Transitive Dependency।

<badge color="danger">3NF Fail</badge>

তাই Transitive Dependency দূর করে Table-কে 3NF-এ Convert করতে হবে।

## Step 3.1: 3NF-এ Convert করা

Station-এর তথ্য আলাদা `stations` Table-এ সংরক্ষণ করব।

### Final Table: stations

| Station ID | Station Code | Station Name |
|---|---|---|
| ST001 | DHA | Dhaka |
| ST002 | JES | Jashore |
| ST003 | KHU | Khulna |
| ST004 | BBA | Biman Bandar |

### Final Table: trip_stops

| Trip ID | Stop Sequence | Station ID | Arrival Time | Departure Time |
|---|---|---|---|---|
| TR001 | 1 | ST001 | NULL | 08:15 |
| TR001 | 2 | ST004 | 08:40 | 08:45 |
| TR001 | 3 | ST002 | 15:00 | NULL |
| TR002 | 1 | ST001 | NULL | 08:15 |
| TR002 | 2 | ST003 | 16:00 | NULL |

**Composite Primary Key:**

```text
(trip_id, stop_sequence)
```

**Functional Dependency:**

```text
(trip_id, stop_sequence)
    → station_id, arrival_time, departure_time
```

এখন Station Name-এর জন্য `station_id` Foreign Key ব্যবহার করে `stations` Table-এর সঙ্গে Join করতে হবে।

<badge color="success">3NF Pass</badge>

**Final Decision:**

Partial Dependency এবং Transitive Dependency দূর করার পর `trip_stops` এবং `stations` Table 3NF মেনে চলে।

**Relationship:**

```text
trips
  |
  | trip_id
  |
  v
trip_stops
  |
  | station_id
  |
  v
stations
```

---

# 8. Table 5: bookings

এই Table-এ একজন User-এর Booking, Trip Information, Selected Seats এবং Reservation Deadline সংরক্ষণ করা হবে।

ধরো, একজন যাত্রী ঢাকা থেকে যশোর যাওয়ার জন্য A1, A2, A3 এবং A4—এই চারটি Seat একসঙ্গে বুক করতে চান।

## Initial Table

| Booking ID | User ID | User Name | Trip ID | Train Name | Departure | Destination | Seats | Status | Total Amount | Expires At |
|---|---|---|---|---|---|---|---|---|---|---|
| B001 | U001 | Murad Hosen | TR001 | Sundarban Express | Dhaka | Jashore | A1,A2,A3,A4 | PENDING_PAYMENT | 3200 | 10:30 |
| B002 | U002 | Rahim Ahmed | TR002 | Sundarban Express | Dhaka | Khulna | B1,B2 | CONFIRMED | 1600 | NULL |
| B003 | U003 | Karim Hasan | TR003 | Chitra Express | Dhaka | Jashore | C1,C2 | PENDING_PAYMENT | 1600 | 11:00 |

## Step 1: 1NF Check

**1NF-এর নিয়ম:**

- প্রতিটি Cell-এ Atomic Value থাকতে হবে।
- একটি Cell-এর মধ্যে একাধিক Value রাখা যাবে না।
- Repeating Group আলাদা Row-তে রাখতে হবে।

**যাচাই:**

এখানে `Seats` Column-এ একাধিক Seat রাখা হয়েছে।

Example:

```text
A1,A2,A3,A4
```

এটি Atomic Value নয়।

একটি Cell-এর মধ্যে চারটি Seat রয়েছে।

তাই এটি 1NF মেনে চলছে না।

<badge color="danger">1NF Fail</badge>

প্রথমে Repeating Group দূর করে Table-কে 1NF-এ Convert করতে হবে।

## Step 1.1: 1NF-এ Convert করা

একটি Booking-এর প্রতিটি Seat আলাদা Row-তে রাখব।

### bookings_1nf

| Booking ID | User ID | User Name | Trip ID | Train Name | Status | Total Amount | Expires At |
|---|---|---|---|---|---|---|---|
| B001 | U001 | Murad Hosen | TR001 | Sundarban Express | PENDING_PAYMENT | 3200 | 10:30 |
| B002 | U002 | Rahim Ahmed | TR002 | Sundarban Express | CONFIRMED | 1600 | NULL |
| B003 | U003 | Karim Hasan | TR003 | Chitra Express | PENDING_PAYMENT | 1600 | 11:00 |

### booking_seats_1nf

| Booking ID | Seat Number |
|---|---|
| B001 | A1 |
| B001 | A2 |
| B001 | A3 |
| B001 | A4 |
| B002 | B1 |
| B002 | B2 |
| B003 | C1 |
| B003 | C2 |

এখন প্রতিটি Row একটি Seat Association উপস্থাপন করছে।

<badge color="success">1NF Pass</badge>

এখন 2NF Check করব।

## Step 2: 2NF Check

### Table A: bookings_1nf

**Primary Key:**

```text
booking_id
```

**Candidate Key:**

```text
booking_id
```

**Functional Dependencies:**

```text
booking_id → user_id, user_name, trip_id,
             train_name, status, total_amount,
             expires_at
```

এখানে Primary Key Single Attribute-এর।

তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

### Table B: booking_seats_1nf

**Composite Primary Key:**

```text
(booking_id, seat_number)
```

**Functional Dependencies:**

```text
(booking_id, seat_number) → fare

seat_number → seat_type
```

তবে বাস্তবে একই Seat Number বিভিন্ন Trip-এ থাকতে পারে।

তাই Seat-এর প্রকৃত পরিচয় হবে:

```text
trip_seat_id
```

এখন আমরা নিচের Functional Dependency বিবেচনা করব:

```text
trip_seat_id → trip_id, seat_number, current_fare
```

কিন্তু `trip_seat_id` হচ্ছে Composite Key-এর একটি অংশ।

তাই `seat_number`, `trip_id` এবং বর্তমান Fare শুধু Composite Key-এর একটি অংশের ওপর নির্ভরশীল।

এটি Partial Dependency।

<badge color="danger">2NF Fail</badge>

তাই Partial Dependency দূর করতে হবে।

## Step 2.1: 2NF-এ Convert করা

**ধাপ ১: Trip Seat Information আলাদা করা**

প্রতিটি Trip-এর Seat Inventory আলাদা Table-এ সংরক্ষণ করব।

### New Table: trip_seats

| Trip Seat ID | Trip ID | Seat Number | Current Fare | Status |
|---|---|---|---|---|
| TS001 | TR001 | A1 | 800 | AVAILABLE |
| TS002 | TR001 | A2 | 800 | AVAILABLE |
| TS003 | TR001 | A3 | 800 | AVAILABLE |
| TS004 | TR001 | A4 | 800 | AVAILABLE |
| TS005 | TR002 | B1 | 800 | BOOKED |

**Functional Dependency:**

```text
trip_seat_id → trip_id, seat_number,
               current_fare, status
```

Constraint:

```sql
UNIQUE (trip_id, seat_number)
```

এতে একই Trip-এর একই Seat-এর একাধিক Inventory Record তৈরি হবে না।

**ধাপ ২: Booking এবং Seat Association আলাদা করা**

### Final Table: booking_seats

| Booking ID | Trip Seat ID | Fare Snapshot |
|---|---|---|
| B001 | TS001 | 800 |
| B001 | TS002 | 800 |
| B001 | TS003 | 800 |
| B001 | TS004 | 800 |
| B002 | TS005 | 800 |

**Composite Primary Key:**

```text
(booking_id, trip_seat_id)
```

এখন Fare Snapshot সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল।

```text
(booking_id, trip_seat_id) → fare_snapshot
```

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে `bookings_1nf` Table পরীক্ষা করব।

**Functional Dependencies:**

```text
booking_id → user_id

user_id → user_name
```

তাহলে:

```text
booking_id
     |
     v
  user_id
     |
     v
 user_name
```

এখানে `user_name` সরাসরি Booking-এর Key-এর ওপর নির্ভরশীল নয়।

এটি `user_id`-এর মাধ্যমে নির্ভরশীল।

এটি Transitive Dependency।

একইভাবে:

```text
booking_id → trip_id

trip_id → train_id

train_id → train_name
```

অর্থাৎ:

```text
booking_id → trip_id → train_id → train_name
```

এখানেও Transitive Dependency রয়েছে।

<badge color="danger">3NF Fail</badge>

তাই Transitive Dependency দূর করতে হবে।

## Step 3.1: 3NF-এ Convert করা

**ধাপ ১: User Information আলাদা করা**

User-এর তথ্য ইতিমধ্যে `users` Table-এ রয়েছে।

তাই Booking Table-এ `user_name` পুনরায় রাখব না।

শুধু `user_id` Foreign Key রাখব।

**ধাপ ২: Trip Information আলাদা করা**

Trip-এর তথ্য `trips` Table-এ রয়েছে।

তাই Booking Table-এ `train_name` অথবা Route Information রাখব না।

শুধু `trip_id` Foreign Key রাখব।

### Final Table: bookings

| Booking ID | User ID | Trip ID | Status | Total Amount | Expires At |
|---|---|---|---|---|---|
| B001 | U001 | TR001 | PENDING_PAYMENT | 3200 | 10:30 |
| B002 | U002 | TR002 | CONFIRMED | 1600 | NULL |
| B003 | U003 | TR003 | PENDING_PAYMENT | 1600 | 11:00 |

**Functional Dependency:**

```text
booking_id → user_id, trip_id, status,
             total_amount, expires_at
```

### Final Table: booking_seats

| Booking ID | Trip Seat ID | Fare Snapshot |
|---|---|---|
| B001 | TS001 | 800 |
| B001 | TS002 | 800 |
| B001 | TS003 | 800 |
| B001 | TS004 | 800 |
| B002 | TS005 | 800 |

**Functional Dependency:**

```text
(booking_id, trip_seat_id) → fare_snapshot
```

এখন Booking এবং Seat Information আলাদা রাখা হয়েছে।

<badge color="success">3NF Pass</badge>

**Final Decision:**

`bookings`, `booking_seats` এবং `trip_seats` Table 3NF মেনে চলে।

**গুরুত্বপূর্ণ Design Note:**

- `trip_seats.current_fare` হলো বর্তমান Trip Seat-এর Fare।
- `booking_seats.fare_snapshot` হলো Booking করার সময় গৃহীত Fare।
- পরবর্তীতে Fare পরিবর্তন হলেও আগের Booking-এর Fare পরিবর্তন হবে না।
- `booking_seats`-এ শুধু `booking_id` এবং `trip_seat_id`-এর Composite Primary Key থাকবে।
- Historical Booking Association রাখার জন্য `trip_seat_id`-এ Global Unique Constraint দেওয়া হবে না।

---

# 9. Table 6: payments

এই Table-এ Booking-এর Payment Attempt, Gateway Transaction এবং Payment Status সংরক্ষণ করা হবে।

একটি Booking-এর Payment Failed হলে Customer আবার Payment Attempt করতে পারবেন।

## Initial Table

| Payment ID | Booking ID | User ID | User Name | Trip ID | Train Name | Payment Reference | Gateway Transaction ID | Amount | Status |
|---|---|---|---|---|---|---|---|---|---|
| P001 | B001 | U001 | Murad Hosen | TR001 | Sundarban Express | PAY001 | TXN001 | 3200 | SUCCESS |
| P002 | B002 | U002 | Rahim Ahmed | TR002 | Sundarban Express | PAY002 | TXN002 | 1600 | FAILED |
| P003 | B003 | U003 | Karim Hasan | TR003 | Chitra Express | PAY003 | TXN003 | 1600 | PENDING |

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ Atomic Value রয়েছে।
- Amount একটি Single Numeric Value।
- Gateway Transaction ID একটি Single Value।
- Status আলাদা Attribute।
- প্রতিটি Payment-এর Unique ID রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
payment_id
```

**Candidate Keys:**

```text
payment_id
payment_reference
```

ধরে নিচ্ছি Payment Reference Unique।

**Functional Dependencies:**

```text
payment_id → booking_id, user_id, user_name,
             trip_id, train_name, payment_reference,
             gateway_transaction_id, amount, status

payment_reference → payment_id, booking_id,
                    amount, status
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- Candidate Key-ও Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে Payment Table-এর মধ্যে Booking এবং User-এর তথ্য পুনরায় রাখা হয়েছে।

**Functional Dependencies:**

```text
payment_id → booking_id

booking_id → user_id, trip_id

user_id → user_name

trip_id → train_id

train_id → train_name
```

তাহলে:

```text
payment_id
     |
     v
 booking_id
     |
     +----------+
     |          |
     v          v
  user_id     trip_id
     |          |
     v          v
 user_name   train_id
                |
                v
            train_name
```

এখানে User Name এবং Train Name Payment-এর Key-এর ওপর সরাসরি নির্ভরশীল নয়।

এগুলো অন্য Non-key Attribute-এর মাধ্যমে নির্ভরশীল।

এটি Transitive Dependency।

<badge color="danger">3NF Fail</badge>

তাই Transitive Dependency দূর করে Table-কে 3NF-এ Convert করতে হবে।

## Step 3.1: 3NF-এ Convert করা

**ধাপ ১: Booking এবং User Information আলাদা করা**

`bookings` Table-এ Booking এবং User-এর সম্পর্ক ইতিমধ্যে সংরক্ষিত রয়েছে।

তাই Payment Table-এ User Name, User ID, Trip ID এবং Train Name পুনরায় রাখব না।

**ধাপ ২: Payment Table-এ Booking Foreign Key ব্যবহার করা**

### Final Table: payments

| Payment ID | Booking ID | Payment Reference | Gateway Transaction ID | Amount | Currency | Status |
|---|---|---|---|---|---|---|
| P001 | B001 | PAY001 | TXN001 | 3200 | BDT | SUCCEEDED |
| P002 | B002 | PAY002 | TXN002 | 1600 | BDT | FAILED |
| P003 | B003 | PAY003 | TXN003 | 1600 | BDT | PENDING |

**Functional Dependency:**

```text
payment_id → booking_id, payment_reference,
             gateway_transaction_id, amount,
             currency, status
```

এখন Payment-এর সব Non-key Attribute সরাসরি Payment-এর Key-এর ওপর নির্ভরশীল।

<badge color="success">3NF Pass</badge>

## Step 3.2: Payment Events আলাদা করা

একটি Payment-এর একাধিক Gateway Event তৈরি হতে পারে।

যেমন:

- PAYMENT_INITIATED
- PAYMENT_PENDING
- PAYMENT_SUCCESS
- PAYMENT_FAILED
- PAYMENT_REFUNDED

তাই Payment Event History আলাদা Table-এ সংরক্ষণ করব।

### New Table: payment_events

| Event ID | Payment ID | Gateway Event ID | Event Type | Processing Status |
|---|---|---|---|---|
| E001 | P001 | EVT001 | PAYMENT_INITIATED | PROCESSED |
| E002 | P001 | EVT002 | PAYMENT_SUCCESS | PROCESSED |
| E003 | P002 | EVT003 | PAYMENT_INITIATED | PROCESSED |
| E004 | P002 | EVT004 | PAYMENT_FAILED | PROCESSED |

**Functional Dependency:**

```text
event_id → payment_id, gateway_event_id,
           event_type, processing_status
```

Constraint:

```sql
UNIQUE (gateway_event_id)
```

এর ফলে একই Gateway Event একাধিকবার Process হওয়া প্রতিরোধ করা যাবে।

**Relationship:**

```text
payments
   |
   | payment_id
   |
   v
payment_events
```

**Final Decision:**

Payment-এর মধ্যে থাকা Transitive Dependency দূর করা হয়েছে। Payment এবং Payment Event History আলাদা করা হয়েছে।

এখন `payments` এবং `payment_events` Table 3NF মেনে চলে।

**মনে রাখবে:** Payment Event আলাদা করা 3NF-এর বাধ্যতামূলক নিয়ম নয়। এটি একটি Payment-এর একাধিক Gateway Event-এর History সংরক্ষণের Business Requirement অনুযায়ী করা হয়েছে।

---

# 10. Final Database Tables

প্রাথমিক ৬টি Table Normalize করার পর এবং Business Requirements অনুযায়ী প্রয়োজনীয় Entity যোগ করার পর Final Database Structure হবে:

| Table | কাজ |
|---|---|
| `users` | যাত্রীদের Account Information |
| `stations` | Railway Station Information |
| `trains` | Train Information |
| `trips` | নির্দিষ্ট তারিখের Train Schedule |
| `trip_stops` | Intermediate Station এবং Stop Sequence |
| `trip_seats` | প্রতিটি Trip-এর Seat Inventory |
| `bookings` | Customer Reservation Information |
| `booking_seats` | Booking এবং Selected Seat-এর সম্পর্ক |
| `payments` | Payment Attempt এবং Status |
| `payment_events` | Gateway Event History |

## 10.1 Additional Business Tables

সম্পূর্ণ Train Ticket Booking System বাস্তবায়নের জন্য আরও কয়েকটি Table প্রয়োজন হবে।

### A. tickets

Confirmed Booking-এর Ticket Information সংরক্ষণ করবে।

| Ticket ID | Booking ID | Ticket Number | Status |
|---|---|---|---|
| TK001 | B001 | TKT-1001 | ISSUED |
| TK002 | B002 | TKT-1002 | ISSUED |

Constraint:

```sql
UNIQUE (booking_id)
UNIQUE (ticket_number)
```

এখানে একটি Booking-এর জন্য একটি Ticket Document ধরে নেওয়া হয়েছে।

### B. refunds

Payment Refund-এর তথ্য সংরক্ষণ করবে।

| Refund ID | Payment ID | Gateway Refund ID | Amount | Status |
|---|---|---|---|---|
| RF001 | P001 | GR001 | 800 | PENDING |
| RF002 | P002 | GR002 | 1600 | SUCCEEDED |

### C. outbox_events

Database Transaction Commit হওয়ার পরে প্রকাশ করতে হবে এমন Event সংরক্ষণ করবে।

| Event ID | Event Type | Aggregate ID | Published At |
|---|---|---|---|
| OE001 | BOOKING_CONFIRMED | B001 | NULL |
| OE002 | PAYMENT_SUCCEEDED | B001 | NULL |

এটি Transactional Outbox Pattern বাস্তবায়নে সাহায্য করবে।

---

# 11. Final Normalization Summary

| Initial Table | 1NF | 2NF | 3NF | Final Action |
|---|---|---|---|---|
| `users` | Pass | Pass | Pass | পরিবর্তন প্রয়োজন নেই |
| `trains` | Pass | Pass | Pass | পরিবর্তন প্রয়োজন নেই |
| `trips` | Pass | Pass | Fail | Train এবং Station Information আলাদা করা |
| `trip_stops` | Pass | Fail | 2NF করার পর Fail | Partial এবং Transitive Dependency দূর করা |
| `bookings` | Fail | 1NF করার পর Pass | Fail | Seat, User এবং Trip Information আলাদা করা |
| `payments` | Pass | Pass | Fail | Booking এবং User Information আলাদা করা |

**Note:** `bookings` Table প্রথমে 1NF Fail করেছিল। Repeating Group দূর করার পর 1NF Pass করে। এরপর 2NF এবং 3NF পরীক্ষা করা হয়েছে।

---

# 12. Final Database Relationship

```text
users
  |
  | 1:N
  v
bookings
  |
  +----------------------+
  |                      |
  | 1:N                  | 1:N
  v                      v
booking_seats         payments
  |                      |
  | N:1                  | 1:N
  v                      v
trip_seats           payment_events
  |
  | N:1
  v
trips
  |
  +----------------------+
  |                      |
  | N:1                  | 1:N
  v                      v
trains                trip_stops
                         |
                         | N:1
                         v
                      stations
```

## 12.1 Important Relationships

| Relationship | Type | Implementation |
|---|---|---|
| Users → Bookings | 1:N | `bookings.user_id` |
| Trains → Trips | 1:N | `trips.train_id` |
| Stations → Trips | 1:N | Departure/Arrival Station FK |
| Trips → Trip Stops | 1:N | `trip_stops.trip_id` |
| Stations → Trip Stops | 1:N | `trip_stops.station_id` |
| Trips → Trip Seats | 1:N | `trip_seats.trip_id` |
| Users → Bookings | 1:N | `bookings.user_id` |
| Bookings → Booking Seats | 1:N | `booking_seats.booking_id` |
| Trip Seats → Booking Seats | 1:N Historical | `booking_seats.trip_seat_id` |
| Bookings → Payments | 1:N | `payments.booking_id` |
| Payments → Payment Events | 1:N | `payment_events.payment_id` |
| Bookings → Tickets | 1:1 | `tickets.booking_id` UNIQUE |
| Payments → Refunds | 1:N | `refunds.payment_id` |

---

# 13. Normalization-এর গুরুত্বপূর্ণ Rules

| Normal Form | কী Check করতে হবে? | সমস্যা থাকলে কী করতে হবে? |
|---|---|---|
| 1NF | Atomic Value আছে কি না | Repeating Group এবং Multiple Value আলাদা করতে হবে |
| 2NF | Partial Dependency আছে কি না | Partial Dependency অনুযায়ী Decompose করতে হবে |
| 3NF | Transitive Dependency আছে কি না | Non-key Attribute-এর Dependency আলাদা করতে হবে |

## মনে রাখার সহজ নিয়ম

**1NF:**

একটি Cell-এ একটি Value।

**2NF:**

একটি Non-key Attribute সম্পূর্ণ Candidate Key-এর ওপর নির্ভর করবে।

**3NF:**

একটি Non-key Attribute অন্য Non-key Attribute-এর মাধ্যমে নির্ভরশীল হবে না।

---

# 14. Interview-এর জন্য গুরুত্বপূর্ণ প্রশ্ন

### Q1. Train এবং Trip আলাদা Table-এ রাখা হয় কেন?

Train হলো একটি স্থায়ী Business Entity। Trip হলো নির্দিষ্ট তারিখ ও সময়ে Train-এর একটি নির্দিষ্ট Journey। একটি Train প্রতিদিন একাধিক Trip পরিচালনা করতে পারে। তাই Train এবং Trip-এর তথ্য আলাদা রাখা হয়।

### Q2. trip_seats Table কেন প্রয়োজন?

একই Physical Seat বিভিন্ন Trip-এ আলাদাভাবে Available, HELD অথবা BOOKED হতে পারে। তাই প্রতিটি Trip-এর জন্য আলাদা Seat Inventory রাখতে হয়।

### Q3. booking_seats Table কেন প্রয়োজন?

একটি Booking-এ একাধিক Seat থাকতে পারে। আবার একই Seat সময়ের সঙ্গে বিভিন্ন Historical Booking-এর সঙ্গে যুক্ত থাকতে পারে। তাই Booking এবং Trip Seat-এর Many-to-Many Historical Relationship পরিচালনার জন্য Junction Table প্রয়োজন।

### Q4. trip_seats এবং booking_seats-এ Fare দুবার রাখা হয় কেন?

`trip_seats.fare` বর্তমান Fare নির্দেশ করে। অন্যদিকে `booking_seats.fare_snapshot` Booking তৈরির সময় গৃহীত Fare সংরক্ষণ করে। ভবিষ্যতে Fare পরিবর্তন হলেও আগের Booking-এর Amount পরিবর্তিত হবে না।

### Q5. একই Seat যেন দুইজন Book করতে না পারে, সেটি কীভাবে নিশ্চিত করবে?

`trip_seats` Table-এ `UNIQUE (trip_id, seat_number)` ব্যবহার করব। পাশাপাশি Transaction, `SELECT ... FOR UPDATE` এবং Seat Status Validation ব্যবহার করব।

### Q6. একটি Booking-এর একাধিক Payment Attempt থাকতে পারে কেন?

Payment Gateway Timeout, Failed Payment অথবা Customer Retry-এর কারণে একটি Booking-এর একাধিক Payment Attempt হতে পারে। তাই `bookings` এবং `payments`-এর মধ্যে One-to-Many Relationship ব্যবহার করা হয়।

### Q7. Payment Timeout হলে কি Booking Failed করা উচিত?

না। Network Timeout মানেই Payment Failed নয়। Payment-এর প্রকৃত ফলাফল জানতে Gateway API অথবা Webhook দিয়ে Reconciliation করতে হবে।

### Q8. Database Normalization করলেই কি Double Booking প্রতিরোধ করা যায়?

না। Normalization Data Duplication কমায়। Double Booking প্রতিরোধের জন্য Database Constraints, Row Locking, Transactions এবং Atomic Seat Allocation প্রয়োজন।

### Q9. 2NF এবং 3NF-এর মধ্যে পার্থক্য কী?

2NF Partial Dependency দূর করে। 3NF Transitive Dependency দূর করে। 3NF-এর আগে Table-কে অবশ্যই 2NF মেনে চলতে হবে।

### Q10. সব Table কি Normalize করার জন্য ভাঙতে হয়?

না। কোনো Table যদি 1NF, 2NF এবং 3NF আগে থেকেই মেনে চলে, তাহলে শুধু Normalization-এর জন্য সেটিকে ভাঙার প্রয়োজন নেই।

---

# 15. Final Learning Flow

```text
Business Requirements
        |
        v
Identify Entities
        |
        v
Initial Database Tables
        |
        v
       1NF
        |
        v
Check Atomic Values
        |
        v
       2NF
        |
        v
Check Partial Dependency
        |
        +----------------+
        |                |
      Pass              Fail
        |                |
        |                v
        |         Remove Partial
        |          Dependency
        |                |
        +----------------+
                |
                v
               3NF
                |
                v
     Check Transitive Dependency
                |
          +-----+-----+
          |           |
         Pass        Fail
          |           |
          |           v
          |     Remove Transitive
          |       Dependency
          |           |
          +-----+-----+
                |
                v
        Final Normalized
            Database
                |
                v
      Define Relationships
                |
                v
      Apply Constraints
                |
                v
      Implement Transactions
```

**সবচেয়ে গুরুত্বপূর্ণ শিক্ষা:**

Database Design শুরু করতে হবে Business Requirements বোঝার মাধ্যমে। এরপর Entity, Attribute, Candidate Key এবং Functional Dependency শনাক্ত করতে হবে।

তারপর ধারাবাহিকভাবে 1NF, 2NF এবং 3NF Check করতে হবে।

- 1NF-এ Repeating Group এবং Multiple Value দূর করতে হবে।
- 2NF-এ Partial Dependency দূর করতে হবে।
- 3NF-এ Transitive Dependency দূর করতে হবে।

সবশেষে Foreign Key, Unique Constraint, Check Constraint এবং Transaction ব্যবহার করে Database Integrity নিশ্চিত করতে হবে।

**মনে রাখবে:** Normalization একটি Database-কে সঠিকভাবে Organize করে, কিন্তু Concurrency Safety নিশ্চিত করার জন্য আলাদাভাবে Transaction, Row Locking এবং Database Constraints Design করতে হয়।