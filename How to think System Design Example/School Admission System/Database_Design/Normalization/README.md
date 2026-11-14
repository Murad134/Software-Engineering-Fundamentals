# Database Normalization: 1NF → 2NF → 3NF
## School Admission Management System

# 1. Database Normalization কী?

Database Normalization হলো Database-এর Data-কে সঠিকভাবে একাধিক সম্পর্কযুক্ত Table-এ সাজানোর একটি প্রক্রিয়া।

এর প্রধান উদ্দেশ্য:

1. Duplicate Data কমানো।
2. Data Inconsistency প্রতিরোধ করা।
3. Insert, Update এবং Delete Anomaly প্রতিরোধ করা।
4. Data Integrity বজায় রাখা।
5. Database Structure পরিষ্কার ও Maintainable করা।

এই Document-এ আমরা School Admission Management System-এর প্রাথমিক ৫টি Table Normalize করব।

## 1.1 Normalization করার নিয়ম

প্রতিটি Table-এর ক্ষেত্রে আমরা নিচের ধারাবাহিকতা অনুসরণ করব:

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

**মনে রাখবে:** 2NF পাস করার আগে 3NF Check করা যাবে না। কারণ 3NF মেনে চলার পূর্বশর্ত হলো Table-কে 2NF মেনে চলতে হবে।

---

# 2. প্রয়োজনীয় কিছু ধারণা

## 2.1 Functional Dependency কী?

একটি Attribute-এর Value দিয়ে অন্য Attribute-এর Value নির্ধারণ করা গেলে তাকে Functional Dependency বলে।

**Example:**

```text
student_id → student_name
```

এখানে `student_id` দিয়ে একজন Student-এর `student_name` নির্ধারণ করা যায়।

## 2.2 Candidate Key কী?

যে Minimal Attribute বা Attribute-এর Combination দিয়ে একটি Table-এর প্রতিটি Row Uniqueভাবে শনাক্ত করা যায়, তাকে Candidate Key বলে।

**Example:**

```text
student_id
birth_registration_no
```

যদি দুটিই Unique হয়, তাহলে দুটিই Candidate Key হতে পারে।

## 2.3 Partial Dependency কী?

যখন কোনো Non-key Attribute একটি Composite Candidate Key-এর সম্পূর্ণ অংশের পরিবর্তে শুধু একটি অংশের ওপর নির্ভর করে, তখন তাকে Partial Dependency বলে।

**Example:**

```text
Composite Key = (student_id, course_id)

student_id → student_name
```

এখানে `student_name` সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল নয়। শুধু `student_id`-এর ওপর নির্ভরশীল।

এটি Partial Dependency।

**2NF-এর জন্য Partial Dependency দূর করতে হবে।**

## 2.4 Transitive Dependency কী?

যখন কোনো Non-key Attribute অন্য একটি Non-key Attribute-এর মাধ্যমে Primary Key-এর ওপর নির্ভরশীল হয়, তখন তাকে Transitive Dependency বলে।

**Example:**

```text
application_id → student_id

student_id → student_name
```

তাহলে:

```text
application_id → student_id → student_name
```

এখানে `student_name` সরাসরি Application-এর তথ্য নয়। এটি Student-এর তথ্য।

এটি Transitive Dependency।

**3NF-এর জন্য Transitive Dependency দূর করতে হবে।**

---

# 3. Initial Database: ৫টি Table

আমাদের প্রাথমিক Database-এ নিচের ৫টি Table রয়েছে:

1. `schools`
2. `class_offerings`
3. `students`
4. `admission_applications`
5. `payments`

---

# 4. Table 1: schools

এই Table-এ School-এর ব্যক্তিগত ও যোগাযোগের তথ্য সংরক্ষণ করা হবে।

## Initial Table

| School ID | School Name | School Code | Address | Phone | Email |
|---|---|---|---|---|---|
| S001 | ABC School | ABC01 | Dhaka | 01711111111 | abc@gmail.com |
| S002 | XYZ School | XYZ01 | Jashore | 01722222222 | xyz@gmail.com |

## Step 1: 1NF Check

**1NF-এর নিয়ম:**

- প্রতিটি Cell-এ Atomic Value থাকতে হবে।
- একটি Cell-এর মধ্যে একাধিক Value রাখা যাবে না।
- প্রতিটি Row-কে Uniqueভাবে শনাক্ত করা যেতে হবে।

**যাচাই:**

- School ID একটি Single Value।
- School Name একটি Single Value।
- Phone এবং Email প্রতিটি Cell-এ একটি করে Value রয়েছে।
- প্রতিটি School-এর Unique ID রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**2NF-এর নিয়ম:**

- Table-কে অবশ্যই 1NF মেনে চলতে হবে।
- কোনো Non-key Attribute Composite Candidate Key-এর একটি অংশের ওপর নির্ভর করতে পারবে না।
- অর্থাৎ Partial Dependency থাকা যাবে না।

**Primary Key:**

```text
school_id
```

**Candidate Keys:**

```text
school_id
school_code
```

ধরে নিচ্ছি `school_code` Unique।

**Functional Dependencies:**

```text
school_id → school_name, school_code, address, phone, email

school_code → school_id, school_name, address, phone, email
```

**যাচাই:**

- এখানে Candidate Key-গুলো Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency হওয়ার সুযোগ নেই।

<badge color="success">2NF Pass</badge>

এই Table 2NF মেনে চলে।

## Step 3: 3NF Check

**3NF-এর নিয়ম:**

- Table-কে অবশ্যই 2NF মেনে চলতে হবে।
- Non-key Attribute-এর মধ্যে Transitive Dependency থাকা যাবে না।

**Functional Dependency:**

```text
school_id → school_name, school_code, address, phone, email
```

এখানে সব Non-key Attribute সরাসরি Candidate Key-এর ওপর নির্ভরশীল।

অন্য কোনো Non-key Attribute-এর মাধ্যমে নির্ভরশীল নয়।

<badge color="success">3NF Pass</badge>

**Final Decision:**

`schools` Table ইতিমধ্যে 1NF, 2NF এবং 3NF মেনে চলে। তাই এই Table ভাঙার প্রয়োজন নেই।

---

# 5. Table 2: class_offerings

এই Table-এ একটি School-এর Academic Year, Class, Shift এবং Seat Capacity সংরক্ষণ করা হবে।

## Initial Table

| Offering ID | School Name | Academic Year | Class Name | Class Code | Shift Name | Total Seats |
|---|---|---|---|---|---|---:|
| O001 | ABC School | 2027 | Class 6 | C6 | Morning | 120 |
| O002 | ABC School | 2027 | Class 6 | C6 | Day | 100 |
| O003 | ABC School | 2027 | Class 7 | C7 | Morning | 100 |
| O004 | XYZ School | 2027 | Class 6 | C6 | Morning | 80 |

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ একটি Atomic Value রয়েছে।
- কোনো Cell-এ একাধিক Class বা Shift রাখা হয়নি।
- প্রতিটি Offering-এর Unique ID রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
offering_id
```

এছাড়া Business Rule অনুযায়ী ধরে নিচ্ছি, একই School-এর একই Academic Year, Class এবং Shift-এর জন্য Duplicate Offering তৈরি করা যাবে না।

তাহলে একটি Composite Candidate Key হবে:

```text
(school_name, academic_year, class_code, shift_name)
```

**Functional Dependencies:**

```text
offering_id → school_name, academic_year, class_name,
              class_code, shift_name, total_seats

(school_name, academic_year, class_code, shift_name)
    → total_seats

(school_name, class_code) → class_name
```

**এখন সমস্যাটি বুঝি:**

Composite Candidate Key:

```text
(school_name, academic_year, class_code, shift_name)
```

কিন্তু:

```text
(school_name, class_code) → class_name
```

অর্থাৎ `class_name` নির্ধারণ করার জন্য সম্পূর্ণ Composite Key প্রয়োজন হচ্ছে না।

শুধু `school_name` এবং `class_code` দিয়েই `class_name` নির্ধারণ করা যাচ্ছে।

এটি Partial Dependency।

<badge color="danger">2NF Fail</badge>

তাই প্রথমে Partial Dependency দূর করে Table-কে 2NF-এ Convert করতে হবে।

## Step 2.1: 2NF-এ Convert করা

Partial Dependency:

```text
(school_name, class_code) → class_name
```

এখন Class-এর তথ্য আলাদা Table-এ রাখব।

**New Table: classes**

| School Name | Class Code | Class Name |
|---|---|---|
| ABC School | C6 | Class 6 |
| ABC School | C7 | Class 7 |
| XYZ School | C6 | Class 6 |

এখানে Composite Primary Key:

```text
(school_name, class_code)
```

Functional Dependency:

```text
(school_name, class_code) → class_name
```

এখন Class Name সম্পূর্ণ Composite Key-এর ওপর নির্ভরশীল।

**Remaining Table: class_offerings_2nf**

| School Name | Academic Year | Class Code | Shift Name | Total Seats |
|---|---|---|---|---:|
| ABC School | 2027 | C6 | Morning | 120 |
| ABC School | 2027 | C6 | Day | 100 |
| ABC School | 2027 | C7 | Morning | 100 |
| XYZ School | 2027 | C6 | Morning | 80 |

এখানে Composite Candidate Key:

```text
(school_name, academic_year, class_code, shift_name)
```

Functional Dependency:

```text
(school_name, academic_year, class_code, shift_name)
    → total_seats
```

এখন কোনো Non-key Attribute Composite Key-এর আংশিক অংশের ওপর নির্ভরশীল নয়।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

**3NF-এর নিয়ম:**

- Table-কে অবশ্যই 2NF মেনে চলতে হবে।
- Non-key Attribute-এর মধ্যে Transitive Dependency থাকা যাবে না।

এখন দুটি Table পরীক্ষা করব।

**Table A: classes**

```text
(school_name, class_code) → class_name
```

এখানে `class_name` সরাসরি Composite Candidate Key-এর ওপর নির্ভরশীল।

অন্য কোনো Non-key Attribute-এর মাধ্যমে নির্ভরশীল নয়।

**Table B: class_offerings_2nf**

```text
(school_name, academic_year, class_code, shift_name)
    → total_seats
```

এখানে `total_seats` সরাসরি Composite Candidate Key-এর ওপর নির্ভরশীল।

অন্য কোনো Non-key Attribute-এর মাধ্যমে নির্ভরশীল নয়।

<badge color="success">3NF Pass</badge>

**Final Decision:**

Partial Dependency দূর করার পর দুটি Table-ই 3NF মেনে চলছে।

**চূড়ান্ত Design:**

```text
classes
    |
    | school_name + class_code
    |
    v
class_offerings
```

**অতিরিক্ত Design Note:**

বাস্তব Project-এ `schools`, `academic_years` এবং `class_shifts`-এর জন্য আলাদা Master Table তৈরি করা ভালো। এগুলো আলাদা করা Database Design-এর উন্নতি; উপরের Functional Dependency অনুযায়ী 3NF পূরণ করার জন্য প্রতিটি আলাদা করা বাধ্যতামূলক নয়।

---

# 6. Table 3: students

এই Table-এ Student-এর ব্যক্তিগত তথ্য সংরক্ষণ করা হবে।

## Initial Table

| Student ID | Birth Registration No | First Name | Last Name | Date of Birth | Gender |
|---|---|---|---|---|---|
| ST001 | 20001234567890123 | Murad | Hosen | 2008-05-10 | Male |
| ST002 | 20001234567890124 | Rahim | Ahmed | 2009-03-15 | Male |
| ST003 | 20001234567890125 | Karim | Hasan | 2008-08-20 | Male |

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ একটি Atomic Value রয়েছে।
- First Name এবং Last Name আলাদা Column-এ রয়েছে।
- প্রতিটি Student-এর Unique ID রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
student_id
```

**Candidate Keys:**

```text
student_id
birth_registration_no
```

ধরে নিচ্ছি প্রতিটি Birth Registration Number Unique।

**Functional Dependencies:**

```text
student_id → birth_registration_no, first_name,
             last_name, date_of_birth, gender

birth_registration_no → student_id, first_name,
                        last_name, date_of_birth, gender
```

**যাচাই:**

- সব Candidate Key Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

**Functional Dependency:**

```text
student_id → birth_registration_no, first_name,
             last_name, date_of_birth, gender
```

সব Non-key Attribute সরাসরি Candidate Key-এর ওপর নির্ভরশীল।

এখানে এমন কোনো Dependency নেই:

```text
student_id → another_non_key_attribute → another_attribute
```

অর্থাৎ Transitive Dependency নেই।

<badge color="success">3NF Pass</badge>

**Final Decision:**

`students` Table ইতিমধ্যে 1NF, 2NF এবং 3NF মেনে চলে। তাই এই Table ভাঙার প্রয়োজন নেই।

---

# 7. Table 4: admission_applications

এই Table-এ Student-এর Admission Application, School, Class, Shift এবং Temporary Hold-এর তথ্য রাখা হয়েছে।

## Initial Table

| Application ID | Application No | Student Name | Birth Registration No | School Name | Academic Year | Class | Shift | Application Status | Hold Status | Hold Expiry |
|---|---|---|---|---|---|---|---|---|---|---|
| A001 | APP001 | Murad Hosen | 20001234567890123 | ABC School | 2027 | Class 6 | Morning | RESERVED | HELD | 10:30 |
| A002 | APP002 | Rahim Ahmed | 20001234567890124 | ABC School | 2027 | Class 6 | Morning | SUBMITTED | NULL | NULL |
| A003 | APP003 | Karim Hasan | 20001234567890125 | ABC School | 2027 | Class 7 | Day | CONFIRMED | CONFIRMED | NULL |

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ একটি Atomic Value রয়েছে।
- Student Name একটি Cell-এ একটি পূর্ণ নাম হিসেবে সংরক্ষিত।
- Application Status এবং Hold Status আলাদা Column-এ রয়েছে।
- প্রতিটি Application-এর Unique ID রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
application_id
```

**Candidate Key:**

```text
application_no
```

ধরে নিচ্ছি `application_no` Unique।

**Functional Dependencies:**

```text
application_id → application_no, student_name,
                 birth_registration_no, school_name,
                 academic_year, class, shift,
                 application_status, hold_status,
                 hold_expiry

application_no → application_id, student_name,
                 birth_registration_no, school_name,
                 academic_year, class, shift,
                 application_status, hold_status,
                 hold_expiry
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- Candidate Key-ও Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে সমস্যা হলো Student এবং Offering-এর তথ্য Application Table-এর মধ্যে রাখা হয়েছে।

**Functional Dependencies:**

```text
application_id → birth_registration_no

birth_registration_no → student_name
```

তাহলে:

```text
application_id
      |
      v
birth_registration_no
      |
      v
student_name
```

এখানে `student_name` সরাসরি Application-এর Key-এর ওপর নির্ভরশীল নয়। এটি Birth Registration Number-এর মাধ্যমে নির্ভরশীল।

এটি Transitive Dependency।

একইভাবে:

```text
application_id → offering_id

offering_id → school, academic_year, class, shift
```

তাহলে:

```text
application_id → offering_id → offering_information
```

এটিও Transitive Dependency।

<badge color="danger">3NF Fail</badge>

তাই Transitive Dependency দূর করে Table-কে 3NF-এ Convert করতে হবে।


### 2. Let's Understand Student Information

Consider the following columns from the initial `admission_applications` table:

| Application ID (PK) | Birth Registration No | Student Name |
|---|---|---|
| A001 | 20001234567890123 | Murad Hosen |
| A002 | 20001234567890124 | Rahim Ahmed |
| A003 | 20001234567890125 | Karim Hasan |

Now consider these two Functional Dependencies:

**First Dependency:**

```text
application_id → birth_registration_no
```

**What does this mean?**

- Every Application ID identifies one student's Birth Registration Number.
- For example, `A001` identifies Birth Registration No `20001234567890123`.

**Second Dependency:**

```text
birth_registration_no → student_name
```

**What does this mean?**

- Every Birth Registration Number identifies one student's name.
- For example, `20001234567890123` identifies `Murad Hosen`.

#### Understanding the Dependency Flow

Now connect these two dependencies:

```text
Application ID (Primary Key)
          |
          | Determines
          v
Birth Registration No (Non-key)
          |
          | Determines
          v
Student Name (Non-key)
```

For example:

```text
A001
  |
  v
20001234567890123
  |
  v
Murad Hosen
```

**Notice what happens:**

1. Application ID determines Birth Registration Number.
2. Birth Registration Number determines Student Name.
3. Therefore, Application ID indirectly determines Student Name through Birth Registration Number.

This is called **Transitive Dependency**.

**In simple words:**

Student Name depends on Birth Registration Number, not directly on Application ID.

**Important Assumption:**

Each Birth Registration Number must uniquely identify one student, and the same student name must be maintained consistently.

---

#### 3. Why Is This a Problem?

Imagine Murad applies to two different schools.

Your `admission_applications` table might look like this:

| Application ID | Birth Registration No | Student Name | School |
|---|---|---|---|
| A001 | 20001234567890123 | Murad Hosen | ABC School |
| A004 | 20001234567890123 | Murad Hosen | XYZ School |

**Notice:**

- The same Birth Registration Number is stored twice.
- The same Student Name is stored twice.
- Student information is duplicated across multiple application records.

This creates some database problems called **Data Anomalies**.

#### 1. Update Anomaly

If Murad changes his name, you need to update his name in multiple rows.

For example:

| Application ID | Birth Registration No | Student Name | School |
|---|---|---|---|
| A001 | 20001234567890123 | Murad Hossain | ABC School |
| A004 | 20001234567890123 | Murad Hosen | XYZ School |

Now the same student has two different names in the database.

This creates data inconsistency.

#### 2. Insertion Anomaly

You cannot easily store a student's information without creating an admission application.

For example:

If a new student registers in the system but has not applied to any school yet, you cannot store their information in this table without creating an application record.

#### 3. Deletion Anomaly

If you delete Murad's last application, you may also lose his student information.

For example:

If you delete application `A001` and `A004`, Murad's Birth Registration Number and Student Name will also disappear from the database.

**That's why we separate Student information from Application information.**

#### Solution: Create a Separate Students Table

To remove this problem, we create a separate `students` table.

**Table 1: students**

| Student ID (PK) | Birth Registration No (Unique) | Student Name |
|---|---|---|
| S001 | 20001234567890123 | Murad Hosen |
| S002 | 20001234567890124 | Rahim Ahmed |
| S003 | 20001234567890125 | Karim Hasan |

**Table 2: admission_applications**

| Application ID (PK) | Student ID (FK) | School |
|---|---|---|
| A001 | S001 | ABC School |
| A004 | S001 | XYZ School |

Now:

- Student information is stored only once in the `students` table.
- Multiple applications can reference the same Student ID.
- If a student's name changes, we only need to update one record.
- Student information can exist even if the student has not submitted an application.

**Result:** Student information is separated from Application information, reducing data duplication and preventing update, insertion and deletion anomalies.

## Step 3.1: 3NF-এ Convert করা

**ধাপ ১: Student Information আলাদা করা**

Student-এর তথ্য ইতিমধ্যে `students` Table-এ রয়েছে।

তাই Application Table-এ Student Name এবং Birth Registration Number পুনরায় না রেখে `student_id` Foreign Key ব্যবহার করব।

**ধাপ ২: Offering Information আলাদা করা**

School, Academic Year, Class এবং Shift-এর তথ্য `class_offerings` Table-এর মাধ্যমে পাওয়া যাবে।

তাই Application Table-এ এই তথ্যগুলো পুনরায় না রেখে `offering_id` Foreign Key ব্যবহার করব।

**ধাপ ৩: Hold Information আলাদা করা**

Hold-এর নিজস্ব Status এবং Expiry Time রয়েছে।

এটি Application-এর মূল তথ্য থেকে আলাদা একটি Business Entity। তাই `admission_holds` নামে আলাদা Table তৈরি করব।

## Final Table: admission_applications

| Application ID | Application No | Student ID | Offering ID | Application Status |
|---|---|---|---|---|
| A001 | APP001 | ST001 | O001 | RESERVED |
| A002 | APP002 | ST002 | O001 | SUBMITTED |
| A003 | APP003 | ST003 | O003 | CONFIRMED |

**Functional Dependency:**

```text
application_id → application_no, student_id,
                 offering_id, application_status
```

এখানে সব Non-key Attribute সরাসরি Candidate Key-এর ওপর নির্ভরশীল।

## New Table: admission_holds

| Hold ID | Application ID | Hold Status | Hold Expiry |
|---|---|---|---|
| H001 | A001 | HELD | 2027-01-01 10:30 |
| H002 | A003 | CONFIRMED | NULL |

**Relationship:**

```text
admission_applications
          |
          | application_id
          |
          v
    admission_holds
```

**Final Decision:**

Student এবং Offering-এর Transitive Dependency দূর করা হয়েছে। Application-এর মূল তথ্য এবং Hold-এর Lifecycle আলাদা করা হয়েছে।

এখন `admission_applications` এবং `admission_holds` Table 3NF মেনে চলে।

**মনে রাখবে:** Hold Table আলাদা করা শুধু 3NF-এর কারণে বাধ্যতামূলক নয়। এটি আলাদা Lifecycle এবং একাধিক Historical Hold সংরক্ষণের Business Requirement অনুযায়ী করা হয়েছে।


```sql
CREATE TABLE admission_applications (
    application_id VARCHAR(20) PRIMARY KEY,
    application_no VARCHAR(20) UNIQUE NOT NULL,

    student_id VARCHAR(20) NOT NULL,
    offering_id VARCHAR(20) NOT NULL,

    application_status VARCHAR(30) NOT NULL,

    -- Foreign Key Constraints
    CONSTRAINT fk_application_student
        FOREIGN KEY (student_id)
        REFERENCES students(student_id),

    CONSTRAINT fk_application_offering
        FOREIGN KEY (offering_id)
        REFERENCES class_offerings(offering_id)
);
```
---

# 8. Table 5: payments

এই Table-এ Payment, Application, Student, School এবং Gateway Event-এর তথ্য রাখা হয়েছে।

## Initial Table

| Payment ID | Application No | Student Name | School Name | Payment Reference | Gateway Transaction ID | Amount | Status | Event Type |
|---|---|---|---|---|---|---:|---|---|
| P001 | APP001 | Murad Hosen | ABC School | PAY001 | TXN001 | 1500 | SUCCESS | PAYMENT_SUCCESS |
| P002 | APP002 | Rahim Ahmed | ABC School | PAY002 | TXN002 | 1500 | FAILED | PAYMENT_FAILED |
| P003 | APP003 | Karim Hasan | ABC School | PAY003 | TXN003 | 1500 | SUCCESS | PAYMENT_SUCCESS |

## Step 1: 1NF Check

**যাচাই:**

- প্রতিটি Cell-এ একটি Atomic Value রয়েছে।
- Amount একটি Single Numeric Value।
- Status এবং Event Type আলাদা Column-এ রয়েছে।
- প্রতিটি Payment-এর Unique ID রয়েছে।

<badge color="success">1NF Pass</badge>

এই Table 1NF মেনে চলে।

## Step 2: 2NF Check

**Primary Key:**

```text
payment_id
```

**Candidate Key:**

```text
payment_reference
```

ধরে নিচ্ছি প্রতিটি Payment Reference Unique।

**Functional Dependencies:**

```text
payment_id → application_no, student_name, school_name,
             payment_reference, gateway_transaction_id,
             amount, status, event_type

payment_reference → payment_id, application_no,
                    student_name, school_name,
                    gateway_transaction_id, amount, status
```

**যাচাই:**

- Primary Key Single Attribute-এর।
- Candidate Key-ও Single Attribute-এর।
- কোনো Composite Candidate Key নেই।
- তাই Partial Dependency নেই।

<badge color="success">2NF Pass</badge>

এখন 3NF Check করব।

## Step 3: 3NF Check

এখানে Payment Table-এর মধ্যে Application-এর Student এবং School Information পুনরায় রাখা হয়েছে।

**Functional Dependencies:**

```text
payment_id → application_no

application_no → student_name, school_name
```

তাহলে:

```text
payment_id
     |
     v
application_no
     |
     v
student_name, school_name
```

এখানে Student Name এবং School Name Application Number-এর মাধ্যমে নির্ধারিত হচ্ছে।

এটি Transitive Dependency।

<badge color="danger">3NF Fail</badge>

তাই Transitive Dependency দূর করে Table-কে 3NF-এ Convert করতে হবে।

## Step 3.1: 3NF-এ Convert করা

**ধাপ ১: Application Information আলাদা করা**

`admission_applications` Table-এ Application-এর Student এবং Offering সম্পর্কিত তথ্য ইতিমধ্যে রয়েছে।

তাই Payment Table-এ Student Name এবং School Name পুনরায় রাখার প্রয়োজন নেই।

**ধাপ ২: Application Foreign Key ব্যবহার করা**

Payment Table-এ `application_no`-এর পরিবর্তে `application_id` Foreign Key ব্যবহার করব।

## Final Table: payments

| Payment ID | Application ID | Payment Reference | Gateway Transaction ID | Amount | Status |
|---|---|---|---|---:|---|
| P001 | A001 | PAY001 | TXN001 | 1500 | SUCCESS |
| P002 | A002 | PAY002 | TXN002 | 1500 | FAILED |
| P003 | A003 | PAY003 | TXN003 | 1500 | SUCCESS |

**Functional Dependency:**

```text
payment_id → application_id, payment_reference,
             gateway_transaction_id, amount, status
```

এখন Payment-এর Non-key Attribute সরাসরি Payment-এর Key-এর ওপর নির্ভরশীল।

## ধাপ ৩: Payment Event আলাদা করা

একটি Payment-এর একাধিক Gateway Event তৈরি হতে পারে।

যেমন:

- PAYMENT_INITIATED
- PAYMENT_PENDING
- PAYMENT_SUCCESS
- PAYMENT_FAILED
- PAYMENT_REFUNDED

একটি Payment-এর Event History আলাদাভাবে সংরক্ষণের জন্য `payment_events` Table তৈরি করব।

## New Table: payment_events

| Event ID | Payment ID | Event Type | Provider Event ID | Received At |
|---|---|---|---|---|
| E001 | P001 | PAYMENT_INITIATED | GW001 | 10:00 |
| E002 | P001 | PAYMENT_SUCCESS | GW002 | 10:02 |
| E003 | P002 | PAYMENT_INITIATED | GW003 | 10:05 |
| E004 | P002 | PAYMENT_FAILED | GW004 | 10:07 |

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

Student এবং School-এর Transitive Dependency দূর করা হয়েছে। Payment এবং Payment Event History আলাদা করা হয়েছে।

এখন `payments` এবং `payment_events` Table 3NF মেনে চলে।

**মনে রাখবে:** Payment Events আলাদা করা 3NF-এর বাধ্যতামূলক নিয়ম নয়। একটি Payment-এর একাধিক Event-এর History সংরক্ষণ করার Business Requirement অনুযায়ী এটি করা হয়েছে।

---

# 9. পাঁচটি Table-এর Final Normalization Summary

| Initial Table | 1NF | 2NF | 3NF | Final Action |
|---|---|---|---|---|
| `schools` | Pass | Pass | Pass | কোনো পরিবর্তন প্রয়োজন নেই |
| `class_offerings` | Pass | Fail | 2NF করার পর Pass | Partial Dependency দূর করা |
| `students` | Pass | Pass | Pass | কোনো পরিবর্তন প্রয়োজন নেই |
| `admission_applications` | Pass | Pass | Fail | Transitive Dependency দূর করা |
| `payments` | Pass | Pass | Fail | Transitive Dependency দূর করা |

## Final Database Tables

প্রাথমিক ৫টি Table Normalize করার পর মূল সম্পর্কগুলো হবে:

| Table | কাজ |
|---|---|
| `schools` | School Information |
| `classes` | Class Information |
| `class_offerings` | School-এর Class Offering এবং Seat Capacity |
| `students` | Student Information |
| `admission_applications` | Student Admission Application |
| `admission_holds` | Temporary Seat Reservation |
| `payments` | Payment Transaction |
| `payment_events` | Payment Gateway Event History |

**গুরুত্বপূর্ণ:** এখানে দেখানো ৮টি Table হলো এই Decomposition-এর একটি সম্ভাব্য ফলাফল। বাস্তব Database-এ `academic_years`, `class_shifts`-এর মতো Master Table আরও তৈরি করা যেতে পারে। তবে সেগুলো এই পাঁচটি Table-এর Normalization-এর বাধ্যতামূলক ফলাফল নয়।

---

# 10. Normalization-এর গুরুত্বপূর্ণ Rules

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

# 11. Interview-এর জন্য গুরুত্বপূর্ণ প্রশ্ন

### Q1. প্রথমে 1NF Check করা হয় কেন?

কারণ 2NF-এর পূর্বশর্ত হলো 1NF। তাই প্রথমে নিশ্চিত করতে হবে প্রতিটি Cell-এ Atomic Value রয়েছে।

### Q2. 2NF Check করার সময় কী দেখতে হয়?

Candidate Key এবং Functional Dependency দেখতে হয়। কোনো Non-key Attribute Composite Candidate Key-এর একটি অংশের ওপর নির্ভরশীল কি না তা পরীক্ষা করতে হয়।

### Q3. Primary Key Single Column হলে কি Partial Dependency হতে পারে?

Primary Key Single Column হলে সেই Key-এর ওপর Partial Dependency হতে পারে না। তবে অন্য কোনো Composite Candidate Key থাকলে সেটিও পরীক্ষা করতে হবে।

### Q4. 2NF Pass করার পর 3NF Check করা হয় কেন?

কারণ 3NF-এর জন্য Table-কে অবশ্যই 2NF মেনে চলতে হবে। এরপর Non-key Attribute-এর মধ্যে Transitive Dependency আছে কি না পরীক্ষা করা হয়।

### Q5. সব Table কি Normalize করার জন্য ভাঙতে হয়?

না। কোনো Table যদি 1NF, 2NF এবং 3NF আগে থেকেই মেনে চলে, তাহলে সেটিকে ভাঙার প্রয়োজন নেই।

### Q6. Partial Dependency এবং Transitive Dependency-এর মধ্যে পার্থক্য কী?

Partial Dependency হলো Composite Candidate Key-এর একটি অংশের ওপর Non-key Attribute-এর নির্ভরশীলতা। Transitive Dependency হলো একটি Non-key Attribute-এর মাধ্যমে অন্য Non-key Attribute-এর ওপর নির্ভরশীলতা।

### Q7. Normalization করার সময় Table-এর সংখ্যা কি সবসময় বাড়ে?

না। Functional Dependency এবং Business Requirement-এর ওপর নির্ভর করে Table-এর সংখ্যা বাড়তে, কমতে অথবা অপরিবর্তিত থাকতে পারে।

---

# 12. Final Learning Flow

```text
Initial Table
     |
     v
    1NF
     |
     v
    2NF
     |
     +----------------------+
     |                      |
    Pass                   Fail
     |                      |
     v                      v
    3NF              Remove Partial
     |                Dependency
     |                      |
     |                      v
     |                     2NF
     |                      |
     |                      v
     |                     3NF
     |                      |
     +----------+-----------+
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
```

**সবচেয়ে গুরুত্বপূর্ণ শিক্ষা:**

Database Normalize করার সময় শুধু Table ভাঙলেই হবে না। প্রথমে Functional Dependency এবং Candidate Key বুঝতে হবে। এরপর 1NF, 2NF এবং 3NF ধারাবাহিকভাবে Check করতে হবে।

যেখানে Partial Dependency থাকবে, সেখানে 2NF Decomposition করতে হবে। এরপর যেখানে Transitive Dependency থাকবে, সেখানে 3NF Decomposition করতে হবে।

এভাবেই একটি সঠিক, Maintainable এবং Consistent Database Design তৈরি করা যায়।