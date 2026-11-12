# Database Normalization — গুরুত্বপূর্ণ মৌলিক ধারণা

## School Admission Management System

# পর্ব ১: Normalization বোঝার আগে যে বিষয়গুলো জানতে হবে

Normalization শেখার আগে তিনটি বিষয় বুঝতে হবে:

1. Functional Dependency
2. Partial Dependency
3. Transitive Dependency

এই তিনটি বিষয় বুঝতে পারলে 1NF, 2NF এবং 3NF-এর পার্থক্য বোঝা অনেক সহজ হবে।

## ১.১ Functional Dependency কী?

Functional Dependency হলো দুটি বা তার বেশি Attribute-এর মধ্যে এমন একটি সম্পর্ক, যেখানে একটি Attribute-এর Value জানা থাকলে অন্য একটি Attribute-এর Value নির্ধারণ করা যায়।

এটি সাধারণত এভাবে প্রকাশ করা হয়:

```text
A → B
```

এর অর্থ হলো, A-এর Value জানা থাকলে B-এর Value নির্ধারণ করা সম্ভব।

### উদাহরণ

ধরো, আমাদের `students` table:

| Student ID | Student Name | Birth Registration No |
|---|---|---|
| ST001 | Murad Hosen | 20001234567890123 |
| ST002 | Rahim Ahmed | 20001234567890124 |
| ST003 | Karim Hasan | 20001234567890125 |

এখানে:

```text
student_id → student_name

student_id → birth_registration_no
```

অর্থাৎ `student_id` দিয়ে একজন শিক্ষার্থীকে শনাক্ত করলে তার নাম এবং Birth Registration Number জানা যাবে।

**মনে রাখবে:** Functional Dependency বোঝায় কোন Attribute অন্য কোন Attribute-এর ওপর নির্ভরশীল।

---

## ১.২ Partial Dependency কী?

Partial Dependency হলো এমন একটি Functional Dependency, যেখানে কোনো Non-key Attribute সম্পূর্ণ Composite Candidate Key-এর পরিবর্তে সেই Key-এর একটি অংশের ওপর নির্ভরশীল থাকে।

সহজভাবে বললে, যখন একটি Composite Key-এর সব অংশ ব্যবহার না করেই কোনো Non-key Attribute-এর Value নির্ধারণ করা যায়, তখন Partial Dependency তৈরি হয়।

### উদাহরণ

ধরো, আমাদের একটি `student_courses` table আছে:

| Student ID | Course ID | Student Name | Course Name | Marks |
|---|---|---|---|---:|
| ST001 | C001 | Murad | Database | 85 |
| ST001 | C002 | Murad | Programming | 90 |
| ST002 | C001 | Rahim | Database | 78 |

এখানে Composite Primary Key:

```text
(student_id, course_id)
```

কারণ একজন Student একাধিক Course নিতে পারে এবং একটি Course-এ একাধিক Student থাকতে পারে।

এখন Functional Dependency-গুলো দেখো:

```text
(student_id, course_id) → marks

student_id → student_name

course_id → course_name
```

এখানে:

- `marks` সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল।
- `student_name` শুধু `student_id`-এর ওপর নির্ভরশীল।
- `course_name` শুধু `course_id`-এর ওপর নির্ভরশীল।

অর্থাৎ `student_name` এবং `course_name` সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল নয়।

এগুলো Partial Dependency-এর উদাহরণ।

### Partial Dependency কেন সমস্যা?

একই Student একাধিক Course নিলে তার নাম বারবার সংরক্ষণ করতে হচ্ছে।

| Student ID | Course ID | Student Name |
|---|---|---|
| ST001 | C001 | Murad |
| ST001 | C002 | Murad |
| ST001 | C003 | Murad |

এতে Data Redundancy তৈরি হচ্ছে।

যদি Murad-এর নাম পরিবর্তন করতে হয়, তাহলে একাধিক Row Update করতে হবে। কোনো Row Update না হলে Data Inconsistency তৈরি হবে।

### Partial Dependency কীভাবে দূর করব?

Student, Course এবং তাদের সম্পর্ক আলাদা Table-এ রাখব।

**students**

| Student ID | Student Name |
|---|---|
| ST001 | Murad |
| ST002 | Rahim |

**courses**

| Course ID | Course Name |
|---|---|
| C001 | Database |
| C002 | Programming |

**student_courses**

| Student ID | Course ID | Marks |
|---|---|---:|
| ST001 | C001 | 85 |
| ST001 | C002 | 90 |
| ST002 | C001 | 78 |

এখন:

- Student-এর তথ্য `students` table-এ থাকবে।
- Course-এর তথ্য `courses` table-এ থাকবে।
- Student কোন Course করছে এবং কত Marks পেয়েছে, তা `student_courses` table-এ থাকবে।

<text weight="semibold">Partial Dependency-এর মূল কথা:</text>

```text
Composite Key-এর একটি অংশ
          |
          v
     Non-key Attribute
```

**2NF-এর সঙ্গে সম্পর্ক:** 2NF অর্জন করতে হলে 1NF মেনে চলার পাশাপাশি Partial Dependency দূর করতে হবে।

**গুরুত্বপূর্ণ:** Partial Dependency তৈরি হওয়ার জন্য Composite Candidate Key প্রয়োজন। Primary Key একক Column-এর হলেই অন্য কোনো Composite Candidate Key নেই, এমন ধরে নেওয়া যাবে না।

---

## ১.৩ Transitive Dependency কী?

Transitive Dependency হলো এমন একটি Functional Dependency, যেখানে কোনো Non-key Attribute সরাসরি Primary Key-এর ওপর নির্ভর না করে অন্য একটি Non-key Attribute-এর মাধ্যমে নির্ভরশীল হয়।

সহজভাবে বললে, একটি Non-key Attribute অন্য একটি Non-key Attribute-এর ওপর নির্ভরশীল হলে এবং সেই Attribute আবার Key-এর ওপর নির্ভরশীল হলে Transitive Dependency তৈরি হতে পারে।

### উদাহরণ

ধরো, আমাদের একটি `employees` table আছে:

| Employee ID | Employee Name | Department ID | Department Name |
|---|---|---|---|
| E001 | Murad | D001 | Engineering |
| E002 | Rahim | D002 | Marketing |
| E003 | Karim | D001 | Engineering |

এখানে:

**Primary Key:** `employee_id`

Functional Dependency:

```text
employee_id → employee_name, department_id

department_id → department_name
```

অর্থাৎ:

- `employee_id` থেকে `department_id` জানা যায়।
- `department_id` থেকে `department_name` জানা যায়।

তাহলে:

```text
employee_id → department_id → department_name
```

এখানে `department_name` সরাসরি `employee_id`-এর মাধ্যমে নির্ধারিত হচ্ছে না। এটি `department_id`-এর মাধ্যমে নির্ধারিত হচ্ছে।

এটিই Transitive Dependency।

### Transitive Dependency কেন সমস্যা?

একই Department-এর নাম একাধিক Employee-এর Row-তে সংরক্ষণ করা হচ্ছে।

| Employee ID | Department ID | Department Name |
|---|---|---|
| E001 | D001 | Engineering |
| E003 | D001 | Engineering |
| E004 | D001 | Engineering |

যদি Department-এর নাম পরিবর্তন করতে হয়, তাহলে একাধিক Row Update করতে হবে।

এতে Data Redundancy এবং Update Anomaly তৈরি হতে পারে।

### Transitive Dependency কীভাবে দূর করব?

Employee এবং Department-এর তথ্য আলাদা Table-এ রাখব।

**employees**

| Employee ID | Employee Name | Department ID |
|---|---|---|
| E001 | Murad | D001 |
| E002 | Rahim | D002 |
| E003 | Karim | D001 |

**departments**

| Department ID | Department Name |
|---|---|
| D001 | Engineering |
| D002 | Marketing |

এখন:

- Employee-এর তথ্য `employees` table-এ থাকবে।
- Department-এর তথ্য `departments` table-এ থাকবে।
- `department_id` Foreign Key হিসেবে ব্যবহার হবে।

<text weight="semibold">Transitive Dependency-এর মূল কথা:</text>

```text
Primary Key
     |
     v
Non-key Attribute
     |
     v
Another Non-key Attribute
```

**3NF-এর সঙ্গে সম্পর্ক:** 3NF অর্জন করতে হলে 2NF মেনে চলার পাশাপাশি Non-key Attribute-এর মাধ্যমে তৈরি হওয়া Transitive Dependency দূর করতে হবে।

---

## ১.৪ Partial Dependency এবং Transitive Dependency-এর পার্থক্য

| বিষয় | Partial Dependency | Transitive Dependency |
|---|---|---|
| নির্ভরশীলতা | Composite Key-এর একটি অংশের ওপর | অন্য Non-key Attribute-এর ওপর |
| Key | Composite Candidate Key প্রয়োজন | Non-key Attribute-এর মধ্যবর্তী Dependency থাকে |
| সম্পর্ক | Key-এর অংশ → Non-key Attribute | Key → Non-key Attribute → Another Non-key Attribute |
| কোন Normal Form-এ দূর হয়? | 2NF | 3NF |
| উদাহরণ | `student_id → student_name` | `department_id → department_name` |

### সহজে মনে রাখার উপায়

**Partial Dependency:**

```text
Composite Key
     |
     v
Key-এর একটি অংশ
     |
     v
Non-key Attribute
```

**Transitive Dependency:**

```text
Primary Key
     |
     v
Non-key Attribute
     |
     v
Another Non-key Attribute
```

---

## ১.৫ 1NF, 2NF এবং 3NF-এর মূল নিয়ম

| Normal Form | মূল নিয়ম | কী দূর করতে হয়? |
|---|---|---|
| 1NF | প্রতিটি Cell-এ Atomic Value থাকতে হবে। | Multiple বা Repeating Values |
| 2NF | 1NF মেনে চলতে হবে এবং Partial Dependency থাকা যাবে না। | Partial Dependency |
| 3NF | 2NF মেনে চলতে হবে এবং Transitive Dependency থাকা যাবে না। | Transitive Dependency |

### Normalization-এর সম্পূর্ণ প্রক্রিয়া

```text
প্রাথমিক Database
       |
       v
      1NF
Atomic Value নিশ্চিত করা
       |
       v
      2NF
Partial Dependency দূর করা
       |
       v
      3NF
Transitive Dependency দূর করা
       |
       v
Normalized Database
```

---

# পর্ব ২: পরিচিতি (Overview)

Database Normalization হলো Database-এর Data-কে একাধিক সম্পর্কযুক্ত Table-এ সঠিকভাবে সাজানোর একটি প্রক্রিয়া। এর প্রধান উদ্দেশ্য হলো:

1. Duplicate Data কমানো।
2. Data Inconsistency প্রতিরোধ করা।
3. Insert, Update এবং Delete Anomaly প্রতিরোধ করা।
4. Database-এর Data Integrity বজায় রাখা।
5. Database-এর Structure আরও পরিষ্কার ও Maintainable করা।

এই Project-এ আমরা প্রথমে ৫টি Denormalized Table দিয়ে Database তৈরি করব। এরপর 1NF, 2NF এবং 3NF প্রয়োগ করে Database Structure উন্নত করব।

## প্রাথমিক ও চূড়ান্ত Database-এর তুলনা

| Database Design | Table-এর সংখ্যা |
|---|---:|
| প্রাথমিক Denormalized Database | ৫টি |
| চূড়ান্ত Normalized Database | ১৪টি |

**গুরুত্বপূর্ণ:** Normalization-এর জন্য নির্দিষ্ট কোনো Table সংখ্যা বাধ্যতামূলক নয়। Functional Dependency, Candidate Key এবং Business Requirements-এর ওপর নির্ভর করে চূড়ান্ত Table-এর সংখ্যা নির্ধারিত হয়।

---

# পর্ব ৩: প্রাথমিক Denormalized Database (৫টি Table)

শুরুতে আমরা নিচের ৫টি Table ব্যবহার করব:

1. `schools`
2. `class_offerings`
3. `students`
4. `admission_applications`
5. `payments`

এরপর প্রতিটি Table-এর 1NF, 2NF এবং 3NF যাচাই করব। যে Table আগে থেকেই Normal Form মেনে চলবে, সেটি পরিবর্তন করব না। আর যেখানে সমস্যা থাকবে, সেখানে প্রয়োজনীয় Decomposition করব।

---

# পর্ব ৪: চূড়ান্ত শিক্ষা

Normalization করার আগে Functional Dependency, Partial Dependency এবং Transitive Dependency ভালোভাবে বুঝতে হবে।

- Functional Dependency বোঝায় কোন Attribute অন্য Attribute-এর ওপর নির্ভরশীল।
- Partial Dependency ঘটে যখন Composite Candidate Key-এর একটি অংশ কোনো Non-key Attribute নির্ধারণ করে।
- Transitive Dependency ঘটে যখন একটি Non-key Attribute অন্য Non-key Attribute-এর মাধ্যমে Key-এর ওপর নির্ভরশীল হয়।

**সবচেয়ে গুরুত্বপূর্ণ বিষয়:** 2NF-এ Partial Dependency এবং 3NF-এ Transitive Dependency দূর করা হয়। তবে প্রতিটি Table-এ এই দুই ধরনের Dependency থাকবে, এমন নয়। প্রতিটি Table-এর Candidate Key এবং Functional Dependency আলাদাভাবে যাচাই করতে হবে।