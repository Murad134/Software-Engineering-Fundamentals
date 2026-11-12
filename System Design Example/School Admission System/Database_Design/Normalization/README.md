# Database Denormalization থেকে Normalization

## School Admission Management System

# পর্ব ১: পরিচিতি (Overview)

Database Normalization হলো database-এর data-কে একাধিক সম্পর্কযুক্ত table-এ সঠিকভাবে সাজানোর একটি প্রক্রিয়া। এর প্রধান উদ্দেশ্য হলো:

1. Duplicate data বা একই তথ্য বারবার সংরক্ষণ করা কমানো।
2. Data inconsistency প্রতিরোধ করা।
3. Insert, Update এবং Delete Anomaly প্রতিরোধ করা।
4. Database-এর data integrity বজায় রাখা।
5. Database-এর structure আরও পরিষ্কার ও maintainable করা।

এই project-এ আমরা প্রথমে **৫টি Denormalized Table** দিয়ে database তৈরি করব। এরপর নিচের তিনটি Normal Form অনুসরণ করে database structure উন্নত করব:

1. First Normal Form (1NF)
2. Second Normal Form (2NF)
3. Third Normal Form (3NF)

## প্রাথমিক ও চূড়ান্ত Database-এর তুলনা

| Database Design | Table-এর সংখ্যা |
|---|---:|
| প্রাথমিক Denormalized Database | ৫টি |
| চূড়ান্ত Normalized Database | ১৪টি |

**গুরুত্বপূর্ণ:** Normalization-এর জন্য নির্দিষ্ট কোনো table সংখ্যা বাধ্যতামূলক নয়। Functional Dependency, Candidate Key এবং Business Requirements-এর ওপর নির্ভর করে চূড়ান্ত table-এর সংখ্যা নির্ধারিত হয়।

---

# পর্ব ২: প্রাথমিক Denormalized Database (৫টি Table)

শুরুতে আমরা নিচের ৫টি table ব্যবহার করব:

1. `schools`
2. `class_offerings`
3. `students`
4. `admission_applications`
5. `payments`

## ২.১ `schools`

এই table-এ স্কুলের যাবতীয় তথ্য সংরক্ষণ করা হবে।

| School ID | School Name | School Code | Address | Phone | Email |
|---|---|---|---|---|---|
| S001 | ABC School | ABC01 | Dhaka | 01711111111 | abc@gmail.com |
| S002 | XYZ School | XYZ01 | Jashore | 01722222222 | xyz@gmail.com |

### Normalization যাচাই

**Primary Key:** `school_id`

**Candidate Key:** `school_id`, `school_code` (ধরে নেওয়া হচ্ছে প্রতিটি school code ইউনিক)।

**Functional Dependency:**

```text
school_id → school_name, school_code, address, phone, email

school_code → school_id, school_name, address, phone, email
```

| Normal Form | অবস্থা | ব্যাখ্যা |
|---|---|---|
| 1NF | পাস | প্রতিটি column-এ একটি Atomic Value রয়েছে। |
| 2NF | পাস | Primary Key একটি column-এর হওয়ায় Partial Dependency সম্ভব নয়। |
| 3NF | পাস | Non-key attribute সরাসরি Candidate Key-এর ওপর নির্ভরশীল। |

**সিদ্ধান্ত:** `schools` table ইতিমধ্যে 1NF, 2NF এবং 3NF মেনে চলে। তাই এই table-কে আলাদা করার প্রয়োজন নেই।

---

## ২.২ `class_offerings`

প্রাথমিক অবস্থায় একটি স্কুলের Academic Year, Class, Shift এবং Seat Capacity-সংক্রান্ত তথ্য একই table-এ রাখা হয়েছে।

| Offering ID | School Name | Academic Year | Class Name | Class Code | Shift Name | Total Seats |
|---|---|---|---|---|---|---:|
| O001 | ABC School | 2027 | Class 6 | C6 | Morning | 120 |
| O002 | ABC School | 2027 | Class 6 | C6 | Day | 100 |
| O003 | ABC School | 2027 | Class 7 | C7 | Morning | 100 |
| O004 | XYZ School | 2027 | Class 6 | C6 | Morning | 80 |

### সমস্যাগুলো

- একই School Name বারবার সংরক্ষণ করা হচ্ছে।
- একই Academic Year বারবার সংরক্ষণ করা হচ্ছে।
- একই Class Information বারবার সংরক্ষণ করা হচ্ছে।
- একই Shift Information বারবার সংরক্ষণ করা হচ্ছে।

### Normalization যাচাই

**Primary Key:** `offering_id`

**Business Candidate Key:** `(school, academic_year, class_code, shift_name)` — ধরে নেওয়া হচ্ছে একই স্কুলে একই academic year, class এবং shift-এর জন্য duplicate offering তৈরি করা যাবে না।

**Functional Dependency:**

```text
offering_id → school_name, academic_year, class_name,
              class_code, shift_name, total_seats

(school, class_code) → class_name

(school, academic_year, class_code, shift_name) → total_seats
```

| Normal Form | অবস্থা | ব্যাখ্যা |
|---|---|---|
| 1NF | পাস | প্রতিটি column-এ একটি Atomic Value রয়েছে। |
| 2NF | শর্তসাপেক্ষে ব্যর্থ | Composite Candidate Key-এর একটি অংশের ওপর `class_name` নির্ভরশীল। |
| 3NF | উল্লিখিত Dependency অনুযায়ী ব্যর্থ | Class-এর তথ্য Offering-এর মধ্যে না রেখে আলাদা Master Table-এ রাখা উচিত। |

### Normalization Process

**ধাপ ১: Academic Year আলাদা করা**

প্রথমে `academic_years` নামে একটি নতুন table তৈরি করব।

| Academic Year ID | School ID | Year |
|---|---|---|
| AY001 | S001 | 2027 |
| AY002 | S002 | 2027 |

এখন প্রতিটি স্কুলের Academic Year আলাদাভাবে সংরক্ষণ করা যাবে।

**ধাপ ২: Class Information আলাদা করা**

এরপর `classes` নামে একটি table তৈরি করব।

| Class ID | Class Code | Class Name |
|---|---|---|
| C001 | C6 | Class 6 |
| C002 | C7 | Class 7 |

এখন Class Name এবং Class Code আলাদাভাবে পরিচালনা করা যাবে।

**ধাপ ৩: Shift Information আলাদা করা**

এরপর `class_shifts` নামে একটি table তৈরি করব।

| Shift ID | Shift Name |
|---|---|
| SH001 | Morning |
| SH002 | Day |

এখন Morning এবং Day Shift-এর তথ্য আলাদাভাবে সংরক্ষণ করা যাবে।

**ধাপ ৪: Offering-এর প্রয়োজনীয় তথ্য রাখা**

এখন `class_offerings` table-এ শুধু Foreign Key এবং Offering-সংক্রান্ত তথ্য রাখব।

| Offering ID | Academic Year ID | Class ID | Shift ID | Total Seats |
|---|---|---|---|---:|
| O001 | AY001 | C001 | SH001 | 120 |
| O002 | AY001 | C001 | SH002 | 100 |
| O003 | AY001 | C002 | SH001 | 100 |
| O004 | AY002 | C001 | SH001 | 80 |

### চূড়ান্ত পরিবর্তন

```text
class_offerings
    ├── academic_years
    ├── classes
    └── class_shifts
```

**সিদ্ধান্ত:** Academic Year, Class এবং Shift-এর তথ্য আলাদা table-এ রাখার ফলে একই তথ্য বারবার সংরক্ষণ করতে হচ্ছে না। পাশাপাশি প্রতিটি তথ্য আলাদাভাবে পরিচালনা করা সহজ হয়েছে।

---

## ২.৩ `students`

এই table-এ শিক্ষার্থীর ব্যক্তিগত তথ্য সংরক্ষণ করা হবে।

| Student ID | Birth Registration No | First Name | Last Name | Date of Birth | Gender |
|---|---|---|---|---|---|
| ST001 | 20001234567890123 | Murad | Hosen | 2008-05-10 | Male |
| ST002 | 20001234567890124 | Rahim | Ahmed | 2009-03-15 | Male |
| ST003 | 20001234567890125 | Karim | Hasan | 2008-08-20 | Male |

### Normalization যাচাই

**Primary Key:** `student_id`

**Candidate Key:** `student_id`, `birth_registration_no` (ধরে নেওয়া হচ্ছে প্রতিটি Birth Registration Number ইউনিক)।

**Functional Dependency:**

```text
student_id → birth_registration_no, first_name, last_name,
             date_of_birth, gender

birth_registration_no → student_id, first_name, last_name,
                        date_of_birth, gender
```

| Normal Form | অবস্থা | ব্যাখ্যা |
|---|---|---|
| 1NF | পাস | প্রতিটি column-এ একটি Atomic Value রয়েছে। |
| 2NF | পাস | Primary Key একটি column-এর হওয়ায় Partial Dependency নেই। |
| 3NF | পাস | সব Non-key Attribute সরাসরি Candidate Key-এর ওপর নির্ভরশীল। |

**সিদ্ধান্ত:** `students` table ইতিমধ্যে 1NF, 2NF এবং 3NF মেনে চলে। তাই এই table-কে আলাদা করার প্রয়োজন নেই।

---

## ২.৪ `admission_applications`

প্রাথমিক অবস্থায় Application, Student, School, Class, Shift এবং Temporary Reservation-সংক্রান্ত তথ্য একই table-এ রাখা হয়েছে।

| Application ID | Application No | Student Name | Birth Registration No | School Name | Academic Year | Class | Shift | Application Status | Hold Status | Hold Expiry |
|---|---|---|---|---|---|---|---|---|---|---|
| A001 | APP001 | Murad Hosen | 20001234567890123 | ABC School | 2027 | Class 6 | Morning | RESERVED | HELD | 10:30 |
| A002 | APP002 | Rahim Ahmed | 20001234567890124 | ABC School | 2027 | Class 6 | Morning | SUBMITTED | NULL | NULL |
| A003 | APP003 | Karim Hasan | 20001234567890125 | ABC School | 2027 | Class 7 | Day | CONFIRMED | CONFIRMED | NULL |

### সমস্যাগুলো

- Student Information বারবার সংরক্ষণ করা হচ্ছে।
- School Information বারবার সংরক্ষণ করা হচ্ছে।
- Class এবং Shift Information বারবার সংরক্ষণ করা হচ্ছে।
- Application এবং Reservation-এর তথ্য একই table-এ রাখা হয়েছে।

### Normalization যাচাই

**Primary Key:** `application_id`

**Candidate Key:** `application_no` (ধরে নেওয়া হচ্ছে প্রতিটি Application Number ইউনিক)।

**Functional Dependency:**

```text
application_id → application_no, birth_registration_no,
                 student_name, school_name, academic_year,
                 class, shift, application_status,
                 hold_status, hold_expiry

application_no → application_id, birth_registration_no,
                 student_name, school_name, academic_year,
                 class, shift, application_status,
                 hold_status, hold_expiry

birth_registration_no → student_name

offering → school, academic_year, class, shift
```

শেষের দুটি Dependency ব্যবসায়িক নিয়মের ওপর নির্ভরশীল। অর্থাৎ Birth Registration Number একজন শিক্ষার্থীকে শনাক্ত করে এবং একটি Offering তার School, Academic Year, Class ও Shift নির্ধারণ করে।

| Normal Form | অবস্থা | ব্যাখ্যা |
|---|---|---|
| 1NF | পাস | প্রতিটি cell-এ একটি Atomic Value রয়েছে। |
| 2NF | পাস | Primary Key এবং Candidate Key একক column-এর হওয়ায় Partial Dependency নেই। |
| 3NF | ব্যর্থ | Student এবং Offering-এর তথ্য Application Table-এ সরাসরি রাখা হয়েছে। Hold-এর তথ্যও Application-এর সঙ্গে মিশে আছে। |

### Normalization Process

**ধাপ ১: Student Information আলাদা করা**

শিক্ষার্থীর তথ্য ইতিমধ্যে `students` table-এ সংরক্ষণ করা হচ্ছে।

তাই `admission_applications` table-এ Student Name এবং Birth Registration Number পুনরায় না রেখে `student_id` ব্যবহার করব।

**ধাপ ২: Class Offering-এর সঙ্গে সম্পর্ক তৈরি করা**

School, Academic Year, Class এবং Shift-এর তথ্য `class_offerings` table-এ সংরক্ষণ করা হয়েছে।

তাই Application Table-এ এসব তথ্য পুনরায় না রেখে `offering_id` Foreign Key ব্যবহার করব।

**ধাপ ৩: Temporary Reservation আলাদা করা**

Reservation-এর নিজস্ব Status এবং Expiry Time রয়েছে। এটি Application থেকে আলাদা একটি Business Entity।

তাই `admission_holds` নামে নতুন table তৈরি করব।

### Normalized `admission_applications`

| Application ID | Application No | Student ID | Offering ID | Application Status |
|---|---|---|---|---|
| A001 | APP001 | ST001 | O001 | RESERVED |
| A002 | APP002 | ST002 | O001 | SUBMITTED |
| A003 | APP003 | ST003 | O003 | CONFIRMED |

### নতুন `admission_holds`

| Hold ID | Application ID | Hold Status | Hold Expiry |
|---|---|---|---|
| H001 | A001 | HELD | 2027-01-01 10:30 |
| H002 | A003 | CONFIRMED | NULL |

### চূড়ান্ত পরিবর্তন

```text
admission_applications
    ├── students
    ├── class_offerings
    └── admission_holds
```

**সিদ্ধান্ত:** Student Information, Offering Information এবং Reservation Information আলাদা করার ফলে Application Table-এ অপ্রয়োজনীয় Data Duplication কমেছে। এখন Application Table-এ সংশ্লিষ্ট Foreign Key সংরক্ষণ করা হচ্ছে।

---

## ২.৫ `payments`

প্রাথমিক অবস্থায় Payment, Application, Student, School এবং Payment Gateway Event-এর তথ্য একই table-এ রাখা হয়েছে।

| Payment ID | Application No | Student Name | School Name | Payment Reference | Gateway Transaction ID | Amount | Status | Event Type |
|---|---|---|---|---|---|---:|---|---|
| P001 | APP001 | Murad Hosen | ABC School | PAY001 | TXN001 | 1500 | SUCCESS | PAYMENT_SUCCESS |
| P002 | APP002 | Rahim Ahmed | ABC School | PAY002 | TXN002 | 1500 | FAILED | PAYMENT_FAILED |
| P003 | APP003 | Karim Hasan | ABC School | PAY003 | TXN003 | 1500 | SUCCESS | PAYMENT_SUCCESS |

### সমস্যাগুলো

- Application Information বারবার সংরক্ষণ করা হচ্ছে।
- Student Information বারবার সংরক্ষণ করা হচ্ছে।
- School Information বারবার সংরক্ষণ করা হচ্ছে।
- একই Payment-এর একাধিক Gateway Event সঠিকভাবে সংরক্ষণ করা যাচ্ছে না।

### Normalization যাচাই

**Primary Key:** `payment_id`

**Candidate Key:** `payment_id`, `payment_reference` (ধরে নেওয়া হচ্ছে প্রতিটি Payment Reference ইউনিক)।

**Functional Dependency:**

```text
payment_id → application_no, student_name, school_name,
             payment_reference, gateway_transaction_id,
             amount, status, event_type

payment_reference → payment_id, application_no,
                    student_name, school_name, amount, status

application_no → student_name, school_name
```

এখানে শেষের Dependency ধরে নেওয়া হয়েছে যে একটি Application একটি Student এবং একটি School-কে শনাক্ত করে।

| Normal Form | অবস্থা | ব্যাখ্যা |
|---|---|---|
| 1NF | পাস | প্রতিটি column-এ একটি Atomic Value রয়েছে। |
| 2NF | পাস | Primary Key এবং Candidate Key একক column-এর হওয়ায় Partial Dependency নেই। |
| 3NF | ব্যর্থ | Student এবং School Information Application Number-এর মাধ্যমে নির্ধারিত হচ্ছে। Gateway Event-এর তথ্যও Payment-এর সঙ্গে মিশে আছে। |

### Normalization Process

**ধাপ ১: Application Information আলাদা করা**

Application Number একটি নির্দিষ্ট Application-কে শনাক্ত করে।

Application Table-এ ইতিমধ্যে Student এবং Class Offering-এর Foreign Key রয়েছে।

তাই Payment Table-এ Student Name এবং School Name পুনরায় সংরক্ষণ করার প্রয়োজন নেই।

**ধাপ ২: Payment-সংক্রান্ত তথ্য রাখা**

`payments` table-এ শুধু Payment-সংক্রান্ত তথ্য এবং `application_id` Foreign Key রাখব।

### Normalized `payments`

| Payment ID | Application ID | Payment Reference | Gateway Transaction ID | Amount | Status |
|---|---|---|---|---:|---|
| P001 | A001 | PAY001 | TXN001 | 1500 | SUCCESS |
| P002 | A002 | PAY002 | TXN002 | 1500 | FAILED |
| P003 | A003 | PAY003 | TXN003 | 1500 | SUCCESS |

**ধাপ ৩: Payment Gateway Event আলাদা করা**

একটি Payment-এর ক্ষেত্রে একাধিক Gateway Event তৈরি হতে পারে। যেমন:

- PAYMENT_INITIATED
- PAYMENT_PENDING
- PAYMENT_SUCCESS
- PAYMENT_FAILED
- PAYMENT_REFUNDED

তাই প্রতিটি Event আলাদাভাবে সংরক্ষণের জন্য `payment_events` table তৈরি করব।

### নতুন `payment_events`

| Event ID | Payment ID | Event Type | Provider Event ID | Received At |
|---|---|---|---|---|
| E001 | P001 | PAYMENT_INITIATED | GW001 | 10:00 |
| E002 | P001 | PAYMENT_SUCCESS | GW002 | 10:02 |
| E003 | P002 | PAYMENT_INITIATED | GW003 | 10:05 |
| E004 | P002 | PAYMENT_FAILED | GW004 | 10:07 |

### চূড়ান্ত পরিবর্তন

```text
payments
    ├── admission_applications
    └── payment_events
```

**সিদ্ধান্ত:** Payment Information এবং Gateway Event History আলাদা করা হয়েছে। ফলে একটি Payment-এর একাধিক Event সংরক্ষণ করা সম্ভব হবে এবং আগের Event-গুলো হারিয়ে যাবে না।

---

# পর্ব ৩: পাঁচটি Table-এর Normalization-এর সারসংক্ষেপ

নিচের table-এ প্রাথমিক পাঁচটি table-এর Normalization Result দেখানো হয়েছে।

| প্রাথমিক Table | 1NF | 2NF | 3NF | প্রয়োজনীয় পরিবর্তন |
|---|---|---|---|---|
| `schools` | পাস | পাস | পাস | কোনো পরিবর্তন প্রয়োজন নেই |
| `class_offerings` | পাস | ব্যর্থ* | ব্যর্থ* | Academic Year, Class এবং Shift আলাদা করা |
| `students` | পাস | পাস | পাস | কোনো পরিবর্তন প্রয়োজন নেই |
| `admission_applications` | পাস | পাস | ব্যর্থ | Student, Offering এবং Hold Information আলাদা করা |
| `payments` | পাস | পাস | ব্যর্থ | Application Reference এবং Payment Events আলাদা করা |

\* `class_offerings`-এর ক্ষেত্রে `(school, academic_year, class_code, shift_name)`-কে Composite Candidate Key এবং `(school, class_code) → class_name`-কে Functional Dependency হিসেবে ধরে এই ফলাফল দেখানো হয়েছে। যদি `offering_id`-ই একমাত্র Candidate Key হয় এবং অন্য কোনো Non-key Functional Dependency না থাকে, তাহলে মূল table-টি প্রযুক্তিগতভাবে 2NF ও 3NF-ও মেনে চলতে পারে। তবে Class এবং Shift-এর মতো Master Data আলাদা রাখা ভালো Database Design Practice।

---

# পর্ব ৪: চূড়ান্ত Normalized Database (১৪টি Table)

Normalization এবং প্রয়োজনীয় Application Feature যুক্ত করার পর আমাদের Database-এ মোট ১৪টি table থাকবে।

| ক্রম | Table Name | কাজ |
|---:|---|---|
| ১ | `schools` | স্কুলের তথ্য সংরক্ষণ করে |
| ২ | `academic_years` | প্রতিটি স্কুলের Academic Year সংরক্ষণ করে |
| ৩ | `classes` | বিভিন্ন Class-এর তথ্য সংরক্ষণ করে |
| ৪ | `class_shifts` | বিভিন্ন Shift-এর তথ্য সংরক্ষণ করে |
| ৫ | `class_offerings` | Academic Year, Class, Shift এবং Seat Capacity-এর সম্পর্ক তৈরি করে |
| ৬ | `students` | শিক্ষার্থীর ব্যক্তিগত তথ্য সংরক্ষণ করে |
| ৭ | `admission_applications` | শিক্ষার্থীর Admission Application সংরক্ষণ করে |
| ৮ | `admission_holds` | অস্থায়ী Seat Reservation পরিচালনা করে |
| ৯ | `admission_documents` | Admission-এর প্রয়োজনীয় Document সংরক্ষণ করে |
| ১০ | `payments` | Payment Transaction সংরক্ষণ করে |
| ১১ | `payment_events` | Payment Gateway-এর Event History সংরক্ষণ করে |
| ১২ | `admission_status_histories` | Application-এর Status পরিবর্তনের ইতিহাস সংরক্ষণ করে |
| ১৩ | `audit_logs` | গুরুত্বপূর্ণ System Activity-এর Record সংরক্ষণ করে |
| ১৪ | `users` | System User-এর Account Information সংরক্ষণ করে |

**গুরুত্বপূর্ণ:** প্রাথমিক পাঁচটি table শুধু 1NF, 2NF এবং 3NF প্রয়োগ করলেই স্বয়ংক্রিয়ভাবে ১৪টি table হয়ে যায় না। `admission_documents`, `admission_status_histories`, `audit_logs` এবং `users`-এর মতো অতিরিক্ত table Application-এর Business Requirements অনুযায়ী যুক্ত করা হয়েছে।

---

# পর্ব ৫: চূড়ান্ত Database-এর Relationship

```mermaid
erDiagram
    schools ||--o{ academic_years : has
    academic_years ||--o{ class_offerings : contains
    classes ||--o{ class_offerings : offered_as
    class_shifts ||--o{ class_offerings : uses

    students ||--o{ admission_applications : submits
    class_offerings ||--o{ admission_applications : receives

    admission_applications ||--o{ admission_holds : has
    admission_applications ||--o{ admission_documents : includes
    admission_applications ||--o{ payments : has
    admission_applications ||--o{ admission_status_histories : tracks

    payments ||--o{ payment_events : generates

    users ||--o{ admission_status_histories : changes
    users ||--o{ audit_logs : performs
```

---

# পর্ব ৬: গুরুত্বপূর্ণ Database Design বিষয়

১. **Primary Key:** প্রতিটি table-এ একটি নির্ভরযোগ্য Primary Key থাকতে হবে।

২. **Unique Constraint:** School Code, Birth Registration Number, Application Number, Payment Reference এবং Gateway Event ID-এর মতো গুরুত্বপূর্ণ তথ্যের জন্য প্রয়োজন অনুযায়ী Unique Constraint ব্যবহার করতে হবে।

৩. **Foreign Key:** Related Table-গুলোর মধ্যে সম্পর্ক তৈরি এবং Referential Integrity বজায় রাখতে Foreign Key ব্যবহার করতে হবে।

৪. **Historical Data:** Payment Event এবং Application Status History আলাদা table-এ রাখতে হবে, যাতে পুরোনো তথ্য নতুন তথ্য দিয়ে মুছে না যায়।

৫. **Temporary Reservation:** প্রয়োজন অনুযায়ী একাধিক পুরোনো Hold Record রাখা যাবে, তবে একই Application-এর জন্য সর্বোচ্চ একটি Active Hold নিশ্চিত করতে হবে।

৬. **Database Transaction:** Seat Availability, Hold, Application Status এবং Payment Status পরিবর্তনের সময় উপযুক্ত Database Transaction ব্যবহার করতে হবে।

৭. **Audit Logs:** গুরুত্বপূর্ণ System Activity-এর Record মূল Business Data থেকে আলাদা রাখতে হবে।

---

# পর্ব ৭: Normalization-এর বাংলা ব্যাখ্যা

## 1NF — First Normal Form

**নিয়ম:**

- প্রতিটি Column-এ Atomic Value থাকতে হবে।
- একটি Cell-এর মধ্যে একাধিক Value রাখা যাবে না।
- প্রতিটি Row-কে আলাদাভাবে শনাক্ত করা যেতে হবে।

### উদাহরণ

ধরো, একটি Cell-এর মধ্যে একাধিক Guardian Phone Number রাখা হয়েছে।

| Student ID | Student Name | Guardian Phones |
|---|---|---|
| ST001 | Murad | 01711111111, 01822222222 |

এটি Atomic Value-এর নিয়ম মেনে চলে না।

এখন Guardian Information আলাদা Entity হিসেবে তৈরি করা যায়।

**guardians**

| Guardian ID | Guardian Name |
|---|---|
| G001 | Rahim Hosen |
| G002 | Karim Hosen |

**student_guardians**

| Student ID | Guardian ID | Phone |
|---|---|---|
| ST001 | G001 | 01711111111 |
| ST001 | G002 | 01822222222 |

এখন একজন শিক্ষার্থীর একাধিক Guardian থাকতে পারবে এবং প্রতিটি Guardian-এর তথ্য আলাদাভাবে সংরক্ষণ করা যাবে।

## 2NF — Second Normal Form

**নিয়ম:**

- Table-কে অবশ্যই 1NF মেনে চলতে হবে।
- কোনো Non-key Attribute Composite Candidate Key-এর একটি অংশের ওপর নির্ভর করতে পারবে না।
- অর্থাৎ Partial Dependency থাকা যাবে না।

### উদাহরণ

ধরো, একটি Class Offering-এর Composite Business Key হলো:

```text
(school_id, academic_year, class_code, shift_id)
```

এখন Functional Dependency:

```text
(school_id, class_code) → class_name
```

এখানে `class_name` সম্পূর্ণ Composite Key-এর ওপর নির্ভর করছে না। এটি শুধু `school_id` এবং `class_code`-এর ওপর নির্ভর করছে।

এটি Partial Dependency-এর উদাহরণ।

তাই Class Information আলাদা `classes` table-এ রাখা হয়েছে।

**মনে রাখবে:** Primary Key যদি একটি Column-এর হয়, তাহলে সেই Primary Key-এর ওপর Partial Dependency সম্ভব নয়। তবে অন্য Composite Candidate Key থাকলে সেটিও যাচাই করতে হবে।

## 3NF — Third Normal Form

**নিয়ম:**

- Table-কে অবশ্যই 2NF মেনে চলতে হবে।
- Non-key Attribute অন্য Non-key Attribute-এর ওপর Transitive Dependency তৈরি করতে পারবে না।

### উদাহরণ

প্রথমে Application Table-এ নিচের তথ্যগুলো ছিল:

| Application ID | Application No | Student ID | Student Name | Birth Registration No |
|---|---|---|---|---|
| A001 | APP001 | ST001 | Murad Hosen | 20001234567890123 |

Functional Dependency:

```text
application_id → student_id

student_id → student_name, birth_registration_no
```

তাহলে:

```text
application_id → student_id → student_name
```

এখানে `student_name` সরাসরি Application-এর Attribute নয়। এটি Student-এর Attribute।

তাই Student Information আলাদা `students` table-এ রাখা হয়েছে এবং `admission_applications` table-এ শুধু `student_id` Foreign Key রাখা হয়েছে।

---

# পর্ব ৮: Interview-এর জন্য গুরুত্বপূর্ণ প্রশ্ন ও উত্তর

### প্রশ্ন ১: Database Normalization কী?

Database Normalization হলো Data Redundancy কমানো, Data Anomaly প্রতিরোধ করা এবং Data Integrity বজায় রাখার জন্য Database-কে একাধিক সম্পর্কযুক্ত Table-এ সাজানোর প্রক্রিয়া।

### প্রশ্ন ২: 1NF, 2NF এবং 3NF-এর মধ্যে পার্থক্য কী?

- **1NF:** প্রতিটি Column-এ Atomic Value থাকতে হবে।
- **2NF:** Table-কে 1NF মেনে চলতে হবে এবং কোনো Partial Dependency থাকা যাবে না।
- **3NF:** Table-কে 2NF মেনে চলতে হবে এবং Non-key Attribute-এর মধ্যে Transitive Dependency থাকা যাবে না।

### প্রশ্ন ৩: Normalization করার সময় কি প্রতিটি Table-কে ভাগ করতে হয়?

না। কোনো Table যদি প্রয়োজনীয় Normal Form আগে থেকেই মেনে চলে, তাহলে সেটিকে ভাগ করার প্রয়োজন নেই।

### প্রশ্ন ৪: `payment_events`-কে `payments` থেকে আলাদা করা হয়েছে কেন?

একটি Payment-এর জন্য একাধিক Gateway Event তৈরি হতে পারে। আলাদা Table ব্যবহার করলে প্রতিটি Event-এর History সংরক্ষণ করা যায় এবং আগের Event মুছে যাওয়ার ঝুঁকি থাকে না।

### প্রশ্ন ৫: Normalization করলে কি সবসময় Table-এর সংখ্যা বাড়ে?

না। Database-এর প্রাথমিক Structure এবং Functional Dependency-এর ওপর নির্ভর করে Normalization করলে Table-এর সংখ্যা বাড়তে, কমতে অথবা অপরিবর্তিত থাকতে পারে।

### প্রশ্ন ৬: Normalization-এর পরে Foreign Key ব্যবহার করা হয় কেন?

Foreign Key একাধিক Table-এর মধ্যে Relationship তৈরি করে এবং Referential Integrity বজায় রাখতে সাহায্য করে।

---

# চূড়ান্ত শিক্ষা

```text
প্রাথমিক Database
      |
      v
   ৫টি Table
      |
      v
First Normal Form (1NF)
      |
      v
Second Normal Form (2NF)
      |
      v
Third Normal Form (3NF)
      |
      v
চূড়ান্ত Database Design
      |
      v
   ১৪টি Table
```

সবচেয়ে গুরুত্বপূর্ণ বিষয় হলো অপ্রয়োজনীয়ভাবে Table-এর সংখ্যা বাড়ানো নয়।

প্রথমে Functional Dependency, Candidate Key এবং Business Relationship বুঝতে হবে। এরপর যেখানে Normalization-এর নিয়ম ভঙ্গ হচ্ছে, শুধু সেখানেই প্রয়োজনীয় Decomposition করতে হবে।

একটি ভালো Database Design তৈরি করার জন্য শুধু Normal Form জানলেই হবে না; Business Requirements, Data Integrity, Transaction Management এবং Historical Data সংরক্ষণের বিষয়গুলোও বুঝতে হবে।