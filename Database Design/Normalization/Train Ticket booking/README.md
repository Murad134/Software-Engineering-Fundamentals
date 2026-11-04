# Functional Dependencies in a Train Ticket Booking System

Database Normalization বোঝার জন্য Train Ticket Booking System একটি ভালো বাস্তব উদাহরণ।

এই Project-এর মাধ্যমে আমরা শিখব:

1. Partial Dependency
2. Full Functional Dependency
3. Transitive Dependency

---

## 1. Partial Dependency

### What is Partial Dependency?

যখন কোনো Non-Prime Attribute একটি Composite Candidate Key-এর সম্পূর্ণ অংশের পরিবর্তে Key-এর শুধু একটি অংশের ওপর নির্ভরশীল হয়, তখন তাকে **Partial Dependency** বলে।

সহজ ভাষায়:

Composite Key-এর সবগুলো Column ব্যবহার না করে শুধু একটি Column দিয়েই যদি কোনো Non-Prime Attribute-এর Value নির্ধারণ করা যায়, তাহলে সেটি Partial Dependency।

### Example: Train Ticket Booking

ধরো, আমাদের একটি `BookingPassengers` Table আছে:

| BookingID | PassengerID | PassengerName | SeatNo |
|---|---|---|---|
| B101 | P01 | Rahim | A1 |
| B101 | P02 | Karim | A2 |
| B102 | P01 | Rahim | B1 |
| B102 | P03 | Sakib | B2 |

**Business Rules:**

- একজন Passenger একাধিক Booking করতে পারে।
- একটি Booking-এ একাধিক Passenger থাকতে পারে।
- প্রতিটি Booking-এর মধ্যে একজন Passenger-এর একটি Seat থাকে।

### Identify the Candidate Key

শুধু `BookingID` দিয়ে Passenger শনাক্ত করা সম্ভব নয়, কারণ একটি Booking-এ একাধিক Passenger থাকতে পারে।

আবার শুধু `PassengerID` দিয়েও Booking শনাক্ত করা সম্ভব নয়, কারণ একজন Passenger একাধিক Booking করতে পারে।

তাই Composite Candidate Key:

```text
(BookingID, PassengerID)
```

### Functional Dependencies

```text
PassengerID → PassengerName

(BookingID, PassengerID) → SeatNo
```

এখন লক্ষ্য করো:

`PassengerName` নির্ধারণ করার জন্য শুধু `PassengerID` যথেষ্ট।

যেমন:

```text
PassengerID = P01
PassengerName = Rahim
```

এখানে সম্পূর্ণ Composite Key `(BookingID, PassengerID)` প্রয়োজন হচ্ছে না।

শুধু `PassengerID` দিয়ে `PassengerName` নির্ধারণ করা যাচ্ছে।

তাই এটি Partial Dependency।

### How to Remove Partial Dependency?

Passenger-এর তথ্য আলাদা Table-এ রাখতে হবে।

**Passengers Table**

| PassengerID (PK) | PassengerName |
|---|---|
| P01 | Rahim |
| P02 | Karim |
| P03 | Sakib |

**BookingPassengers Table**

| BookingID (PK, FK) | PassengerID (PK, FK) | SeatNo |
|---|---|---|
| B101 | P01 | A1 |
| B101 | P02 | A2 |
| B102 | P01 | B1 |
| B102 | P03 | B2 |

এখন:

- Passenger-এর তথ্য `Passengers` Table-এ থাকবে।
- Booking-এর সঙ্গে Passenger-এর সম্পর্ক এবং Seat-এর তথ্য `BookingPassengers` Table-এ থাকবে।

এভাবে Partial Dependency দূর করা হয়েছে।

**Remember:**

```text
Partial Dependency =
Composite Key-এর একটি অংশের ওপর
Non-Prime Attribute নির্ভরশীল।
```

---

## 2. Full Functional Dependency

### What is Full Functional Dependency?

যখন কোনো Non-Prime Attribute-এর Value নির্ধারণ করার জন্য Composite Candidate Key-এর সম্পূর্ণ অংশ প্রয়োজন হয়, তখন তাকে **Full Functional Dependency** বলে।

সহজ ভাষায়:

Composite Key-এর একটি Column দিয়ে কোনো Attribute-এর Value নির্দিষ্টভাবে বের করা যায় না, কিন্তু সম্পূর্ণ Composite Key ব্যবহার করলে Value বের করা যায়।

### Example: Train Ticket Booking

আমরা আগের `BookingPassengers` Table-এর উদাহরণ ব্যবহার করব।

| BookingID | PassengerID | SeatNo |
|---|---|---|
| B101 | P01 | A1 |
| B101 | P02 | A2 |
| B102 | P01 | B1 |
| B102 | P03 | B2 |

Composite Candidate Key:

```text
(BookingID, PassengerID)
```

### Functional Dependency

```text
(BookingID, PassengerID) → SeatNo
```

এখন লক্ষ্য করো:

- শুধু `BookingID` দিয়ে নির্দিষ্ট Passenger-এর Seat জানা সম্ভব নয়।
- শুধু `PassengerID` দিয়েও নির্দিষ্ট Booking-এর Seat জানা সম্ভব নয়।
- কিন্তু `BookingID` এবং `PassengerID` একসঙ্গে ব্যবহার করলে Seat জানা যায়।

অর্থাৎ:

```text
BookingID ↛ SeatNo

PassengerID ↛ SeatNo

(BookingID, PassengerID) → SeatNo
```

তাই এটি Full Functional Dependency।

### Why is Full Dependency Important?

Full Functional Dependency নিশ্চিত করে যে কোনো Non-Prime Attribute Composite Candidate Key-এর সম্পূর্ণ অংশের ওপর নির্ভরশীল, শুধু Key-এর একটি অংশের ওপর নয়।

এটি Second Normal Form (2NF) বোঝার জন্য গুরুত্বপূর্ণ।

**Remember:**

```text
Full Dependency =
Composite Key-এর সম্পূর্ণ অংশের ওপর
Non-Prime Attribute নির্ভরশীল।
```

---

## 3. Transitive Dependency

### What is Transitive Dependency?

যখন কোনো Non-Prime Attribute অন্য একটি Non-Prime Attribute-এর মাধ্যমে Candidate Key-এর ওপর নির্ভরশীল হয়, তখন তাকে সাধারণত **Transitive Dependency** বলে।

সহজ ভাষায়:

একটি Attribute অন্য একটি Attribute-এর ওপর নির্ভরশীল, আর সেই Attribute আবার Candidate Key-এর ওপর নির্ভরশীল হলে Transitive Dependency তৈরি হতে পারে।

### General Structure

```text
A → B

B → C

Therefore:

A → C
```

### Example: Train Ticket Booking

ধরো, আমাদের একটি `Bookings` Table আছে:

| BookingID | ScheduleID | TrainID | TrainName |
|---|---|---|---|
| B101 | S01 | T01 | Subarna Express |
| B102 | S02 | T02 | Ekota Express |
| B103 | S03 | T01 | Subarna Express |

**Business Rules:**

- প্রতিটি Booking-এর একটি Unique BookingID রয়েছে।
- প্রতিটি Schedule একটি নির্দিষ্ট Train-এর জন্য তৈরি।
- প্রতিটি Train-এর একটি TrainName রয়েছে।

### Identify the Candidate Key

```text
BookingID
```

এখানে `BookingID` একটি Single-Column Candidate Key।

### Functional Dependencies

```text
BookingID → ScheduleID

ScheduleID → TrainID

TrainID → TrainName
```

এখন Dependency-গুলো লক্ষ্য করো:

1. `BookingID` দিয়ে `ScheduleID` জানা যায়।
2. `ScheduleID` দিয়ে `TrainID` জানা যায়।
3. `TrainID` দিয়ে `TrainName` জানা যায়।

তাই Dependency Structure:

```text
BookingID
    ↓
ScheduleID
    ↓
TrainID
    ↓
TrainName
```

অর্থাৎ:

```text
BookingID → ScheduleID

ScheduleID → TrainID

TrainID → TrainName
```

এখানে `TrainName` সরাসরি `BookingID`-এর পরিবর্তে অন্য Attribute-এর মাধ্যমে নির্ধারিত হচ্ছে।

তাই এখানে Transitive Dependency রয়েছে।

### Why is Transitive Dependency a Problem?

একই Train-এর Name বারবার Booking Table-এ সংরক্ষণ করতে হচ্ছে।

এর ফলে:

1. **Update Anomaly:** Train-এর নাম পরিবর্তন হলে একাধিক Booking-এর Row Update করতে হতে পারে।
2. **Insertion Anomaly:** কোনো Booking তৈরি হওয়ার আগে Train-এর তথ্য সংরক্ষণ করা কঠিন হতে পারে।
3. **Deletion Anomaly:** কোনো Train-এর শেষ Booking Delete করলে Train-এর তথ্যও হারিয়ে যেতে পারে।

### How to Remove Transitive Dependency?

Train এবং Schedule-এর তথ্য আলাদা Table-এ রাখতে হবে।

**Trains Table**

| TrainID (PK) | TrainName |
|---|---|
| T01 | Subarna Express |
| T02 | Ekota Express |

**Schedules Table**

| ScheduleID (PK) | TrainID (FK) |
|---|---|
| S01 | T01 |
| S02 | T02 |
| S03 | T01 |

**Bookings Table**

| BookingID (PK) | ScheduleID (FK) |
|---|---|
| B101 | S01 |
| B102 | S02 |
| B103 | S03 |

এখন:

- Train-এর তথ্য `Trains` Table-এ থাকবে।
- Schedule-এর তথ্য `Schedules` Table-এ থাকবে।
- Booking-এর তথ্য `Bookings` Table-এ থাকবে।

এভাবে Transitive Dependency দূর করা হয়েছে।

**Remember:**

```text
Transitive Dependency =
Candidate Key → Non-Prime Attribute
→ Another Non-Prime Attribute
```

---

## 4. Partial vs Full vs Transitive Dependency

| বিষয় | Partial Dependency | Full Dependency | Transitive Dependency |
|---|---|---|---|
| Dependency | Composite Key-এর একটি অংশের ওপর | সম্পূর্ণ Composite Key-এর ওপর | অন্য Attribute-এর মাধ্যমে Key-এর ওপর |
| Composite Key | প্রয়োজন | প্রয়োজন | প্রয়োজন নেই |
| Example | PassengerID → PassengerName | (BookingID, PassengerID) → SeatNo | BookingID → ScheduleID → TrainID |
| Normalization | 2NF-এর নিয়ম ভঙ্গ করে | 2NF-এর জন্য গুরুত্বপূর্ণ | সাধারণ Non-Prime Attribute-এর ক্ষেত্রে 3NF-এর নিয়ম ভঙ্গ করে |

---

## 5. Quick Revision for Interview

**Q1. What is Partial Dependency?**

যখন কোনো Non-Prime Attribute Composite Candidate Key-এর সম্পূর্ণ Key-এর পরিবর্তে তার একটি অংশের ওপর নির্ভরশীল হয়, তখন তাকে Partial Dependency বলে।

**Q2. What is Full Functional Dependency?**

যখন কোনো Non-Prime Attribute নির্ধারণ করার জন্য Composite Candidate Key-এর সম্পূর্ণ অংশ প্রয়োজন হয়, তখন তাকে Full Functional Dependency বলে।

**Q3. What is Transitive Dependency?**

যখন কোনো Non-Prime Attribute অন্য একটি Non-Prime Attribute-এর মাধ্যমে Candidate Key-এর ওপর নির্ভরশীল হয়, তখন তাকে সাধারণত Transitive Dependency বলে।

**Q4. Which Normal Form removes Partial Dependency?**

Second Normal Form (2NF)।

**Q5. Which Normal Form removes Transitive Dependency?**

Third Normal Form (3NF), সাধারণ Non-Prime Attribute-এর ক্ষেত্রে।

**Q6. Can Partial Dependency exist with a single-column Candidate Key?**

না। Single-Column Candidate Key-এর কোনো proper subset নেই। তাই ওই Key-এর ওপর Partial Dependency সম্ভব নয়।

---

## 6. Easy Way to Remember

```text
Partial Dependency:

(BookingID, PassengerID) → PassengerName

PassengerID → PassengerName


Full Functional Dependency:

(BookingID, PassengerID) → SeatNo

BookingID ↛ SeatNo

PassengerID ↛ SeatNo


Transitive Dependency:

BookingID → ScheduleID

ScheduleID → TrainID

TrainID → TrainName
```