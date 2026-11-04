# Functional Dependency and Its Types

## 1. What is Functional Dependency?

**Functional Dependency** হলো Database-এর দুটি Attribute বা Attribute Set-এর মধ্যে এমন একটি Relationship, যেখানে একটি Attribute-এর Value ব্যবহার করে অন্য Attribute-এর Value নির্দিষ্টভাবে নির্ধারণ করা যায়।

সহজ ভাষায়:

একটি Column-এর Value জানা থাকলে যদি অন্য একটি Column-এর Value নির্দিষ্টভাবে জানা যায়, তাহলে বলা হয় দ্বিতীয় Column-টি প্রথম Column-এর ওপর Functionally Dependent।

### Example

ধরো, আমাদের একটি `Students` Table আছে:

| roll_no | name | city |
|---|---|---|
| 1 | Yash | Delhi |
| 2 | Kartik | Mumbai |
| 3 | Aditya | Delhi |
| 4 | Kartik | Pune |

এখানে `roll_no` প্রতিটি Student-এর জন্য Unique।

তাই `roll_no` ব্যবহার করে নির্দিষ্ট Student-এর Name এবং City বের করা সম্ভব।

**Functional Dependencies:**

```text
roll_no → name
roll_no → city
```

এখানে:

- `roll_no` হলো Determinant।
- `name` এবং `city` হলো Dependent Attributes।

কিন্তু `name` দিয়ে `roll_no` নির্ধারণ করা সম্ভব নয়। কারণ একই নাম একাধিক Student-এর থাকতে পারে।

একইভাবে, `city` দিয়েও `roll_no` নির্ধারণ করা সম্ভব নয়। কারণ একই City-তে একাধিক Student থাকতে পারে।

### Why is Functional Dependency Used?

- Maintain Data Integrity.
- Easy Database Maintenance.
- Efficient Data Storage.
- Reduce Data Redundancy.

---

## 2. Types of Functional Dependency

Functional Dependency প্রধানত তিন ধরনের:

1. Partial Dependency
2. Full Functional Dependency
3. Transitive Dependency

---

## 3. Partial Dependency

### What is Partial Dependency?

যখন কোনো Non-Prime Attribute একটি Composite Candidate Key-এর সম্পূর্ণ অংশের পরিবর্তে Key-এর শুধু একটি অংশের ওপর নির্ভরশীল হয়, তখন তাকে **Partial Dependency** বলে।

সহজ ভাষায়:

একটি Composite Key-এর সবগুলো Column ব্যবহার না করেই যদি শুধু Key-এর একটি অংশ দিয়ে কোনো Non-Prime Attribute-এর Value নির্ধারণ করা যায়, তাহলে সেটি Partial Dependency।

### Example

ধরো, আমাদের একটি `StudentSubjects` Table আছে:

| roll_no | sub_id | sub_name | sub_mark |
|---|---|---|---|
| 1 | 121 | Science | 80 |
| 1 | 131 | Math | 65 |
| 2 | 131 | Math | 95 |
| 2 | 141 | English | 75 |

এখানে:

- একজন Student একাধিক Subject নিতে পারে।
- একই Subject একাধিক Student নিতে পারে।

তাই শুধু `roll_no` দিয়ে নির্দিষ্ট Subject-এর তথ্য পাওয়া যাবে না।

আবার শুধু `sub_id` দিয়েও নির্দিষ্ট Student-এর Marks পাওয়া যাবে না।

সুতরাং Composite Candidate Key:

```text
(roll_no, sub_id)
```

### Functional Dependencies

```text
sub_id → sub_name

(roll_no, sub_id) → sub_mark
```

এখন লক্ষ্য করো:

`sub_name` নির্ধারণ করার জন্য `roll_no` প্রয়োজন হচ্ছে না।

শুধু `sub_id` জানলেই `sub_name` জানা যাচ্ছে।

যেমন:

```text
sub_id = 131
sub_name = Math
```

অর্থাৎ, Composite Key `(roll_no, sub_id)`-এর শুধু একটি অংশ `sub_id` দিয়ে `sub_name` নির্ধারণ করা যাচ্ছে।

এটিই Partial Dependency।

### Why is Partial Dependency a Problem?

একই Subject-এর নাম বারবার সংরক্ষণ করতে হচ্ছে।

এর ফলে:

1. **Update Anomaly:** Subject-এর নাম পরিবর্তন হলে একাধিক Row Update করতে হতে পারে।
2. **Insertion Anomaly:** Student ছাড়াই নতুন Subject-এর তথ্য সংরক্ষণ করা কঠিন হতে পারে।
3. **Deletion Anomaly:** কোনো Subject-এর শেষ Student-এর Record Delete করলে Subject-এর তথ্য হারিয়ে যেতে পারে।

### How to Remove Partial Dependency?

Partial Dependency দূর করতে Table-টিকে আলাদা Table-এ ভাগ করতে হবে।

**Students Table**

| roll_no (PK) |
|---|
| 1 |
| 2 |

**Subjects Table**

| sub_id (PK) | sub_name |
|---|---|
| 121 | Science |
| 131 | Math |
| 141 | English |

**StudentSubjects Table**

| roll_no (PK, FK) | sub_id (PK, FK) | sub_mark |
|---|---|---|
| 1 | 121 | 80 |
| 1 | 131 | 65 |
| 2 | 131 | 95 |
| 2 | 141 | 75 |

এখন Subject-এর তথ্য `Subjects` Table-এ এবং Student-এর Subject ও Marks-এর তথ্য `StudentSubjects` Table-এ রাখা হয়েছে।

এভাবে Partial Dependency দূর করা হয়েছে।

**Remember:**

```text
Partial Dependency =
Composite Key-এর একটি অংশের ওপর
Non-Prime Attribute নির্ভরশীল।
```

---

## 4. Full Functional Dependency

### What is Full Functional Dependency?

যখন কোনো Non-Prime Attribute-এর Value নির্ধারণ করার জন্য Composite Candidate Key-এর সম্পূর্ণ অংশ প্রয়োজন হয়, তখন তাকে **Full Functional Dependency** বলে।

সহজ ভাষায়:

Composite Key-এর একটি Column দিয়ে যদি কোনো Attribute-এর Value নির্দিষ্টভাবে বের করা না যায়, কিন্তু সম্পূর্ণ Composite Key ব্যবহার করলে Value বের করা যায়, তাহলে সেটি Full Functional Dependency।

### Example

ধরো, আমাদের একটি `StudentMarks` Table আছে:

| roll_no | sub_id | marks |
|---|---|---|
| 1 | 121 | 80 |
| 1 | 131 | 65 |
| 2 | 131 | 95 |
| 2 | 141 | 75 |

এখানে Composite Candidate Key:

```text
(roll_no, sub_id)
```

কারণ:

- শুধু `roll_no` দিয়ে Marks বের করা সম্ভব নয়। একজন Student একাধিক Subject নিতে পারে।
- শুধু `sub_id` দিয়েও Marks বের করা সম্ভব নয়। একই Subject একাধিক Student নিতে পারে।

তাই নির্দিষ্ট Student-এর নির্দিষ্ট Subject-এর Marks জানতে দুটি Column-ই প্রয়োজন।

### Functional Dependency

```text
(roll_no, sub_id) → marks
```

এখানে:

```text
roll_no ↛ marks

sub_id ↛ marks
```

অর্থাৎ:

- শুধু `roll_no` দিয়ে Marks নির্ধারণ করা যায় না।
- শুধু `sub_id` দিয়েও Marks নির্ধারণ করা যায় না।
- কিন্তু `(roll_no, sub_id)` একসঙ্গে ব্যবহার করলে Marks নির্ধারণ করা যায়।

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

## 5. Transitive Dependency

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

এখানে:

- A হলো Candidate Key।
- B হলো Non-Prime Attribute।
- C হলো Non-Prime Attribute।

### Example

ধরো, আমাদের একটি `Students` Table আছে:

| roll_no | name | city | zip_code |
|---|---|---|---|
| 1 | ABC | Pune | 411044 |
| 2 | JKL | Mumbai | 400001 |
| 3 | UVW | Pune | 411044 |
| 4 | XYZ | Delhi | 110001 |

এখানে:

- `roll_no` হলো Primary Key।
- `name`, `city` এবং `zip_code` হলো Non-Prime Attributes।

ধরে নেওয়া হয়েছে, প্রতিটি City-এর একটি নির্দিষ্ট Zip Code রয়েছে।

### Functional Dependencies

```text
roll_no → city

city → zip_code
```

এখন লক্ষ্য করো:

- `roll_no` দিয়ে Student-এর City জানা যাচ্ছে।
- `city` দিয়ে Zip Code জানা যাচ্ছে।
- তাই `roll_no` থেকে `zip_code`-ও নির্ধারণ করা যাচ্ছে।

Dependency Structure:

```text
roll_no → city → zip_code
```

এখানে `zip_code` সরাসরি `roll_no`-এর পরিবর্তে `city`-এর মাধ্যমে নির্ধারিত হচ্ছে।

এটিই Transitive Dependency।

### Why is Transitive Dependency a Problem?

একই City-এর Zip Code বারবার সংরক্ষণ করতে হচ্ছে।

এর ফলে:

1. **Update Anomaly:** কোনো City-এর Zip Code পরিবর্তন হলে একাধিক Row Update করতে হতে পারে।
2. **Insertion Anomaly:** Student ছাড়াই নতুন City এবং Zip Code-এর তথ্য সংরক্ষণ করা কঠিন হতে পারে।
3. **Deletion Anomaly:** কোনো City-এর শেষ Student-এর Record Delete করলে City-এর তথ্য হারিয়ে যেতে পারে।

### How to Remove Transitive Dependency?

Transitive Dependency দূর করতে Table-টিকে আলাদা Table-এ ভাগ করা যায়।

**Students Table**

| roll_no (PK) | name | city_id (FK) |
|---|---|---|
| 1 | ABC | C01 |
| 2 | JKL | C02 |
| 3 | UVW | C01 |
| 4 | XYZ | C03 |

**Cities Table**

| city_id (PK) | city | zip_code |
|---|---|---|
| C01 | Pune | 411044 |
| C02 | Mumbai | 400001 |
| C03 | Delhi | 110001 |

এখন:

- Student-এর তথ্য `Students` Table-এ থাকবে।
- City এবং Zip Code-এর তথ্য `Cities` Table-এ থাকবে।
- `city_id` Foreign Key হিসেবে দুই Table-এর মধ্যে Relationship তৈরি করবে।

এভাবে Transitive Dependency দূর করা হয়েছে।

**Remember:**

```text
Transitive Dependency =
Candidate Key → Non-Prime Attribute
→ Another Non-Prime Attribute
```

---

## 6. Partial vs Full vs Transitive Dependency

| বিষয় | Partial Dependency | Full Dependency | Transitive Dependency |
|---|---|---|---|
| Dependency | Composite Key-এর একটি অংশের ওপর | সম্পূর্ণ Composite Key-এর ওপর | অন্য Attribute-এর মাধ্যমে Key-এর ওপর |
| Composite Key | প্রয়োজন | প্রয়োজন | প্রয়োজন নেই |
| Example | `sub_id → sub_name` | `(roll_no, sub_id) → marks` | `roll_no → city → zip_code` |
| Normalization | 2NF-এর নিয়ম ভঙ্গ করে | 2NF-এর জন্য গুরুত্বপূর্ণ | সাধারণ Non-Prime Attribute-এর ক্ষেত্রে 3NF-এর নিয়ম ভঙ্গ করে |

---

## 7. Quick Revision for Interview

**Q1. What is Functional Dependency?**

একটি Attribute বা Attribute Set ব্যবহার করে অন্য Attribute-এর Value নির্দিষ্টভাবে নির্ধারণ করা গেলে তাকে Functional Dependency বলে।

**Q2. What is Partial Dependency?**

যখন কোনো Non-Prime Attribute Composite Candidate Key-এর সম্পূর্ণ Key-এর পরিবর্তে তার একটি অংশের ওপর নির্ভরশীল হয়, তখন তাকে Partial Dependency বলে।

**Q3. What is Full Functional Dependency?**

যখন কোনো Non-Prime Attribute নির্ধারণ করার জন্য Composite Candidate Key-এর সম্পূর্ণ অংশ প্রয়োজন হয়, তখন তাকে Full Functional Dependency বলে।

**Q4. What is Transitive Dependency?**

যখন কোনো Non-Prime Attribute অন্য একটি Non-Prime Attribute-এর মাধ্যমে Candidate Key-এর ওপর নির্ভরশীল হয়, তখন তাকে সাধারণত Transitive Dependency বলে।

**Q5. Which Normal Form removes Partial Dependency?**

Second Normal Form (2NF)।

**Q6. Which Normal Form removes Transitive Dependency?**

Third Normal Form (3NF), সাধারণ Non-Prime Attribute-এর ক্ষেত্রে।

---

## 8. Easy Way to Remember

```text
Functional Dependency:
A → B

Partial Dependency:
(A, B) → C
A → C

Full Dependency:
(A, B) → C
A ↛ C
B ↛ C

Transitive Dependency:
A → B
B → C
Therefore, A → C
```