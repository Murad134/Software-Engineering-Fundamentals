# Software Engineering and Database Interview Questions

A concise study guide covering SQL, database design, software development, operating systems, networking, and web fundamentals.

## Contents

- [SQL and database fundamentals](#sql-and-database-fundamentals)
  - [SQL command categories](#sql-command-categories)
  - [SELECT, INSERT, UPDATE, and DELETE](#select-insert-update-and-delete)
  - [CREATE, ALTER, and DROP](#create-alter-and-drop)
  - [COMMIT and ROLLBACK](#commit-and-rollback)
  - [GROUP BY, ORDER BY, and DISTINCT](#group-by-order-by-and-distinct)
  - [Concurrent updates](#what-happens-when-two-users-update-the-same-record)
  - [Database indexes](#how-does-an-index-improve-database-performance)
  - [Users, locations, and activities schema](#how-would-you-design-tables-for-users-locations-and-activities)
- [Software development](#software-development)
  - [SDLC phases](#what-are-the-phases-of-the-sdlc)
  - [Requirements analysis](#what-is-software-requirements-analysis)
  - [Functional and non-functional requirements](#functional-vs-non-functional-requirements)
- [Operating systems](#operating-systems)
  - [Deadlock](#what-is-deadlock)
- [Networking](#networking)
  - [IPv4 and IPv6](#ipv4-vs-ipv6)
  - [TCP and UDP](#tcp-vs-udp)
- [Web and API fundamentals](#web-and-api-fundamentals)
  - [HTTP and HTTPS](#http-vs-https)
  - [Common terms](#common-terms)
  - [JWT](#what-is-a-jwt)
  - [Synchronous and asynchronous communication](#synchronous-vs-asynchronous-communication)
- [Data structures and algorithms](#data-structures-and-algorithms)
  - [Arrays](#what-is-an-array)
  - [Arrays vs. linked lists](#array-vs-linked-list)
  - [Linked lists](#what-is-a-linked-list)
  - [Stacks](#what-is-a-stack)
  - [Queues](#what-is-a-queue)
  - [Stacks vs. queues](#stack-vs-queue)
  - [Trees and terminology](#what-is-a-tree)
  - [Binary search trees](#what-is-a-binary-search-tree)
  - [Graphs vs. trees](#graph-vs-tree)
  - [Hashing and hash tables](#hashing-and-hash-tables)
  - [Time and space complexity](#time-and-space-complexity)
  - [Algorithms](#what-is-an-algorithm)
  - [Big O notation](#big-o-notation)
  - [Recursion](#what-is-recursion)
  - [BFS and DFS](#breadth-first-search-and-depth-first-search)
  - [BFS vs. DFS](#bfs-vs-dfs)
  - [Greedy algorithms vs. dynamic programming](#greedy-algorithms-vs-dynamic-programming)
- [OOP, C#, .NET, and database interview questions](#oop-c-net-and-database-interview-questions)
- [SQL query practice](#b-sql-query-practice)

## SQL and database fundamentals

### SQL command categories

SQL commands are commonly grouped by their purpose. The exact classification and behavior of some commands can vary between database systems.

| Category | Full form | Main purpose | Common commands |
| --- | --- | --- | --- |
| DDL | Data Definition Language | Defines or changes database structures. | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML | Data Manipulation Language | Reads or changes table data. | `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| DCL | Data Control Language | Manages access and permissions. | `GRANT`, `REVOKE` |
| TCL | Transaction Control Language | Manages transactions. | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

- **DDL:** `CREATE` creates database objects, `ALTER` changes their structure, `DROP` removes them, and `TRUNCATE` removes all rows from a table.
- **DML:** `INSERT` adds rows, `UPDATE` changes rows, `DELETE` removes rows, and `SELECT` retrieves rows. Some references classify `SELECT` separately as DQL (Data Query Language).
- **DCL:** `GRANT` gives permissions and `REVOKE` removes permissions.
- **TCL:** `COMMIT` saves a transaction, `ROLLBACK` undoes uncommitted changes, and `SAVEPOINT` marks a point to which a transaction can be rolled back.

### SELECT, INSERT, UPDATE, and DELETE

These statements retrieve or modify data in database tables.

#### SELECT

Retrieves data from one or more tables.

```sql
SELECT *
FROM Employees;
```

#### INSERT

Adds a new row to a table.

```sql
INSERT INTO Employees (EmployeeID, Name, DepartmentID, Salary)
VALUES (5, 'Sakib', 1, 45000);
```

#### UPDATE

Changes existing rows. Use a `WHERE` clause when only specific rows should be changed.

```sql
UPDATE Employees
SET Salary = 55000
WHERE EmployeeID = 1;
```

#### DELETE

Removes existing rows. Without a `WHERE` clause, the statement removes every row in the table.

```sql
DELETE FROM Employees
WHERE EmployeeID = 1;
```

### CREATE, ALTER, and DROP

These are DDL commands used to create, modify, and remove database objects.

#### CREATE

Creates a database object, such as a table.

```sql
CREATE TABLE Students (
    ID INT,
    Name VARCHAR(50)
);
```

#### ALTER

Changes the structure of an existing database object.

```sql
ALTER TABLE Students
ADD Age INT;
```

#### DROP

Removes a database object, including its structure and data.

```sql
DROP TABLE Students;
```

**Short answer:** `CREATE` creates database objects, `ALTER` changes their structure, and `DROP` removes them.

### COMMIT and ROLLBACK

These TCL commands control the current transaction.

```sql
COMMIT;
```

`COMMIT` saves the changes made in the current transaction.

```sql
ROLLBACK;
```

`ROLLBACK` undoes changes in the current transaction that have not been committed. Transaction behavior, including the treatment of DDL statements, depends on the database system.

**Short answer:** `COMMIT` saves transaction changes; `ROLLBACK` undoes uncommitted changes.

### GROUP BY, ORDER BY, and DISTINCT

#### GROUP BY

`GROUP BY` combines rows with matching values in the specified columns. It is often used with aggregate functions such as `COUNT`, `SUM`, `AVG`, `MAX`, and `MIN`.

```sql
SELECT DepartmentID, COUNT(*) AS TotalEmployees
FROM Employees
GROUP BY DepartmentID;
```

**Short answer:** `GROUP BY` groups rows with the same values so that aggregate calculations can be performed for each group.

#### ORDER BY

`ORDER BY` sorts the result set by one or more columns. `ASC` sorts in ascending order and is the default; `DESC` sorts in descending order.

```sql
SELECT *
FROM Employees
ORDER BY Salary DESC;
```

**Short answer:** `ORDER BY` sorts query results in ascending (`ASC`) or descending (`DESC`) order.

#### DISTINCT

`DISTINCT` removes duplicate rows from the query result.

```sql
SELECT DISTINCT DepartmentID
FROM Employees;
```

### What happens when two users update the same record?

Concurrent updates can cause a conflict. If the database or application does not coordinate the updates, one user's change may overwrite another user's change. This is known as a **lost update**.

Common ways to manage concurrent updates include:

1. **Pessimistic locking:** Lock the row while a transaction is working with it, preventing conflicting changes until the lock is released.
2. **Optimistic locking:** Let transactions proceed, then check a version number or timestamp before saving. Reject or retry an update if the row has changed.
3. **Transactions and isolation levels:** Use appropriate transaction boundaries and isolation settings to maintain the required consistency.

### How does an index improve database performance?

An index is a data structure that helps a database locate rows without scanning the entire table.

**Benefits**

- Can speed up lookups and filtering, especially for suitable `WHERE` conditions.
- Can help with sorting and joins when the query and index align.

**Trade-offs**

- Uses additional storage.
- Can slow down `INSERT`, `UPDATE`, and `DELETE` operations because indexes may also need to be updated.
- Unnecessary indexes add overhead, so indexes should be chosen based on query patterns.

### How would you design tables for users, locations, and activities?

Use primary keys to identify each row and foreign keys to represent relationships. A normalized design can use three tables:

#### Users

| Column | Data type | Constraint or purpose |
| --- | --- | --- |
| `UserID` | `INT` | Primary key |
| `Name` | `VARCHAR(100)` | `NOT NULL` |
| `Email` | `VARCHAR(100)` | `UNIQUE` |
| `PasswordHash` | `VARCHAR(255)` | `NOT NULL`; stores a password hash, not the original password |
| `CreatedAt` | `DATETIME` | Account creation time |

#### Locations

| Column | Data type | Constraint or purpose |
| --- | --- | --- |
| `LocationID` | `INT` | Primary key |
| `LocationName` | `VARCHAR(100)` | `NOT NULL` |
| `Address` | `VARCHAR(255)` | Location address |
| `Latitude` | `DECIMAL(10,7)` | Latitude |
| `Longitude` | `DECIMAL(10,7)` | Longitude |

#### Activities

| Column | Data type | Constraint or purpose |
| --- | --- | --- |
| `ActivityID` | `INT` | Primary key |
| `UserID` | `INT` | Foreign key referencing `Users.UserID` |
| `LocationID` | `INT` | Foreign key referencing `Locations.LocationID` |
| `ActivityName` | `VARCHAR(100)` | `NOT NULL` |
| `ActivityDate` | `DATETIME` | Activity date and time |
| `Description` | `TEXT` | Optional details |

**Relationships**

- One user can have many activities; each activity belongs to one user.
- One location can be associated with many activities; each activity refers to one location.

## Software development

### What are the phases of the SDLC?

The **Software Development Life Cycle (SDLC)** is a structured process for planning, building, testing, releasing, and maintaining software.

1. **Planning:** Define goals, scope, budget, resources, timeline, and feasibility.
2. **Requirements analysis:** Gather and document functional and non-functional requirements.
3. **System design:** Define the architecture, database, interfaces, modules, and technologies.
4. **Development / implementation:** Build the software according to the design.
5. **Testing:** Find defects and verify that the software meets its requirements.
6. **Deployment:** Release the software to its intended environment.
7. **Maintenance:** Monitor the software, fix defects, improve it, and deliver updates.

**Short answer:** SDLC is the process of planning, analyzing requirements, designing, developing, testing, deploying, and maintaining software.

### What is software requirements analysis?

Software requirements analysis is the process of gathering, examining, documenting, and validating stakeholder needs to define what a software system should do and how it should perform.

**Main activities**

1. **Gathering:** Collect requirements from users and stakeholders.
2. **Analysis:** Examine requirements for clarity, feasibility, and conflicts.
3. **Prioritization:** Identify which requirements are most important.
4. **Documentation:** Record requirements, often in a Software Requirements Specification (SRS).
5. **Validation:** Confirm that requirements are clear, complete, and correct.

**Short answer:** Requirements analysis gathers, analyzes, documents, prioritizes, and validates what a software system should do and how it should perform.

### Functional vs. non-functional requirements

| Functional requirements | Non-functional requirements |
| --- | --- |
| Describe **what** the system should do. | Describe **how well** the system should perform or constraints it must meet. |
| Specify features, user interactions, inputs, processing, and outputs. | Specify qualities such as performance, reliability, security, scalability, and usability. |
| Example: A user can reset their password. | Example: A password-reset request must complete within a defined time. |

## Operating systems

### What is deadlock?

A deadlock occurs when two or more processes or transactions wait indefinitely for resources held by one another, so none can proceed.

**Four necessary conditions**

1. **Mutual exclusion:** A resource can be used by only one process at a time.
2. **Hold and wait:** A process holds one resource while waiting for another.
3. **No preemption:** A resource cannot be forcibly taken from its holder.
4. **Circular wait:** Processes form a cycle, each waiting for a resource held by the next.

**Handling techniques**

- **Prevention:** Ensure at least one necessary condition cannot occur.
- **Avoidance:** Allocate resources so the system remains in a safe state.
- **Detection:** Identify deadlocks after they occur.
- **Recovery:** Resolve a deadlock, for example by terminating a process or releasing resources.

## Networking

### IPv4 vs. IPv6

**IPv4** (Internet Protocol version 4) uses 32-bit addresses. **IPv6** (Internet Protocol version 6) uses 128-bit addresses, providing a much larger address space.

| Feature | IPv4 | IPv6 |
| --- | --- | --- |
| Address size | 32 bits | 128 bits |
| Address space | About 4.3 billion addresses | `2^128` possible addresses |
| Notation | Decimal groups separated by dots | Hexadecimal groups separated by colons |
| Example | `192.168.1.1` | `2001:db8::1` |
| Broadcast | Supports broadcast | Does not use broadcast; supports multicast and anycast |
| Header | Variable length (20–60 bytes) | Fixed 40-byte base header |
| NAT | Commonly used due to address constraints | Generally not required for address conservation, though it can still be used |

### TCP vs. UDP

**TCP** (Transmission Control Protocol) is connection-oriented and provides reliable, ordered delivery. **UDP** (User Datagram Protocol) is connectionless and does not guarantee delivery or ordering.

| Feature | TCP | UDP |
| --- | --- | --- |
| Connection | Connection-oriented | Connectionless |
| Delivery | Reliable; uses acknowledgments and retransmission | Delivery is not guaranteed |
| Ordering | Preserves byte-stream order | Packet order is not guaranteed |
| Flow and congestion control | Built in | Not provided by UDP itself |
| Setup | Uses a handshake to establish a connection | Does not require a connection-establishment handshake |
| Typical trade-off | More protocol overhead | Lower overhead; applications handle any reliability they require |
| Common uses | HTTP/HTTPS, FTP, and email protocols | DNS, online gaming, and real-time media |

## Web and API fundamentals

### HTTP vs. HTTPS

**HTTP** (Hypertext Transfer Protocol) is an application-layer protocol used for communication between clients and servers. HTTP alone does not encrypt the communication. **HTTPS** uses HTTP over TLS to encrypt the connection and authenticate the server.

| Feature | HTTP | HTTPS |
| --- | --- | --- |
| Encryption | No encryption by HTTP itself | Encrypts the connection using TLS |
| Server authentication | No TLS certificate required | Uses a TLS certificate to authenticate the server |
| Default port | 80 | 443 |
| URL scheme | `http://` | `https://` |
| Recommendation | Avoid for sensitive traffic | Use HTTPS for websites, including those handling sensitive data |

### Common terms

1. **API (Application Programming Interface):** A defined interface that allows software components or applications to communicate.
2. **REST API (Representational State Transfer API):** A web API designed around REST architectural constraints and commonly accessed using HTTP.
3. **JWT (JSON Web Token):** A compact, URL-safe token format often used to carry signed claims for authentication or authorization.
4. **IP address (Internet Protocol address):** A logical network address used to identify an interface and route network traffic.

### What is a JWT?

A **JSON Web Token (JWT)** is a compact, URL-safe format for carrying claims between parties. JWTs are commonly used in authentication and authorization systems. A signed JWT can provide integrity, but its payload is typically encoded—not encrypted—and should not be treated as secret.

**Typical flow**

1. The user submits login credentials.
2. The server verifies the credentials.
3. If they are valid, the server issues a token.
4. The client sends the token with later requests, commonly in the `Authorization` header.
5. The server validates the token's signature and claims, such as its expiration, before granting access.

**Structure**

A signed JWT commonly has three Base64URL-encoded parts separated by periods:

```text
Header.Payload.Signature
```

- **Header:** Identifies the token type and signing algorithm.
- **Payload:** Contains claims, such as a subject identifier, role, or expiration time. Do not put secrets in an unencrypted payload.
- **Signature:** Lets the receiver verify that the signed token has not been altered. It is produced using the selected algorithm and a secret or private key.

### Synchronous vs. asynchronous communication

**Synchronous communication** makes the sender wait for an operation or response before continuing. **Asynchronous communication** lets the sender continue without waiting for the operation to finish immediately.

| Synchronous | Asynchronous |
| --- | --- |
| The caller waits for the result. | The caller can continue while work is pending. |
| Often follows a blocking request/response pattern. | Often uses callbacks, promises, `async`/`await`, or messages. |
| Straightforward for simple, immediate interactions. | Can improve responsiveness, but requires managing completion and errors. |
| Example: A normal function call that returns before the next statement runs. | Example: An API request awaited with `async`/`await`. |

## Data structures and algorithms

### What is an array?

An array stores elements in indexed positions. In many languages, arrays have a fixed size and store elements of the same type in contiguous memory. An index usually starts at 0, allowing direct access to an element in O(1) time.

### Array vs. linked list

| Array | Linked list |
|---|---|
| Elements are generally stored in contiguous memory. | Nodes can be stored in separate memory locations and connected by pointers. |
| Often has a fixed size, depending on the language and array type. | Can grow or shrink by adding or removing nodes. |
| Supports direct access by index, usually in O(1) time. | Requires traversal to reach a position, typically O(n). |
| Insertions or deletions in the middle may require shifting elements. | Insertion or deletion is O(1) when the relevant node or position is already known; finding that position may take O(n). |
| Uses little per-element overhead and usually has good cache locality. | Requires pointer storage and often has poorer cache locality. |
| Usually straightforward to implement and use. | Requires managing node links. |

### What is a linked list?

A linked list is a linear data structure made of nodes. Each node stores data and one or more links (pointers) to other nodes.

**Common types**

1. **Singly linked list:** Each node points to the next node. Traversal is forward-only, and the last node points to `NULL` (or its language's equivalent).
2. **Doubly linked list:** Each node points to both the previous and next nodes, allowing traversal in either direction.
3. **Circular singly linked list:** The last node points back to the first node rather than to `NULL`, allowing traversal to cycle through the list.

### What is a stack?

A stack is a linear data structure that follows **LIFO** (Last In, First Out): the most recently added element is removed first.

| Operation | Purpose |
|---|---|
| `push` | Adds an element to the top. |
| `pop` | Removes the top element. |
| `peek` / `top` | Returns the top element without removing it. |
| `isEmpty` | Checks whether the stack has no elements. |
| `isFull` | Checks whether a fixed-capacity stack is full. |

### What is a queue?

A queue is a linear data structure that follows **FIFO** (First In, First Out): the earliest added element is removed first. Elements are added at the rear and removed from the front. A line of people waiting for service is a familiar example.

| Operation | Purpose |
|---|---|
| `enqueue` | Adds an element at the rear. |
| `dequeue` | Removes an element from the front. |
| `peek` / `front` | Returns the front element without removing it. |
| `rear` | Returns the last element. |
| `isEmpty` | Checks whether the queue has no elements. |
| `isFull` | Checks whether a fixed-capacity queue is full. |

### Stack vs. queue

| Stack | Queue |
|---|---|
| Follows LIFO (Last In, First Out). | Follows FIFO (First In, First Out). |
| Main operations are `push`, `pop`, and `peek`. | Main operations are `enqueue`, `dequeue`, `front`, and `rear`. |
| Adds and removes elements at the same end (the top). | Adds at the rear and removes from the front. |
| Used in function calls, expression evaluation, and undo operations. | Used in scheduling, service lines, and graph BFS. |
| Example: browser history navigation or reversing data. | Example: a ticket line or customer-service queue. |
| Core operations are typically O(1). | Core operations are typically O(1) in standard implementations. |
| Can be implemented with arrays or linked lists. | Can be implemented with arrays, linked lists, or circular buffers. |

### What is a tree?

A tree is a hierarchical, connected, acyclic structure of nodes and edges. In a rooted tree, the top node is the root, and the other nodes are arranged in parent-child relationships. Examples include folder structures and family trees.

| Term | Meaning |
|---|---|
| Node | An element that stores data. |
| Root | The top node of a rooted tree; it has no parent. |
| Edge | A connection between two nodes. |
| Parent | A node with one or more children. |
| Child | A node directly below another node. |
| Siblings | Nodes that share the same parent. |
| Leaf | A node with no children. |
| Internal node | A node with at least one child. |
| Degree of a node | The number of children that node has. |
| Level | A node's position by layer; the root is level 0 under this convention. |
| Depth | The number of edges from the root to the node. |
| Height | The number of edges on the longest downward path from a node to a leaf. |
| Subtree | A node together with its descendants and their connecting edges. |

### What is a binary search tree?

A **binary search tree (BST)** is a binary tree in which each node has at most two children and values are ordered according to the tree's comparison rule:

- Values in the left subtree are less than the node's value.
- Values in the right subtree are greater than the node's value.
- Both subtrees follow the same rule.

How duplicates are handled depends on the BST implementation.

| Operation | Purpose |
|---|---|
| Insertion | Adds a value at the position determined by the ordering rule. |
| Search | Looks for a value by comparing it with nodes along a path. |
| Deletion | Removes a value while preserving the BST ordering rule. |
| Traversal | Visits the nodes, for example in sorted order using in-order traversal. |

### Graph vs. tree

A tree is a special kind of graph: an undirected, connected, acyclic graph. The table compares it with a general graph.

| General graph | Tree |
|---|---|
| Consists of vertices (nodes) and edges. | Is a connected, acyclic graph. |
| May contain cycles. | Contains no cycles. |
| May be directed or undirected and may or may not have a root. | Can be viewed as an unrooted tree or given a root for hierarchical use. |
| A node may connect to any number of other nodes. | In a rooted tree, each non-root node has one parent. |
| May be disconnected. | Is connected. |
| Edge count varies. | An undirected tree with n nodes has exactly n−1 edges. |
| Examples: social networks and road maps. | Examples: file hierarchies and family trees. |
| Used to model general relationships and routes. | Used to model hierarchical relationships. |

### Hashing and hash tables

**Hashing** uses a hash function to map a key to an index or hash value. A **hash table** stores key-value pairs and uses this mapping to support efficient insertion, lookup, and deletion on average.

**Basic operations**

- **Insert:** Adds a key-value pair.
- **Search:** Looks up a value by key.
- **Delete:** Removes a key-value pair.

Different keys can map to the same index, which is called a **collision**. Hash table implementations need a collision-handling strategy.

**Example**

For the hash function `hash(key) = key % 10`, a student ID of 101 maps to index 1:

```text
hash(101) = 101 % 10 = 1
```

### Time and space complexity

- **Time complexity** describes how an algorithm's operation count grows as input size increases.
- **Space complexity** describes how an algorithm's memory use grows as input size increases. Auxiliary space refers to extra memory used beyond the input itself.

| Complexity | Common name |
|---|---|
| O(1) | Constant |
| O(log n) | Logarithmic |
| O(n) | Linear |
| O(n log n) | Linearithmic |
| O(n²) | Quadratic |

For example, searching an unsorted array one element at a time takes O(n) time in the worst case. Using one extra variable takes O(1) auxiliary space.

### What is an algorithm?

An algorithm is a finite, well-defined sequence of steps for solving a problem or completing a task. For example, an algorithm can compare three numbers and return the largest.

**Characteristics of a good algorithm**

1. **Input:** Accepts zero or more inputs.
2. **Output:** Produces at least one result.
3. **Definiteness:** Each step is clear and unambiguous.
4. **Finiteness:** Terminates after a finite number of steps.
5. **Effectiveness:** Each step is practical to carry out.
6. **Efficiency:** Uses time and memory appropriately.

### Big O notation

Big O notation describes an upper bound on how an algorithm's resource use grows with input size. It is commonly used to compare time complexity and space complexity.

| Big O | Name | General behavior | Example |
|---|---|---|---|
| O(1) | Constant | Does not grow with input size. | Accessing an array element by index. |
| O(log n) | Logarithmic | Grows with repeated reductions of the search space. | Binary search on sorted data. |
| O(n) | Linear | Grows proportionally to input size. | Linear search. |
| O(n log n) | Linearithmic | Combines linear work with logarithmic levels. | Merge sort. |
| O(n²) | Quadratic | Often compares each item with many others. | A simple nested-loop comparison. |
| O(2ⁿ) | Exponential | Can roughly double with each additional input. | Basic recursive Fibonacci. |

### What is recursion?

Recursion is a technique in which a function calls itself to solve smaller instances of a problem. It needs a **base case** that stops the calls and a **recursive case** that moves toward that base case.

**Example: factorial**

For a non-negative integer n, `n! = n × (n − 1)!`, with `0! = 1`.

```cpp
int factorial(int n) {
    if (n == 0) return 1; // Base case
    return n * factorial(n - 1);
}
```

For example:

```text
factorial(5) = 5 × factorial(4)
             = 5 × 4 × factorial(3)
             = 5 × 4 × 3 × factorial(2)
             = 5 × 4 × 3 × 2 × factorial(1)
             = 5 × 4 × 3 × 2 × 1 × factorial(0)
             = 120
```

### Breadth-first search and depth-first search

**Breadth-first search (BFS)** visits a graph level by level, exploring a node's neighbors before moving farther away. It uses a queue and finds shortest paths in an unweighted graph.

**Depth-first search (DFS)** explores one path as far as possible before backtracking. It uses a stack or recursion and does not generally guarantee a shortest path.

With an adjacency-list representation, both algorithms run in O(V + E) time, where V is the number of vertices and E is the number of edges.

### BFS vs. DFS

| BFS | DFS |
|---|---|
| Visits nodes level by level. | Explores a path deeply before backtracking. |
| Uses a queue. | Uses a stack or recursion. |
| Finds a shortest path in an unweighted graph. | Does not generally find a shortest path. |
| Useful for shortest-path and level-order problems. | Useful for cycle detection, traversal, and backtracking. |
| O(V + E) with an adjacency list. | O(V + E) with an adjacency list. |

### Greedy algorithms vs. dynamic programming

Greedy algorithms and dynamic programming are techniques for solving some optimization problems.

| Greedy algorithm | Dynamic programming (DP) |
|---|---|
| Makes a locally best choice at each step. | Solves subproblems and combines or reuses their results. |
| Does not normally revisit earlier choices. | Stores computed results when subproblems overlap. |
| Is optimal only when the problem has the required greedy-choice property. | Can find an optimal solution when the problem has suitable optimal substructure and is correctly formulated. |
| Often uses less memory and can be simpler. | May use more memory to store subproblem results. |
| Examples include Kruskal's and Prim's minimum spanning tree algorithms and Huffman coding. | Examples include 0/1 knapsack, Fibonacci with memoization, and longest common subsequence. |

**In short:** A greedy algorithm commits to a best-looking choice at each step; dynamic programming solves and reuses subproblems to build a solution.

## OOP, C#, .NET, and database interview questions

This section reviews common object-oriented programming (OOP), C#, .NET, and database topics for exams, interviews, and practical preparation.

### Object-oriented programming

#### What is object-oriented programming?

Object-oriented programming (OOP) is a programming paradigm that organizes code around classes and objects. Objects combine state (data) and behavior (methods), which can help make software modular, reusable, and easier to maintain.

#### Four main principles of OOP

| Principle | Explanation |
|---|---|
| **Encapsulation** | Combines data and methods and controls access to an object's state. |
| **Inheritance** | Lets a class derive and extend behavior from another class. |
| **Polymorphism** | Lets a common method or interface have different implementations. |
| **Abstraction** | Exposes essential behavior while hiding implementation details. |

#### What is a class and an object?

A **class** is a template that defines the data and behavior its instances can have. An **object** is an instance of a class with its own state.

```csharp
using System;

class Car
{
    public string Color { get; set; } = string.Empty;

    public void Drive()
    {
        Console.WriteLine("Car is driving");
    }
}

class Program
{
    static void Main()
    {
        Car myCar = new Car();
        myCar.Color = "Red";
        myCar.Drive();
    }
}
```

In this example, `Car` is the class, `myCar` is an object, `Color` is a property, and `Drive()` is a method. A car blueprint is a useful real-world analogy for a class; a car built from it is an object.

#### Class vs. object

| Class | Object |
|---|---|
| Defines a type or template. | Is an instance of a type. |
| Declares possible properties and methods. | Has its own state and can use the class's behavior. |
| Does not represent the state of one particular instance. | Represents a particular instance at runtime. |

#### Explain the four pillars of OOP

The four pillars are **encapsulation, inheritance, polymorphism, and abstraction**. Together, they help structure code so that behavior can be reused, extended, and changed behind clear interfaces.

##### Encapsulation

Encapsulation groups data and the methods that operate on it in a class and limits direct access to state. Access modifiers such as `private` and `public` help implement it. For example, a bank account can keep its balance private and expose controlled `Deposit` and `Withdraw` methods.

##### Inheritance

Inheritance allows a derived (child) class to reuse or extend a base (parent) class. It is appropriate when the derived type genuinely represents a more specific form of the base type—for example, a `Dog` is an `Animal`.

##### Polymorphism

Polymorphism means “many forms.” A common interface or base-class method can be implemented differently by different types. Method overloading is resolved at compile time; virtual method overriding enables runtime dispatch.

##### Abstraction

Abstraction exposes the essential operations of a type while hiding implementation details. Abstract classes and interfaces can define abstractions. For example, a driver uses a car's controls without needing to know the internal details of its engine.

#### What is method overloading?

Method overloading defines multiple methods with the same name but different parameter lists (by number, types, or order of parameters). The compiler selects an overload based on the arguments.

```csharp
class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public int Add(int a, int b, int c)
    {
        return a + b + c;
    }
}
```

The return type alone cannot distinguish overloads.

#### What is method overriding?

Method overriding lets a derived class provide a new implementation of an overridable base-class method. In C#, the base method is marked `virtual` (or `abstract`) and the derived implementation uses `override`.

```csharp
using System;

class Animal
{
    public virtual void Sound()
    {
        Console.WriteLine("Animal sound");
    }
}

class Dog : Animal
{
    public override void Sound()
    {
        Console.WriteLine("Dog barks");
    }
}
```

When `Sound()` is called through an `Animal` reference that points to a `Dog`, the `Dog` implementation runs.

#### Explain `public`, `private`, `protected`, and `internal`

These C# access modifiers control where types and members can be accessed. A member's accessibility is also limited by the accessibility of its containing type.

| Modifier | Accessibility |
|---|---|
| `public` | Accessible wherever the containing type is accessible. |
| `private` | Accessible only within the containing type. |
| `protected` | Accessible within the containing type and its derived types. |
| `internal` | Accessible within the same assembly. |

#### Abstract class vs. interface

An **abstract class** is a base class that cannot be instantiated directly and can provide shared implementation or state. An **interface** defines a contract that types can implement; modern C# also allows some interface members to provide default implementations.

| Abstract class | Interface |
|---|---|
| Declared with the `abstract` keyword. | Declared with the `interface` keyword. |
| Can include implemented and abstract members. | Defines a contract and can include default implementations in modern C#. |
| Can have instance fields and constructors. | Cannot have instance fields or instance constructors. |
| A class can derive from only one class. | A class or struct can implement multiple interfaces. |
| Useful for shared state or implementation among related types. | Useful for shared capabilities or contracts across different types. |

#### When should you use an abstract class or an interface?

Use an **abstract class** when related types need a shared base, state, constructors, or common implementation. Use an **interface** when different types should promise the same capability, especially when a type needs to implement multiple contracts or when loose coupling is useful.

#### What is a constructor?

A constructor initializes an instance when it is created. It has the same name as its class and no return type. A class can define multiple constructors with different parameter lists.

Commonly discussed constructor forms in C# include:

| Type | Description |
|---|---|
| Parameterless constructor | Takes no parameters. A class gets an implicit parameterless constructor only when no instance constructor is declared. |
| Parameterized constructor | Takes parameters to initialize the new object. |
| Copy constructor | A user-defined constructor that initializes an object from another object of the same type; C# does not generate one automatically. |
| Static constructor | Initializes static data; it is called automatically by the runtime and cannot be called directly. |

#### Composition vs. inheritance

**Inheritance** models an **IS-A** relationship: a `Dog` is an `Animal`. **Composition** models a **HAS-A** relationship: a `Car` has an `Engine` object.

| Feature | Inheritance | Composition |
|---|---|---|
| Relationship | IS-A | HAS-A |
| Reuse | Reuses or extends a base class. | Reuses behavior through contained objects. |
| Coupling | Can tightly couple a derived class to its base class. | Often allows components to be replaced or combined more flexibly. |
| Best fit | A genuine subtype relationship. | An object is built from collaborating components. |

#### How does OOP improve code reusability and maintainability?

- **Inheritance and composition** can reuse existing behavior rather than duplicating it.
- **Modularity** separates responsibilities into types.
- **Encapsulation** protects state and limits unintended changes.
- **Polymorphism and abstractions** let implementations change behind stable contracts.
- These practices can make code easier to extend, test, and debug when the design fits the problem.

#### Create an employee class with properties and methods

```csharp
using System;

class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Salary { get; set; }

    public void DisplayInfo()
    {
        Console.WriteLine($"Employee ID: {Id}");
        Console.WriteLine($"Employee Name: {Name}");
        Console.WriteLine($"Employee Salary: {Salary}");
    }
}

class Program
{
    static void Main()
    {
        Employee employee = new Employee
        {
            Id = 101,
            Name = "Murad",
            Salary = 30000m
        };

        employee.DisplayInfo();
    }
}
```

### C# and .NET

#### What is the CLR?

The **Common Language Runtime (CLR)** is the runtime environment used to execute managed .NET code. It provides services such as garbage collection, exception handling, type safety, and just-in-time (JIT) compilation. Modern .NET uses CoreCLR; .NET Framework uses its own CLR implementation.

**Key responsibilities**

1. **Memory management and garbage collection:** Reclaims memory used by objects that are no longer reachable.
2. **Exception handling:** Provides a consistent mechanism for reporting and handling runtime exceptions.
3. **Type safety:** Enforces runtime rules for managed types.
4. **JIT compilation:** Compiles intermediate language (IL) into native machine code at runtime.
5. **Threading support:** Provides runtime facilities used by multithreaded applications.

#### What is exception handling?

Exception handling lets a program respond to exceptional runtime conditions rather than leaving errors unhandled.

| Keyword | Purpose |
|---|---|
| `try` | Encloses code that may throw an exception. |
| `catch` | Handles a matching exception thrown from the associated `try` block. |
| `finally` | Runs after the `try`/`catch` flow in ordinary execution, whether or not an exception occurred; often used for cleanup. |
| `throw` | Throws an exception or rethrows a caught exception. |

#### Explain `try`, `catch`, `finally`, and `throw`

- **`try`:** Contains code that may fail.
- **`catch`:** Handles an exception of a specified type.
- **`finally`:** Performs cleanup after the `try`/`catch` flow.
- **`throw`:** Raises an exception explicitly. Use `throw;` inside a `catch` block to rethrow the current exception while preserving its stack trace.

#### What is LINQ?

**Language Integrated Query (LINQ)** provides C# syntax and APIs for querying and transforming data from sources such as in-memory collections, databases, and XML.

Common operations include filtering, sorting, projection, grouping, and searching. The exact execution behavior depends on the source; for example, LINQ to Objects runs against in-memory data, while an ORM may translate a query into SQL.

#### Value types vs. reference types

A **value type** variable contains its value. Assigning it to another variable copies the value. A **reference type** variable contains a reference to an object; assigning it copies the reference, so both variables can refer to the same object.

| Value type examples | Reference type examples |
|---|---|
| `int`, `float`, `double`, `char`, `bool` | Classes, arrays, delegates, and `string` |
| User-defined `struct` and `enum` types | `object` and interface types |

The exact storage and lifetime behavior depends on context and runtime implementation; value/reference type describes C# assignment and type semantics, not simply “stack versus heap.”

#### C# vs. .NET

**C#** is a programming language. **.NET** is a development platform that provides runtimes, libraries, and tools for building and running applications.

| C# | .NET |
|---|---|
| Defines language syntax and features. | Provides runtimes, libraries, SDKs, and tools. |
| Used to write application code. | Used to build and run applications. |
| Commonly used with .NET. | Supports multiple languages, including C# and F#. |
| Example: a C# class or method. | Examples: .NET libraries, the .NET runtime, and ASP.NET Core. |

#### What is an enum, and why use it?

An **enum** is a value type that defines a set of named constants, usually backed by an integral type.

Enums can make code more readable than unexplained numeric values and help constrain a value to a known set of options. They are not a complete guarantee that only declared values can appear, because values can be cast to an enum's underlying type.

#### `string` vs. `StringBuilder`

`string` is immutable: an operation that appears to modify a string produces a new string value. `StringBuilder` is mutable and can be more efficient when repeatedly building or changing text, such as inside a loop. For a small number of concatenations, ordinary string operations are usually clearer.

### Database fundamentals

#### What is a database?

A database is an organized collection of data that can be stored, retrieved, and managed. A database management system (DBMS) provides tools for querying and changing the data, controlling access, and enforcing rules.

**Common database capabilities**

- Store and retrieve data.
- Insert, update, and delete records.
- Control access to data.
- Enforce integrity and consistency rules.
- Share data among authorized users and applications.

**Common database categories**

1. **Relational databases:** Organize data in related tables.
2. **Non-relational databases:** Use models such as documents, key-value pairs, columns, or graphs.

**Short answer:** A database is an organized collection of data used for storing, managing, and retrieving information.

#### What are DBMS and RDBMS?

A **database management system (DBMS)** is software used to create, manage, and query databases. A **relational database management system (RDBMS)** is a DBMS that organizes data in relations, commonly represented as tables, and supports relationships and constraints.

| DBMS | RDBMS |
|---|---|
| General term for software that manages databases. | A DBMS based on the relational model. |
| Data models and constraints depend on the system. | Commonly represents data in tables with rows and columns. |
| May or may not use relationships between records. | Supports relationships through keys and constraints. |
| Examples vary by data model. | Examples include PostgreSQL, MySQL, SQL Server, and Oracle Database. |

#### SQL vs. NoSQL

**SQL** is a language commonly used to query relational databases. **NoSQL** refers broadly to database systems that use non-relational data models, such as document, key-value, column-family, or graph models.

| Relational databases (often called SQL databases) | NoSQL databases |
|---|---|
| Commonly store data in related tables. | Use models such as documents, key-value pairs, columns, or graphs. |
| Often use a schema defined in advance. | Often allow flexible or evolving schemas; specific behavior varies. |
| SQL is widely used for querying. | Query methods depend on the database. |
| Relationships are commonly represented with keys and joins. | Relationships may be represented or queried differently by each model. |
| Transaction and consistency behavior is system-specific. | Transaction and consistency behavior is system-specific. |
| Examples: PostgreSQL, MySQL, SQL Server, Oracle Database. | Examples: MongoDB, Redis, Cassandra, Neo4j. |

#### What is a primary key?

A **primary key** is a column or set of columns that uniquely identifies each row in a table. Its values must be unique and cannot be `NULL`. A table has one primary-key constraint, which may contain multiple columns.

**Short answer:** A primary key uniquely identifies each row and cannot contain duplicate or `NULL` key values.

#### What is a foreign key?

A **foreign key** is a column or set of columns whose values reference a candidate key—typically a primary key or unique key—in another or the same table. It establishes a relationship and helps enforce referential integrity. Whether `NULL` is allowed depends on the column's nullability constraint.

**Short answer:** A foreign key references a key in another (or the same) table and helps maintain referential integrity.

#### What is a unique constraint?

A **unique constraint** ensures that values in a column or combination of columns are unique according to the database's rules. A table can have multiple unique constraints. How `NULL` values are treated varies by database system.

**Short answer:** A unique constraint prevents duplicate key values, with `NULL` handling depending on the database.

#### Primary key vs. foreign key vs. unique constraint

| Primary key | Foreign key | Unique constraint |
|---|---|---|
| Identifies a row in its table. | References a candidate key in a table. | Ensures values or value combinations are unique. |
| Must be unique and non-`NULL`. | May contain duplicates; `NULL` depends on column nullability. | `NULL` behavior depends on the database. |
| One primary-key constraint per table. | A table may have multiple foreign keys. | A table may have multiple unique constraints. |
| Supports entity identification. | Enforces referential integrity. | Enforces uniqueness. |

#### What is database normalization?

Database normalization organizes relational data to reduce unnecessary duplication and prevent update anomalies while preserving data integrity.

**Objectives**

- Reduce redundant data.
- Improve consistency and integrity.
- Prevent insertion, update, and deletion anomalies.
- Make data relationships easier to maintain.

**Common normal forms**

1. **First Normal Form (1NF):** Each column contains a single value for each row, and repeating groups are avoided.
2. **Second Normal Form (2NF):** The table is in 1NF, and each non-key attribute depends on the whole candidate key, not just part of a composite key.
3. **Third Normal Form (3NF):** The table is in 2NF, and non-key attributes do not depend transitively on a candidate key.

#### What is a JOIN?

A `JOIN` combines rows from tables based on a related column or join condition.

| Join type | Result |
|---|---|
| `INNER JOIN` | Rows with matching join values in both inputs. |
| `LEFT JOIN` (`LEFT OUTER JOIN`) | All rows from the left input and matching rows from the right; unmatched right-side columns are `NULL`. |
| `RIGHT JOIN` (`RIGHT OUTER JOIN`) | All rows from the right input and matching rows from the left; unmatched left-side columns are `NULL`. |
| `FULL OUTER JOIN` | Matched rows and unmatched rows from both inputs; missing-side columns are `NULL`. |

#### Explain ACID properties

ACID describes four properties commonly associated with reliable database transactions:

- **Atomicity:** A transaction is treated as a unit: its changes are committed together or rolled back together.
- **Consistency:** A transaction preserves defined database constraints and invariants.
- **Isolation:** Concurrent transactions are controlled so their effects follow the database's isolation guarantees.
- **Durability:** Once committed, changes are preserved according to the database's durability guarantees, including across failures.

### Quick exam revision

| Topic | Key point |
|---|---|
| **OOP** | Organizes software around classes and objects. |
| **Encapsulation** | Groups behavior and state and controls access. |
| **Inheritance** | Derives a type from a base type. |
| **Polymorphism** | Allows a common contract to have different implementations. |
| **Abstraction** | Exposes essential behavior and hides implementation details. |
| **Class** | Defines a type and its members. |
| **Object** | An instance of a type. |
| **Overloading** | Same method name with different parameter lists. |
| **Overriding** | Derived type replaces an overridable base implementation. |
| **Constructor** | Initializes an instance or static type data. |
| **CLR** | Runtime services for executing managed .NET code. |
| **LINQ** | C# query and transformation APIs for data sources. |
| **DBMS** | Software that manages databases. |
| **RDBMS** | A DBMS based on the relational model. |
| **Primary key** | Uniquely identifies a row. |
| **Foreign key** | References a key and helps enforce referential integrity. |
| **Unique constraint** | Ensures unique values under database-specific `NULL` rules. |
| **Normalization** | Structures relational data to reduce redundancy and anomalies. |
| **JOIN** | Combines rows using a join condition. |
| **ACID** | Atomicity, Consistency, Isolation, Durability. |

## B. SQL Query Practice

Common SQL query problems for exams, interviews, and practical preparation.

### Sample tables and assumptions

The examples use an `Employees` table with columns such as `EmployeeID`, `Name`, `DepartmentID`, and `Salary`, and a `Departments` table with `DepartmentID` and `DepartmentName`. Your actual schema, data, and SQL dialect may differ. Sample outputs below are illustrative and depend on the data in the tables.

### 1. Find the highest salary

```sql
SELECT MAX(Salary) AS HighestSalary
FROM Employees;
```

`MAX()` returns the largest non-`NULL` value in `Salary`. If there are no non-`NULL` salaries, the result is `NULL`.

### 2. Find the second-highest distinct salary

```sql
SELECT MAX(Salary) AS SecondHighestSalary
FROM Employees
WHERE Salary < (
    SELECT MAX(Salary)
    FROM Employees
);
```

The subquery finds the highest salary; the outer query finds the greatest salary below it. Duplicate top salaries do not affect the result because the outer query looks for a lower value. If there is no second distinct salary, the result is `NULL`.

### 3. Find the top 3 highest-paid employees

```sql
SELECT EmployeeID, Name, Salary
FROM Employees
ORDER BY Salary DESC, EmployeeID
LIMIT 3;
```

The ordering uses `EmployeeID` as a tie-breaker so the result is deterministic when salaries match. Without a tie-breaker, the order among employees with equal salaries is unspecified. `LIMIT` is supported by PostgreSQL and MySQL.

**SQL Server:**

```sql
SELECT TOP 3 EmployeeID, Name, Salary
FROM Employees
ORDER BY Salary DESC, EmployeeID;
```

If the requirement is to include every employee tied with the third salary, use `WITH TIES` in SQL Server or a ranking function such as `RANK()`/`DENSE_RANK()`.

### 4. Count employees in each department

```sql
SELECT DepartmentID, COUNT(*) AS TotalEmployees
FROM Employees
GROUP BY DepartmentID;
```

`GROUP BY` forms a group for each department value, and `COUNT(*)` counts rows in each group. Rows with a `NULL` department form their own group. To show departments with zero employees as well, start from `Departments` and use a `LEFT JOIN`.

### 5. Find employees earning more than 40000

```sql
SELECT *
FROM Employees
WHERE Salary > 40000;
```

`WHERE` filters rows before they are returned. Rows with a `NULL` salary do not match this condition.

### 6. Find the average salary

```sql
SELECT AVG(Salary) AS AverageSalary
FROM Employees;
```

`AVG()` calculates the average of non-`NULL` salary values. The displayed result and precision depend on the database and column type.

### 7. Find the department with the highest average salary

```sql
SELECT DepartmentID, AVG(Salary) AS AverageSalary
FROM Employees
WHERE DepartmentID IS NOT NULL
GROUP BY DepartmentID
ORDER BY AverageSalary DESC, DepartmentID
LIMIT 1;
```

The query groups employees by department, calculates each average, and returns the highest one. The `DepartmentID` tie-breaker makes the selected department deterministic if averages tie. Remove `WHERE DepartmentID IS NOT NULL` if the `NULL` group should also be considered.

**SQL Server:**

```sql
SELECT TOP 1 DepartmentID, AVG(Salary) AS AverageSalary
FROM Employees
WHERE DepartmentID IS NOT NULL
GROUP BY DepartmentID
ORDER BY AverageSalary DESC, DepartmentID;
```

### 8. Write an INNER JOIN between employees and departments

```sql
SELECT e.Name, d.DepartmentName
FROM Employees AS e
INNER JOIN Departments AS d
    ON e.DepartmentID = d.DepartmentID;
```

`INNER JOIN` returns only employees with a matching department row.

### 9. Write a LEFT JOIN between employees and departments

```sql
SELECT e.Name, d.DepartmentName
FROM Employees AS e
LEFT JOIN Departments AS d
    ON e.DepartmentID = d.DepartmentID;
```

`LEFT JOIN` returns every employee. If an employee has no matching department, `DepartmentName` is `NULL`.

### 10. Update one employee's salary

```sql
UPDATE Employees
SET Salary = 55000
WHERE EmployeeID = 1;
```

`WHERE` selects the row to update. Without it, every row in the table would be updated. Check that `EmployeeID` uniquely identifies the intended employee.

### 11. Delete an employee by ID

```sql
DELETE FROM Employees
WHERE EmployeeID = 4;
```

This deletes the row matching `EmployeeID = 4`. Without a `WHERE` clause, all rows in `Employees` are deleted (the table itself remains).

### 12. Find repeated employee names

```sql
SELECT Name, COUNT(*) AS Total
FROM Employees
GROUP BY Name
HAVING COUNT(*) > 1;
```

This finds names that occur on multiple rows; it does not necessarily mean the rows are duplicate employee records. Use the columns that define a duplicate for the specific requirement.

### 13. Find employees earning more than the average salary

```sql
SELECT *
FROM Employees
WHERE Salary > (
    SELECT AVG(Salary)
    FROM Employees
);
```

The subquery calculates the average salary; the outer query returns employees whose salary is above it. `AVG()` ignores `NULL` values.

### 14. Order employees by salary descending

```sql
SELECT *
FROM Employees
ORDER BY Salary DESC, EmployeeID;
```

`DESC` sorts salaries from highest to lowest. Add a tie-breaker such as `EmployeeID` for a stable order. `ASC` sorts from lowest to highest and is the default direction.

### 15. Find departments with more than 2 employees

```sql
SELECT DepartmentID, COUNT(*) AS TotalEmployees
FROM Employees
WHERE DepartmentID IS NOT NULL
GROUP BY DepartmentID
HAVING COUNT(*) > 2;
```

`HAVING` filters groups after aggregation. The result may contain rows or none, depending on the table data. Remove the `WHERE` condition if the group of employees with a `NULL` department should be included.

### 16. Find the minimum and maximum salary

```sql
SELECT
    MIN(Salary) AS MinimumSalary,
    MAX(Salary) AS MaximumSalary
FROM Employees;
```

`MIN()` returns the lowest non-`NULL` salary; `MAX()` returns the highest non-`NULL` salary. Either result is `NULL` when there are no non-`NULL` salary values.

### 17. Find the total salary for each department

```sql
SELECT DepartmentID, SUM(Salary) AS TotalSalary
FROM Employees
GROUP BY DepartmentID;
```

`SUM()` calculates a total for each department group. It ignores `NULL` salary values. To list departments with no employees as well, query from `Departments` with a `LEFT JOIN`.

### 18. Find employees who do not belong to a department

```sql
SELECT *
FROM Employees
WHERE DepartmentID IS NULL;
```

Use `IS NULL` to test for `NULL`; `DepartmentID = NULL` does not work because `NULL` is not compared using ordinary equality.

To find employees with a department value:

```sql
SELECT *
FROM Employees
WHERE DepartmentID IS NOT NULL;
```

### 19. Find the third-highest distinct salary

```sql
SELECT DISTINCT Salary
FROM Employees
WHERE Salary IS NOT NULL
ORDER BY Salary DESC
LIMIT 1 OFFSET 2;
```

`DISTINCT` removes duplicate salaries, `OFFSET 2` skips the first two distinct values, and `LIMIT 1` returns the next value. If fewer than three distinct non-`NULL` salaries exist, no row is returned.

**SQL Server:**

```sql
SELECT DISTINCT Salary
FROM Employees
WHERE Salary IS NOT NULL
ORDER BY Salary DESC
OFFSET 2 ROWS FETCH NEXT 1 ROW ONLY;
```

### 20. Find employees whose names start with a letter

```sql
SELECT *
FROM Employees
WHERE Name LIKE 'R%';
```

`LIKE` performs pattern matching. `%` matches zero or more characters, so `R%` matches names beginning with `R`. Case sensitivity depends on the database's collation.

| Pattern | Meaning |
|---|---|
| `'R%'` | Starts with `R`. |
| `'%R'` | Ends with `R`. |
| `'%R%'` | Contains `R`. |