# Software Engineering Interview Preparation
## Part 3: Core Computer Science Fundamentals & DSA

---

# 6. Core Computer Science Fundamentals

# A. Object-Oriented Programming (OOP)

### 1. What are the four pillars of OOP?

**English Answer:**

The four pillars of OOP are Encapsulation, Abstraction, Inheritance, and Polymorphism. They help organize code into reusable and maintainable structures. These concepts make software easier to extend and manage.

**বাংলা ব্যাখ্যা:**

OOP-এর চারটি মূল ভিত্তি হলো Encapsulation, Abstraction, Inheritance এবং Polymorphism। এগুলো code reusable, organized এবং maintainable করতে সাহায্য করে।

### 2. What is Encapsulation?

**English Answer:**

Encapsulation means bundling data and methods inside a class and controlling access to the internal state. It protects data from unauthorized modification. Access modifiers such as private and public help implement encapsulation.

**বাংলা ব্যাখ্যা:**

Encapsulation হলো class-এর মধ্যে data ও methods একসঙ্গে রাখা এবং data access নিয়ন্ত্রণ করা। এতে বাইরের code সরাসরি sensitive data পরিবর্তন করতে পারে না। Private ও Public access modifier ব্যবহার করা হয়।

### 3. What is Abstraction?

**English Answer:**

Abstraction means hiding implementation details and exposing only essential functionality. It reduces complexity for users of a class or system. Interfaces and abstract classes are common ways to implement abstraction.

**বাংলা ব্যাখ্যা:**

Abstraction হলো implementation-এর জটিলতা লুকিয়ে শুধু প্রয়োজনীয় functionality দেখানো। এতে ব্যবহারকারী ভিতরের implementation না জেনেও feature ব্যবহার করতে পারে।

### 4. What is Inheritance?

**English Answer:**

Inheritance allows one class to acquire properties and methods from another class. It supports code reuse and creates an is-a relationship. However, excessive inheritance can make code tightly coupled.

**বাংলা ব্যাখ্যা:**

Inheritance-এর মাধ্যমে একটি class অন্য class-এর properties ও methods ব্যবহার করতে পারে। এতে code reuse হয় এবং parent-child relationship তৈরি হয়। অতিরিক্ত inheritance code জটিল করতে পারে।

### 5. What is Polymorphism?

**English Answer:**

Polymorphism means one interface or method can have different behaviors depending on the object or context. Method overloading and method overriding are common examples. It improves flexibility and extensibility.

**বাংলা ব্যাখ্যা:**

Polymorphism মানে একই method বা interface বিভিন্ন পরিস্থিতিতে ভিন্নভাবে কাজ করতে পারে। Method Overloading এবং Overriding এর উদাহরণ। এটি code flexible করে।

### 6. What is the difference between Method Overloading and Overriding?

**English Answer:**

Overloading means defining multiple methods with the same name but different parameter lists. Overriding means a child class provides a new implementation of an inherited method. Overloading is generally compile-time polymorphism, while overriding supports runtime polymorphism.

**বাংলা ব্যাখ্যা:**

Overloading-এ একই নামের একাধিক method থাকে, কিন্তু parameter আলাদা হয়। Overriding-এ child class parent class-এর method-এর নতুন implementation দেয়। Overloading compile-time এবং Overriding runtime polymorphism-এর সঙ্গে সম্পর্কিত।

### 7. What is the difference between an Abstract Class and an Interface?

**English Answer:**

An abstract class can contain abstract and implemented methods, fields, and constructors. An interface defines a contract that implementing classes must follow, and modern C# interfaces can also contain default implementations. A class can implement multiple interfaces.

**বাংলা ব্যাখ্যা:**

Abstract Class-এ abstract ও normal method, field এবং constructor থাকতে পারে। Interface মূলত একটি contract নির্ধারণ করে, যা implementing class অনুসরণ করে। C#-এ একটি class একাধিক interface implement করতে পারে।

### 8. What is the difference between Composition and Inheritance?

**English Answer:**

Inheritance represents an is-a relationship, where a child class extends a parent class. Composition represents a has-a relationship, where one object contains or uses another object. Composition often provides more flexibility and reduces tight coupling.

**বাংলা ব্যাখ্যা:**

Inheritance হলো is-a relationship, যেমন Dog is an Animal। Composition হলো has-a relationship, যেমন Car has an Engine। Composition অনেক ক্ষেত্রে বেশি flexibility দেয়।

### 9. What is a Constructor?

**English Answer:**

A constructor is a special class member used to initialize an object when it is created. It can initialize fields and establish the object's initial state. In C#, constructors have the same name as the class.

**বাংলা ব্যাখ্যা:**

Constructor হলো object তৈরি হওয়ার সময় initialize করার special member। এটি object-এর initial state নির্ধারণ করে। C#-এ constructor-এর নাম class-এর নামের মতো হয়।

### 10. What is the difference between Compile-time and Runtime Polymorphism?

**English Answer:**

Compile-time polymorphism is resolved by the compiler, commonly through method overloading. Runtime polymorphism is resolved during execution, commonly through method overriding and virtual methods. Runtime polymorphism supports dynamic behavior.

**বাংলা ব্যাখ্যা:**

Compile-time polymorphism compiler-এর সময় resolve হয়, যেমন Method Overloading। Runtime polymorphism program চলার সময় resolve হয়, যেমন Method Overriding। এটি dynamic behavior support করে।

---

# B. Database Management System (DBMS)

### 1. What is DBMS?

**English Answer:**

DBMS stands for Database Management System. It is software used to store, organize, retrieve, and manage data. It provides mechanisms for security, consistency, and controlled access to information.

**বাংলা ব্যাখ্যা:**

DBMS হলো Database Management System। এটি data store, organize, retrieve এবং manage করার software। Data security ও consistency বজায় রাখতে সাহায্য করে।

### 2. What is the difference between SQL and NoSQL?

**English Answer:**

SQL databases store data in relational tables and generally use structured schemas. NoSQL databases support models such as documents, key-value pairs, and graphs. The choice depends on data relationships and application requirements.

**বাংলা ব্যাখ্যা:**

SQL database-এ relational table ব্যবহার করা হয়। NoSQL-এ document, key-value এবং graph-এর মতো data model থাকে। Application-এর data structure অনুযায়ী database নির্বাচন করতে হয়।

### 3. What are Primary Key and Foreign Key?

**English Answer:**

A Primary Key uniquely identifies each row in a table and cannot contain duplicate or NULL values. A Foreign Key references a key in another table to establish a relationship. It helps maintain referential integrity.

**বাংলা ব্যাখ্যা:**

Primary Key প্রতিটি row-কে uniquely identify করে। Foreign Key অন্য table-এর key reference করে relationship তৈরি করে। এতে database-এর referential integrity বজায় থাকে।

### 4. What is Normalization?

**English Answer:**

Normalization is the process of organizing database tables to reduce unnecessary data duplication. It helps prevent insertion, update, and deletion anomalies. Common normal forms include 1NF, 2NF, and 3NF.

**বাংলা ব্যাখ্যা:**

Normalization হলো database table এমনভাবে organize করা যাতে unnecessary data duplication কমে। এতে Insert, Update এবং Delete anomaly কমানো যায়।

### 5. Explain 1NF, 2NF, and 3NF.

**English Answer:**

1NF requires atomic values and no repeating groups. 2NF requires 1NF and removes partial dependency on a composite candidate key. 3NF requires 2NF and removes transitive dependencies of non-key attributes.

**বাংলা ব্যাখ্যা:**

1NF-এ প্রতিটি cell-এ atomic value থাকতে হবে। 2NF-এ partial dependency দূর করতে হয়। 3NF-এ non-key attribute-এর transitive dependency দূর করতে হয়।

### 6. What is Functional Dependency?

**English Answer:**

Functional Dependency describes a relationship where one attribute or set of attributes determines another attribute. It is written as X → Y. It is an important concept in database normalization.

**বাংলা ব্যাখ্যা:**

Functional Dependency হলো এমন relationship যেখানে একটি attribute অন্য attribute-এর value নির্ধারণ করে। যেমন StudentID → StudentName। Normalization বুঝতে এটি গুরুত্বপূর্ণ।

### 7. What is Indexing?

**English Answer:**

Indexing is a database technique used to speed up data retrieval. An index helps the database locate records without scanning every row. However, indexes require additional storage and can slow down write operations.

**বাংলা ব্যাখ্যা:**

Indexing database-এ data দ্রুত খুঁজে বের করতে সাহায্য করে। এতে সব row scan না করেও record পাওয়া যায়। তবে index storage নেয় এবং Insert, Update ও Delete operation কিছুটা ধীর করতে পারে।

### 8. What are the different types of JOIN?

**English Answer:**

Common SQL JOIN types include INNER JOIN, LEFT JOIN, RIGHT JOIN, and FULL OUTER JOIN. INNER JOIN returns matching records, while LEFT JOIN returns all records from the left table and matching records from the right. Other joins include CROSS JOIN and SELF JOIN.

**বাংলা ব্যাখ্যা:**

প্রধান JOIN হলো INNER, LEFT, RIGHT এবং FULL OUTER JOIN। INNER JOIN শুধু matching record দেয়। LEFT JOIN বাম table-এর সব record এবং ডান table-এর matching record দেয়।

### 9. What is the difference between DELETE, DROP, and TRUNCATE?

**English Answer:**

DELETE removes selected rows and supports a WHERE condition. TRUNCATE removes all rows from a table, generally without filtering individual rows. DROP removes the table structure itself; transaction and rollback behavior depends on the database system.

**বাংলা ব্যাখ্যা:**

DELETE দিয়ে নির্দিষ্ট row মুছে ফেলা যায়। TRUNCATE সাধারণত table-এর সব row মুছে ফেলে। DROP সম্পূর্ণ table structure-সহ মুছে দেয়। Rollback-এর behavior database অনুযায়ী ভিন্ন হতে পারে।

### 10. What are ACID properties?

**English Answer:**

ACID stands for Atomicity, Consistency, Isolation, and Durability. Atomicity means all-or-nothing execution, Consistency preserves rules, Isolation controls concurrent transactions, and Durability ensures committed data persists.

**বাংলা ব্যাখ্যা:**

ACID-এর চারটি property হলো Atomicity, Consistency, Isolation এবং Durability। এগুলো transaction-কে reliable রাখে এবং database-এর consistency নিশ্চিত করে।

### 11. What is a Database Transaction?

**English Answer:**

A transaction is a group of database operations treated as one logical unit. Either all operations succeed or the transaction is rolled back when an error occurs. Transactions help maintain data consistency.

**বাংলা ব্যাখ্যা:**

Transaction হলো একাধিক database operation-এর একটি logical unit। সব operation সফল হলে commit হয়, আর সমস্যা হলে rollback করা যায়। এতে database consistency বজায় থাকে।

### 12. What is the difference between SQL JOIN and UNION?

**English Answer:**

JOIN combines columns from related tables based on a relationship or join condition. UNION combines rows from multiple compatible SELECT results. UNION removes duplicates by default, while UNION ALL keeps duplicates.

**বাংলা ব্যাখ্যা:**

JOIN relationship অনুযায়ী একাধিক table-এর column একসঙ্গে দেখায়। UNION একাধিক SELECT query-এর row একত্র করে। UNION duplicate বাদ দেয়, আর UNION ALL duplicate রাখে।

---

# C. Operating System

### 1. What is an Operating System?

**English Answer:**

An Operating System is system software that manages computer hardware and software resources. It provides services for applications and users. Examples include Windows, Linux, macOS, and Android.

**বাংলা ব্যাখ্যা:**

Operating System হলো system software, যা computer-এর hardware ও software resources manage করে। এটি user এবং application-এর মধ্যে interface হিসেবে কাজ করে।

### 2. What is a Process?

**English Answer:**

A process is a program that is currently executing. It has its own address space, resources, and execution state. The operating system manages process creation, scheduling, and termination.

**বাংলা ব্যাখ্যা:**

Process হলো চলমান একটি program। এর নিজস্ব memory address space, resource এবং execution state থাকে। Operating System process manage করে।

### 3. What is a Thread?

**English Answer:**

A thread is the smallest unit of execution scheduled within a process. Threads in the same process share memory and resources but have their own stack and execution state. They allow multiple tasks to run concurrently.

**বাংলা ব্যাখ্যা:**

Thread হলো process-এর মধ্যে execution-এর একটি ছোট unit। একই process-এর thread-গুলো memory share করে, কিন্তু প্রত্যেকের নিজস্ব stack ও execution state থাকে।

### 4. What is the difference between Process and Thread?

**English Answer:**

A process has its own address space and is more isolated from other processes. Threads within a process share memory and resources. Creating and switching threads is generally less expensive than doing the same with processes.

**বাংলা ব্যাখ্যা:**

Process-এর নিজস্ব memory space থাকে। একই process-এর Thread-গুলো memory share করে। সাধারণত thread তৈরি ও switch করা process-এর তুলনায় কম ব্যয়বহুল।

### 5. What is Multithreading?

**English Answer:**

Multithreading means executing multiple threads within a single process. It can improve responsiveness and allow tasks to overlap. Proper synchronization is necessary when threads access shared data.

**বাংলা ব্যাখ্যা:**

Multithreading হলো একটি process-এর মধ্যে একাধিক thread চালানো। এতে application responsive হতে পারে। Shared data access করলে synchronization প্রয়োজন হয়।

### 6. What is Concurrency?

**English Answer:**

Concurrency means managing multiple tasks during overlapping periods of time. Tasks may make progress by taking turns, even on a single CPU core. It improves resource utilization and responsiveness.

**বাংলা ব্যাখ্যা:**

Concurrency হলো একাধিক task-এর কাজ overlapping সময়ের মধ্যে পরিচালনা করা। Single CPU core-এও task পালাক্রমে চালিয়ে concurrency তৈরি করা যায়।

### 7. What is Parallelism?

**English Answer:**

Parallelism means executing multiple tasks at the same time using multiple processing resources. It is useful for workloads that can be divided into independent parts. Concurrency does not always require parallel execution.

**বাংলা ব্যাখ্যা:**

Parallelism হলো একাধিক processing resource ব্যবহার করে একই সময়ে একাধিক task execute করা। এটি independent কাজগুলো দ্রুত সম্পন্ন করতে সাহায্য করে।

### 8. What is Deadlock?

**English Answer:**

Deadlock is a situation where two or more processes wait indefinitely for resources held by each other. As a result, none of them can continue execution. Proper resource management helps prevent deadlocks.

**বাংলা ব্যাখ্যা:**

Deadlock হলো এমন অবস্থা যেখানে একাধিক process একে অপরের দখলে থাকা resource-এর জন্য অপেক্ষা করে। ফলে কোনো process-ই সামনে এগোতে পারে না।

### 9. What are the four necessary conditions for Deadlock?

**English Answer:**

The four conditions are Mutual Exclusion, Hold and Wait, No Preemption, and Circular Wait. All four must hold simultaneously for a deadlock to occur. Breaking at least one condition can prevent deadlock.

**বাংলা ব্যাখ্যা:**

Deadlock-এর চারটি শর্ত হলো Mutual Exclusion, Hold and Wait, No Preemption এবং Circular Wait। চারটি শর্ত একসঙ্গে থাকলে deadlock হতে পারে।

### 10. What is Context Switching?

**English Answer:**

Context Switching is the process of saving the state of one running task and restoring the state of another. It allows the CPU to switch between processes or threads. Context switching introduces some overhead.

**বাংলা ব্যাখ্যা:**

Context Switching হলো একটি process বা thread-এর state save করে অন্যটির state load করা। এর মাধ্যমে CPU বিভিন্ন task-এর মধ্যে switch করতে পারে। এতে কিছু processing overhead হয়।

---

# D. Computer Networking

### 1. What is the OSI Model?

**English Answer:**

The OSI Model is a conceptual framework that describes network communication in seven layers. Each layer has specific responsibilities. It helps understand and troubleshoot networking problems.

**বাংলা ব্যাখ্যা:**

OSI Model হলো network communication বোঝার একটি সাত স্তরের framework। প্রতিটি layer-এর আলাদা দায়িত্ব রয়েছে। Network problem বুঝতে এটি সাহায্য করে।

### 2. Explain the seven layers of the OSI Model.

**English Answer:**

The seven layers are Physical, Data Link, Network, Transport, Session, Presentation, and Application. They handle physical transmission, framing, routing, delivery, session management, data representation, and application-level communication.

**বাংলা ব্যাখ্যা:**

সাতটি layer হলো Physical, Data Link, Network, Transport, Session, Presentation এবং Application। এগুলো physical transmission থেকে শুরু করে application-level communication পর্যন্ত বিভিন্ন কাজ করে।

### 3. What is TCP and UDP?

**English Answer:**

TCP is a connection-oriented transport protocol that provides reliable, ordered data delivery. UDP is connectionless and does not guarantee delivery or ordering. TCP is useful for reliable transfers, while UDP is useful for latency-sensitive communication.

**বাংলা ব্যাখ্যা:**

TCP reliable এবং ordered data delivery নিশ্চিত করে। UDP connectionless এবং delivery guarantee দেয় না। File transfer-এর জন্য TCP এবং latency-sensitive communication-এ UDP উপযোগী হতে পারে।

### 4. What is the difference between HTTP and HTTPS?

**English Answer:**

HTTP is a protocol used for communication between clients and servers. HTTPS is HTTP secured with TLS encryption. HTTPS protects data confidentiality and integrity during transmission and helps authenticate the server.

**বাংলা ব্যাখ্যা:**

HTTP হলো client ও server-এর মধ্যে communication protocol। HTTPS হলো TLS encryption-সহ HTTP। এটি data transmission নিরাপদ রাখতে সাহায্য করে।

### 5. What is DNS?

**English Answer:**

DNS stands for Domain Name System. It translates human-readable domain names into IP addresses. This allows users to access websites using names instead of remembering IP addresses.

**বাংলা ব্যাখ্যা:**

DNS-এর পূর্ণরূপ Domain Name System। এটি domain name-কে IP address-এ convert করে। ফলে IP মনে না রেখেও website access করা যায়।

### 6. What happens when you enter a URL into a browser?

**English Answer:**

The browser resolves the domain through DNS and establishes a connection with the server. For HTTPS, it performs a TLS handshake. It then sends an HTTP request, receives the response, and renders the page.

**বাংলা ব্যাখ্যা:**

Browser প্রথমে DNS-এর মাধ্যমে domain-এর IP address খুঁজে বের করে। HTTPS হলে TLS handshake করে। এরপর HTTP request পাঠায়, response গ্রহণ করে এবং webpage render করে।

### 7. What is an IP Address?

**English Answer:**

An IP Address is a logical address used to identify a device or network interface on an IP network. It helps route data packets to the correct destination. IPv4 and IPv6 are the two main versions.

**বাংলা ব্যাখ্যা:**

IP Address হলো network-এ device বা interface শনাক্ত করার logical address। এর মাধ্যমে data packet সঠিক destination-এ পাঠানো হয়।

### 8. What is the difference between IPv4 and IPv6?

**English Answer:**

IPv4 uses 32-bit addresses, while IPv6 uses 128-bit addresses. IPv6 provides a much larger address space and simplifies some aspects of network configuration. Both are used for identifying devices on IP networks.

**বাংলা ব্যাখ্যা:**

IPv4 হলো 32-bit address এবং IPv6 হলো 128-bit address। IPv6-এ অনেক বেশি address তৈরি করা সম্ভব। তাই IPv4-এর address shortage সমস্যা কমাতে IPv6 তৈরি করা হয়েছে।

### 9. What is REST API?

**English Answer:**

REST stands for Representational State Transfer. It is an architectural style for designing network-based APIs around resources. REST APIs commonly use HTTP methods and stateless communication.

**বাংলা ব্যাখ্যা:**

REST হলো API design করার একটি architectural style। এখানে resource-based endpoint এবং HTTP method ব্যবহার করা হয়। REST API সাধারণত stateless communication অনুসরণ করে।

### 10. What are HTTP methods?

**English Answer:**

GET retrieves data, POST creates resources or triggers operations, PUT replaces a resource, PATCH partially updates a resource, and DELETE removes a resource. Each method communicates the intended operation to the server.

**বাংলা ব্যাখ্যা:**

GET data আনে, POST নতুন resource তৈরি করে, PUT সম্পূর্ণ resource replace করে, PATCH আংশিক update করে এবং DELETE resource মুছে ফেলে।

### 11. Explain HTTP status codes: 200, 201, 400, 401, 403, 404, 500.

**English Answer:**

200 means OK, and 201 means Created. 400 indicates a Bad Request, 401 means authentication is required or invalid, 403 means access is forbidden, 404 means the resource was not found, and 500 indicates an internal server error.

**বাংলা ব্যাখ্যা:**

200 মানে request সফল, 201 মানে resource তৈরি হয়েছে। 400 হলো ভুল request, 401 authentication সমস্যা, 403 permission নেই, 404 resource পাওয়া যায়নি এবং 500 server-এর internal error।

### 12. What is the difference between PUT and PATCH?

**English Answer:**

PUT is generally used to replace the complete representation of a resource. PATCH is used to apply partial modifications. Both are intended to be idempotent in properly designed APIs, although PATCH semantics depend on the patch operation.

**বাংলা ব্যাখ্যা:**

PUT দিয়ে সাধারণত একটি resource সম্পূর্ণ replace করা হয়। PATCH দিয়ে resource-এর নির্দিষ্ট অংশ update করা হয়। সঠিকভাবে design করলে দুটোই idempotent হতে পারে।

---

# 7. Data Structures & Algorithms

## A. Array

### 1. What is an Array?

**English Answer:**

An Array is a data structure that stores elements in an indexed sequence. It provides constant-time access by index in typical implementations. Inserting or deleting elements in the middle may require shifting elements.

**বাংলা ব্যাখ্যা:**

Array হলো indexed data structure, যেখানে ধারাবাহিকভাবে element রাখা হয়। Index দিয়ে element access সাধারণত O(1)। তবে মাঝখানে insert বা delete করতে element shift করতে হতে পারে।

### 2. How do you find the second largest element in an array?

**English Answer:**

I can traverse the array once while maintaining the largest and second-largest distinct values. Whenever I find a new largest value, the previous largest becomes the second largest. This approach takes O(n) time and O(1) extra space.

**বাংলা ব্যাখ্যা:**

একবার array traverse করে largest ও second-largest value track করব। নতুন largest পেলে আগের largest-কে second largest করব। Time complexity O(n) এবং extra space O(1)।

---

## B. String

### 3. What is a String?

**English Answer:**

A String is a sequence of characters used to represent text. Many programming languages treat strings as immutable objects. Common string operations include searching, concatenation, comparison, and substring extraction.

**বাংলা ব্যাখ্যা:**

String হলো character-এর একটি sequence, যা text represent করে। অনেক language-এ string immutable। Search, concatenate, compare এবং substring operation সাধারণ কাজ।

### 4. How do you check whether a string is a palindrome?

**English Answer:**

A palindrome reads the same forward and backward. I can use two pointers, one at the beginning and one at the end, and compare characters while moving inward. This takes O(n) time and O(1) extra space.

**বাংলা ব্যাখ্যা:**

Palindrome হলো এমন string যা সামনে ও পেছন থেকে একইভাবে পড়া যায়। Two Pointer ব্যবহার করে প্রথম ও শেষ character compare করব। Time complexity O(n) এবং space O(1)।

---

## C. HashMap

### 5. What is a HashMap?

**English Answer:**

A HashMap stores data as key-value pairs. It uses a hash function to locate values efficiently. Average lookup, insertion, and deletion time is O(1), although worst-case behavior can be O(n).

**বাংলা ব্যাখ্যা:**

HashMap key-value pair আকারে data সংরক্ষণ করে। Hash function ব্যবহার করে value দ্রুত খুঁজে বের করে। Average lookup, insert ও delete complexity O(1)।

### 6. How do you find the frequency of elements?

**English Answer:**

I use a HashMap where each element is a key and its frequency is the value. I traverse the array and increment the count for each element. The average time complexity is O(n).

**বাংলা ব্যাখ্যা:**

একটি HashMap ব্যবহার করব, যেখানে element হবে key এবং frequency হবে value। Array traverse করে প্রতিটি element-এর count বাড়াব। Average time complexity O(n)।

---

## D. Linked List

### 7. What is a Linked List?

**English Answer:**

A Linked List is a linear data structure made of nodes. Each node stores data and a reference to the next node, while a doubly linked list also stores a previous reference. Insertion and deletion can be efficient when the target node is known.

**বাংলা ব্যাখ্যা:**

Linked List হলো node দিয়ে তৈরি linear data structure। প্রতিটি node-এ data ও next node-এর reference থাকে। Doubly Linked List-এ previous reference-ও থাকে।

### 8. How do you reverse a Linked List?

**English Answer:**

I use three pointers: previous, current, and next. I reverse each node's next reference while traversing the list. This takes O(n) time and O(1) extra space.

**বাংলা ব্যাখ্যা:**

Previous, Current এবং Next নামে তিনটি pointer ব্যবহার করব। Traverse করার সময় প্রতিটি node-এর next reference উল্টো করে দেব। Time complexity O(n) এবং space O(1)।

---

## E. Stack

### 9. What is a Stack?

**English Answer:**

A Stack is a linear data structure that follows Last In, First Out (LIFO). The main operations are Push, Pop, and Peek. It is commonly used in function calls, undo operations, and expression evaluation.

**বাংলা ব্যাখ্যা:**

Stack হলো LIFO data structure, অর্থাৎ সর্বশেষে ঢোকা element প্রথমে বের হয়। Push, Pop ও Peek এর প্রধান operation। Function call এবং expression evaluation-এ ব্যবহার হয়।

### 10. How do you check valid parentheses?

**English Answer:**

I use a Stack to store opening brackets. When a closing bracket appears, I check whether it matches the most recent opening bracket. The string is valid if all brackets match and the stack is empty at the end.

**বাংলা ব্যাখ্যা:**

Opening bracket Stack-এ রাখব। Closing bracket এলে Stack-এর top-এর সঙ্গে মিলিয়ে দেখব। সব bracket সঠিকভাবে match করলে এবং শেষে Stack empty থাকলে string valid।

---

## F. Queue

### 11. What is a Queue?

**English Answer:**

A Queue is a linear data structure that follows First In, First Out (FIFO). Elements are inserted at the rear and removed from the front. It is used in scheduling, buffering, and BFS.

**বাংলা ব্যাখ্যা:**

Queue হলো FIFO data structure, অর্থাৎ প্রথমে ঢোকা element প্রথমে বের হয়। Rear-এ insert এবং Front থেকে remove করা হয়। BFS ও scheduling-এ ব্যবহার হয়।

### 12. How do you implement a Queue using two Stacks?

**English Answer:**

I use two stacks: an input stack and an output stack. Enqueue pushes elements into the input stack. For dequeue, I transfer elements to the output stack when it is empty, then pop from it.

**বাংলা ব্যাখ্যা:**

দুটি Stack ব্যবহার করব: Input Stack ও Output Stack। Enqueue করলে Input Stack-এ push করব। Dequeue-এর সময় Output Stack empty হলে Input থেকে সব element transfer করে pop করব।

---

## G. Binary Search

### 13. What is Binary Search?

**English Answer:**

Binary Search is an efficient searching algorithm that works on sorted data. It repeatedly divides the search range into two halves. Its time complexity is O(log n).

**বাংলা ব্যাখ্যা:**

Binary Search sorted array-তে কাজ করে। প্রতিবার search range দুই ভাগে ভাগ করে প্রয়োজনীয় অংশে search চালানো হয়। Time complexity O(log n)।

### 14. How do you search in a sorted array using Binary Search?

**English Answer:**

I maintain left and right boundaries and calculate the middle index. If the middle element matches the target, I return its index. Otherwise, I continue searching in the appropriate half.

**বাংলা ব্যাখ্যা:**

Left ও Right boundary রাখব এবং Middle index বের করব। Middle element target-এর সমান হলে index return করব। না হলে প্রয়োজনীয় অর্ধেকে search চালাব।

---

## H. Sorting

### 15. What is Merge Sort?

**English Answer:**

Merge Sort is a divide-and-conquer sorting algorithm. It divides the array into smaller parts, recursively sorts them, and merges the sorted parts. Its time complexity is O(n log n).

**বাংলা ব্যাখ্যা:**

Merge Sort হলো Divide and Conquer algorithm। Array-কে ছোট অংশে ভাগ করে sort করা হয় এবং পরে merge করা হয়। Time complexity O(n log n)।

### 16. What is Quick Sort?

**English Answer:**

Quick Sort is a divide-and-conquer sorting algorithm based on partitioning around a pivot. It places smaller elements on one side and larger elements on the other. Its average time complexity is O(n log n), while worst-case complexity is O(n²).

**বাংলা ব্যাখ্যা:**

Quick Sort একটি pivot নির্বাচন করে array partition করে। Pivot-এর ছোট element এক পাশে এবং বড় element অন্য পাশে রাখা হয়। Average complexity O(n log n), worst case O(n²)।

### 17. What is the difference between Merge Sort and Quick Sort?

**English Answer:**

Merge Sort guarantees O(n log n) time and generally requires O(n) auxiliary space for arrays. Quick Sort has O(n log n) average time, O(n²) worst-case time, and is often implemented in-place. Their practical performance depends on the implementation and data.

**বাংলা ব্যাখ্যা:**

Merge Sort-এর time complexity সব ক্ষেত্রেই O(n log n), কিন্তু অতিরিক্ত memory লাগে। Quick Sort average-এ O(n log n), তবে worst case O(n²)। Quick Sort সাধারণত in-place করা যায়।

---

## I. Recursion

### 18. What is Recursion?

**English Answer:**

Recursion is a technique where a function calls itself to solve smaller versions of a problem. Every recursive solution needs a base case to stop further calls. Without a proper base case, it may cause a stack overflow.

**বাংলা ব্যাখ্যা:**

Recursion হলো একটি function-এর নিজের মধ্যেই নিজেকে call করা। Problem-কে ছোট অংশে সমাধান করা হয়। Recursion বন্ধ করার জন্য Base Case প্রয়োজন।

### 19. How do you calculate Factorial using Recursion?

**English Answer:**

Factorial of n is defined as n multiplied by factorial of n minus one. The base case is 0! = 1. The time complexity is O(n), with O(n) call stack space.

**বাংলা ব্যাখ্যা:**

Factorial(n) = n × Factorial(n-1)। Base Case হলো 0! = 1। Time complexity O(n) এবং recursive call-এর জন্য O(n) stack space লাগে।

### 20. How do you calculate Fibonacci using Recursion?

**English Answer:**

Each Fibonacci number is the sum of the previous two numbers. The base cases are F(0) = 0 and F(1) = 1. The simple recursive solution takes exponential time, while memoization reduces it to O(n).

**বাংলা ব্যাখ্যা:**

Fibonacci sequence-এ প্রতিটি সংখ্যা আগের দুটি সংখ্যার যোগফল। Base Case হলো F(0) = 0 এবং F(1) = 1। সাধারণ recursion exponential time নেয়, কিন্তু memoization ব্যবহার করলে O(n) করা যায়।

---

## J. Tree

### 21. What is a Binary Tree?

**English Answer:**

A Binary Tree is a hierarchical data structure in which each node has at most two children: left and right. It is used in searching, hierarchical representation, and expression evaluation. Different binary tree types have different properties.

**বাংলা ব্যাখ্যা:**

Binary Tree হলো hierarchical data structure, যেখানে প্রতিটি node-এর সর্বোচ্চ দুটি child থাকতে পারে: Left ও Right। Searching ও hierarchical data representation-এ ব্যবহার হয়।

### 22. What are Binary Tree Traversals?

**English Answer:**

The main depth-first traversals are Preorder, Inorder, and Postorder. Preorder visits Root, Left, Right; Inorder visits Left, Root, Right; and Postorder visits Left, Right, Root. Level Order uses BFS.

**বাংলা ব্যাখ্যা:**

Binary Tree-এর প্রধান traversal হলো Preorder, Inorder ও Postorder। Preorder: Root-Left-Right, Inorder: Left-Root-Right এবং Postorder: Left-Right-Root। Level Order-এ BFS ব্যবহার হয়।

---

## K. Graph

### 23. What is a Graph?

**English Answer:**

A Graph is a non-linear data structure consisting of vertices and edges. It can be directed or undirected, weighted or unweighted. It is used to represent networks, relationships, and connections.

**বাংলা ব্যাখ্যা:**

Graph হলো Vertex ও Edge দিয়ে তৈরি non-linear data structure। এটি Directed বা Undirected এবং Weighted বা Unweighted হতে পারে। Network ও relationship বোঝাতে ব্যবহার হয়।

### 24. What is BFS?

**English Answer:**

Breadth-First Search explores a graph level by level. It uses a Queue to process neighboring vertices. In an unweighted graph, BFS can find the shortest path in terms of number of edges.

**বাংলা ব্যাখ্যা:**

BFS graph-এর node level by level visit করে। এখানে Queue ব্যবহার করা হয়। Unweighted graph-এ minimum number of edges-এর shortest path বের করতে পারে।

### 25. What is DFS?

**English Answer:**

Depth-First Search explores a graph by going as deep as possible before backtracking. It can be implemented using recursion or an explicit Stack. It is useful for connectivity, cycle detection, and graph traversal.

**বাংলা ব্যাখ্যা:**

DFS একটি path ধরে যতদূর সম্ভব গভীরে যায়, এরপর backtrack করে। Recursion বা Stack দিয়ে implement করা যায়। Connectivity ও cycle detection-এ ব্যবহার হয়।

---

## L. Dynamic Programming

### 26. What is Dynamic Programming?

**English Answer:**

Dynamic Programming solves problems by breaking them into overlapping subproblems and storing their results. It avoids repeated calculations. Common approaches include Memoization and Tabulation.

**বাংলা ব্যাখ্যা:**

Dynamic Programming হলো overlapping subproblem-এর result সংরক্ষণ করে repeated calculation কমানোর technique। Memoization ও Tabulation এর দুটি প্রধান পদ্ধতি।

### 27. How do you solve the Climbing Stairs problem?

**English Answer:**

If a person can climb one or two steps at a time, the number of ways to reach step n is dp[n] = dp[n-1] + dp[n-2]. The base cases are defined for the first steps. The time complexity is O(n).

**বাংলা ব্যাখ্যা:**

একবারে ১ বা ২ ধাপ উঠতে পারলে n ধাপে ওঠার উপায় হলো আগের দুটি ধাপের উপায়ের যোগফল। অর্থাৎ dp[n] = dp[n-1] + dp[n-2]। Time complexity O(n)।

### 28. What is the Knapsack Problem?

**English Answer:**

The 0/1 Knapsack Problem involves selecting items with given weights and values without exceeding a capacity. Each item can be selected at most once. Dynamic Programming helps maximize total value within the capacity.

**বাংলা ব্যাখ্যা:**

Knapsack problem-এ নির্দিষ্ট weight ও value-সহ item থেকে capacity অতিক্রম না করে সর্বোচ্চ value নির্বাচন করতে হয়। 0/1 Knapsack-এ প্রতিটি item সর্বোচ্চ একবার নেওয়া যায়।

---

## M. Complexity Questions

### 1. What is Time Complexity?

**English Answer:**

Time Complexity describes how an algorithm's running time grows as the input size increases. It helps compare algorithm efficiency. It is commonly expressed using Big O notation.

**বাংলা ব্যাখ্যা:**

Time Complexity বোঝায় input size বাড়লে algorithm-এর execution time কীভাবে বাড়ে। Algorithm-এর efficiency তুলনা করতে এটি ব্যবহার করা হয়।

### 2. What is Space Complexity?

**English Answer:**

Space Complexity describes how much memory an algorithm requires as input size grows. It includes auxiliary memory used by the algorithm. Recursive calls can also consume stack space.

**বাংলা ব্যাখ্যা:**

Space Complexity বোঝায় input size বাড়ার সঙ্গে algorithm কত memory ব্যবহার করে। Extra data structure এবং recursive call-এর stack memory এতে অন্তর্ভুক্ত হতে পারে।

### 3. What is Big O Notation?

**English Answer:**

Big O notation describes an asymptotic upper bound on an algorithm's growth rate. It focuses on how performance scales with input size rather than exact execution time. It is commonly used to express worst-case complexity.

**বাংলা ব্যাখ্যা:**

Big O notation input size বাড়লে algorithm-এর growth rate বোঝায়। এটি exact execution time নয়, বরং বড় input-এ algorithm-এর performance কেমন হবে তা প্রকাশ করে।

### 4. What is the difference between O(1), O(log n), O(n), O(n log n), and O(n²)?

**English Answer:**

O(1) is constant time, O(log n) grows logarithmically, and O(n) grows linearly. O(n log n) is common in efficient sorting algorithms, while O(n²) often appears in nested loops over the same input.

**বাংলা ব্যাখ্যা:**

O(1) constant, O(log n) logarithmic এবং O(n) linear complexity। O(n log n) efficient sorting-এ দেখা যায়, আর O(n²) সাধারণত nested loop-এ দেখা যায়।

### 5. What is the time complexity of Binary Search?

**English Answer:**

Binary Search has O(log n) time complexity because it halves the search space in every iteration. Its iterative implementation uses O(1) extra space. The input must be sorted.

**বাংলা ব্যাখ্যা:**

Binary Search-এর complexity O(log n), কারণ প্রতিবার search space অর্ধেক হয়ে যায়। Iterative implementation-এ extra space O(1)। Input sorted হতে হবে।

### 6. What is the time complexity of Merge Sort?

**English Answer:**

Merge Sort has O(n log n) time complexity in the best, average, and worst cases. It repeatedly divides the input and merges sorted parts. Array implementations generally require O(n) auxiliary space.

**বাংলা ব্যাখ্যা:**

Merge Sort-এর best, average ও worst case complexity O(n log n)। এটি array ভাগ করে sort করে আবার merge করে। সাধারণ array implementation-এ O(n) extra space লাগে।

### 7. How do you optimize a solution from O(n²) to O(n log n)?

**English Answer:**

First, I identify the repeated operations causing the quadratic complexity. Then I consider sorting, binary search, efficient data structures, or divide-and-conquer techniques. The best optimization depends on the problem's constraints.

**বাংলা ব্যাখ্যা:**

প্রথমে O(n²) complexity তৈরি করছে এমন repeated operation খুঁজে বের করব। এরপর Sorting, Binary Search, HashMap বা Divide and Conquer ব্যবহার করা যায় কি না দেখব। Problem-এর constraints অনুযায়ী optimization নির্বাচন করতে হবে।