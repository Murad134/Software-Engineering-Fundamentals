# Software Engineering Viva & Interview Preparation

## Advanced Topics: OOP & Data Structures and Algorithms (DSA)

This section covers important Object-Oriented Programming (OOP) concepts and Data Structures & Algorithms (DSA) questions for Entry-Level Software Engineer and Junior Developer interviews.

Each question includes:
- **English Answer:** Interview-friendly explanation.
- **বাংলা ব্যাখ্যা:** সহজভাবে concept বোঝার জন্য।
- **Examples:** Where necessary, practical examples and quick memory tips.

---

# Table of Contents

- [13. Object-Oriented Programming (OOP)](#13-object-oriented-programming-oop)
- [14. Data Structures & Algorithms (DSA)](#14-data-structures--algorithms-dsa)
- [Top Priority OOP Questions](#top-priority-oop-questions)
- [Top Priority DSA Questions](#top-priority-dsa-questions)
- [Preparation Strategy](#preparation-strategy)

---

# 13. Object-Oriented Programming (OOP)

<details>
<summary><strong>Basic OOP Concepts</strong></summary>

### 51. What is OOP?

**English:**

OOP stands for Object-Oriented Programming. It is a programming paradigm where we organize software using **classes and objects** that contain data and behavior.

**বাংলা:**

OOP হলো এমন একটি programming approach যেখানে **class ও object** ব্যবহার করে data এবং behavior organize করা হয়।

### 52. Why do we use OOP?

**English:**

We use OOP to make software more **modular, reusable, maintainable, and scalable**. It also helps us model real-world entities in code.

**বাংলা:**

OOP ব্যবহার করলে code **reusable, maintainable এবং organized** হয় এবং বড় project manage করা সহজ হয়।

### 53. What are the four pillars of OOP?

**English:**

The four pillars are **Encapsulation, Inheritance, Polymorphism, and Abstraction**.

**বাংলা:**

OOP-এর চারটি মূল pillar হলো **Encapsulation, Inheritance, Polymorphism এবং Abstraction**.

</details>

<details>
<summary><strong>Four Pillars of OOP</strong></summary>

### 54. Explain Encapsulation.

**English:**

Encapsulation means **bundling data and methods together** inside a class and controlling access to that data. It helps protect the internal state of an object.

**বাংলা:**

Encapsulation হলো data এবং related methods-কে একসাথে রাখা এবং data-তে direct access control করা।

**Example:** `private` variable + `public` getter/setter.

### 55. Explain Inheritance.

**English:**

Inheritance allows one class to **inherit properties and methods from another class**. It promotes code reuse and represents an **is-a relationship**.

**বাংলা:**

একটি child class যখন parent class-এর properties এবং methods পায়, সেটাকে inheritance বলে।

**Example:** `Dog` inherits from `Animal`.

### 56. Explain Polymorphism.

**English:**

Polymorphism means **one interface or method can have multiple forms**. The same method name can behave differently depending on the object.

**বাংলা:**

Polymorphism মানে একই method/interface বিভিন্ন object-এর জন্য **ভিন্নভাবে কাজ করতে পারে**।

**Example:** Method overriding.

### 57. Explain Abstraction.

**English:**

Abstraction means **hiding implementation details and showing only the essential features** to the user.

**বাংলা:**

Abstraction-এ complex implementation details hide করে user-কে শুধু প্রয়োজনীয় functionality দেখানো হয়।

**Example:** We use a car's steering wheel without knowing its internal mechanism.

### 58. Encapsulation vs Abstraction?

**English:**

**Encapsulation** focuses on protecting and controlling data, while **Abstraction** focuses on hiding implementation complexity.

**বাংলা:**

Encapsulation-এর মূল বিষয় **data protection**, আর Abstraction-এর মূল বিষয় **implementation details hide করা**।

</details>

<details>
<summary><strong>Polymorphism & Method Concepts</strong></summary>

### 59. Overloading vs Overriding?

**English:**

**Overloading** means having methods with the same name but different parameters, usually at compile time.

**Overriding** means a child class provides a new implementation of a parent method.

**বাংলা:**

Overloading = একই নাম, **different parameters**।

Overriding = child class parent-এর method-এর **নিজস্ব implementation** দেয়।

### 60. What is a class?

**English:**

A class is a **blueprint or template for creating objects**. It defines the properties and behaviors that its objects will have.

**বাংলা:**

Class হলো object তৈরির **blueprint/template**।

**Example:** `Car` is a class.

### 61. What is an object?

**English:**

An object is an **instance of a class**. It has its own data and can use the behaviors defined by the class.

**বাংলা:**

Object হলো কোনো class-এর **instance**।

**Example:** If `Car` is a class, `myCar` can be an object.

</details>

<details>
<summary><strong>Constructors, Destructors & Interfaces</strong></summary>

### 62. What is a Constructor?

**English:**

A constructor is a special method that is automatically called when an object is created. It is mainly used to **initialize object properties**.

**বাংলা:**

Object তৈরি হওয়ার সময় automatically যে special method call হয় এবং initial value set করে, তাকে constructor বলে।

### 63. What is a Destructor?

**English:**

A destructor is used to perform **cleanup when an object is destroyed**. In C++, it is called automatically when the object's lifetime ends.

**বাংলা:**

Object destroy হওয়ার সময় cleanup করার জন্য destructor ব্যবহৃত হয়।

**C++ Example:**

```cpp
~ClassName() {
    // Cleanup code
}
```

### 64. What is an Interface?

**English:**

An interface defines a **contract** that specifies what methods a class should implement, without providing the complete implementation.

**বাংলা:**

Interface হলো একটি contract—এটি বলে দেয় class-কে **কোন methods implement করতে হবে**।

### 65. What is an Abstract Class?

**English:**

An abstract class is a class that **cannot normally be instantiated directly** and is designed to be inherited. It can contain both abstract and implemented methods.

**বাংলা:**

Abstract class থেকে সরাসরি object তৈরি করা যায় না; এটি সাধারণত অন্য class-এর base হিসেবে ব্যবহৃত হয়।

### 66. Interface vs Abstract Class?

**English:**

An interface mainly defines a **contract**, while an abstract class can provide both **common behavior and abstract methods**.

**বাংলা:**

Interface মূলত কী করতে হবে সেটা define করে; Abstract class **কী করতে হবে + কিছু implementation** দুটোই দিতে পারে।

</details>

<details>
<summary><strong>Inheritance & Object Relationships</strong></summary>

### 67. What is Multiple Inheritance?

**English:**

Multiple inheritance means a class inherits from **more than one parent class**.

**বাংলা:**

একটি class যখন একাধিক parent class থেকে properties বা methods inherit করে, তাকে multiple inheritance বলে।

**C++ Example:**

```cpp
class C : public A, public B {
};
```

### 68. What is Composition?

**English:**

Composition is a relationship where one object **contains another object** as a part of itself. It represents a strong **has-a relationship**.

**বাংলা:**

একটি object-এর ভিতরে অন্য object থাকলে তাকে composition বলা যায়।

**Example:** `Car has an Engine`.

### 69. Composition vs Inheritance?

**English:**

Inheritance represents an **is-a relationship**, while composition represents a **has-a relationship**. Composition is often preferred when we want more flexibility and loose coupling.

**বাংলা:**

Inheritance = **is-a**, যেমন Dog is an Animal।

Composition = **has-a**, যেমন Car has an Engine।

</details>

## OOP Quick Revision

| Concept | Key Idea |
|---|---|
| OOP | Classes and Objects |
| Encapsulation | Data hiding and protection |
| Abstraction | Hiding implementation complexity |
| Inheritance | Code reuse / Is-a |
| Polymorphism | One interface, different behavior |
| Class | Blueprint |
| Object | Instance of a class |
| Constructor | Object initialization |
| Destructor | Object cleanup |
| Interface | Contract |
| Abstract Class | Common behavior + abstract methods |
| Composition | Has-a relationship |
| Overloading | Same name, different parameters |
| Overriding | Redefining inherited method |

---

# 14. Data Structures & Algorithms (DSA)

## Competitive Programming Background

### 70. How many problems have you solved?

**English:**

I have solved **1,100+ algorithmic problems** across platforms like Codeforces, CodeChef, LeetCode, and Toph. Competitive programming has helped me improve my problem-solving and algorithmic thinking.

**বাংলা:**

আমি বিভিন্ন platform-এ **1,100+ problem solve করেছি**, যা আমার problem-solving এবং algorithmic thinking improve করতে সাহায্য করেছে।

> **Note:** CV-তে যে exact number আছে, interview-তে সেটাই consistently বলবে।

### 71. Which platform do you use most?

**English:**

I mainly use **Codeforces** for competitive programming. I also practice on LeetCode, CodeChef, and Toph.

**বাংলা:**

Competitive programming-এর জন্য আমি mainly **Codeforces** ব্যবহার করি, পাশাপাশি LeetCode, CodeChef এবং Toph-এ practice করি।

### 72. What is your Codeforces rating?

**English:**

My Codeforces rating is around **1372**. I have solved more than 780 problems on Codeforces.

**বাংলা:**

আমার Codeforces rating প্রায় **1372**, এবং সেখানে 780+ problem solve করেছি।

### 73. Why is your rating 1372 despite solving 780+ problems?

**English:**

The number of solved problems and rating measure different things. Rating mainly depends on **contest performance**, while solved problems show practice and problem-solving experience.

**বাংলা:**

Solved problem আর rating এক জিনিস measure করে না। Rating মূলত **contest performance**-এর উপর নির্ভর করে।

### 74. Which language do you use for competitive programming?

**English:**

I mainly use **C++** because of its STL, performance, and strong support for data structures and algorithms.

**বাংলা:**

আমি competitive programming-এর জন্য mainly **C++** ব্যবহার করি, কারণ এর STL এবং DSA support খুব ভালো।

### 75. What is your favorite data structure?

**English:**

My favorite data structure is **vector/array** because it is simple, efficient, and widely used in algorithmic problems.

**বাংলা:**

আমার favorite data structure হলো **vector/array**, কারণ এটি simple, efficient এবং অনেক problem-এ ব্যবহার করা যায়।

### 76. What is your favorite algorithm?

**English:**

I particularly like **binary search and dynamic programming** because they can significantly reduce the time complexity of many problems.

**বাংলা:**

আমার পছন্দের algorithm-এর মধ্যে Binary Search এবং Dynamic Programming আছে, কারণ এগুলো অনেক problem-এর complexity significantly কমাতে পারে।

---

## Array, Linked List, Stack & Queue

### 77. Array vs Linked List?

**English:**

An array stores elements in **contiguous memory** and provides fast random access, usually O(1). A linked list stores nodes connected through pointers and is better for insertion/deletion at known positions.

**বাংলা:**

Array contiguous memory-তে data রাখে এবং index access O(1)। Linked List node ও pointer ব্যবহার করে এবং insertion/deletion-এ সুবিধা দিতে পারে।

### 78. Stack vs Queue?

**English:**

A **Stack follows LIFO**, meaning Last In, First Out. A **Queue follows FIFO**, meaning First In, First Out.

**বাংলা:**

Stack = **LIFO**।

Queue = **FIFO**।

**Example:**

- Stack → Plates.
- Queue → Line of people.

---

## Searching & Graph Traversal

### 79. BFS vs DFS?

**English:**

BFS explores a graph **level by level** using a queue. DFS explores **as deep as possible** before backtracking, usually using recursion or a stack.

**বাংলা:**

BFS level-by-level search করে এবং Queue ব্যবহার করে। DFS depth অনুযায়ী search করে এবং Stack/Recursion ব্যবহার করে।

### 80. What is Binary Search?

**English:**

Binary Search is an algorithm for finding an element in a **sorted data structure** by repeatedly dividing the search range into half.

**বাংলা:**

Sorted array-তে মাঝের element-এর সাথে compare করে বারবার search space অর্ধেক করার algorithm হলো Binary Search।

### 81. What is the time complexity of Binary Search?

**English:**

The time complexity is **O(log n)** because the search space is divided by half at every step.

**বাংলা:**

Binary Search-এর time complexity **O(log n)**।

---

## Hashing

### 82. What is Hashing?

**English:**

Hashing is a technique that converts a key into a **hash value/index** using a hash function, allowing fast data lookup.

**বাংলা:**

Hashing-এ একটি key-কে hash function-এর মাধ্যমে একটি index/value-তে convert করা হয়, যাতে দ্রুত data খুঁজে পাওয়া যায়।

### 83. How does a Hash Table work?

**English:**

A hash table uses a **hash function** to map a key to a bucket or index. It then stores and retrieves the corresponding value from that location.

**বাংলা:**

Key → Hash Function → Index/Bucket → Value।

এই mapping-এর মাধ্যমে দ্রুত data access করা হয়।

### 84. What is Collision in Hashing?

**English:**

A collision occurs when **two different keys produce the same hash index**.

**বাংলা:**

দুইটি different key যদি একই hash index-এ map করে, তখন সেটাকে collision বলে।

### 85. How can Collisions be handled?

**English:**

Common techniques are **separate chaining** and **open addressing**, such as linear probing or quadratic probing.

**বাংলা:**

Collision handle করার common methods হলো **separate chaining** এবং **open addressing**।

---

## Trees & Heaps

### 86. What is a Tree?

**English:**

A tree is a **hierarchical, non-linear data structure** consisting of nodes connected by edges. It has a root node and contains no cycles.

**বাংলা:**

Tree হলো একটি hierarchical non-linear data structure যেখানে nodes এবং edges থাকে এবং সাধারণত cycle থাকে না।

### 87. Binary Tree vs BST?

**English:**

A Binary Tree allows each node to have at most **two children**. In a BST, the left subtree contains smaller values and the right subtree contains larger values, following the BST ordering property.

**বাংলা:**

Binary Tree-তে সর্বোচ্চ দুইটি child থাকে। BST-তে **left < root < right** ordering maintain করা হয়।

### 88. What is a Heap?

**English:**

A heap is a **complete binary tree** that follows a heap property. It is commonly used to implement priority queues.

**বাংলা:**

Heap হলো complete binary tree যার নির্দিষ্ট heap property থাকে এবং এটি priority queue-তে ব্যবহৃত হয়।

### 89. Min Heap vs Max Heap?

**English:**

In a **Min Heap**, the smallest element is at the root. In a **Max Heap**, the largest element is at the root.

**বাংলা:**

Min Heap → root-এ **smallest** value।

Max Heap → root-এ **largest** value।

---

## Graph Theory

### 90. What is a Graph?

**English:**

A graph is a non-linear data structure consisting of **vertices/nodes and edges** that represent relationships between nodes.

**বাংলা:**

Graph হলো nodes/vertices এবং edges-এর collection, যা বিভিন্ন node-এর মধ্যে relationship represent করে।

### 91. Directed vs Undirected Graph?

**English:**

In a **directed graph**, edges have a specific direction. In an **undirected graph**, edges have no direction and the relationship works both ways.

**বাংলা:**

Directed graph-এ edge-এর direction থাকে। Undirected graph-এ edge-এর নির্দিষ্ট direction থাকে না।

---

## Algorithm Design Techniques

### 92. What is Dynamic Programming?

**English:**

Dynamic Programming is a technique for solving problems by breaking them into **overlapping subproblems** and storing their results to avoid repeated computation.

**বাংলা:**

একই subproblem বারবার solve না করে তার result store করে reuse করার technique হলো Dynamic Programming।

### 93. Greedy vs Dynamic Programming?

**English:**

Greedy makes the **best local choice at each step**, while DP considers subproblems and stores results to find an optimal solution.

**বাংলা:**

Greedy প্রতিটি step-এ locally best choice নেয়। DP subproblem-এর result store করে এবং overall optimal solution বের করার চেষ্টা করে।

### 94. Recursion vs Iteration?

**English:**

Recursion solves a problem by **calling the function itself**, while iteration uses loops such as `for` or `while`. Recursion uses call stack memory.

**বাংলা:**

Recursion-এ function নিজেকেই call করে। Iteration-এ loop ব্যবহার করা হয়।

### 95. What is Sorting?

**English:**

Sorting is the process of arranging data in a specific order, such as **ascending or descending order**.

**বাংলা:**

Data-কে ascending বা descending order-এ সাজানোর process হলো sorting।

### 96. What is Quick Sort complexity?

**English:**

Quick Sort has **O(n log n)** average time complexity and **O(n²)** worst-case complexity. Its performance depends on the choice of pivot.

**বাংলা:**

Quick Sort-এর average complexity **O(n log n)** এবং worst case **O(n²)**।

### 97. What is Merge Sort complexity?

**English:**

Merge Sort has **O(n log n)** time complexity in the best, average, and worst cases. It uses the divide-and-conquer approach.

**বাংলা:**

Merge Sort-এর best, average এবং worst case complexity **O(n log n)**।

### 98. What is Stable Sorting?

**English:**

A stable sorting algorithm preserves the **relative order of elements with equal keys**.

**বাংলা:**

যদি একই value/key-এর elements-এর original relative order sorting-এর পরেও একই থাকে, তাহলে সেটাকে stable sorting বলে।

**Example:** Merge Sort is stable in its standard implementation.

---

## Common Problem-Solving Techniques

### 99. What is the Two-Pointer Technique?

**English:**

Two Pointer is a technique where we use **two indices/pointers** to process an array or string efficiently, often reducing O(n²) solutions to O(n).

**বাংলা:**

দুইটি pointer ব্যবহার করে array/string efficiently process করার technique হলো Two Pointer।

### 100. What is Sliding Window?

**English:**

Sliding Window maintains a **dynamic range or window** over an array or string and moves it efficiently to solve subarray or substring problems.

**বাংলা:**

Array/string-এর একটি চলমান range maintain করে efficiently problem solve করার technique হলো Sliding Window।

### 101. What is Memoization?

**English:**

Memoization is a **top-down dynamic programming technique** where we store the results of previously solved subproblems and reuse them.

**বাংলা:**

আগে solve করা subproblem-এর result store করে পরে reuse করাকে Memoization বলে।

### 102. What is the difference between BFS and DFS?

**English:**

BFS explores nodes **level by level** using a queue, while DFS explores a path **as deeply as possible** using recursion or a stack.

**বাংলা:**

BFS → **Level-wise + Queue**

DFS → **Depth-wise + Stack/Recursion**

**Interview One-liner:**

> BFS is generally useful for finding the shortest path in an unweighted graph, while DFS is useful for traversal, connectivity, and backtracking-type problems.

---