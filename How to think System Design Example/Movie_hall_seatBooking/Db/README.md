# Database Normalization: 1NF → 2NF → 3NF

## Cinema Hall Seat Booking System

# 1. Database Normalization কী?

Database Normalization হলো Database-এর Data-কে সঠিকভাবে একাধিক সম্পর্কযুক্ত Table-এ সাজানোর একটি প্রক্রিয়া।

এর প্রধান উদ্দেশ্য:

1. Duplicate Data কমানো।
2. Data Inconsistency প্রতিরোধ করা।
3. Insert, Update এবং Delete Anomaly প্রতিরোধ করা।
4. Data Integrity বজায় রাখা।
5. Database Structure পরিষ্কার ও Maintainable করা।
6. Concurrent Booking-এর সময় Data Consistency বজায় রাখতে সাহায্য করা।

এই Document-এ আমরা Cinema Hall Seat Booking System-এর প্রাথমিক ৬টি Table Normalize করব।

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
     |                  2NF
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

**মনে রাখবে:** 2NF পাস করার আগে 3NF Check করা যাবে না। কারণ 3NF-এর পূর্বশর্ত হলো Table-কে 2NF মেনে চলতে হবে।

---

# 2. প্রয়োজনীয় কিছু ধারণা

## 2.1 Functional Dependency কী?

একটি Attribute-এর Value দিয়ে অন্য Attribute-এর Value নির্ধারণ করা গেলে তাকে Functional Dependency বলে।

Example:

```text
cinema_id → cinema_name
```

এখানে `cinema_id` দিয়ে একটি Cinema-এর `cinema_name` নির্ধারণ করা যায়।

## 2.2 Candidate Key কী?

যে Minimal Attribute বা Attribute-এর Combination দিয়ে একটি Table-এর প্রতিটি Row Uniqueভাবে শনাক্ত করা যায়, তাকে Candidate Key বলে।

Example:

```text
show_id
```

অথবা:

```text
(show_id, seat_id)
```

যদি দ্বিতীয় Combination-টি Unique হয় এবং এর কোনো অংশ একা Row শনাক্ত করতে না পারে, তাহলে এটি একটি Composite Candidate Key।

## 2.3 Partial Dependency কী?

যখন কোনো Non-key Attribute একটি Composite Candidate Key-এর সম্পূর্ণ অংশের পরিবর্তে শুধু একটি অংশের ওপর নির্ভর করে, তখন তাকে Partial Dependency বলে।

Example:

```text
Composite Key = (show_id, seat_id)

show_id → movie_title
```

এখানে `movie_title` সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল নয়। শুধু `show_id`-এর ওপর নির্ভরশীল।

এটি Partial Dependency।

**2NF-এর জন্য Partial Dependency দূর করতে হবে।**

## 2.4 Transitive Dependency কী?

যখন কোনো Non-key Attribute অন্য একটি Non-key Attribute-এর মাধ্যমে Primary Key-এর ওপর নির্ভরশীল হয়, তখন তাকে Transitive Dependency বলে।

Example:

```text
show_id → movie_id

movie_id → movie_title
```

তাহলে:

```text
show_id → movie_id → movie_title
```

এখানে `movie_title` সরাসরি Show-এর তথ্য নয়। এটি Movie-এর তথ্য।

এটি Transitive Dependency।

**3NF-এর জন্য Transitive Dependency দূর করতে হবে।**

---

# 3. Initial Database: ৬টি Table

আমাদের প্রাথমিক Database-এ নিচের ৬টি Table বিবেচনা করব:

1. `cinemas`
2. `halls`
3. `seats`
4. `movies`
5. `shows`
6. `show_seats`

এর মধ্যে `show_seats` হলো সবচেয়ে গুরুত্বপূর্ণ Table। কারণ একটি নির্দিষ্ট Show-এর প্রতিটি Seat-এর Availability, Hold এবং Booking Status এই Table-এর মাধ্যমে নিয়ন্ত্রণ করা হবে।

পরবর্তীতে Booking এবং Payment-এর জন্য প্রয়োজনীয় Table তৈরি করব।

---

# 4. Table 1: cinemas

এই Table-এ Cinema Hall-এর মালিকানা প্রতিষ্ঠান বা Cinema Location-এর তথ্য সংরক্ষণ করা হবে।

## Initial Table

| Cinema ID | Cinema Name | Address | City | Phone | Email |
|---|---|---|---|---|---|
| C001 | Star Cineplex | Bashundhara City | Dhaka | 01711111111 | star@gmail.com |
| C002 | Blockbuster Cinemas | Jamuna Future Park | Dhaka | 01722222222 | blockbuster@gmail.com |
| C003 | Silver Screen | Chattogram | Chattogram | 01733333333 | silver@gmail.com |

## Step 1: 1NF Check

**1NF-এর নিয়ম:**

- প্রতিটি Cell-এ Atomic Value থাকতে হবে।
- একটি Cell-এর মধ্যে একাধিক Value রাখা যাবে না।
- প্রতিটি Row-কে Uniqueভাবে শনাক্ত করা যেতে হবে।

**যাচাই:**

- Cinema ID একটি Single Value।
- Cinema Name একটি Single Value।
- Address এবং City আলাদা Column-এ রয়েছে।
- Phone এবং Email প্রতিটি Cell-এ একটি করে Value রয়েছে।
- প্রতিটি Cinema-এর Unique ID রয়েছে।

**1NF Pass**

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
cinema_id
```

**Candidate Keys:**

```text
cinema_id
email
```

ধরে নিচ্ছি প্রতিটি Cinema-এর Email Unique।

**Functional Dependencies:**

```text
cinema_id → cinema_name, address, city, phone, email

email → cinema_id, cinema_name, address, city, phone
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- Candidate Key-ও Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency হওয়ার সুযোগ নেই।

**2NF Pass**

এই Table 2NF মেনে চলে।

## Step 3: 3NF Check

**Functional Dependency:**

```text
cinema_id → cinema_name, address, city, phone, email
```

এখানে সব Non-key Attribute সরাসরি Candidate Key-এর ওপর নির্ভরশীল।

অন্য কোনো Non-key Attribute-এর মাধ্যমে নির্ভরশীল নয়।

**3NF Pass**

**Final Decision:**

`cinemas` Table ইতিমধ্যে 1NF, 2NF এবং 3NF মেনে চলে। তাই এই Table ভাঙার প্রয়োজন নেই।

---

# 5. Table 2: halls

এই Table-এ প্রতিটি Cinema-এর ভিতরে থাকা Hall-এর তথ্য সংরক্ষণ করা হবে।

## Initial Table

| Hall ID | Hall Name | Cinema ID | Cinema Name | City | Total Seats |
|---|---|---|---|---|---|
| H001 | Hall 1 | C001 | Star Cineplex | Dhaka | 120 |
| H002 | Hall 2 | C001 | Star Cineplex | Dhaka | 100 |
| H003 | Hall 1 | C002 | Blockbuster Cinemas | Dhaka | 150 |
| H004 | Hall 1 | C003 | Silver Screen | Chattogram | 90 |

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ একটি Atomic Value রয়েছে।
- Cinema ID এবং Hall ID আলাদা Attribute।
- প্রতিটি Hall-এর Unique ID রয়েছে।

**1NF Pass**

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
hall_id
```

**Candidate Keys:**

```text
hall_id
(cinema_id, hall_name)
```

ধরে নিচ্ছি একই Cinema-এর মধ্যে Hall Name Unique।

**Functional Dependencies:**

```text
hall_id → hall_name, cinema_id, cinema_name, city, total_seats

(cinema_id, hall_name) → hall_id, total_seats

cinema_id → cinema_name, city
```

**যাচাই:**

- `hall_id` Single Attribute।
- Composite Candidate Key হলো `(cinema_id, hall_name)`।
- `total_seats` সম্পূর্ণ Composite Candidate Key-এর ওপর নির্ভরশীল।
- `cinema_name` এবং `city` শুধু `cinema_id`-এর ওপর নির্ভরশীল।

এখানে একটি বিষয় বুঝতে হবে:

```text
cinema_id → cinema_name, city
```

এটি Partial Dependency নয়, কারণ `cinema_id` Composite Candidate Key-এর একটি অংশ।

কিন্তু এটি `hall_id`-এর মাধ্যমে Transitive Dependency তৈরি করছে।

2NF-এর ক্ষেত্রে `hall_id` Primary Key এবং Composite Candidate Key-এর ওপর নির্ভরশীলতা পরীক্ষা করতে হবে।

এখানে Composite Candidate Key-এর কোনো Partial Dependency নেই।

**2NF Pass**

এখন 3NF Check করব।

## Step 3: 3NF Check

**Functional Dependencies:**

```text
hall_id → cinema_id

cinema_id → cinema_name, city
```

তাহলে:

```text
hall_id
    |
    v
cinema_id
    |
    v
cinema_name, city
```

এখানে `cinema_name` এবং `city` সরাসরি Hall-এর Primary Key-এর ওপর নির্ভরশীল নয়।

এগুলো `cinema_id`-এর মাধ্যমে নির্ভরশীল।

এটি Transitive Dependency।

**3NF Fail**

তাই Transitive Dependency দূর করতে হবে।

## Step 3.1: 3NF-এ Convert করা

Cinema-এর তথ্য ইতিমধ্যে `cinemas` Table-এ রয়েছে।

তাই `halls` Table-এ Cinema Name এবং City পুনরায় রাখার প্রয়োজন নেই।

**Final Table: halls**

| Hall ID | Hall Name | Cinema ID | Total Seats |
|---|---|---|---|
| H001 | Hall 1 | C001 | 120 |
| H002 | Hall 2 | C001 | 100 |
| H003 | Hall 1 | C002 | 150 |
| H004 | Hall 1 | C003 | 90 |

**Functional Dependency:**

```text
hall_id → hall_name, cinema_id, total_seats

(cinema_id, hall_name) → hall_id, total_seats
```

এখন Cinema Name এবং City-এর কোনো Transitive Dependency নেই।

**3NF Pass**

**Final Decision:**

`cinema_name` এবং `city` আলাদা করার মাধ্যমে Transitive Dependency দূর হয়েছে।

চূড়ান্ত Relationship:

```text
cinemas
   |
   | cinema_id
   |
   v
 halls
```

---

# 6. Table 3: seats

এই Table-এ প্রতিটি Hall-এর Physical Seat-এর তথ্য সংরক্ষণ করা হবে।

## Initial Table

| Seat ID | Hall ID | Hall Name | Cinema Name | Row Label | Seat Number | Seat Type |
|---|---|---|---|---|---|---|
| S001 | H001 | Hall 1 | Star Cineplex | A | 1 | STANDARD |
| S002 | H001 | Hall 1 | Star Cineplex | A | 2 | STANDARD |
| S003 | H001 | Hall 1 | Star Cineplex | B | 1 | PREMIUM |
| S004 | H002 | Hall 2 | Star Cineplex | A | 1 | VIP |

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ Atomic Value রয়েছে।
- Row Label এবং Seat Number আলাদা।
- প্রতিটি Seat-এর Unique ID রয়েছে।

**1NF Pass**

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
seat_id
```

**Candidate Keys:**

```text
seat_id

(hall_id, row_label, seat_number)
```

ধরে নিচ্ছি একটি Hall-এর একই Row-তে একই Seat Number দুইবার থাকবে না।

**Functional Dependencies:**

```text
seat_id → hall_id, row_label, seat_number, seat_type

(hall_id, row_label, seat_number) → seat_id, seat_type

hall_id → hall_name, cinema_name
```

**যাচাই:**

- `seat_id` Single Attribute।
- Composite Candidate Key হলো `(hall_id, row_label, seat_number)`।
- `seat_type` সম্পূর্ণ Composite Candidate Key-এর ওপর নির্ভরশীল।
- Hall Name এবং Cinema Name শুধুমাত্র `hall_id` দিয়ে নির্ধারণ করা যাচ্ছে।

এখানে কোনো Partial Dependency নেই।

**2NF Pass**

এখন 3NF Check করব।

## Step 3: 3NF Check

**Functional Dependencies:**

```text
seat_id → hall_id

hall_id → hall_name, cinema_name
```

তাহলে:

```text
seat_id
   |
   v
hall_id
   |
   v
hall_name, cinema_name
```

Hall Name এবং Cinema Name সরাসরি Seat-এর তথ্য নয়।

এগুলো Hall-এর মাধ্যমে নির্ধারিত হচ্ছে।

এটি Transitive Dependency।

**3NF Fail**

## Step 3.1: 3NF-এ Convert করা

Hall-এর তথ্য `halls` Table-এ রয়েছে।

তাই `seats` Table-এ শুধু `hall_id` Foreign Key রাখব।

**Final Table: seats**

| Seat ID | Hall ID | Row Label | Seat Number | Seat Type |
|---|---|---|---|---|
| S001 | H001 | A | 1 | STANDARD |
| S002 | H001 | A | 2 | STANDARD |
| S003 | H001 | B | 1 | PREMIUM |
| S004 | H002 | A | 1 | VIP |

**Functional Dependency:**

```text
seat_id → hall_id, row_label, seat_number, seat_type
```

এখন সব Attribute সরাসরি Candidate Key-এর ওপর নির্ভরশীল।

**3NF Pass**

**Final Decision:**

`seats` Table থেকে Hall Name এবং Cinema Name সরিয়ে দেওয়া হয়েছে।

---

# 7. Table 4: movies

এই Table-এ Cinema Platform-এর Movie Information সংরক্ষণ করা হবে।

## Initial Table

| Movie ID | Movie Title | Director | Language | Duration | Genre | Genre Description |
|---|---|---|---|---|---|---|
| M001 | Inception | Christopher Nolan | English | 148 | Sci-Fi | Science Fiction |
| M002 | Interstellar | Christopher Nolan | English | 169 | Sci-Fi | Science Fiction |
| M003 | Parasite | Bong Joon-ho | Korean | 132 | Thriller | Suspense Story |

## Step 1: 1NF Check

**যাচাই:**

- Movie ID একটি Single Value।
- Movie Title একটি Single Value।
- Duration একটি Numeric Value।
- Genre এবং Genre Description আলাদা Column-এ রয়েছে।
- প্রতিটি Movie-এর Unique ID রয়েছে।

**1NF Pass**

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
movie_id
```

**Candidate Keys:**

```text
movie_id
```

**Functional Dependency:**

```text
movie_id → movie_title, director, language,
           duration, genre, genre_description
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

**2NF Pass**

এখন 3NF Check করব।

## Step 3: 3NF Check

**Functional Dependency:**

```text
movie_id → genre

genre → genre_description
```

তাহলে:

```text
movie_id
    |
    v
  genre
    |
    v
genre_description
```

এখানে `genre_description` একটি Non-key Attribute `genre`-এর মাধ্যমে নির্ধারিত হচ্ছে।

এটি Transitive Dependency।

**3NF Fail**

## Step 3.1: 3NF-এ Convert করা

Genre-এর তথ্য আলাদা Table-এ রাখব।

**New Table: genres**

| Genre ID | Genre Name | Description |
|---|---|---|
| G001 | Sci-Fi | Science Fiction |
| G002 | Thriller | Suspense Story |
| G003 | Action | Action Based Movie |

**Final Table: movies**

| Movie ID | Movie Title | Director | Language | Duration | Genre ID |
|---|---|---|---|---|---|
| M001 | Inception | Christopher Nolan | English | 148 | G001 |
| M002 | Interstellar | Christopher Nolan | English | 169 | G001 |
| M003 | Parasite | Bong Joon-ho | Korean | 132 | G002 |

**Functional Dependencies:**

```text
genres:

genre_id → genre_name, description


movies:

movie_id → movie_title, director, language,
           duration, genre_id
```

এখন Genre Description-এর কোনো Transitive Dependency নেই।

**3NF Pass**

**Final Decision:**

Movie এবং Genre-এর তথ্য আলাদা করা হয়েছে।

চূড়ান্ত Relationship:

```text
genres
   |
   | genre_id
   |
   v
 movies
```

---

# 8. Table 5: shows

এই Table-এ কোন Movie কোন Cinema-এর কোন Hall-এ কখন প্রদর্শিত হবে তা সংরক্ষণ করা হবে।

## Initial Table

| Show ID | Movie ID | Movie Title | Hall ID | Hall Name | Cinema ID | Cinema Name | Start Time | End Time | Ticket Price |
|---|---|---|---|---|---|---|---|---|---|
| SH001 | M001 | Inception | H001 | Hall 1 | C001 | Star Cineplex | 2026-11-14 10:00 | 2026-11-14 12:30 | 500 |
| SH002 | M002 | Interstellar | H002 | Hall 2 | C001 | Star Cineplex | 2026-11-14 13:00 | 2026-11-14 16:00 | 600 |
| SH003 | M003 | Parasite | H003 | Hall 1 | C002 | Blockbuster | 2026-11-14 17:00 | 2026-11-14 19:30 | 450 |

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ Atomic Value রয়েছে।
- Start Time এবং End Time আলাদা।
- Movie ID এবং Hall ID আলাদা।
- প্রতিটি Show-এর Unique ID রয়েছে।

**1NF Pass**

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
show_id
```

**Candidate Keys:**

```text
show_id
```

**Functional Dependencies:**

```text
show_id → movie_id, movie_title, hall_id,
          hall_name, cinema_id, cinema_name,
          start_time, end_time, ticket_price
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

**2NF Pass**

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে Movie এবং Hall-এর তথ্য Show Table-এর মধ্যে পুনরায় রাখা হয়েছে।

**Functional Dependencies:**

```text
show_id → movie_id

movie_id → movie_title

show_id → hall_id

hall_id → hall_name, cinema_id

cinema_id → cinema_name
```

Dependency Flow:

```text
show_id
   |
   +--------------------+
   |                    |
   v                    v
movie_id              hall_id
   |                    |
   v                    v
movie_title          hall_name
                        |
                        v
                    cinema_id
                        |
                        v
                    cinema_name
```

এখানে Movie Title, Hall Name এবং Cinema Name সরাসরি Show-এর Key-এর ওপর নির্ভরশীল নয়।

এগুলো অন্য Non-key Attribute-এর মাধ্যমে নির্ধারিত হচ্ছে।

এটি Transitive Dependency।

**3NF Fail**

## Step 3.1: 3NF-এ Convert করা

Movie Information `movies` Table-এ রয়েছে।

Hall এবং Cinema Information যথাক্রমে `halls` এবং `cinemas` Table-এ রয়েছে।

তাই `shows` Table-এ শুধু Movie ID এবং Hall ID Foreign Key হিসেবে রাখব।

**Final Table: shows**

| Show ID | Movie ID | Hall ID | Start Time | End Time | Status |
|---|---|---|---|---|---|
| SH001 | M001 | H001 | 2026-11-14 10:00 | 2026-11-14 12:30 | SCHEDULED |
| SH002 | M002 | H002 | 2026-11-14 13:00 | 2026-11-14 16:00 | SCHEDULED |
| SH003 | M003 | H003 | 2026-11-14 17:00 | 2026-11-14 19:30 | SCHEDULED |

**Functional Dependency:**

```text
show_id → movie_id, hall_id, start_time,
          end_time, status
```

এখন সব Non-key Attribute সরাসরি Candidate Key-এর ওপর নির্ভরশীল।

**3NF Pass**

**Final Decision:**

Movie, Hall এবং Cinema-এর Transitive Dependency দূর করা হয়েছে।

---

# 9. Table 6: show_seats

এই Table-টি সবচেয়ে গুরুত্বপূর্ণ।

একটি নির্দিষ্ট Show-এর জন্য প্রতিটি Seat-এর Current Availability, Hold এবং Booking Status এখানে সংরক্ষণ করা হবে।

প্রতিটি Show-এর প্রতিটি Physical Seat-এর জন্য একটি করে Row থাকবে।

## Initial Table

| Show ID | Seat ID | Movie Title | Hall Name | Cinema Name | Row | Seat No | Seat Type | Status | Price |
|---|---|---|---|---|---|---|---|---|---|
| SH001 | S001 | Inception | Hall 1 | Star Cineplex | A | 1 | STANDARD | AVAILABLE | 500 |
| SH001 | S002 | Inception | Hall 1 | Star Cineplex | A | 2 | STANDARD | HELD | 500 |
| SH001 | S003 | Inception | Hall 1 | Star Cineplex | B | 1 | PREMIUM | BOOKED | 700 |
| SH002 | S001 | Interstellar | Hall 1 | Star Cineplex | A | 1 | STANDARD | AVAILABLE | 600 |

## Step 1: 1NF Check

**1NF-এর নিয়ম:**

- প্রতিটি Cell-এ Atomic Value থাকতে হবে।
- কোনো Repeating Group রাখা যাবে না।
- প্রতিটি Row-কে Uniqueভাবে শনাক্ত করতে হবে।

**যাচাই:**

- প্রতিটি Show এবং Seat-এর তথ্য আলাদা Row-তে রয়েছে।
- একটি Cell-এ একাধিক Seat ID নেই।
- Status একটি Single Value।
- একই Physical Seat বিভিন্ন Show-তে থাকতে পারে।

একটি Seat-এর ID দিয়ে Show Seat-এর Row Unique করা যাবে না।

তাই Composite Key ব্যবহার করতে হবে।

**Primary Key:**

```text
(show_id, seat_id)
```

**1NF Pass**

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Composite Candidate Key:**

```text
(show_id, seat_id)
```

**Functional Dependencies:**

```text
(show_id, seat_id) → status, price

show_id → movie_title, hall_name, cinema_name

seat_id → row_label, seat_number, seat_type
```

এখন সমস্যাটি বুঝি।

Composite Candidate Key:

```text
(show_id, seat_id)
```

কিন্তু:

```text
show_id → movie_title
```

অর্থাৎ Movie Title নির্ধারণ করার জন্য সম্পূর্ণ Composite Key প্রয়োজন হচ্ছে না।

শুধু `show_id` দিয়েই Movie Title নির্ধারণ করা যাচ্ছে।

একইভাবে:

```text
seat_id → row_label, seat_number, seat_type
```

শুধু `seat_id` দিয়েই Physical Seat-এর তথ্য নির্ধারণ করা যাচ্ছে।

এগুলো Partial Dependency।

**2NF Fail**

তাই Partial Dependency দূর করতে হবে।

## Step 2.1: 2NF-এ Convert করা

Partial Dependency:

```text
show_id → movie_title, hall_name, cinema_name

seat_id → row_label, seat_number, seat_type
```

Movie এবং Hall-এর তথ্য আগেই আলাদা Table-এ রয়েছে।

Physical Seat-এর তথ্য `seats` Table-এ রয়েছে।

তাই Show এবং Seat-এর তথ্য আলাদা করে রাখব।

**New Table: show_seats_2nf**

| Show ID | Seat ID | Status | Price |
|---|---|---|---|
| SH001 | S001 | AVAILABLE | 500 |
| SH001 | S002 | HELD | 500 |
| SH001 | S003 | BOOKED | 700 |
| SH002 | S001 | AVAILABLE | 600 |

**Functional Dependency:**

```text
(show_id, seat_id) → status, price
```

এখন `status` এবং `price` সম্পূর্ণ Composite Candidate Key-এর ওপর নির্ভরশীল।

**2NF Pass**

এখন 3NF Check করব।

## Step 3: 3NF Check

**Functional Dependency:**

```text
(show_id, seat_id) → status, price
```

এখানে:

- `status` সরাসরি Composite Key-এর ওপর নির্ভরশীল।
- `price` সরাসরি Composite Key-এর ওপর নির্ভরশীল।
- কোনো Non-key Attribute অন্য Non-key Attribute-এর মাধ্যমে নির্ভরশীল নয়।

**3NF Pass**

**Final Decision:**

Partial Dependency দূর করার পরে `show_seats` Table ইতিমধ্যে 3NF মেনে চলছে।

এই Table ভাঙার প্রয়োজন নেই।

তবে একটি গুরুত্বপূর্ণ বিষয়:

`show_seats`-এ `price` রাখা হয়েছে কারণ এটি নির্দিষ্ট Show-এর জন্য Seat-এর Price Snapshot। একই Physical Seat-এর Price বিভিন্ন Show-তে ভিন্ন হতে পারে।

## 9.1 Seat Status-এর অর্থ

| Status | অর্থ |
|---|---|
| AVAILABLE | Seat খালি রয়েছে |
| HELD | কোনো Customer সাময়িকভাবে Seat Reserve করেছে |
| BOOKED | Payment Verify হওয়ার পরে Seat Confirmed হয়েছে |

**মনে রাখবে:** `AVAILABLE` দেখালেই Frontend থেকে সরাসরি Booking Confirm করা যাবে না। Backend-কে Database Transaction-এর মধ্যে Seat আবার যাচাই করতে হবে।

---

# 10. Initial 6 Tables-এর Normalization Summary

| Initial Table | 1NF | 2NF | 3NF | Final Action |
|---|---|---|---|---|
| cinemas | Pass | Pass | Pass | কোনো পরিবর্তন নেই |
| halls | Pass | Pass | Fail | Cinema Information আলাদা করা |
| seats | Pass | Pass | Fail | Hall Information আলাদা করা |
| movies | Pass | Pass | Fail | Genre Information আলাদা করা |
| shows | Pass | Pass | Fail | Movie এবং Hall Information আলাদা করা |
| show_seats | Pass | Fail | 2NF করার পর Pass | Partial Dependency দূর করা |

**গুরুত্বপূর্ণ:** এই উদাহরণে `show_seats` Table-এর Composite Candidate Key-এর ওপর নির্ভরশীলতার মাধ্যমে Partial Dependency দেখানো হয়েছে। অন্য Table-গুলোর Single-Column Key থাকলেও 3NF Check করার সময় তাদের Candidate Key-গুলোও বিবেচনা করা হয়েছে।

---

# 11. Normalization-এর পরে প্রয়োজনীয় Additional Tables

উপরের ছয়টি Table Normalize করার পর এখন Booking এবং Payment-এর Business Requirement অনুযায়ী Additional Table তৈরি করব।

এগুলো Initial Six Tables-এর সরাসরি Normalization ফলাফল নয়। এগুলো System-এর Functionality এবং Data Integrity বজায় রাখার জন্য প্রয়োজনীয়।

## 11.1 users

Customer এবং Admin-এর তথ্য সংরক্ষণ করবে।

| Column | Description |
|---|---|
| user_id | Primary Key |
| name | User Name |
| email | Unique Email |
| password_hash | Hashed Password |
| role | CUSTOMER / ADMIN |
| created_at | Account Creation Time |

## 11.2 bookings

একটি Booking-এর মূল তথ্য সংরক্ষণ করবে।

| Column | Description |
|---|---|
| booking_id | Primary Key |
| booking_reference | Unique Booking Reference |
| user_id | Foreign Key |
| show_id | Foreign Key |
| status | Booking Status |
| total_amount | Total Booking Amount |
| currency | Currency Code |
| idempotency_key | Duplicate Request Protection |
| expires_at | Payment Deadline |
| created_at | Booking Creation Time |

**Booking Status:**

```text
PENDING_PAYMENT
CONFIRMED
EXPIRED
CANCELLED
```

## 11.3 booking_seats

একটি Booking-এর মধ্যে কোন কোন Seat Confirm হয়েছে তা সংরক্ষণ করবে।

| Booking ID | Show ID | Seat ID | Unit Price |
|---|---|---|---|
| B001 | SH001 | S001 | 500 |
| B001 | SH001 | S002 | 500 |
| B001 | SH001 | S003 | 700 |

এখানে একটি Booking-এর একাধিক Seat থাকতে পারে।

**Primary Key:**

```text
(booking_id, seat_id)
```

**Unique Constraint:**

```text
UNIQUE (show_id, seat_id)
```

এটি নিশ্চিত করবে একই Show-এর একই Seat একাধিক Confirmed Booking-এ যুক্ত হতে পারবে না।

## 11.4 payments

Payment Transaction-এর তথ্য সংরক্ষণ করবে।

| Payment ID | Booking ID | Provider | Transaction ID | Amount | Status |
|---|---|---|---|---|---|
| P001 | B001 | BKASH | TXN001 | 1700 | SUCCEEDED |
| P002 | B002 | SSLCOMMERZ | TXN002 | 1200 | PENDING |
| P003 | B003 | BKASH | TXN003 | 1000 | FAILED |

একটি Booking-এর একাধিক Payment Attempt থাকতে পারে।

তাই Booking এবং Payment আলাদা Table-এ রাখা হয়েছে।

## 11.5 payment_events

Gateway থেকে আসা Webhook এবং Payment Event History সংরক্ষণ করবে।

| Event ID | Payment ID | Provider Event ID | Event Type |
|---|---|---|---|
| E001 | P001 | EVT001 | PAYMENT_INITIATED |
| E002 | P001 | EVT002 | PAYMENT_SUCCESS |
| E003 | P002 | EVT003 | PAYMENT_PENDING |

`(provider, provider_event_id)` Unique হবে, যাতে একই Webhook Event একাধিকবার Process না হয়।

## 11.6 booking_history

Booking-এর প্রতিটি Status Change-এর Audit Trail সংরক্ষণ করবে।

| History ID | Booking ID | Old Status | New Status | Event Type |
|---|---|---|---|---|
| BH001 | B001 | NULL | PENDING_PAYMENT | BOOKING_CREATED |
| BH002 | B001 | PENDING_PAYMENT | CONFIRMED | PAYMENT_SUCCESS |
| BH003 | B002 | PENDING_PAYMENT | EXPIRED | HOLD_EXPIRED |

---

# 12. Final Normalized Database Tables

এখন আমাদের Cinema Hall Seat Booking System-এর Final Database Structure হবে:

| Table | কাজ |
|---|---|
| users | Customer এবং Admin Information |
| cinemas | Cinema Information |
| halls | Cinema-এর Hall Information |
| seats | Physical Seat Information |
| genres | Movie Genre Information |
| movies | Movie Information |
| shows | Movie Show Schedule |
| show_seats | Show অনুযায়ী Seat Availability |
| bookings | Booking Information |
| booking_seats | Booking-এর Confirmed Seat Details |
| payments | Payment Transactions |
| payment_events | Payment Gateway Event History |
| booking_history | Booking Status Audit Trail |

এখানে মোট ১৩টি Table রয়েছে।

---

# 13. Final ER Diagram

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : creates

    CINEMAS ||--o{ HALLS : contains
    HALLS ||--o{ SEATS : contains

    GENRES ||--o{ MOVIES : categorizes
    MOVIES ||--o{ SHOWS : schedules
    HALLS ||--o{ SHOWS : hosts

    SHOWS ||--o{ SHOW_SEATS : has
    SEATS ||--o{ SHOW_SEATS : allocated_to

    SHOWS ||--o{ BOOKINGS : receives
    BOOKINGS ||--o{ BOOKING_SEATS : contains
    SHOW_SEATS ||--o| BOOKING_SEATS : confirmed_as

    BOOKINGS ||--o{ PAYMENTS : has
    PAYMENTS ||--o{ PAYMENT_EVENTS : receives

    BOOKINGS ||--o{ BOOKING_HISTORY : tracks
```

---

# 14. Complete PostgreSQL CREATE TABLE Statements

এখন Normalization-এর পরে তৈরি হওয়া Database-এর SQL Schema তৈরি করব।

## Step 1: Users

```sql
CREATE TABLE users (
    user_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password_hash TEXT,
    role VARCHAR(20) NOT NULL DEFAULT 'CUSTOMER',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT chk_user_role
        CHECK (role IN ('CUSTOMER', 'ADMIN'))
);
```

**Description:** Customer এবং Admin-এর Account Information সংরক্ষণ করে। Email Unique রাখা হয়েছে এবং External Authentication ব্যবহার করলে `password_hash` NULL হতে পারে।

## Step 2: Cinemas

```sql
CREATE TABLE cinemas (
    cinema_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cinema_name VARCHAR(150) NOT NULL,
    address TEXT NOT NULL,
    city VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    email VARCHAR(150) UNIQUE
);
```

**Description:** Cinema-এর মূল তথ্য সংরক্ষণ করে।

## Step 3: Halls

```sql
CREATE TABLE halls (
    hall_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cinema_id BIGINT NOT NULL,
    hall_name VARCHAR(100) NOT NULL,
    total_seats INTEGER NOT NULL,

    CONSTRAINT fk_hall_cinema
        FOREIGN KEY (cinema_id)
        REFERENCES cinemas(cinema_id),

    CONSTRAINT unique_cinema_hall
        UNIQUE (cinema_id, hall_name),

    CONSTRAINT chk_total_seats
        CHECK (total_seats > 0)
);
```

**Description:** একটি Cinema-এর অধীনে একাধিক Hall থাকতে পারে। তাই `cinema_id` Foreign Key হিসেবে ব্যবহার করা হয়েছে।

## Step 4: Seats

```sql
CREATE TABLE seats (
    seat_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    hall_id BIGINT NOT NULL,
    row_label VARCHAR(10) NOT NULL,
    seat_number INTEGER NOT NULL,
    seat_type VARCHAR(20) NOT NULL DEFAULT 'STANDARD',

    CONSTRAINT fk_seat_hall
        FOREIGN KEY (hall_id)
        REFERENCES halls(hall_id),

    CONSTRAINT unique_hall_seat
        UNIQUE (hall_id, row_label, seat_number),

    CONSTRAINT chk_seat_type
        CHECK (seat_type IN ('STANDARD', 'PREMIUM', 'VIP')),

    CONSTRAINT chk_seat_number
        CHECK (seat_number > 0)
);
```

**Description:** Physical Seat-এর তথ্য সংরক্ষণ করে। একই Hall-এ একই Row এবং Seat Number Duplicate হতে পারবে না।

## Step 5: Genres

```sql
CREATE TABLE genres (
    genre_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    genre_name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT
);
```

**Description:** Movie Genre-এর তথ্য আলাদা করে সংরক্ষণ করে।

## Step 6: Movies

```sql
CREATE TABLE movies (
    movie_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    genre_id BIGINT NOT NULL,
    movie_title VARCHAR(200) NOT NULL,
    director VARCHAR(150),
    language VARCHAR(50),
    duration_minutes INTEGER NOT NULL,

    CONSTRAINT fk_movie_genre
        FOREIGN KEY (genre_id)
        REFERENCES genres(genre_id),

    CONSTRAINT chk_movie_duration
        CHECK (duration_minutes > 0)
);
```

**Description:** Movie Information সংরক্ষণ করে। Genre-এর তথ্য `genre_id` Foreign Key দিয়ে পাওয়া যাবে।

## Step 7: Shows

```sql
CREATE TABLE shows (
    show_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    movie_id BIGINT NOT NULL,
    hall_id BIGINT NOT NULL,
    start_time TIMESTAMPTZ NOT NULL,
    end_time TIMESTAMPTZ NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'SCHEDULED',

    CONSTRAINT fk_show_movie
        FOREIGN KEY (movie_id)
        REFERENCES movies(movie_id),

    CONSTRAINT fk_show_hall
        FOREIGN KEY (hall_id)
        REFERENCES halls(hall_id),

    CONSTRAINT chk_show_time
        CHECK (end_time > start_time),

    CONSTRAINT chk_show_status
        CHECK (status IN ('SCHEDULED', 'CANCELLED', 'COMPLETED')),

    CONSTRAINT unique_show_hall
        UNIQUE (show_id, hall_id)
);
```

**Description:** Movie কোন Hall-এ কখন প্রদর্শিত হবে তা সংরক্ষণ করে। একই Hall-এর Overlapping Show প্রতিরোধ করতে Production Database-এ PostgreSQL Exclusion Constraint ব্যবহার করা যেতে পারে।

## Step 8: Bookings

```sql
CREATE TABLE bookings (
    booking_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    booking_reference VARCHAR(50) NOT NULL UNIQUE,
    user_id BIGINT NOT NULL,
    show_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'PENDING_PAYMENT',
    total_amount NUMERIC(12, 2) NOT NULL,
    currency CHAR(3) NOT NULL DEFAULT 'BDT',
    idempotency_key VARCHAR(100) NOT NULL,
    request_hash TEXT,
    expires_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_booking_user
        FOREIGN KEY (user_id)
        REFERENCES users(user_id),

    CONSTRAINT fk_booking_show
        FOREIGN KEY (show_id)
        REFERENCES shows(show_id),

    CONSTRAINT unique_user_idempotency
        UNIQUE (user_id, idempotency_key),

    CONSTRAINT unique_booking_show
        UNIQUE (booking_id, show_id),

    CONSTRAINT chk_booking_status
        CHECK (
            status IN (
                'PENDING_PAYMENT',
                'CONFIRMED',
                'EXPIRED',
                'CANCELLED'
            )
        ),

    CONSTRAINT chk_booking_amount
        CHECK (total_amount >= 0)
);
```

**Description:** Booking-এর মূল তথ্য সংরক্ষণ করে। `idempotency_key` ব্যবহার করে একই User-এর Duplicate Booking Request প্রতিরোধ করা হয়।

## Step 9: Show Seats

```sql
CREATE TABLE show_seats (
    show_id BIGINT NOT NULL,
    seat_id BIGINT NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'AVAILABLE',
    booking_id BIGINT,
    hold_expires_at TIMESTAMPTZ,
    unit_price NUMERIC(12, 2) NOT NULL,

    PRIMARY KEY (show_id, seat_id),

    CONSTRAINT fk_show_seat_show
        FOREIGN KEY (show_id)
        REFERENCES shows(show_id),

    CONSTRAINT fk_show_seat_seat
        FOREIGN KEY (seat_id)
        REFERENCES seats(seat_id),

    CONSTRAINT fk_show_seat_booking
        FOREIGN KEY (booking_id, show_id)
        REFERENCES bookings(booking_id, show_id),

    CONSTRAINT chk_show_seat_status
        CHECK (status IN ('AVAILABLE', 'HELD', 'BOOKED')),

    CONSTRAINT chk_show_seat_price
        CHECK (unit_price >= 0),

    CONSTRAINT chk_show_seat_hold
        CHECK (
            (status = 'HELD' AND booking_id IS NOT NULL
                AND hold_expires_at IS NOT NULL)
            OR
            (status = 'BOOKED' AND booking_id IS NOT NULL
                AND hold_expires_at IS NULL)
            OR
            (status = 'AVAILABLE' AND booking_id IS NULL
                AND hold_expires_at IS NULL)
        )
);
```

**Description:** প্রতিটি Show-এর প্রতিটি Physical Seat-এর Current State সংরক্ষণ করে। Composite Primary Key `(show_id, seat_id)` একই Show-তে একই Seat-এর Duplicate Inventory Row প্রতিরোধ করে।

## Step 10: Booking Seats

```sql
CREATE TABLE booking_seats (
    booking_id BIGINT NOT NULL,
    show_id BIGINT NOT NULL,
    seat_id BIGINT NOT NULL,
    unit_price NUMERIC(12, 2) NOT NULL,

    PRIMARY KEY (booking_id, seat_id),

    CONSTRAINT unique_confirmed_show_seat
        UNIQUE (show_id, seat_id),

    CONSTRAINT fk_booking_seat_booking
        FOREIGN KEY (booking_id, show_id)
        REFERENCES bookings(booking_id, show_id),

    CONSTRAINT fk_booking_seat_show_seat
        FOREIGN KEY (show_id, seat_id)
        REFERENCES show_seats(show_id, seat_id),

    CONSTRAINT chk_booking_seat_price
        CHECK (unit_price >= 0)
);
```

**Description:** একটি Confirmed Booking-এর Seat এবং Price Snapshot সংরক্ষণ করে। `UNIQUE (show_id, seat_id)` একই Show-এর একই Seat একাধিক Booking-এ Confirm হওয়া আটকায়।

**গুরুত্বপূর্ণ:** `booking_seats`-এ শুধু Confirmed Seat রাখা হবে। Hold চলাকালে Seat-এর তথ্য `show_seats`-এ থাকবে। Booking Confirmation এবং Seat Snapshot তৈরি একই Transaction-এ করতে হবে।

## Step 11: Payments

```sql
CREATE TABLE payments (
    payment_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    booking_id BIGINT NOT NULL,
    provider VARCHAR(30) NOT NULL,
    provider_payment_id VARCHAR(150),
    idempotency_key VARCHAR(100) NOT NULL,
    amount NUMERIC(12, 2) NOT NULL,
    currency CHAR(3) NOT NULL DEFAULT 'BDT',
    status VARCHAR(30) NOT NULL DEFAULT 'PENDING',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_payment_booking
        FOREIGN KEY (booking_id)
        REFERENCES bookings(booking_id),

    CONSTRAINT unique_payment_request
        UNIQUE (booking_id, idempotency_key),

    CONSTRAINT unique_provider_transaction
        UNIQUE (provider, provider_payment_id),

    CONSTRAINT chk_payment_amount
        CHECK (amount >= 0),

    CONSTRAINT chk_payment_status
        CHECK (
            status IN (
                'PENDING',
                'PROCESSING',
                'UNKNOWN',
                'SUCCEEDED',
                'FAILED',
                'REFUND_PENDING',
                'REFUNDED'
            )
        )
);
```

**Description:** Booking-এর জন্য Payment Attempt এবং Gateway Transaction Information সংরক্ষণ করে। একটি Booking-এর একাধিক Payment Attempt থাকতে পারে।

## Step 12: Payment Events

```sql
CREATE TABLE payment_events (
    event_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    payment_id BIGINT NOT NULL,
    provider VARCHAR(30) NOT NULL,
    provider_event_id VARCHAR(150) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB,
    received_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processed_at TIMESTAMPTZ,

    CONSTRAINT fk_payment_event_payment
        FOREIGN KEY (payment_id)
        REFERENCES payments(payment_id),

    CONSTRAINT unique_provider_event
        UNIQUE (provider, provider_event_id)
);
```

**Description:** Payment Gateway-এর Webhook Event History সংরক্ষণ করে। Unique Provider Event ID একই Webhook একাধিকবার Process হওয়া প্রতিরোধে সাহায্য করে।

## Step 13: Booking History

```sql
CREATE TABLE booking_history (
    history_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    booking_id BIGINT NOT NULL,
    old_status VARCHAR(30),
    new_status VARCHAR(30) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    actor_id BIGINT,
    metadata JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_booking_history_booking
        FOREIGN KEY (booking_id)
        REFERENCES bookings(booking_id),

    CONSTRAINT fk_booking_history_actor
        FOREIGN KEY (actor_id)
        REFERENCES users(user_id)
);
```

**Description:** Booking-এর Status Change এবং সংশ্লিষ্ট Business Event-এর Audit Trail সংরক্ষণ করে।

---

# 15. Important Indexes

Primary Key এবং Unique Constraint প্রয়োজনীয় Index তৈরি করলেও Frequently Used Query-এর জন্য অতিরিক্ত Index তৈরি করতে হবে।

## 15.1 Available Seats

```sql
CREATE INDEX idx_show_seats_available
ON show_seats(show_id, status)
WHERE status = 'AVAILABLE';
```

**Description:** নির্দিষ্ট Show-এর Available Seat দ্রুত খুঁজে পেতে সাহায্য করে।

## 15.2 Booking History

```sql
CREATE INDEX idx_bookings_user_created
ON bookings(user_id, created_at DESC);
```

**Description:** নির্দিষ্ট User-এর Recent Booking দ্রুত খুঁজে পেতে সাহায্য করে।

## 15.3 Expired Booking

```sql
CREATE INDEX idx_bookings_expiry
ON bookings(expires_at)
WHERE status = 'PENDING_PAYMENT';
```

**Description:** Expiry Worker-এর জন্য মেয়াদ শেষ হওয়া Pending Booking খুঁজে পেতে সাহায্য করে।

## 15.4 Payment Lookup

```sql
CREATE INDEX idx_payments_booking
ON payments(booking_id);
```

**Description:** নির্দিষ্ট Booking-এর Payment Attempt খুঁজে পেতে সাহায্য করে।

---

# 16. Concurrency Control: Double Booking Prevention

Normalization করার পাশাপাশি Cinema Booking System-এ Concurrency Control অত্যন্ত গুরুত্বপূর্ণ।

ধরো, Customer A এবং Customer B একই সময়ে Seat A1 Book করতে চায়।

```text
Customer A                  Customer B
    |                            |
    v                            v
Select Seat A1              Select Seat A1
    |                            |
    v                            v
Booking API                 Booking API
    |                            |
    v                            v
BEGIN                       BEGIN
    |                            |
    v                            v
Lock Seat A1                Wait for Lock
    |
    v
Check AVAILABLE
    |
    v
Update HELD
    |
    v
COMMIT
    |
    +----------------------------+
                                 |
                                 v
                           Acquire Lock
                                 |
                                 v
                         Check Seat Status
                                 |
                                 v
                              HELD
                                 |
                                 v
                            Booking Failed
```

## 16.1 Lock Seats

```sql
BEGIN;

SELECT show_id, seat_id, status
FROM show_seats
WHERE show_id = 1
  AND seat_id IN (101, 102)
ORDER BY seat_id
FOR UPDATE;
```

**Description:** `FOR UPDATE` নির্বাচিত Seat-এর Row Lock করে। অন্য Transaction একই Row Lock করতে চাইলে প্রথম Transaction শেষ হওয়া পর্যন্ত অপেক্ষা করবে।

## 16.2 Hold Seats

```sql
UPDATE show_seats
SET status = 'HELD',
    booking_id = 501,
    hold_expires_at = NOW() + INTERVAL '10 minutes'
WHERE show_id = 1
  AND seat_id IN (101, 102)
  AND status = 'AVAILABLE'
RETURNING seat_id;
```

**Description:** নির্বাচিত Seat-গুলো ১০ মিনিটের জন্য Hold করে। Returned Row-এর সংখ্যা Requested Seat-এর সংখ্যার সমান না হলে পুরো Transaction Rollback করতে হবে।

## 16.3 Confirm Booking

```sql
UPDATE bookings
SET status = 'CONFIRMED',
    expires_at = NULL
WHERE booking_id = 501
  AND status = 'PENDING_PAYMENT'
  AND expires_at > NOW()
RETURNING booking_id;
```

**Description:** Payment Verified এবং Booking Hold Valid থাকলেই Booking Confirm হবে। একই Transaction-এ Seat Status `BOOKED` করতে হবে এবং `booking_seats`-এ Seat Snapshot তৈরি করতে হবে।

## 16.4 Expire Booking

```sql
BEGIN;

SELECT booking_id
FROM bookings
WHERE booking_id = 501
  AND status = 'PENDING_PAYMENT'
  AND expires_at <= NOW()
FOR UPDATE;

UPDATE bookings
SET status = 'EXPIRED'
WHERE booking_id = 501
  AND status = 'PENDING_PAYMENT'
  AND expires_at <= NOW();

UPDATE show_seats
SET status = 'AVAILABLE',
    booking_id = NULL,
    hold_expires_at = NULL
WHERE booking_id = 501
  AND status = 'HELD';

COMMIT;
```

**Description:** Payment Deadline শেষ হলে Booking Expire করে এবং সংশ্লিষ্ট Held Seat Release করে। Booking Expiry এবং Seat Release একই Transaction-এ করতে হবে।

---

# 17. Normalization এবং Concurrency-এর মধ্যে পার্থক্য

| Concept | উদ্দেশ্য |
|---|---|
| 1NF | Atomic Value নিশ্চিত করা |
| 2NF | Partial Dependency দূর করা |
| 3NF | Transitive Dependency দূর করা |
| Primary Key | Row Uniqueভাবে শনাক্ত করা |
| Foreign Key | Table-এর মধ্যে Referential Integrity বজায় রাখা |
| UNIQUE Constraint | Duplicate Data প্রতিরোধ করা |
| SELECT FOR UPDATE | Concurrent Transaction-এর মধ্যে Row Lock করা |
| ACID Transaction | Database Operation Atomic এবং Consistent রাখা |
| Idempotency | Duplicate Request-এর Side Effect প্রতিরোধ করা |

**মনে রাখবে:** Normalization একা Double Booking প্রতিরোধ করতে পারে না। এর জন্য Database Constraint, Transaction, Row Lock এবং Booking State Validation একসঙ্গে ব্যবহার করতে হবে।

---

# 18. Final Normalization Rules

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

# 19. Interview-এর জন্য গুরুত্বপূর্ণ প্রশ্ন

### Q1. Cinema Booking System-এ `show_seats` Table কেন প্রয়োজন?

একটি Physical Seat বিভিন্ন Show-তে আলাদাভাবে Book হতে পারে। তাই প্রতিটি Show-এর জন্য Seat-এর Current Availability এবং Booking Status আলাদাভাবে সংরক্ষণ করতে হয়।

### Q2. কেন `(show_id, seat_id)` Composite Primary Key ব্যবহার করা হয়েছে?

কারণ একটি Seat বিভিন্ন Show-তে থাকতে পারে। শুধু `seat_id` দিয়ে একটি Show-এর Seat Inventory Row Uniqueভাবে শনাক্ত করা যায় না।

### Q3. Normalization কি Double Booking প্রতিরোধ করতে পারে?

না। Normalization Duplicate Data এবং Dependency সমস্যা কমায়। Double Booking প্রতিরোধের জন্য Row Lock, Transaction এবং Unique Constraint ব্যবহার করতে হয়।

### Q4. `SELECT FOR UPDATE` কী কাজ করে?

এটি Transaction চলাকালে নির্বাচিত Row Lock করে। ফলে অন্য Transaction একই Row পরিবর্তন করতে চাইলে প্রথম Transaction শেষ হওয়া পর্যন্ত অপেক্ষা করে।

### Q5. কেন Booking এবং Payment আলাদা Table?

একটি Booking-এর একাধিক Payment Attempt থাকতে পারে। তাই Booking এবং Payment আলাদা Entity হিসেবে সংরক্ষণ করলে Payment History এবং Retry সহজে Manage করা যায়।

### Q6. Payment Timeout হলে কি Payment Failed ধরে নিতে হবে?

না। Network Timeout হলে Payment-এর Outcome Unknown হতে পারে। Gateway থেকে Payment Status Verify বা Reconcile করার পর সিদ্ধান্ত নিতে হবে।

### Q7. `show_seats` এবং `booking_seats` কেন আলাদা?

`show_seats` হলো Current Seat Inventory এবং Availability-এর Source of Truth। `booking_seats` হলো Confirmed Booking-এর Seat Snapshot।

### Q8. একটি Booking-এর একাধিক Seat কীভাবে সংরক্ষণ করা হয়?

`booking_seats` Junction Table ব্যবহার করে। একটি Booking ID-এর অধীনে একাধিক Seat ID সংরক্ষণ করা যায়।

### Q9. Idempotency কেন প্রয়োজন?

Customer একই Request একাধিকবার পাঠালে যেন Duplicate Booking বা Payment তৈরি না হয়, সে জন্য Idempotency Key ব্যবহার করা হয়।

### Q10. Microservices দিয়ে শুরু করা উচিত কি?

না। Junior-Level বা MVP Cinema Booking System-এর জন্য প্রথমে Modular Monolith এবং একটি PostgreSQL Database যথেষ্ট। Scale, Team Ownership এবং Operational Requirement বাড়লে Microservices বিবেচনা করা যায়।

---

# 20. Final Learning Flow

```text
Initial 6 Tables
       |
       v
      1NF
       |
       v
      2NF
       |
       +-----------------------+
       |                       |
      Pass                   Fail
       |                       |
       v                       v
      3NF                Remove Partial
       |                  Dependency
       |                       |
       |                       v
       |                      2NF
       |                       |
       +-----------------------+
                 |
                 v
       Check Transitive
          Dependency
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
             Final 3NF
                 |
                 v
       Additional Tables
                 |
                 v
       PostgreSQL Schema
                 |
                 v
       Constraints & Indexes
                 |
                 v
       Transactions & Locks
                 |
                 v
       Concurrency-Safe
       Booking System
```

**সবচেয়ে গুরুত্বপূর্ণ শিক্ষা:**

Database Normalize করার সময় শুধু Table ভাঙলেই হবে না। প্রথমে Candidate Key এবং Functional Dependency বুঝতে হবে।

এরপর ধারাবাহিকভাবে 1NF, 2NF এবং 3NF Check করতে হবে।

যেখানে Partial Dependency থাকবে, সেখানে 2NF Decomposition করতে হবে। এরপর যেখানে Transitive Dependency থাকবে, সেখানে 3NF Decomposition করতে হবে।

Cinema Hall Seat Booking System-এর ক্ষেত্রে Normalization-এর পাশাপাশি Transaction, Row Lock, Unique Constraint, Idempotency এবং Payment Verification ব্যবহার করতে হবে।

এভাবেই একটি Consistent, Maintainable এবং Concurrency-Safe Database Design তৈরি করা সম্ভব।