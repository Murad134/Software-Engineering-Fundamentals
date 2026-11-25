# OOP and C# Interview / Exam Solutions

This section contains common **Object-Oriented Programming (OOP), C#, .NET, and Database** questions for **exam, interview, and practical preparation**.

---

# Object-Oriented Programming (OOP)

## What is Object-Oriented Programming (OOP)?

Object-Oriented Programming (OOP) is a programming paradigm that organizes code using **objects and classes**. It combines data and methods into objects to make programs more modular, reusable, secure, and easier to maintain.

## Four Main Principles of OOP

| Principle | Explanation |
|---|---|
| **Encapsulation** | Combines data and methods into a single unit and controls access to data. |
| **Inheritance** | Allows one class to inherit properties and methods from another class. |
| **Polymorphism** | Allows the same method or interface to behave differently in different situations. |
| **Abstraction** | Hides implementation details and shows only essential features. |

---

# What is a Class and an Object?

## 1. What is a Class?

A **Class** is a blueprint or template that defines the properties (data) and methods (behavior) of objects. It describes how objects will be created.

## 2. What is an Object?

An **Object** is an instance of a class. It has its own data and can use the methods defined in the class.

### Example (C#)

```csharp
class Car
{
    public string color;

    public void Drive()
    {
        Console.WriteLine("Car is driving");
    }
}

// Creating an object
Car myCar = new Car();
myCar.color = "Red";
myCar.Drive();
```

### Key Concepts

```text
Car → Class

myCar → Object

color → Property / Data

Drive() → Method / Behavior
```

### Real-Life Example

A **car blueprint** is a Class, and an **actual car built from that blueprint** is an Object.

---

# Difference Between Class and Object

| Class | Object |
|---|---|
| A class is a blueprint or template. | An object is an instance of a class. |
| It defines properties and methods. | It uses the properties and methods defined by the class. |
| It is a logical definition. | It is a real instance created in memory. |
| It does not represent an individual object's state. | It has its own state and behavior. |

---

# Explain the Four Pillars of OOP

The four pillars of Object-Oriented Programming (OOP) are:

1. **Encapsulation**
2. **Inheritance**
3. **Polymorphism**
4. **Abstraction**

These principles help make software reusable, secure, maintainable, and flexible.

---

## 1. Encapsulation

Encapsulation is the process of combining data and methods into a single unit (class) and restricting direct access to the data.

### Advantages

- Protects data from unauthorized access.
- Uses access modifiers such as `private` and `public`.

### Example

A bank account hides its balance and allows users to access or modify it through methods such as `deposit()` and `withdraw()`.

---

## 2. Inheritance

Inheritance is a mechanism through which one class acquires the properties and methods of another class. It helps reuse existing code.

### Key Terms

- The existing class is called the **Parent** or **Base** class.
- The new class is called the **Child** or **Derived** class.

### Example

A `Dog` class inherits common properties and methods from an `Animal` class.

---

## 3. Polymorphism

Polymorphism means **"many forms."** It allows the same method or interface to behave differently depending on the object or situation.

### Types

- **Method Overloading** → Compile-time polymorphism.
- **Method Overriding** → Runtime polymorphism.

### Example

The same `sound()` method can produce different sounds for a `Dog` and a `Cat`.

---

## 4. Abstraction

Abstraction is the process of hiding implementation details and showing only the essential features of an object.

### Advantages

- Reduces complexity.
- Focuses on what an object does rather than how it works.
- Can be achieved using abstract classes and interfaces.

### Example

We drive a car using the steering wheel and pedals without needing to understand the internal engine mechanism.

---

# What is Method Overloading?

Method Overloading is a feature of OOP where multiple methods in the same class have the same name but different parameter lists (different number, type, or order of parameters).

It is a form of **compile-time polymorphism**.

### Example (C#)

```csharp
class Calculator
{
    int Add(int a, int b)
    {
        return a + b;
    }

    int Add(int a, int b, int c)
    {
        return a + b + c;
    }
}
```

Here, the `Add()` method is overloaded because the methods have the same name but different numbers of parameters.

---

# What is Method Overriding?

Method Overriding is a feature of OOP where a child class provides its own implementation of a method already defined in the parent class.

It is a form of **runtime polymorphism**.

### Example (C#)

```csharp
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

Here, the `Dog` class overrides the `Sound()` method of the `Animal` class to provide its own implementation.

---

# Explain public, private, protected and internal

These are access modifiers in C# that control the accessibility of classes, methods, properties, and variables from different parts of a program.

| Modifier | Explanation |
|---|---|
| **public** | Can be accessed from anywhere, as long as the containing type is accessible. |
| **private** | Can be accessed only within the same class or struct. |
| **protected** | Can be accessed within the same class and its derived (child) classes. |
| **internal** | Can be accessed from anywhere within the same assembly (project). |

---

# What is the Difference Between Abstract Class and Interface?

An **Abstract Class** is a class that cannot be instantiated and can contain both implemented and abstract methods. It is used to provide common functionality to derived classes.

An **Interface** is a contract that defines methods, properties, or other members that a class must implement. Modern C# interfaces can also provide default implementations.

It is used to define common behavior across different classes.

## Difference Between Abstract Class and Interface

| Abstract Class | Interface |
|---|---|
| Declared using the `abstract` keyword. | Declared using the `interface` keyword. |
| Can contain both implemented and abstract methods. | Mainly defines a contract; can also have default implementations in modern C#. |
| Can have instance fields and constructors. | Cannot have instance fields or constructors. |
| A class can inherit only one class. | A class can implement multiple interfaces. |
| Supports access modifiers for members. | Interface members are generally public contract members, with some special access rules for default/private members. |
| Used to share common state and functionality. | Used to define common behavior or capabilities. |

---

# What is a Constructor? Explain its Types

## 1. What is a Constructor?

A constructor is a special method of a class that is automatically called when an object is created. It is used to initialize the object's data or fields.

### Characteristics

- A constructor has the same name as the class.
- It has no return type, not even `void`.
- It is automatically called when an object is created using `new`.
- A class can have multiple constructors (constructor overloading).

## 2. Types of Constructors in C#

In C#, constructors are commonly explained using these four types:

| Type | Description |
|---|---|
| **Default Constructor** | A constructor with no parameters. |
| **Parameterized Constructor** | A constructor that takes parameters to initialize values. |
| **Copy Constructor** | A constructor that creates an object by copying data from another object. |
| **Static Constructor** | A constructor that initializes static members of a class. |

---

# What is the Difference Between Composition and Inheritance?

## 1. Inheritance

Inheritance is an OOP concept where one class inherits properties and methods from another class.

It establishes an **IS-A** relationship.

### Example

A `Dog` is an `Animal`, so the `Dog` class can inherit from the `Animal` class.

---

## 2. Composition

Composition is an OOP concept where one class contains an object of another class to reuse its functionality.

It establishes a **HAS-A** relationship.

### Example

A `Car` has an `Engine`, so the `Car` class can contain an `Engine` object.

## Difference Between Inheritance and Composition

| Feature | Inheritance | Composition |
|---|---|---|
| **Relationship** | IS-A | HAS-A |
| **Definition** | One class inherits from another class. | One class contains another class's object. |
| **Code reuse** | Reuses code through inheritance. | Reuses code through object composition. |
| **Coupling** | Generally more tightly coupled. | Generally more loosely coupled. |
| **Flexibility** | Less flexible in changing behavior. | More flexible in changing behavior. |
| **Example** | Dog is an Animal. | Car has an Engine. |
| **Usage** | When a clear hierarchical relationship exists. | When building objects using different components. |

---

# How does OOP improve Code Reusability and Maintainability?

## Code Reusability

- **Inheritance:** Reuses code from existing classes.
- **Composition:** Reuses functionality using objects of other classes.
- **Less Code Duplication:** Avoids writing the same code repeatedly.

## Code Maintainability

- **Modularity:** Divides code into separate classes, making it easier to manage.
- **Encapsulation:** Protects data and reduces unwanted changes.
- **Easy Debugging:** Makes it easier to find and fix errors.
- **Easy Modification:** Makes it easier to update or extend code.

---

# Create an Employee Class with Properties and Methods (C#)

```csharp
using System;

class Employee
{
    // Properties
    public int Id { get; set; }
    public string Name { get; set; }
    public double Salary { get; set; }

    // Method
    public void DisplayInfo()
    {
        Console.WriteLine("Employee ID: " + Id);
        Console.WriteLine("Employee Name: " + Name);
        Console.WriteLine("Employee Salary: " + Salary);
    }
}

class Program
{
    static void Main()
    {
        // Create an object
        Employee emp = new Employee();

        // Set property values
        emp.Id = 101;
        emp.Name = "Murad";
        emp.Salary = 30000;

        // Call method
        emp.DisplayInfo();
    }
}
```

---

# Abstract Class vs. Interface: When Do You Use Which?

## 1. Abstract Class

An abstract class is a class that cannot be instantiated directly. It can contain both abstract and implemented methods.

### When to Use

1. When related classes share common properties and methods.
2. When you want to provide common functionality to child classes.
3. When you need constructors and instance variables.
4. When you want to enforce specific methods in child classes.

---

## 2. Interface

An interface is a contract that defines methods and properties that a class should implement.

### When to Use

1. When different classes need to follow the same contract.
2. When you need multiple interface implementation.
3. When you want to achieve loose coupling.
4. When you want to define common behavior without sharing a base class.

---

# What is CLR (Common Language Runtime)?

CLR (Common Language Runtime) is the execution engine of the **.NET Framework/.NET**. It manages the execution of .NET programs and provides a runtime environment.

## Main Responsibilities of CLR

1. **Memory Management:** Automatically manages memory allocation and deallocation.
2. **Garbage Collection:** Removes unused objects from memory.
3. **Exception Handling:** Handles runtime errors and exceptions.
4. **Security:** Provides runtime security and type safety.
5. **JIT Compilation:** Converts Intermediate Language (IL) code into machine code.
6. **Thread Management:** Manages the execution of multiple threads.

---

# What is Exception Handling?

Exception Handling is a mechanism used to handle runtime errors in a program so that the program can continue executing without crashing unexpectedly.

## Main Keywords in C#

1. **try:** Contains code that may generate an exception.
2. **catch:** Handles the exception if an error occurs.
3. **finally:** Executes whether an exception occurs or not. Commonly used for resource cleanup.
4. **throw:** Used to explicitly generate an exception.

---

# Explain try, catch, finally and throw in C#

Exception Handling is a mechanism used to handle runtime errors in a program and prevent unexpected program termination.

## 1. try

Contains code that may cause an exception (runtime error).

## 2. catch

Handles the exception that occurs inside the `try` block.

## 3. finally

Executes whether an exception occurs or not. It is commonly used for resource cleanup.

## 4. throw

Used to explicitly throw an exception.

---

# What is LINQ?

LINQ (Language Integrated Query) is a feature of C# that allows developers to query, filter, sort, and manipulate data from different data sources using a common syntax.

## Main Features of LINQ

1. **Filtering:** Retrieves data based on specific conditions.
2. **Sorting:** Arranges data in ascending or descending order.
3. **Searching:** Finds specific data from a collection.
4. **Grouping:** Groups data based on common values.
5. **Data Manipulation:** Makes it easier to work with collections and databases.

---

# What is the Difference Between Value Type and Reference Type?

## 1. Value Type

A Value Type stores the actual value directly. When assigned to another variable, a copy of the value is created.

### Examples

- `int`
- `float`
- `double`
- `char`
- `bool`
- `struct`
- `enum`

## 2. Reference Type

A Reference Type stores a reference to an object in memory. When assigned to another variable, the reference is copied, not the actual object.

### Examples

- `class`
- `string`
- `array`
- `object`
- `interface`
- `delegate`

---

# What is the Difference Between C# and .NET?

## 1. C#

C# (C-Sharp) is a modern, object-oriented programming language developed by Microsoft. It is used to write application code.

## 2. .NET

.NET is a development platform developed by Microsoft. It provides tools, libraries, and a runtime environment to build and run applications.

## Main Differences

| C# | .NET |
|---|---|
| It is a programming language. | It is a development platform. |
| Used to write application code. | Used to build and run applications. |
| Provides programming syntax and features. | Provides runtime, libraries, and tools. |
| Mainly used with the .NET platform. | Supports multiple programming languages, including C# and F#. |
| Example: C# code. | Example: ASP.NET Core, .NET libraries, CLR. |

---

# What is enum? Why Do We Use It?

Enum (Enumeration) is a user-defined value type in C# that contains a set of named constant values.

## Why Do We Use enum?

1. **Readability:** Makes code easier to read and understand.
2. **Maintainability:** Makes code easier to update and manage.
3. **Fixed Values:** Defines a fixed set of related constant values.
4. **Type Safety:** Prevents assigning unrelated values accidentally.
5. **Less Error:** Reduces mistakes caused by using numeric or string values directly.

---

# Difference Between string and StringBuilder

## 1. String

`string` is an immutable reference type in C#. Once a string is created, its value cannot be changed. Any modification creates a new string object.

## 2. StringBuilder

`StringBuilder` is a mutable class in C#. It allows us to modify a string without creating a new object every time.

---

# Database

## What is a Database?

A database is an organized collection of data that allows us to store, manage, retrieve, update, and delete information efficiently.

## Main Features of a Database

1. **Data Storage:** Stores large amounts of data in an organized way.
2. **Data Retrieval:** Helps to find and access required information quickly.
3. **Data Management:** Allows users to insert, update, and delete data.
4. **Data Security:** Protects data from unauthorized access.
5. **Data Integrity:** Maintains the accuracy and consistency of data.
6. **Data Sharing:** Allows multiple users or applications to access data.

## Types of Database

### 1. Relational Database

Stores data in tables with rows and columns.

### 2. NoSQL Database

Stores data in flexible formats such as documents, key-value pairs, and graphs.

## Short Exam Answer

A database is an organized collection of data used to store, manage, retrieve, update, and delete information efficiently. It helps maintain data security, accuracy, consistency, and easy access.

---

# What is DBMS and RDBMS? Explain the Differences

## 1. What is DBMS?

DBMS (Database Management System) is software that allows users to create, store, manage, retrieve, update, and delete data in a database.

### Main Features of DBMS

1. Stores and manages data.
2. Provides data security.
3. Supports data insertion, deletion, and updating.
4. Controls data access.
5. Helps maintain data consistency.

---

## 2. What is RDBMS?

RDBMS (Relational Database Management System) is a type of DBMS that stores data in tables consisting of rows and columns.

It uses relationships between tables through keys.

### Main Features of RDBMS

1. Stores data in tables.
2. Establishes relationships between tables.
3. Uses Primary Keys and Foreign Keys.
4. Supports SQL.
5. Maintains data integrity through constraints.

---

## 3. Difference Between DBMS and RDBMS

| DBMS | RDBMS |
|---|---|
| DBMS stands for Database Management System. | RDBMS stands for Relational Database Management System. |
| It manages data in different formats. | It stores data in tables (rows and columns). |
| Relationships between tables are not necessary. | Supports relationships between tables. |
| May not enforce relational constraints. | Supports constraints such as Primary Key and Foreign Key. |
| Generally provides less relational data integrity. | Provides stronger relational data integrity. |
| Suitable for simple data management. | Suitable for structured and relational data management. |
| Example: File-based database systems. | Example: MySQL, PostgreSQL, SQL Server, Oracle. |

---

# Difference Between SQL and NoSQL

## 1. What is SQL?

SQL (Structured Query Language) is a standard language used to store, retrieve, update, and manage data in relational databases.

SQL databases store data in tables with rows and columns.

## 2. What is NoSQL?

NoSQL (Not Only SQL) refers to non-relational databases that store data in flexible formats such as documents, key-value pairs, columns, and graphs.

## 3. Difference Between SQL and NoSQL

| SQL | NoSQL |
|---|---|
| SQL databases are relational databases. | NoSQL databases are generally non-relational databases. |
| Stores data in tables (rows and columns). | Stores data in documents, key-value pairs, graphs, etc. |
| Uses a predefined schema. | Often supports a flexible schema. |
| Uses SQL for querying data. | Query methods depend on the database. |
| Suitable for structured data. | Suitable for structured, semi-structured, and unstructured data. |
| Supports relationships using Primary and Foreign Keys. | Relationships are handled differently depending on the database. |
| Commonly emphasizes ACID transactions. | Transaction support and consistency models vary by database. |
| Example: MySQL, PostgreSQL, SQL Server, Oracle. | Example: MongoDB, Redis, Cassandra, Neo4j. |

---

# What is a Primary Key?

A Primary Key is a column or combination of columns that uniquely identifies each record in a database table.

## Main Features

1. Each record must have a unique Primary Key value.
2. It cannot contain `NULL` values.
3. A table can have only one Primary Key constraint.
4. It ensures data uniqueness and integrity.
5. It can consist of one or multiple columns.

## Short Exam Answer

A Primary Key is a column or combination of columns that uniquely identifies each record in a table. It does not allow duplicate or `NULL` values.

---

# What is a Foreign Key?

Foreign Key is a column or combination of columns in one table that references a Primary Key or a Unique Key in another table.

## Main Features

1. It establishes relationships between tables.
2. It maintains referential integrity.
3. It can contain duplicate values.
4. It can contain `NULL` values unless restricted by a `NOT NULL` constraint.
5. A table can have multiple Foreign Keys.

## Short Exam Answer

A Foreign Key is a column or combination of columns that references a key in another table. It establishes relationships between tables and maintains referential integrity.

---

# What is a Unique Key?

Unique Key is a constraint that ensures all values in a column or combination of columns are unique in a table.

## Main Features

1. It prevents duplicate values.
2. A table can have multiple Unique Key constraints.
3. `NULL` values are allowed, depending on the database system.
4. It maintains data uniqueness.
5. It can consist of one or multiple columns.

## Short Exam Answer

A Unique Key is a constraint that ensures all values in a column or combination of columns are unique. It prevents duplicate data in a table.

---

# Difference Between Primary Key, Foreign Key and Unique Key

| Primary Key | Foreign Key | Unique Key |
|---|---|---|
| Uniquely identifies each record. | Establishes relationships between tables. | Ensures unique values. |
| Does not allow `NULL` values. | Allows `NULL` unless restricted. | `NULL` handling depends on the database. |
| Does not allow duplicates. | Allows duplicate values. | Does not allow duplicate non-`NULL` values. |
| One Primary Key constraint per table. | Multiple Foreign Keys are allowed. | Multiple Unique Key constraints are allowed. |
| Maintains entity integrity. | Maintains referential integrity. | Maintains uniqueness. |

---

# What is Database Normalization?

Database Normalization is the process of organizing data in database tables to reduce data redundancy (duplicate data) and improve data integrity.

## Objectives of Database Normalization

1. **Reduce Data Redundancy:** Avoids unnecessary duplication of data.
2. **Improve Data Integrity:** Maintains data accuracy and consistency.
3. **Prevent Data Anomalies:** Prevents insertion, update, and deletion problems.
4. **Organize Data:** Divides data into properly structured tables.
5. **Improve Maintainability:** Makes database management easier.

## Types of Database Normalization

There are several normal forms.

### 1. 1NF (First Normal Form)

- Each column contains atomic (single) values.
- No repeating groups or multiple values in a single cell.

### 2. 2NF (Second Normal Form)

- Must satisfy 1NF.
- No partial dependency on a part of a candidate key.

### 3. 3NF (Third Normal Form)

- Must satisfy 2NF.
- No transitive dependency of non-key attributes on a candidate key.

---

# What is a JOIN?

JOIN is an SQL operation used to combine rows from two or more tables based on a related column between them.

## Main Features

1. Combines data from multiple tables.
2. Uses related columns to match records.
3. Helps retrieve data from multiple tables.
4. Reduces data duplication in database queries.

## Types of JOIN

### 1. INNER JOIN

Returns only matching records from both tables. Non-matching records are excluded.

### 2. LEFT JOIN (LEFT OUTER JOIN)

Returns all records from the left table and matching records from the right table.

If no match exists, `NULL` values are returned for the right table columns.

### 3. RIGHT JOIN (RIGHT OUTER JOIN)

Returns all records from the right table and matching records from the left table.

If no match exists, `NULL` values are returned for the left table columns.

### 4. FULL OUTER JOIN

Returns all records from both tables, including matching and non-matching records.

Missing values are represented by `NULL`.

---

# Explain ACID Properties

ACID stands for:

- **Atomicity**
- **Consistency**
- **Isolation**
- **Durability**

These are four important properties of database transactions that ensure data reliability and integrity.

---

## 1. Atomicity

A transaction is treated as a single unit of work.

Either all operations are completed successfully, or none of them are applied.

---

## 2. Consistency

Ensures that a transaction maintains the correctness and integrity of the database by following all defined rules and constraints.

---

## 3. Isolation

Ensures that multiple transactions execute independently without interfering with each other.

---

## 4. Durability

Ensures that once a transaction is committed, the changes are permanently saved, even after a system failure.

---

# Quick Exam Revision

| Topic | Key Point |
|---|---|
| **OOP** | Programming paradigm based on objects and classes. |
| **Encapsulation** | Bundles data and methods and controls access. |
| **Inheritance** | Allows a child class to inherit from a parent class. |
| **Polymorphism** | Same interface/method can behave differently. |
| **Abstraction** | Hides implementation details. |
| **Class** | Blueprint or template for objects. |
| **Object** | Instance of a class. |
| **Overloading** | Same method name with different parameters. |
| **Overriding** | Child class provides its own implementation of a parent method. |
| **Constructor** | Initializes an object when it is created. |
| **CLR** | Runtime execution engine of .NET. |
| **LINQ** | Query and manipulate data using C# syntax. |
| **DBMS** | Software for managing databases. |
| **RDBMS** | DBMS based on relational tables. |
| **Primary Key** | Uniquely identifies a record. |
| **Foreign Key** | Establishes relationships between tables. |
| **Unique Key** | Ensures unique values. |
| **Normalization** | Reduces redundancy and improves data integrity. |
| **JOIN** | Combines data from multiple tables. |
| **ACID** | Atomicity, Consistency, Isolation, Durability. |