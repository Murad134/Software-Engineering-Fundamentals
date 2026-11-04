# Partial Dependency and Transitive Dependency

Database Normalization-এর ক্ষেত্রে **Partial Dependency** এবং **Transitive Dependency** দুটি গুরুত্বপূর্ণ বিষয়। এগুলো বুঝতে হলে প্রথমে Functional Dependency এবং Candidate Key সম্পর্কে পরিষ্কার ধারণা থাকতে হবে।

---

## 1. Partial Dependency

### What is Partial Dependency?

যখন কোনো টেবিলের একটি Non-Prime Attribute একটি Composite Candidate Key-এর সম্পূর্ণ অংশের পরিবর্তে তার একটি অংশের ওপর নির্ভর করে, তখন তাকে **Partial Dependency** বলে।

সহজ ভাষায়:

একটি টেবিলে যদি Composite Primary Key থাকে এবং অন্য কোনো সাধারণ Column সেই Key-এর সম্পূর্ণ Combination-এর পরিবর্তে Key-এর শুধু একটি Column-এর ওপর নির্ভর করে, তাহলে সেটি Partial Dependency।

### Example

ধরো, আমাদের একটি `StudentCourse` টেবিল আছে:

| StudentID | CourseID | StudentName | CourseName | Grade |
|---|---|---|---|---|
| S01 | C01 | Rahim | Database | A |
| S01 | C02 | Rahim | Networking | B |
| S02 | C01 | Karim | Database | A+ |

এখানে:

- একজন Student একাধিক Course করতে পারে।
- একটি Course-এ একাধিক Student থাকতে পারে।
- একজন Student-এর প্রতিটি Course-এর জন্য আলাদা Grade থাকতে পারে।

তাই একটি Student-এর কোন Course-এর Grade কত, তা শনাক্ত করতে `StudentID` এবং `CourseID` দুটোই প্রয়োজন।

**Composite Candidate Key:**

```text
(StudentID, CourseID)
```

### Functional Dependencies

```text
StudentID → StudentName

CourseID → CourseName

(StudentID, CourseID) → Grade
```

এখন লক্ষ্য করো:

- `StudentName` শুধু `StudentID`-এর ওপর নির্ভরশীল।
- `CourseName` শুধু `CourseID`-এর ওপর নির্ভরশীল।
- কিন্তু Candidate Key হলো `(StudentID, CourseID)`।

অর্থাৎ, `StudentName` এবং `CourseName` নির্ধারণ করার জন্য সম্পূর্ণ Composite Key প্রয়োজন হচ্ছে না।

তাই এখানে Partial Dependency রয়েছে।

### Why is Partial Dependency a Problem?

Partial Dependency-এর কারণে একই তথ্য বারবার সংরক্ষণ করতে হয়।

যেমন:

- Rahim একাধিক Course করলে তার নাম বারবার সংরক্ষণ হচ্ছে।
- Database Course-এ একাধিক Student থাকলে CourseName বারবার সংরক্ষণ হচ্ছে।

এর ফলে:

1. **Update Anomaly:** Student-এর নাম পরিবর্তন হলে একাধিক Row Update করতে হতে পারে।
2. **Insertion Anomaly:** Student বা Course-এর তথ্য আলাদাভাবে সংরক্ষণ করা কঠিন হতে পারে।
3. **Deletion Anomaly:** কোনো Student-এর শেষ Course-এর তথ্য Delete করলে Student-এর তথ্যও হারিয়ে যেতে পারে।

### How to Remove Partial Dependency?

Partial Dependency দূর করতে টেবিলটিকে আলাদা টেবিলে ভাগ করতে হবে।

**Students Table**

| StudentID (PK) | StudentName |
|---|---|
| S01 | Rahim |
| S02 | Karim |

**Courses Table**

| CourseID (PK) | CourseName |
|---|---|
| C01 | Database |
| C02 | Networking |

**StudentCourses Table**

| StudentID (PK, FK) | CourseID (PK, FK) | Grade |
|---|---|---|
| S01 | C01 | A |
| S01 | C02 | B |
| S02 | C01 | A+ |

এখন:

- Student-এর তথ্য `Students` টেবিলে থাকবে।
- Course-এর তথ্য `Courses` টেবিলে থাকবে।
- Student কোন Course করছে এবং Grade কত, তা `StudentCourses` টেবিলে থাকবে।

এভাবে Partial Dependency দূর করা হয়েছে।

---

## 2. Transitive Dependency

### What is Transitive Dependency?

যখন একটি Candidate Key সরাসরি কোনো Non-Prime Attribute-এর পরিবর্তে অন্য একটি Non-Prime Attribute-এর মাধ্যমে সেই Attribute-কে নির্ধারণ করে, তখন সাধারণত তাকে **Transitive Dependency** বলা হয়।

সহজ ভাষায়:

একটি Attribute অন্য একটি Attribute-এর ওপর নির্ভরশীল, আর সেই Attribute আবার Primary Key-এর ওপর নির্ভরশীল হলে Transitive Dependency তৈরি হতে পারে।

এর সাধারণ Structure:

```text
A → B → C
```

এখানে:

- A হলো Candidate Key।
- B হলো Non-Prime Attribute।
- C হলো Non-Prime Attribute।

অর্থাৎ:

```text
A → B
B → C

Therefore:
A → C
```

### Example

ধরো, আমাদের একটি `Orders` টেবিল আছে:

| OrderID | CustomerID | CustomerName | Email | TotalAmount |
|---|---|---|---|---|
| O101 | C01 | Rahim | rahim@gmail.com | 1500 |
| O102 | C02 | Karim | karim@gmail.com | 2000 |
| O103 | C01 | Rahim | rahim@gmail.com | 3000 |
| O104 | C03 | Sakib | sakib@gmail.com | 2500 |

Business Rules:

- প্রতিটি Order-এর একটি Unique OrderID রয়েছে।
- একজন Customer একাধিক Order করতে পারে।
- প্রতিটি Customer-এর একটি Name এবং Email রয়েছে।

**Candidate Key:**

```text
OrderID
```

### Functional Dependencies

```text
OrderID → CustomerID, TotalAmount

CustomerID → CustomerName, Email
```

এখন Dependency-গুলো লক্ষ্য করো:

```text
OrderID → CustomerID

CustomerID → CustomerName, Email
```

অর্থাৎ:

```text
OrderID → CustomerID → CustomerName, Email
```

এখানে:

- `OrderID` নির্ধারণ করছে `CustomerID`।
- `CustomerID` নির্ধারণ করছে `CustomerName` এবং `Email`।
- তাই `CustomerName` এবং `Email` সরাসরি OrderID-এর ওপর নয়, CustomerID-এর মাধ্যমে নির্ভরশীল।

এটিই Transitive Dependency-এর উদাহরণ।

### Why is Transitive Dependency a Problem?

একজন Customer একাধিক Order করলে তার Name এবং Email বারবার সংরক্ষণ করতে হয়।

এর ফলে:

1. **Update Anomaly:** Customer-এর Email পরিবর্তন হলে তার সব Order-এর Row Update করতে হবে।
2. **Insertion Anomaly:** কোনো Customer এখনো Order না করলেও তার তথ্য আলাদাভাবে সংরক্ষণ করা কঠিন হতে পারে।
3. **Deletion Anomaly:** Customer-এর একমাত্র Order Delete করলে Customer-এর তথ্যও হারিয়ে যেতে পারে।

### How to Remove Transitive Dependency?

Transitive Dependency দূর করতে Customer-এর তথ্য আলাদা টেবিলে রাখতে হবে।

**Customers Table**

| CustomerID (PK) | CustomerName | Email |
|---|---|---|
| C01 | Rahim | rahim@gmail.com |
| C02 | Karim | karim@gmail.com |
| C03 | Sakib | sakib@gmail.com |

**Orders Table**

| OrderID (PK) | CustomerID (FK) | TotalAmount |
|---|---|---|
| O101 | C01 | 1500 |
| O102 | C02 | 2000 |
| O103 | C01 | 3000 |
| O104 | C03 | 2500 |

এখন:

- Customer-এর Name এবং Email থাকবে `Customers` টেবিলে।
- Order-এর তথ্য থাকবে `Orders` টেবিলে।
- `CustomerID` Foreign Key হিসেবে দুই টেবিলের মধ্যে Relationship তৈরি করবে।

এভাবে Transitive Dependency দূর করা হয়েছে।

---

## 3. Partial Dependency vs Transitive Dependency

| বিষয় | Partial Dependency | Transitive Dependency |
|---|---|---|
| Dependency | Composite Key-এর একটি অংশের ওপর নির্ভরশীলতা | Key থেকে অন্য Attribute-এর মাধ্যমে নির্ভরশীলতা |
| Key | Composite Candidate Key প্রয়োজন | Composite Key প্রয়োজন নেই |
| Example | StudentID → StudentName | OrderID → CustomerID → Email |
| Normal Form | 2NF-এর নিয়ম ভঙ্গ করে | সাধারণ Non-Prime Attribute-এর ক্ষেত্রে 3NF-এর নিয়ম ভঙ্গ করে |
| Solution | আলাদা টেবিলে Decompose করা | আলাদা টেবিলে Decompose করা |

---

## 4. Important Concepts to Remember

### Prime Attribute

যে Attribute অন্তত একটি Candidate Key-এর অংশ, তাকে Prime Attribute বলে।

### Non-Prime Attribute

যে Attribute কোনো Candidate Key-এর অংশ নয়, তাকে Non-Prime Attribute বলে।

### Composite Candidate Key

দুই বা ততোধিক Attribute একসঙ্গে একটি Row-কে Uniquely Identify করলে এবং Key-টি Minimal হলে তাকে Composite Candidate Key বলে।

### Important Note

শুধু একাধিক Row-তে একই CustomerID বা StudentID থাকলেই Partial Dependency তৈরি হয় না।

Partial Dependency নির্ধারণ করতে Functional Dependency এবং Candidate Key দেখতে হয়।

একইভাবে, কোনো Attribute অন্য Attribute-এর সঙ্গে সম্পর্কিত হলেই Transitive Dependency হয় না। Functional Dependency এবং Attribute-এর Key Status বিবেচনা করতে হয়।

---

## 5. Quick Revision for Interview

**Q1. What is Partial Dependency?**

যখন কোনো Non-Prime Attribute একটি Composite Candidate Key-এর সম্পূর্ণ Key-এর পরিবর্তে তার একটি অংশের ওপর নির্ভরশীল হয়, তখন তাকে Partial Dependency বলে।

**Q2. What is Transitive Dependency?**

যখন কোনো Non-Prime Attribute Candidate Key-এর ওপর অন্য একটি Non-Prime Attribute-এর মাধ্যমে নির্ভরশীল হয়, তখন তাকে সাধারণত Transitive Dependency বলে।

**Q3. Which Normal Form removes Partial Dependency?**

Second Normal Form (2NF)।

**Q4. Which Normal Form removes Transitive Dependency?**

Third Normal Form (3NF), সাধারণ Non-Prime Attribute-এর ক্ষেত্রে।

**Q5. Can Partial Dependency exist with a single-column Primary Key?**

না। একটি Single-Column Candidate Key-এর proper subset নেই। তাই সেই Key-এর ওপর Partial Dependency সম্ভব নয়।

---

## 6. Easy Way to Remember

```text
1NF:
Every column should contain atomic values.

2NF:
1NF + No Partial Dependency.

3NF:
2NF + No violating Transitive Dependency
(according to the formal 3NF rules).
```

**মনে রাখবে:**

- Partial Dependency = Composite Key-এর একটি অংশের ওপর নির্ভরশীলতা।
- Transitive Dependency = Key → Non-Key → Non-Key।

Normalization করার সময় প্রথমে Candidate Key খুঁজে বের করবে, তারপর Functional Dependency নির্ধারণ করবে। তাহলেই Partial এবং Transitive Dependency চিহ্নিত করা অনেক সহজ হবে।