# Bangladesh Army Software Programmer Written Preparation

## 100-Question Answer Guide

This guide covers core topics for a software programmer written examination, including software engineering, programming, databases, algorithms, networking, system design and security.

**Answer style:** Simple English, with definitions, key points, examples, diagrams and code where useful.

## Contents

- [Part 1: Software Engineering & System Analysis](#part-1)
- [Part 2: OOP & C#](#part-2)
- [Part 3: C#, .NET & ASP.NET Core](#part-3)
- [Part 4: Database Management System & SQL](#part-4)
- [Part 5: SQL vs NoSQL & MongoDB](#part-5)
- [Part 6: Data Structures & Algorithms](#part-6)
- [Part 7: Programming & Algorithm Writing](#part-7)
- [Part 8: Web Development & REST API](#part-8)
- [Part 9: UI/UX & Frontend Development](#part-9)
- [Part 10: Software Testing](#part-10)
- [Part 11: Computer Networking](#part-11)
- [Part 12: Simulation, System Design & Security](#part-12)

<a id="part-1"></a>

## Part 1: Software Engineering & System Analysis

### 1. What is Software Engineering? Why is it important?

Software Engineering is a systematic, disciplined and measurable approach to developing, operating, testing and maintaining software.

Importance of Software Engineering:
- Quality: Ensures reliable, efficient and maintainable software.
- Cost Management: Reduces development and maintenance costs.
- Time Management: Helps complete projects within deadlines.
- Maintainability: Makes software easier to modify and update.
- Teamwork: Provides standard processes for collaborative development.
- Reliability: Helps develop software that works correctly and consistently.
Conclusion: Software Engineering helps develop high-quality software systematically within the required time and budget.

### 2. What is SDLC? Explain its phases in order.

SDLC (Software Development Life Cycle) is a systematic process used to develop software through a series of well-defined phases.

Phases of SDLC:
1. Planning: Define project objectives, scope, budget and timeline.
2. Requirement Analysis: Gather and analyze user and system requirements.
3. Design: Design the system architecture, database, UI and software components.
4. Development: Write code to implement the system.
5. Testing: Identify and fix defects to ensure software quality.
6. Deployment: Release the software for users.
7. Maintenance: Fix bugs, update features and improve the system.
Planning

Requirement Analysis

Design

Development

Testing

Deployment

Maintenance



### 3. Describe the Waterfall Model with a diagram.

The Waterfall Model is a linear and sequential Software Development Life Cycle model where each phase is completed before the next phase begins.

Phases:
1. Requirement Analysis
2. System Design
3. Implementation
4. Testing
5. Deployment
6. Maintenance
Requirement Analysis

System Design

Implementation

Testing

Deployment

Maintenance


Advantages:
- Easy to understand and manage.
- Clearly defined phases and documentation.
- Suitable for projects with stable requirements.
Disadvantages:
- Changes are difficult after a phase is completed.
- Testing happens relatively late.
- Not suitable for projects with frequently changing requirements.

### 4. Explain the Agile Software Development Model.

Agile is an iterative and incremental software development approach where software is developed in small cycles called iterations or sprints.

Each iteration involves planning, development, testing and review. Working software is delivered incrementally, and feedback is used to improve subsequent iterations.

Agile Process:
1. Requirement gathering and backlog preparation.
2. Sprint planning.
3. Development of selected features.
4. Testing.
5. Sprint review and feedback.
6. Retrospective and next sprint.
Sprint Planning

Development + Testing

Sprint Review

Retrospective

Next Sprint (Repeat)


Advantages:
- Flexible to changing requirements.
- Frequent delivery of working software.
- Continuous user feedback.
- Early detection of defects.

### 5. Compare Waterfall and Agile Models.

| Waterfall | Agile |
| --- | --- |
| Linear and sequential model. | Iterative and incremental model. |
| Requirements are defined early. | Requirements can change during development. |
| Testing generally occurs after implementation. | Testing occurs continuously during iterations. |
| Limited customer involvement during development. | Frequent customer feedback. |
| Changes are comparatively difficult. | Changes are comparatively easier. |
| Suitable for stable requirements. | Suitable for evolving requirements. |
| Deliverables are often produced at the end. | Working software is delivered incrementally. |


### 6. What is Software Requirement Analysis?

Software Requirement Analysis is the process of collecting, analyzing, documenting and validating the requirements of a software system.

Steps of Requirement Analysis:
1. Requirement Gathering: Collect requirements from stakeholders.
2. Requirement Analysis: Examine feasibility, consistency and completeness.
3. Requirement Prioritization: Identify the most important requirements.
4. Requirement Documentation: Document requirements in an SRS.
5. Requirement Validation: Ensure requirements correctly reflect stakeholder needs.
Importance: It helps understand user needs, reduce misunderstandings, control project scope and build the correct software.

### 7. What is the difference between Functional and Non-functional Requirements?

Functional Requirements describe what a software system must do.

Examples:
- A user can log in.
- An administrator can manage users.
- A system can generate reports.
- A user can search records.
Non-functional Requirements describe how the system should perform or the quality attributes it should satisfy.

Examples:
- The system should respond within 2 seconds under specified conditions.
- The system should be secure.
- The system should support 1,000 concurrent users.
- The system should be available 99.9% of the time.

| Functional Requirements | Non-functional Requirements |
| --- | --- |
| Define system features. | Define system quality and constraints. |
| Describe system behavior. | Describe performance, security, usability, reliability, etc. |
| Example: User Login. | Example: Login response within 2 seconds. |


### 8. What is Software Requirement Specification (SRS)? What are its characteristics?

SRS (Software Requirement Specification) is a formal document that describes the functional and non-functional requirements of a software system.

Typical contents of SRS:
- Introduction and project scope.
- Functional requirements.
- Non-functional requirements.
- System interfaces.
- Constraints.
- User requirements.
- Acceptance criteria.
Characteristics of a Good SRS:
1. Correct: Reflects actual stakeholder requirements.
2. Complete: Includes all necessary requirements.
3. Clear: Easy to understand and unambiguous.
4. Consistent: Contains no conflicting requirements.
5. Verifiable: Requirements can be tested.
6. Traceable: Requirements can be traced throughout development.
7. Modifiable: Easy to update when requirements change.

### 9. What is Verification and Validation? Explain the difference.

Verification checks whether the software is being developed according to specifications, design and requirements.

Validation checks whether the developed software meets the actual needs of users.

| Verification | Validation |
| --- | --- |
| Are we building the product right? | Are we building the right product? |
| Checks specifications and implementation. | Checks whether software meets user needs. |
| Often involves reviews, inspections and static analysis. | Often involves testing and user evaluation. |
| May not require executing the software. | Commonly involves executing the software. |

Example:
- Verification: Reviewing the login code to ensure it follows the design.
- Validation: Testing whether users can successfully log in as expected.

### 10. What is MVC Architecture? Explain Model, View and Controller with a diagram.

MVC (Model-View-Controller) is a software architectural pattern that separates an application into three components: Model, View and Controller.
- Model: Manages data, business logic and application rules.
- View: Presents data to the user through the UI.
- Controller: Handles user requests, interacts with the Model and selects the appropriate View.
View
User Interface

Controller
Request Handling

Model
Data & Business Logic


Typical interaction: View sends user actions to Controller; Controller interacts with Model and returns the appropriate View.
Advantages:
- Separation of concerns.
- Easier maintenance.
- Better testability.
- Independent development of components.

<a id="part-2"></a>

## Part 2: OOP & C#

### 11. What is Object-Oriented Programming (OOP)? Explain its four fundamental principles.

OOP (Object-Oriented Programming) is a programming paradigm that organizes software around objects containing data and behavior.

The four fundamental principles are:
1. Encapsulation: Bundling data and methods together and restricting direct access to internal data.
2. Abstraction: Hiding implementation details and exposing only necessary functionality.
3. Inheritance: Allowing one class to reuse and extend another class.
4. Polymorphism: Allowing the same interface or method name to behave differently in different situations.
Advantages:
- Code reusability.
- Modularity.
- Maintainability.
- Easier extension.
- Better organization of complex software.

### 12. What is the difference between Class and Object?

Class: A class is a blueprint that defines the properties and behaviors of objects.

Object: An object is an instance of a class that contains actual data and can use the class's behaviors.

Example in C#:
class Car
{
    public string Brand;
    public void Start()
    {
        Console.WriteLine("Car started");
    }
}

class Program
{
    static void Main()
    {
        Car myCar = new Car();

        myCar.Brand = "Toyota";
        myCar.Start();
    }
}


Here, Car is the class and myCar is an object of that class.

| Class | Object |
| --- | --- |
| Blueprint or template. | Instance of a class. |
| Defines properties and methods. | Uses properties and methods. |
| Logical definition. | Represents an actual instance in memory. |


### 13. Explain Encapsulation with a C# example.

Encapsulation is the OOP principle of combining data and methods within a class and restricting direct access to internal data.

It protects data from unauthorized or invalid modification.

Example:
class BankAccount
{
    private decimal balance;

    public void Deposit(decimal amount)
    {
        if (amount > 0)
            balance += amount;
    }

    public decimal GetBalance()
    {
        return balance;
    }
}


Here, balance is private, so it cannot be directly accessed from outside the class. The Deposit() and GetBalance() methods provide controlled access.

Advantages:
- Protects data.
- Prevents invalid modifications.
- Improves maintainability.
- Supports controlled access.

### 14. Explain Abstraction with a C# example.

Abstraction is the process of hiding implementation details and exposing only the essential functionality to the user.

It can be implemented using abstract classes and interfaces in C#.

Example:
abstract class Shape
{
    public abstract double CalculateArea();
}

class Circle : Shape
{
    private double radius;

    public Circle(double radius)
    {
        this.radius = radius;
    }

    public override double CalculateArea()
    {
        return Math.PI * radius * radius;
    }
}


Here, the Shape class defines what a shape must do, while Circle provides the implementation.

Advantages:
- Reduces complexity.
- Hides implementation details.
- Improves flexibility.
- Supports modular design.

### 15. What is Inheritance? Explain its types.

Inheritance is an OOP mechanism where one class inherits properties and methods from another class.

In C#, inheritance is implemented using the : symbol.

Example:
class Animal
{
    public void Eat()
    {
        Console.WriteLine("Eating");
    }
}

class Dog : Animal
{
    public void Bark()
    {
        Console.WriteLine("Barking");
    }
}


Here, Dog inherits the Eat() method from Animal.

Types of Inheritance:
1. Single: One child class inherits from one parent class.
2. Multilevel: A class inherits from another derived class.
3. Hierarchical: Multiple child classes inherit from the same parent class.
4. Multiple: A class inherits from multiple parent classes. C# does not support multiple inheritance of classes, but it supports implementing multiple interfaces.
Animal

Dog



### 16. What is Polymorphism? Explain Compile-time and Runtime Polymorphism.

Polymorphism means "many forms". It allows the same method name or interface to behave differently depending on the context.
Compile-time Polymorphism
Compile-time polymorphism is achieved through method overloading. The compiler determines which method to call based on the method signature.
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


Runtime Polymorphism
Runtime polymorphism is achieved through method overriding using virtual and override.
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
        Console.WriteLine("Bark");
    }
}


When a Dog object is accessed through an Animal reference, the overridden Sound() method is executed.

### 17. Compare Method Overloading and Method Overriding.

| Method Overloading | Method Overriding |
| --- | --- |
| Same method name with different parameter lists. | Redefines an inherited method in a derived class. |
| Usually occurs in the same class. | Occurs between base and derived classes. |
| Compile-time polymorphism. | Runtime polymorphism. |
| Does not require virtual or override. | Usually uses virtual and override in C#. |
| Return type alone cannot distinguish overloaded methods. | The overridden method generally maintains a compatible signature. |

Example of Overloading:
int Add(int a, int b) => a + b;
int Add(int a, int b, int c) => a + b + c;


Example of Overriding:
class Parent
{
    public virtual void Show()
    {
        Console.WriteLine("Parent");
    }
}

class Child : Parent
{
    public override void Show()
    {
        Console.WriteLine("Child");
    }
}



### 18. What is the difference between Interface and Abstract Class?

Interface: Defines a contract that implementing classes must follow.

Abstract Class: A base class that can contain abstract and implemented members, state and constructors.

| Interface | Abstract Class |
| --- | --- |
| Defines a contract. | Defines a common base and partial implementation. |
| A class can implement multiple interfaces. | A class can inherit only one class. |
| Traditionally does not contain instance fields. | Can contain instance fields. |
| Cannot be instantiated. | Cannot be instantiated if abstract. |
| Supports multiple interface implementation. | Supports class inheritance. |

Example:
interface IAnimal
{
    void Sound();
}

abstract class Animal
{
    public abstract void Sound();

    public void Eat()
    {
        Console.WriteLine("Eating");
    }
}



### 19. What is the difference between Value Types and Reference Types in C#?

Value Types store their values directly within their variable or storage location. Examples include int, double, bool, char, struct and enum.

Reference Types store a reference to an object. Examples include classes, arrays, strings, interfaces and delegates.

| Value Types | Reference Types |
| --- | --- |
| Include int, bool, struct, etc. | Include classes, arrays, strings, etc. |
| Assignment typically copies the value. | Assignment copies the reference. |
| Can be stored on the stack or inline in other memory; not necessarily on the stack. | Objects are generally allocated on the managed heap. |
| Default values depend on the type. | Can be null, unless restricted by type features. |

Example:
int a = 10;
int b = a;
b = 20;

Console.WriteLine(a); // 10


When a value type is copied, the original value is not changed.

### 20. Explain Constructor, Access Modifiers, this and base keywords in C#.

Constructor: A special method that initializes an object when it is created. It has the same name as the class and no return type.
class Student
{
    public string Name;

    public Student(string name)
    {
        Name = name;
    }
}


Access Modifiers: Define the accessibility of classes and members.
- public: Accessible wherever the accessibility rules permit.
- private: Accessible only within the containing type.
- protected: Accessible within the containing type and derived types.
- internal: Accessible within the same assembly.
this keyword: Refers to the current instance of the class.
class Student
{
    private string name;

    public Student(string name)
    {
        this.name = name;
    }
}


base keyword: Refers to members of the base class.
class Parent
{
    public void Show()
    {
        Console.WriteLine("Parent");
    }
}

class Child : Parent
{
    public void Display()
    {
        base.Show();
    }
}



<a id="part-3"></a>

## Part 3: C#, .NET & ASP.NET Core

### 21. What is C# and .NET? Explain their relationship.

C# is a modern, object-oriented and strongly typed programming language developed by Microsoft.

.NET is a development platform that provides runtime, libraries, tools and frameworks for building applications.

Relationship:
- C# is a programming language used to write application code.
- .NET provides the environment and libraries for executing and developing applications.
- C# code is compiled into Intermediate Language (IL).
- The .NET runtime executes the compiled code.
Applications developed using C# and .NET:
- Web applications.
- REST APIs.
- Desktop applications.
- Cloud applications.
- Console applications.

### 22. Explain CLR, CTS, CLS and JIT Compiler.

CLR (Common Language Runtime): The execution environment of .NET that manages program execution, memory, garbage collection, exceptions and other runtime services.

CTS (Common Type System): Defines common data types and rules for using types across .NET languages.

CLS (Common Language Specification): Defines a set of rules that .NET languages should follow to support interoperability.

JIT (Just-In-Time) Compiler: Converts Intermediate Language (IL) into native machine code for execution.
C# Source Code

C# Compiler → IL

CLR

JIT Compiler

Native Machine Code



### 23. What is the difference between .NET Framework and modern .NET?

| .NET Framework | Modern .NET |
| --- | --- |
| Primarily designed for Windows. | Supports Windows, Linux and macOS. |
| Older platform. | Modern, actively developed platform. |
| Mainly used for legacy Windows applications. | Used for modern web, cloud, desktop and cross-platform applications. |
| Commonly associated with ASP.NET, Windows Forms and WPF. | Supports ASP.NET Core and other modern application frameworks. |
| Typically installed as a Windows system framework. | Can be installed or deployed using different approaches. |

Conclusion: Modern .NET is generally preferred for new cross-platform applications, while .NET Framework remains important for maintaining older applications.

### 24. What is ASP.NET Core Web API? How does it work?

ASP.NET Core Web API is a framework for developing HTTP-based APIs using .NET. It allows applications to exchange data, commonly in JSON format.

Working Process:
1. A client sends an HTTP request.
2. The request passes through the middleware pipeline.
3. Routing identifies the appropriate endpoint or controller action.
4. The controller processes the request.
5. The application may interact with services and databases.
6. The API returns an HTTP response, commonly containing JSON data.
Client (Browser / App)

HTTP Request

Middleware & Routing

Controller / Service

Database

HTTP Response (JSON)


Example:
GET /api/students


The API may return:
[
  { "id": 1, "name": "Rahim" },
  { "id": 2, "name": "Karim" }
]



### 25. What is Middleware in ASP.NET Core? Explain the Middleware Pipeline.

Middleware is a component in ASP.NET Core that handles HTTP requests and responses as they pass through the application pipeline.

Each middleware can:
- Process an incoming request.
- Pass the request to the next middleware.
- Process the outgoing response.
- Stop the pipeline and return a response.
Example middleware pipeline:
Incoming HTTP Request

Exception Handling Middleware

Authentication Middleware

Authorization Middleware

Routing / Endpoint Middleware

Outgoing HTTP Response


Example in ASP.NET Core:
var app = builder.Build();

app.UseExceptionHandler();

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();

app.Run();


Importance: Middleware helps implement authentication, authorization, logging, exception handling, routing and other request-processing tasks.

### 26. What is Dependency Injection? Explain Singleton, Scoped and Transient lifetimes.

Dependency Injection (DI) is a design technique in which an object receives its dependencies from an external source instead of creating them directly.

It reduces coupling and improves testability and maintainability.

Example:
public interface IMessageService
{
    string GetMessage();
}

public class MessageService : IMessageService
{
    public string GetMessage()
    {
        return "Hello";
    }
}


Registration:
builder.Services.AddScoped<IMessageService, MessageService>();


Service Lifetimes:

| Lifetime | Description |
| --- | --- |
| Singleton | One instance is created and shared for the lifetime of the application. |
| Scoped | One instance is created per scope, commonly per HTTP request in a web application. |
| Transient | A new instance is created each time the service is requested. |

Example:
builder.Services.AddSingleton<IMessageService, MessageService>();
builder.Services.AddScoped<IMessageService, MessageService>();
builder.Services.AddTransient<IMessageService, MessageService>();



### 27. What is REST API? Explain GET, POST, PUT, PATCH and DELETE.

REST API is an API that follows the principles of REST (Representational State Transfer) and uses HTTP to interact with resources.

| HTTP Method | Purpose | Example |
| --- | --- | --- |
| GET | Retrieve data. | GET /api/students |
| POST | Create a resource or submit data. | POST /api/students |
| PUT | Replace a resource or update it according to the API's semantics. | PUT /api/students/1 |
| PATCH | Partially update a resource. | PATCH /api/students/1 |
| DELETE | Delete a resource. | DELETE /api/students/1 |

REST Characteristics:
- Client-server architecture.
- Stateless communication.
- Resource-based URLs.
- Standard HTTP methods.
- Representation of resources, commonly using JSON.
- Cacheability where appropriate.

### 28. What is DTO? Why is it used in ASP.NET Core Web API?

DTO (Data Transfer Object) is an object used to transfer data between different layers or between a client and server.

It allows the API to control which data is received or returned without exposing the internal database entity directly.

Example:
public class StudentDto
{
    public string Name { get; set; }
    public string Email { get; set; }
}


Why DTO is used:
- Prevents unnecessary data exposure.
- Separates API contracts from database entities.
- Supports input validation.
- Reduces unnecessary data transfer.
- Makes API design more flexible.

### 29. What is Entity Framework Core? What is ORM and Database Migration?

Entity Framework Core (EF Core) is an Object-Relational Mapper (ORM) for .NET that allows developers to work with relational databases using C# objects.

ORM: Object-Relational Mapping is a technique that maps objects in programming languages to tables and records in relational databases.

Database Migration: A migration is a mechanism for applying changes to the database schema based on changes to the application's data model.

Example:
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; }
}


Example migration commands:
dotnet ef migrations add InitialCreate
dotnet ef database update


Advantages of EF Core:
- Reduces manual SQL for common operations.
- Supports LINQ queries.
- Supports database migrations.
- Supports multiple relational database providers.
- Helps integrate database operations with C#.

### 30. What is JWT Authentication? Explain Authentication and Authorization in ASP.NET Core.

JWT (JSON Web Token) is a compact token format commonly used to transmit claims between parties and support authentication or authorization in web applications.

JWT Structure:
1. Header – contains token metadata, such as the signing algorithm.
2. Payload – contains claims, such as user ID or roles.
3. Signature – verifies token integrity and authenticity.
Authentication: Determines who the user is.

Authorization: Determines what the authenticated user is allowed to do.

Typical JWT Authentication Process:
1. The user submits credentials.
2. The server validates the credentials.
3. The server issues a signed JWT.
4. The client sends the token with subsequent requests.
5. The server validates the token.
6. Authorization policies determine access to protected resources.
Example request:
Authorization: Bearer <token>


Advantages:
- Supports stateless authentication patterns.
- Can carry claims.
- Useful for API authentication.
- Supports role-based and policy-based authorization.
Security note: JWT payloads are generally encoded, not encrypted. Sensitive information should not be placed in a JWT payload unless protected appropriately.

<a id="part-4"></a>

## Part 4: Database Management System & SQL

### 31. What is DBMS and RDBMS? Compare DBMS and RDBMS.

DBMS (Database Management System) is software used to store, manage, retrieve and manipulate data.

RDBMS (Relational Database Management System) is a DBMS that stores data in tables and manages relationships between tables using relational concepts.

| DBMS | RDBMS |
| --- | --- |
| General system for managing databases. | Manages relational databases. |
| May use different data models. | Uses tables, rows and columns. |
| Relationships may not be enforced through relational constraints. | Supports relationships through keys and constraints. |
| Examples depend on the database model. | Examples include MySQL, PostgreSQL, SQL Server and Oracle. |


### 32. What is a Primary Key, Foreign Key, Candidate Key and Composite Key?

- Primary Key: A column or set of columns that uniquely identifies each record in a table.
- Foreign Key: A column or set of columns that references a key in another table or the same table.
- Candidate Key: A minimal set of columns that can uniquely identify each record.
- Composite Key: A key consisting of two or more columns used together to identify a record.
Example:

Student Table

| StudentID (PK) | Name |
| --- | --- |
| 1 | Rahim |
| 2 | Karim |

Enrollment Table

| StudentID (FK) | CourseID |
| --- | --- |
| 1 | C101 |
| 1 | C102 |
| 2 | C101 |

Here, StudentID is the Primary Key in the Student table and a Foreign Key in the Enrollment table. In the Enrollment table, StudentID and CourseID together may form a Composite Key.

### 33. Explain One-to-One, One-to-Many and Many-to-Many Relationships.

One-to-One (1:1): One record in a table is associated with at most one record in another table.

Example: One person has one passport record.

One-to-Many (1:N): One record in a table can be associated with multiple records in another table.

Example: One department has many employees.

Many-to-Many (M:N): Multiple records in one table can be associated with multiple records in another table.

Example: Many students can enroll in many courses.

A Many-to-Many relationship is commonly implemented using a junction table.
Students


Courses



Many-to-Many relationshipEnrollment (Junction Table)



### 34. What is Database Normalization? Explain 1NF, 2NF and 3NF.

Database Normalization is the process of organizing data into tables to reduce redundancy and improve data integrity.
First Normal Form (1NF)
A table is in 1NF when each cell contains a single atomic value and there are no repeating groups.
Second Normal Form (2NF)
A table is in 2NF when it is in 1NF and every non-key attribute depends on the whole candidate key, not just part of a composite key.
Third Normal Form (3NF)
A table is in 3NF when it is in 2NF and has no inappropriate transitive dependencies of non-key attributes on candidate keys.

Advantages:
- Reduces data redundancy.
- Prevents update anomalies.
- Prevents insertion anomalies.
- Prevents deletion anomalies.
- Improves data consistency.

### 35. What is a Database Transaction? Explain ACID Properties.

Database Transaction: A transaction is a logical unit of database operations that should be completed successfully as a whole or rolled back if it fails.

ACID Properties:
1. Atomicity: All operations in a transaction succeed or none of them are committed.
2. Consistency: A transaction preserves defined database constraints and integrity.
3. Isolation: Concurrent transactions are controlled to prevent inappropriate interference.
4. Durability: Committed changes survive failures according to the database's durability guarantees.
Example: Bank Transfer

If ৳1,000 is transferred from Account A to Account B:
- ৳1,000 must be deducted from Account A.
- ৳1,000 must be added to Account B.
- Both operations must succeed together.
If one operation fails, the transaction should be rolled back.

### 36. What is Database Indexing? Why is it important?

Database Index is a data structure used by a database to find records more efficiently without scanning the entire table in many situations.

Importance:
- Improves query performance.
- Speeds up searching and filtering.
- Can improve JOIN performance.
- Can help ORDER BY operations.
Disadvantages:
- Requires additional storage.
- Can slow down INSERT, UPDATE and DELETE operations because indexes may need to be maintained.
Example:
CREATE INDEX idx_student_email
ON Students(Email);


This index can help queries that search by Email.

### 37. Explain INNER JOIN, LEFT JOIN, RIGHT JOIN and FULL OUTER JOIN.

JOIN is used to combine rows from two or more tables based on a related column.
INNER JOIN
Returns rows that match in both tables.
SELECT s.Name, d.DepartmentName
FROM Students s
INNER JOIN Departments d
ON s.DepartmentID = d.DepartmentID;


LEFT JOIN
Returns all rows from the left table and matching rows from the right table. Unmatched right-side values are NULL.
SELECT s.Name, d.DepartmentName
FROM Students s
LEFT JOIN Departments d
ON s.DepartmentID = d.DepartmentID;


RIGHT JOIN
Returns all rows from the right table and matching rows from the left table.
SELECT s.Name, d.DepartmentName
FROM Students s
RIGHT JOIN Departments d
ON s.DepartmentID = d.DepartmentID;


FULL OUTER JOIN
Returns matching and non-matching rows from both tables, with NULL for missing side values.
SELECT s.Name, d.DepartmentName
FROM Students s
FULL OUTER JOIN Departments d
ON s.DepartmentID = d.DepartmentID;



### 38. What is the difference between WHERE and HAVING? Explain GROUP BY.

GROUP BY groups rows based on one or more columns.

WHERE filters individual rows before grouping.

HAVING filters groups after grouping and aggregation.

Example:
SELECT DepartmentID, AVG(Salary) AS AvgSalary
FROM Employees
WHERE Salary > 10000
GROUP BY DepartmentID
HAVING AVG(Salary) > 30000;


| WHERE | HAVING |
| --- | --- |
| Filters rows. | Filters groups. |
| Applied before grouping. | Applied after grouping. |
| Usually used with row conditions. | Commonly used with aggregate conditions. |


### 39. What is the difference between DELETE, TRUNCATE and DROP?

| DELETE | TRUNCATE | DROP |
| --- | --- | --- |
| Deletes selected or all rows. | Removes all rows from a table. | Removes the table itself. |
| Supports WHERE in common SQL implementations. | Does not normally support WHERE. | Removes table structure and data. |
| Usually row-oriented logging, depending on DBMS. | Often more efficient for removing all rows, depending on DBMS. | Removes the object. |
| Table remains. | Table remains. | Table no longer exists. |

Example:
DELETE FROM Students WHERE StudentID = 1;


TRUNCATE TABLE Students;


DROP TABLE Students;


Note: Transaction behavior, permissions, identity reset behavior and logging details can differ across database systems.

### 40. What is SQL Injection? How can it be prevented?

SQL Injection is a security vulnerability in which an attacker manipulates SQL queries through untrusted input.

Example of vulnerable code:
SELECT * FROM Users
WHERE Username = 'input'
AND Password = 'input';


If untrusted input is concatenated directly into SQL, an attacker may alter the query's logic.

Prevention:
1. Use parameterized queries.
2. Use ORM tools appropriately.
3. Validate input.
4. Avoid dynamic SQL built from untrusted strings.
5. Apply least-privilege database access.
6. Avoid exposing database error details.
Example:
string sql = "SELECT * FROM Users WHERE Email = @Email";

using SqlCommand cmd = new SqlCommand(sql, connection);
cmd.Parameters.AddWithValue("@Email", email);



### 41. Write an SQL query to find the second-highest salary.

One solution using a subquery:
SELECT MAX(Salary) AS SecondHighestSalary
FROM Employees
WHERE Salary < (
    SELECT MAX(Salary)
    FROM Employees
);


Explanation:
1. The inner query finds the highest salary.
2. The outer query considers salaries below the highest salary.
3. MAX() returns the highest value among those remaining.
This returns the second-highest distinct salary.

### 42. Write an SQL query to find the highest salary in each department.

SELECT DepartmentID, MAX(Salary) AS HighestSalary
FROM Employees
GROUP BY DepartmentID;


Explanation:
- GROUP BY DepartmentID groups employees by department.
- MAX(Salary) finds the highest salary in each group.
- The result contains one highest salary per department.

<a id="part-5"></a>

## Part 5: SQL vs NoSQL & MongoDB

### 43. What is SQL and NoSQL? Compare SQL and NoSQL Databases.

SQL Databases: Relational databases that commonly use SQL to query and manage data structured in tables.

Examples: MySQL, PostgreSQL, Microsoft SQL Server, Oracle.

NoSQL Databases: Databases designed for non-relational or alternative data models such as document, key-value, graph and column-family models.

Examples: MongoDB, Redis, Cassandra.

| SQL | NoSQL |
| --- | --- |
| Commonly stores data in relational tables. | Supports various data models. |
| Often uses fixed or explicitly managed schemas. | Often supports flexible data structures. |
| Supports relational queries and joins. | Data relationships are handled differently depending on the database. |
| Commonly supports ACID transactions. | Transaction support varies; many also support ACID transactions. |
| Useful for relational and structured data. | Useful for document, key-value, graph or other workloads. |


### 44. What is MongoDB? Explain Document, Collection and BSON.

MongoDB is a NoSQL document-oriented database that stores data in BSON documents.
- Document: A record stored as key-value data in BSON format.
- Collection: A group of documents.
- BSON: Binary JSON, a binary-encoded format used by MongoDB.
Example document:
{
  "_id": 1,
  "name": "Rahim",
  "age": 22,
  "department": "CSE"
}


Advantages:
- Flexible document structure.
- Suitable for many document-oriented applications.
- Supports indexing.
- Supports aggregation.
- Supports replication and sharding.

### 45. Compare MongoDB and PostgreSQL.

| MongoDB | PostgreSQL |
| --- | --- |
| Document-oriented database. | Relational database. |
| Stores data in BSON documents. | Stores data in relational tables. |
| Supports flexible document structures. | Uses relational schemas with rich data types. |
| Relationships can be modeled using embedding or referencing. | Relationships commonly use foreign keys and JOINs. |
| Supports document queries and aggregation. | Supports SQL, relational queries and advanced database features. |
| Suitable for document-oriented data models. | Suitable for relational, transactional and complex query workloads. |


### 46. What is the difference between Embedding and Referencing in MongoDB?

Embedding: Stores related data inside the same document.

Example:
{
  "name": "Rahim",
  "addresses": [
    { "city": "Dhaka" },
    { "city": "Jashore" }
  ]
}


Referencing: Stores a reference to another document.

Example:
{
  "name": "Rahim",
  "departmentId": 10
}


Comparison:

| Embedding | Referencing |
| --- | --- |
| Related data is stored together. | Related data is stored separately. |
| Can simplify reads of related data. | Can support independently managed records. |
| May duplicate data. | Reduces some duplication. |
| Useful for bounded related data. | Useful for shared or large related data. |


### 47. What is an Index in MongoDB? Why is it used?

Index is a data structure that helps MongoDB locate documents more efficiently.

Example:
db.students.createIndex({ email: 1 });


Importance:
- Improves query performance.
- Helps search and sorting operations.
- Can support uniqueness constraints.
- Reduces the number of documents examined in suitable queries.
Disadvantages:
- Uses additional storage.
- Adds maintenance overhead during data modification.

### 48. How would you choose between MySQL, PostgreSQL, MS SQL Server, Oracle and MongoDB for a software project?

I would select a database based on the application's data structure, transaction requirements, query complexity, scalability, security, cost and deployment environment.

| Database | Suitable considerations |
| --- | --- |
| MySQL | Common web applications and relational workloads. |
| PostgreSQL | Complex queries, relational integrity and advanced SQL capabilities. |
| MS SQL Server | Microsoft-oriented enterprise environments and SQL Server tooling. |
| Oracle | Enterprise workloads requiring Oracle's database capabilities and ecosystem. |
| MongoDB | Document-oriented data models and flexible document structures. |

Conclusion: The best database depends on the application's requirements, not simply the popularity of the database.

<a id="part-6"></a>

## Part 6: Data Structures & Algorithms

### 49. What is a Data Structure? Explain its importance in Software Development.

Data Structure is a way of organizing and storing data so that it can be accessed, processed and modified efficiently.

Types of Data Structures:
- Linear: Array, Linked List, Stack, Queue.
- Non-linear: Tree, Graph.
- Hash-based: Hash Table.
Importance:
- Efficient data storage.
- Faster searching and sorting.
- Efficient memory usage.
- Better algorithm performance.
- Helps solve complex programming problems.

### 50. Compare Array and Linked List.

| Array | Linked List |
| --- | --- |
| Stores elements in indexed positions. | Stores elements in nodes connected by links. |
| Commonly uses contiguous memory for ordinary arrays. | Nodes may be located in different memory locations. |
| Index access is generally \(O(1)\). | Access by index is generally \(O(n)\). |
| Insertion and deletion may require shifting elements. | Insertion and deletion can be efficient when the relevant node is known. |
| Often has better cache locality. | Requires additional memory for links. |


### 51. What is a Stack? Explain its operations with an example.

Stack is a linear data structure that follows the LIFO (Last In, First Out) principle.

Operations:
- Push: Adds an element to the top.
- Pop: Removes the top element.
- Peek: Returns the top element without removing it.
- IsEmpty: Checks whether the stack is empty.
Top → 30

20

10

Stack — Last In, First Out
Example: Stack of plates. The last plate placed on top is the first one removed.

Applications:
- Function call stack.
- Undo operations.
- Expression evaluation.
- Backtracking.

### 52. What is a Queue? Explain its operations with an example.

Queue is a linear data structure that follows the FIFO (First In, First Out) principle.

Operations:
- Enqueue: Adds an element to the rear.
- Dequeue: Removes an element from the front.
- Peek: Returns the front element without removing it.
- IsEmpty: Checks whether the queue is empty.
Front

10
20
30
Rear


Queue — First In, First Out
Applications:
- Printer queues.
- Task scheduling.
- BFS traversal.
- Request processing.

### 53. What is Hashing and Hash Table? Explain Collision Resolution Techniques.

Hashing is a technique that converts a key into an index using a Hash Function.

Hash Table is a data structure that stores key-value pairs using hashing for efficient access.

Collision: A collision occurs when two different keys map to the same index.

Collision Resolution Techniques:
1. Separate Chaining: Stores multiple entries in the same bucket using a linked structure or another collection.
2. Linear Probing: Searches the next available slot sequentially.
3. Quadratic Probing: Searches using quadratic increments.
4. Double Hashing: Uses a second hash function to determine the probing step.
Average Complexity:
- Search: \(O(1)\) average under suitable assumptions.
- Insert: \(O(1)\) average under suitable assumptions.
- Delete: \(O(1)\) average under suitable assumptions.
Worst-case operations may be \(O(n)\).

### 54. What is a Tree? Explain Binary Tree and Binary Search Tree (BST).

Tree: A non-linear data structure consisting of nodes connected by edges, with a hierarchical structure.

Binary Tree: A tree in which each node has at most two children.

Binary Search Tree (BST): A binary tree in which, under the usual ordering convention, values in the left subtree are smaller than the node's value and values in the right subtree are greater.
50

30

20



70

80





Applications:
- Searching.
- Sorting.
- Hierarchical data.
- File systems.
- Database indexing concepts.

### 55. What is a Graph? Explain its types.

Graph is a non-linear data structure consisting of vertices (nodes) and edges (connections) between them.

Types of Graphs:
1. Directed Graph: Edges have directions.
2. Undirected Graph: Edges have no directions.
3. Weighted Graph: Edges contain weights such as distance or cost.
4. Unweighted Graph: Edges do not contain weights for the model's purposes.
5. Connected Graph: Every pair of vertices has a path in an undirected graph.
6. Disconnected Graph: Some vertices cannot be reached from others.
7. Cyclic Graph: Contains a cycle.
8. Acyclic Graph: Contains no cycle.
Applications:
- Road networks.
- Social networks.
- Communication networks.
- Routing.
- Simulation systems.

### 56. Compare Adjacency Matrix and Adjacency List.

Adjacency Matrix: A two-dimensional matrix used to represent connections between vertices.

Adjacency List: A collection of lists that stores the neighbors of each vertex.

| Adjacency Matrix | Adjacency List |
| --- | --- |
| Uses \(O(V^2)\) space. | Uses \(O(V+E)\) space. |
| Edge lookup is \(O(1)\). | Edge lookup is generally \(O(\deg(u))\). |
| Efficient for dense graphs. | Efficient for sparse graphs. |
| Iterating neighbors takes \(O(V)\). | Iterating neighbors takes \(O(\deg(u))\). |

Conclusion: An Adjacency List is generally preferable for sparse graphs, while an Adjacency Matrix can be suitable for dense graphs.

### 57. What is Time Complexity and Space Complexity? Explain Big O Notation.

Time Complexity describes how the running time of an algorithm grows as the input size increases.

Space Complexity describes how the memory usage of an algorithm grows as the input size increases.

Big O Notation expresses an upper-bound growth rate and is commonly used to describe algorithm performance.

| Complexity | Meaning | Example |
| --- | --- | --- |
| \(O(1)\) | Constant | Array index access |
| \(O(\log n)\) | Logarithmic | Binary Search |
| \(O(n)\) | Linear | Linear Search |
| \(O(n\log n)\) | Linearithmic | Merge Sort |
| \(O(n^2)\) | Quadratic | Bubble Sort in typical worst-case analysis |

Example:
for (int i = 0; i < n; i++)
{
    Console.WriteLine(i);
}


This loop has \(O(n)\) time complexity.

### 58. Explain BFS and DFS with examples.

BFS (Breadth-First Search): Traverses a graph level by level, typically using a Queue.

DFS (Depth-First Search): Traverses a graph by exploring as far as possible along a path before backtracking, typically using recursion or a Stack.
A

B



C




D



E





BFS:
- Uses a Queue.
- Visits neighbors before moving to deeper levels.
- Finds shortest paths in unweighted graphs.
DFS:
- Uses a Stack or recursion.
- Explores deeper paths first.
- Useful for cycle detection, connected components and traversal.

| BFS | DFS |
| --- | --- |
| Queue. | Stack or recursion. |
| Level-by-level. | Depth-first. |
| Useful for shortest path in unweighted graphs. | Useful for exploring paths and graph structure. |


### 59. Explain Dijkstra's Algorithm for finding the shortest path.

Dijkstra's Algorithm is a shortest-path algorithm used to find the shortest distance from a source vertex to other vertices in a weighted graph with non-negative edge weights.

Steps:
1. Initialize the source distance to 0 and all other distances to infinity.
2. Select the unvisited vertex with the smallest known distance.
3. Relax its outgoing edges by updating neighboring distances if a shorter path is found.
4. Mark the vertex as processed.
5. Repeat until the relevant vertices are processed or no reachable unprocessed vertices remain.
Example:

A — 4 — B — 3 — C

A to C through B = \(4+3=7\).

If there is another path A to C with cost 10, Dijkstra finds the path with cost 7.

Applications:
- GPS route planning.
- Network routing.
- Shortest-path calculation.
- Simulation systems.
Important: Dijkstra's Algorithm does not work correctly for general graphs containing negative-weight edges.

### 60. Compare Linear Search and Binary Search. Explain their time complexities.

Linear Search: Searches sequentially through elements until the target is found or the collection is exhausted.

Binary Search: Searches a sorted collection by repeatedly dividing the search range into halves.

| Linear Search | Binary Search |
| --- | --- |
| Works on unsorted or sorted data. | Requires sorted data. |
| Checks elements sequentially. | Divides search space into halves. |
| \(O(n)\) worst-case time. | \(O(\log n)\) worst-case time. |
| Suitable for small or unsorted collections. | Suitable for sorted collections. |

Example Binary Search:
int[] arr = { 10, 20, 30, 40, 50 };
int target = 40;
int left = 0;
int right = arr.Length - 1;

while (left <= right)
{
    int mid = left + (right - left) / 2;

    if (arr[mid] == target)
    {
        Console.WriteLine("Found");
        break;
    }
    else if (arr[mid] < target)
        left = mid + 1;
    else
        right = mid - 1;
}



<a id="part-7"></a>

## Part 7: Programming & Algorithm Writing

### 61. Write a program to find the largest and smallest elements in an array.

using System;

class Program
{
    static void Main()
    {
        int[] arr = { 10, 25, 5, 40, 15 };

        int max = arr[0];
        int min = arr[0];

        foreach (int num in arr)
        {
            if (num > max)
                max = num;

            if (num < min)
                min = num;
        }

        Console.WriteLine("Largest: " + max);
        Console.WriteLine("Smallest: " + min);
    }
}


Explanation:
- Initialize max and min with the first element.
- Traverse the array.
- Update max if a larger value is found.
- Update min if a smaller value is found.
Time Complexity: \(O(n)\)

Space Complexity: \(O(1)\)

### 62. Write a program to find the second-largest element in an array.

using System;

class Program
{
    static void Main()
    {
        int[] arr = { 10, 25, 5, 40, 15 };

        int largest = int.MinValue;
        int second = int.MinValue;

        foreach (int num in arr)
        {
            if (num > largest)
            {
                second = largest;
                largest = num;
            }
            else if (num > second && num < largest)
            {
                second = num;
            }
        }

        if (second == int.MinValue)
            Console.WriteLine("No second distinct largest element");
        else
            Console.WriteLine("Second Largest: " + second);
    }
}


Explanation:
- Track the largest and second-largest distinct values.
- Update both when a new largest value is found.
- Otherwise, update the second-largest if the value is between the largest and second-largest.
Time Complexity: \(O(n)\)

Space Complexity: \(O(1)\)

### 63. Write a program to reverse a string and check whether it is a palindrome.

using System;

class Program
{
    static void Main()
    {
        string str = "madam";
        string reversed = "";

        for (int i = str.Length - 1; i >= 0; i--)
        {
            reversed += str[i];
        }

        Console.WriteLine("Reversed: " + reversed);

        if (str == reversed)
            Console.WriteLine("Palindrome");
        else
            Console.WriteLine("Not Palindrome");
    }
}


Explanation:
- Traverse the string from the last character to the first.
- Construct the reversed string.
- Compare the original and reversed strings.
Time Complexity: \(O(n^2)\) for repeated string concatenation in this simple implementation.

Space Complexity: \(O(n)\)

Note: A StringBuilder or character array can be used to improve the reversal implementation to linear time.

### 64. Write a program to check whether a number is prime.

using System;

class Program
{
    static void Main()
    {
        int n = 17;
        bool isPrime = true;

        if (n <= 1)
            isPrime = false;

        for (int i = 2; i <= Math.Sqrt(n) && isPrime; i++)
        {
            if (n % i == 0)
                isPrime = false;
        }

        if (isPrime)
            Console.WriteLine("Prime");
        else
            Console.WriteLine("Not Prime");
    }
}


Explanation:
- A prime number is greater than 1 and has exactly two positive divisors: 1 and itself.
- Check whether any number from 2 up to the square root divides the number.
- If no divisor is found, it is prime.
Time Complexity: \(O(\sqrt n)\)

Space Complexity: \(O(1)\)

### 65. Write a program to generate the Fibonacci Series using a loop and recursion.

Using a Loop
using System;

class Program
{
    static void Main()
    {
        int n = 10;
        int a = 0, b = 1;

        for (int i = 0; i < n; i++)
        {
            Console.Write(a + " ");

            int next = a + b;
            a = b;
            b = next;
        }
    }
}


Using Recursion
using System;

class Program
{
    static int Fibonacci(int n)
    {
        if (n <= 1)
            return n;

        return Fibonacci(n - 1) + Fibonacci(n - 2);
    }

    static void Main()
    {
        int n = 10;

        for (int i = 0; i < n; i++)
        {
            Console.Write(Fibonacci(i) + " ");
        }
    }
}


Explanation:

The Fibonacci Series begins with 0 and 1. Each subsequent number is the sum of the previous two numbers.

Complexity:
- Iterative approach: \(O(n)\) time and \(O(1)\) auxiliary space.
- Naive recursive approach: Exponential time, approximately \(O(2^n)\), and \(O(n)\) stack space.

### 66. Write a program to sort an array using Bubble Sort.

using System;

class Program
{
    static void Main()
    {
        int[] arr = { 5, 3, 8, 2, 1 };

        for (int i = 0; i < arr.Length - 1; i++)
        {
            for (int j = 0; j < arr.Length - 1 - i; j++)
            {
                if (arr[j] > arr[j + 1])
                {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }

        foreach (int num in arr)
        {
            Console.Write(num + " ");
        }
    }
}


Explanation:
- Compare adjacent elements.
- Swap them if they are in the wrong order.
- Repeat until the array is sorted.
Time Complexity: \(O(n^2)\) worst-case and average-case.

Space Complexity: \(O(1)\)

### 67. Write a program to implement Binary Search.

using System;

class Program
{
    static void Main()
    {
        int[] arr = { 10, 20, 30, 40, 50 };
        int target = 30;

        int left = 0;
        int right = arr.Length - 1;
        bool found = false;

        while (left <= right)
        {
            int mid = left + (right - left) / 2;

            if (arr[mid] == target)
            {
                found = true;
                break;
            }
            else if (arr[mid] < target)
            {
                left = mid + 1;
            }
            else
            {
                right = mid - 1;
            }
        }

        Console.WriteLine(found ? "Found" : "Not Found");
    }
}


Explanation:
- The array must be sorted.
- Find the middle element.
- If the target is greater, search the right half.
- If the target is smaller, search the left half.
- Repeat until the target is found or the search range is empty.
Time Complexity: \(O(\log n)\)

Space Complexity: \(O(1)\)

### 68. Write a program to reverse a Linked List.

using System;

class Node
{
    public int Data;
    public Node Next;

    public Node(int data)
    {
        Data = data;
    }
}

class Program
{
    static Node Reverse(Node head)
    {
        Node prev = null;
        Node current = head;

        while (current != null)
        {
            Node next = current.Next;
            current.Next = prev;
            prev = current;
            current = next;
        }

        return prev;
    }

    static void Print(Node head)
    {
        while (head != null)
        {
            Console.Write(head.Data + " ");
            head = head.Next;
        }
    }

    static void Main()
    {
        Node head = new Node(10);
        head.Next = new Node(20);
        head.Next.Next = new Node(30);

        head = Reverse(head);

        Print(head);
    }
}


Explanation:
- Store the previous node, current node and next node.
- Reverse each node's link.
- Move to the next node.
- Return the new head.
Time Complexity: \(O(n)\)

Space Complexity: \(O(1)\)

<a id="part-8"></a>

## Part 8: Web Development & REST API

### 69. What is the difference between a Website and a Web Application?

Website: A collection of web pages primarily used to display information.

Web Application: An interactive software application accessed through a web browser that allows users to perform tasks.

| Website | Web Application |
| --- | --- |
| Primarily provides information. | Provides interactive functionality. |
| Often less interactive. | Often more interactive. |
| May have limited user input. | Commonly supports user input and operations. |
| Example: A simple informational website. | Example: Online banking or an online management system. |

Note: The distinction is not absolute; modern websites often contain web application features.

### 70. Explain Client-Server Architecture with a diagram.

Client-Server Architecture is a computing model where clients request services or resources from a server.
- Client: Sends requests and displays results.
- Server: Processes requests and provides services.
- Network: Enables communication between clients and servers.
Client (Browser / Mobile App)

HTTP Request
Server (Application / API)

Database

HTTP Response
Client


Advantages:
- Centralized data and services.
- Easier management.
- Supports multiple clients.
- Enables data sharing.
- Supports centralized security and access control.

### 71. What is HTTP and HTTPS? Compare them.

HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for communication between web clients and servers.

HTTPS (HTTP Secure) is HTTP secured using TLS, providing confidentiality, integrity and server authentication through the TLS protocol and certificate system.

| HTTP | HTTPS |
| --- | --- |
| Communication is not encrypted by HTTP itself. | Communication is protected by TLS. |
| Data may be exposed if intercepted. | TLS encrypts data in transit. |
| Does not provide TLS-based server authentication. | TLS can authenticate the server using certificates. |
| Commonly uses port 80. | Commonly uses port 443. |

Importance of HTTPS:
- Protects data during transmission.
- Helps prevent tampering.
- Provides server authentication.
- Protects sensitive information.

### 72. What is an API? Explain REST API and its characteristics.

API (Application Programming Interface) is a set of rules and interfaces that allows software components to communicate with each other.

REST API is an API designed according to REST principles, using HTTP and resource-based operations.

REST Characteristics:
- Client-server architecture.
- Stateless requests.
- Resource-based structure.
- HTTP methods.
- Cacheability where appropriate.
- Uniform interface.
Example:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | /api/students | Retrieve students. |
| POST | /api/students | Create a student. |
| PUT | /api/students/1 | Replace a student. |
| PATCH | /api/students/1 | Update part of a student. |
| DELETE | /api/students/1 | Delete a student. |


### 73. What is JSON? Compare JSON and XML.

JSON (JavaScript Object Notation) is a lightweight data-interchange format used to represent structured data.

Example:
{
  "name": "Rahim",
  "age": 22,
  "department": "CSE"
}


XML (Extensible Markup Language) is a markup format used to represent structured data through tags.

Example:
<Student>
    <Name>Rahim</Name>
    <Age>22</Age>
    <Department>CSE</Department>
</Student>


| JSON | XML |
| --- | --- |
| Uses objects, arrays and key-value structures. | Uses tags and attributes. |
| Generally less verbose. | Can be more verbose. |
| Commonly used in REST APIs. | Used in various document and data exchange systems. |
| Easily supported by JavaScript. | Requires XML parsing. |


### 74. What is CORS? Why is it important in Web Development?

CORS (Cross-Origin Resource Sharing) is a browser security mechanism that allows a server to specify which origins can access its resources through browser-based cross-origin requests.

An origin consists of the scheme, host and port.

Example:
- Frontend: http://localhost:3000
- Backend: http://localhost:5000
These are different origins because their ports differ.

Importance:
- Allows controlled cross-origin access.
- Helps servers specify trusted frontend origins.
- Prevents unauthorized browser-based cross-origin access according to browser security rules.
Example ASP.NET Core configuration:
builder.Services.AddCors(options =>
{
    options.AddPolicy("FrontendPolicy", policy =>
    {
        policy.WithOrigins("http://localhost:3000")
              .AllowAnyHeader()
              .AllowAnyMethod();
    });
});

var app = builder.Build();

app.UseCors("FrontendPolicy");


Note: CORS is not a substitute for authentication, authorization or general API security.

### 75. What is the difference between Authentication and Authorization in a Web Application?

Authentication verifies the identity of a user.

Authorization determines what an authenticated user is permitted to access.

| Authentication | Authorization |
| --- | --- |
| Verifies identity. | Determines permissions. |
| Answers: Who are you? | Answers: What are you allowed to do? |
| Example: Login using credentials. | Example: Admin can delete users. |
| May use passwords, tokens or other methods. | May use roles, policies and permissions. |

Example: A user logs in successfully but cannot access an admin page because they do not have the required role.

### 76. How would you design and develop a CRUD-based Web Application using ASP.NET Core and a Database?

I would develop the application using a layered approach to separate the frontend, API, business logic and database.

Steps:
1. Requirement Analysis: Identify CRUD operations and system requirements.
2. Database Design: Design tables, relationships and constraints.
3. Frontend Development: Create user interfaces for Create, Read, Update and Delete.
4. API Development: Create ASP.NET Core Web API endpoints.
5. Business Logic: Implement validation and application rules.
6. Database Integration: Use EF Core to interact with the database.
7. Authentication: Protect the application using appropriate authentication and authorization.
8. Testing: Test endpoints, database operations and user interface.
9. Deployment: Deploy the application to the appropriate environment.
Frontend (HTML / CSS / JS)

ASP.NET Core Web API

Service / Business Logic

Entity Framework Core

Database


Example CRUD endpoints:
GET    /api/students
GET    /api/students/1
POST   /api/students
PUT    /api/students/1
DELETE /api/students/1



<a id="part-9"></a>

## Part 9: UI/UX & Frontend Development

### 77. What is UI and UX? Explain the difference.

UI (User Interface) is the visual and interactive part of a software system through which users interact with the application.

UX (User Experience) is the overall experience of a user when interacting with a product or system, including usability, efficiency, accessibility and satisfaction.

| UI | UX |
| --- | --- |
| Focuses on visual and interactive design. | Focuses on the overall user experience. |
| Includes buttons, colors, layouts and typography. | Includes usability, user flow and user satisfaction. |
| Concerned with how the interface looks and works visually. | Concerned with how easy and effective the product is to use. |

Example: In a login page, UI includes the input fields, button and layout. UX includes how easy it is to log in, understand error messages and recover a forgotten password.

### 78. What is Wireframe, Mockup and Prototype? Compare them.

Wireframe: A basic layout showing the structure and placement of UI elements.

Mockup: A static visual design showing the appearance of the interface, including colors, typography and visual details.

Prototype: An interactive model of the interface used to demonstrate user flows and interactions.

| Wireframe | Mockup | Prototype |
| --- | --- | --- |
| Shows basic layout. | Shows visual design. | Shows interactive behavior. |
| Low detail. | More visual detail. | Can simulate user interaction. |
| Focuses on structure. | Focuses on appearance. | Focuses on experience and interaction. |

Purpose: They help designers and developers understand the interface before building the final application.

### 79. What is Responsive Web Design? How can it be implemented?

Responsive Web Design is an approach to web development that allows a website to adapt its layout and content to different screen sizes and devices.

Implementation Techniques:
- Use flexible layouts.
- Use CSS Flexbox and Grid.
- Use relative units such as %, rem and vw appropriately.
- Use Media Queries.
- Use responsive images.
- Follow mobile-first design when appropriate.
Example:
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}

@media (max-width: 768px) {
    .container {
        grid-template-columns: 1fr;
    }
}


Importance: Responsive design improves usability across desktops, tablets and mobile devices.

### 80. What is the difference between HTML, CSS and JavaScript?

HTML (HyperText Markup Language) defines the structure and content of a webpage.

CSS (Cascading Style Sheets) controls the appearance and layout of a webpage.

JavaScript adds behavior, interaction and dynamic functionality to webpages.

| HTML | CSS | JavaScript |
| --- | --- | --- |
| Structure. | Presentation. | Behavior. |
| Defines elements. | Styles elements. | Manipulates elements and handles events. |
| Headings, forms, links. | Colors, layouts, fonts. | Validation, interactions, dynamic updates. |


### 81. Explain CSS Flexbox and Grid. Compare them.

Flexbox is a CSS layout system designed primarily for arranging items along one dimension, either a row or a column.

CSS Grid is a CSS layout system designed for arranging items in two dimensions, using rows and columns.

| Flexbox | Grid |
| --- | --- |
| Primarily one-dimensional. | Two-dimensional. |
| Works along a main axis and cross axis. | Works with rows and columns. |
| Useful for navigation bars and aligned components. | Useful for page layouts and structured grids. |
| Flexible alignment of items. | Control over rows and columns. |

Example Flexbox:
.container {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 10px;
}


Example Grid:
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
}



### 82. What is DOM Manipulation? Explain Event Handling in JavaScript.

DOM (Document Object Model) is a tree-like representation of an HTML document that allows JavaScript to access and modify its elements, content, attributes and structure.

DOM Manipulation: The process of modifying webpage elements through the DOM.

Event Handling: The process of responding to user or browser events such as clicks, keyboard input and form submissions.

Example:
<button id="btn">Click Me</button>
<p id="message"></p>

<script>
    document.getElementById("btn")
        .addEventListener("click", function() {
            document.getElementById("message")
                .textContent = "Hello World!";
        });
</script>


Explanation:
- getElementById() selects elements.
- addEventListener() attaches an event handler.
- textContent changes the content of an element.

<a id="part-10"></a>

## Part 10: Software Testing

### 83. What is Software Testing? Why is it important?

Software Testing is the process of evaluating software to identify defects and verify that it meets specified requirements.

Importance:
- Identifies bugs.
- Improves software quality.
- Verifies functionality.
- Improves reliability.
- Helps ensure security.
- Reduces the risk of software failures.

### 84. Explain Unit Testing, Integration Testing, System Testing and Acceptance Testing.

Unit Testing: Tests individual components or functions in isolation.

Integration Testing: Tests whether multiple components work correctly together.

System Testing: Tests the complete integrated software system against its requirements.

Acceptance Testing: Tests whether the software meets user or business acceptance criteria.

| Testing | Purpose |
| --- | --- |
| Unit | Test individual units. |
| Integration | Test interactions between components. |
| System | Test the complete system. |
| Acceptance | Verify that the system meets acceptance criteria. |


### 85. Compare Manual Testing and Automation Testing.

Manual Testing: Testers execute test cases manually without using automated test scripts to perform the testing actions.

Automation Testing: Test execution is performed using scripts and tools.

| Manual Testing | Automation Testing |
| --- | --- |
| Tests are executed manually. | Tests are executed using tools or scripts. |
| Useful for exploratory and usability testing. | Useful for repetitive and regression testing. |
| Can be time-consuming for repeated tasks. | Can reduce repetitive execution time. |
| Does not require test automation code. | Requires automation scripts and maintenance. |
| Human interaction is central. | Execution is tool-driven. |


### 86. What is Black Box Testing and White Box Testing?

Black Box Testing: Tests the functionality of software without examining its internal code structure.

White Box Testing: Tests internal logic, code paths and structure.

| Black Box Testing | White Box Testing |
| --- | --- |
| Focuses on inputs and outputs. | Focuses on internal implementation. |
| Does not require knowledge of internal code. | Requires knowledge of internal code. |
| Tests functional behavior. | Tests statements, branches, paths and logic. |
| Example: Testing login behavior. | Example: Testing code branches of login logic. |


### 87. How would you test a Login System? Write some test cases.

I would test a Login System using positive, negative, validation, security and usability test cases.

| Test Case | Input | Expected Result |
| --- | --- | --- |
| Valid login | Correct username and password. | User successfully logs in. |
| Invalid password | Correct username, wrong password. | Login fails. |
| Invalid username | Wrong username, correct password. | Login fails. |
| Empty fields | Username and password empty. | Validation message appears. |
| Missing password | Username entered, password empty. | Password validation appears. |
| Invalid format | Invalid email format. | Validation message appears. |
| Account lock policy | Repeated failed attempts. | Expected rate limit or lock policy is applied. |
| Unauthorized access | Access protected page without authentication. | Access is denied or user is redirected. |
| Logout | User logs out. | Session or authentication state is invalidated appropriately. |
| SQL Injection input | Malicious input is entered. | Input does not alter query behavior; request is safely handled. |


<a id="part-11"></a>

## Part 11: Computer Networking

### 88. Explain the seven layers of the OSI Model.

OSI (Open Systems Interconnection) Model is a conceptual networking model that divides communication into seven layers.

| Layer | Name | Function | Example |
| --- | --- | --- | --- |
| 7 | Application | Provides network services to applications. | HTTP, DNS, SMTP |
| 6 | Presentation | Data representation, encoding and related functions. | Encoding, encryption concepts |
| 5 | Session | Establishes, manages and terminates sessions. | Session management concepts |
| 4 | Transport | End-to-end transport, reliability and ports. | TCP, UDP |
| 3 | Network | Logical addressing and routing. | IP |
| 2 | Data Link | Framing and local network communication. | Ethernet, Wi-Fi link layer |
| 1 | Physical | Transmits bits through physical media. | Cable, radio signals |

7. Application

6. Presentation

5. Session

4. Transport

3. Network

2. Data Link

1. Physical



### 89. Compare TCP and UDP.

TCP (Transmission Control Protocol) is a connection-oriented transport protocol that provides reliable, ordered delivery of a byte stream.

UDP (User Datagram Protocol) is a connectionless transport protocol that provides datagram delivery without built-in reliable delivery or ordering.

| TCP | UDP |
| --- | --- |
| Connection-oriented. | Connectionless. |
| Provides reliable delivery. | Does not guarantee delivery. |
| Provides ordered delivery. | Does not guarantee ordering. |
| Retransmission and flow-control mechanisms. | No built-in retransmission or flow control. |
| Higher protocol overhead. | Lower protocol overhead. |
| Suitable for many reliable data-transfer applications. | Suitable for real-time or low-overhead applications where application needs vary. |

Examples:
- TCP: Web traffic using HTTP/1.1 or HTTP/2, email, file transfer.
- UDP: DNS queries, many real-time media applications, some gaming and transport protocols such as QUIC that operate over UDP.

### 90. Compare IPv4 and IPv6.

IPv4 is a version of the Internet Protocol that uses 32-bit addresses.

IPv6 is a newer version of the Internet Protocol that uses 128-bit addresses.

| IPv4 | IPv6 |
| --- | --- |
| 32-bit address. | 128-bit address. |
| Written in dotted decimal. | Written in hexadecimal separated by colons. |
| Smaller address space. | Much larger address space. |
| Example: 192.168.1.1 | Example: 2001:db8::1 |
| NAT is widely used in many deployments. | Designed to support a much larger address space. |

Advantages of IPv6:
- Much larger address space.
- Supports modern network design.
- Provides standardized mechanisms for address configuration.
- Supports IPsec specifications, although IPsec is not universally mandatory in all IPv6 implementations.

### 91. What is DNS? Explain how DNS works.

DNS (Domain Name System) is a distributed system that translates domain names into IP addresses and provides other DNS records.

Working Process:
1. The user enters a domain name.
2. The computer checks its DNS cache.
3. If necessary, it queries a DNS resolver.
4. The resolver may query Root, TLD and authoritative DNS servers.
5. The resolver receives the relevant DNS record.
6. The IP address is returned to the client.
7. The client can then connect to the server.
User enters example.com

Browser / OS DNS Cache

DNS Resolver

Root / TLD / Authoritative DNS (as needed)

IP Address returned



### 92. What happens when a user enters a URL into a Web Browser?

When a user enters a URL into a browser, the browser performs several steps to retrieve and display the webpage.

Steps:
1. URL Parsing: The browser identifies the scheme, hostname, path and other URL components.
2. DNS Resolution: The hostname is resolved to an IP address when needed.
3. Connection Establishment: The browser establishes a connection, using TCP or an appropriate transport such as QUIC.
4. TLS Handshake: For HTTPS, a TLS-secured connection is established.
5. HTTP Request: The browser sends an HTTP request.
6. Server Processing: The server processes the request and retrieves necessary data.
7. HTTP Response: The server returns HTML, CSS, JavaScript, images or other content.
8. Rendering: The browser parses HTML and CSS, executes JavaScript and renders the page.
9. Additional Requests: The browser fetches required resources and may execute further scripts.
URL Parsing

DNS Resolution

Connection Establishment

TLS (HTTPS)

HTTP Request

Server Processing

HTTP Response

Browser Rendering



<a id="part-12"></a>

## Part 12: Simulation, System Design & Security

### 93. What is Simulation? What is a Simulation System?

Simulation is the process of imitating the behavior of a real-world or hypothetical system using a model.

Simulation System is a software or computational system that represents entities, processes, rules and interactions to study or observe how a system behaves under different conditions.

Components of a Simulation System:
1. Model: Represents the real-world system.
2. Entities: Objects participating in the simulation.
3. State: Current condition of the simulated system.
4. Events: Occurrences that change the system's state.
5. Rules: Define how entities interact and how the system behaves.
6. Input: Initial data and scenario parameters.
7. Output: Simulation results, statistics or visualizations.
Applications:
- Training.
- Scientific research.
- Engineering.
- Traffic modelling.
- Logistics.
- Scenario analysis.

### 94. What is a War Game Simulation System? What are its possible software components?

A War Game Simulation System is a software system used to model, simulate and analyze military or strategic scenarios involving different entities, environments, resources and events.

It can help users visualize scenarios, evaluate different decisions and analyze simulated outcomes.

Possible Software Components:
1. Scenario Management: Creates, stores and manages scenarios.
2. Entity Management: Manages simulated entities and their properties.
3. Map and Geographic Module: Represents geographical locations and terrain.
4. Movement and Route Module: Calculates movement and routes.
5. Simulation Engine: Executes simulation rules and events.
6. Visualization Module: Displays simulation states and results.
7. Data Management: Stores scenarios, configuration and results.
8. Reporting Module: Generates reports and statistics.
9. User Management: Manages users and permissions.
10. Communication Module: Supports communication between software components where required.
War Game Simulation System

Scenario Management


Entity Management


Map & Geography


Simulation Engine


Visualization


Reporting



Database & Data Management



### 95. How can a software system represent different locations and connections using Graphs?

A software system can represent locations and connections using a Graph Data Structure.
- Vertices (Nodes): Represent locations.
- Edges: Represent connections between locations.
- Weights: Represent distance, time, cost or another measurable value.
For example, locations A, B and C can be represented as nodes, while roads between them can be represented as edges.
A


B


C



Example: Three locations connected by edges. Edge weights can represent distances.
Graph Representation Methods:

1. Adjacency Matrix: Uses a two-dimensional array to represent connections.

2. Adjacency List: Stores the neighboring nodes of each node.

Example Adjacency List:
A → B, C
B → A, C
C → A, B


Applications:
- Road networks.
- Route planning.
- Network modelling.
- Simulation systems.

### 96. How can a Simulation System calculate the shortest route between two locations? Explain Dijkstra's Algorithm.

A Simulation System can represent locations as vertices and connections as weighted edges in a graph. It can use Dijkstra's Algorithm to calculate the shortest path between two locations when edge weights are non-negative.

Steps of Dijkstra's Algorithm:
1. Represent the locations and connections as a weighted graph.
2. Set the source location's distance to 0.
3. Set all other distances to infinity.
4. Select the unprocessed node with the smallest known distance.
5. Update the distances of its neighboring nodes if a shorter path is found.
6. Mark the current node as processed.
7. Repeat until the destination is reached or no reachable unprocessed nodes remain.
8. Reconstruct the path using the predecessor information.
Example:

Suppose:
- A to B = 4
- B to C = 3
- A to C = 10
Possible routes from A to C:
- Direct: A → C = 10
- Through B: A → B → C = 4 + 3 = 7
A

B — Cost: 4

C — Cost: 3

Path through B has total cost 7, which is shorter than the direct cost 10.
Applications:
- Shortest-path calculations.
- Routing.
- Navigation systems.
- Graph-based simulation.
Note: Dijkstra's Algorithm is appropriate when the graph contains non-negative edge weights.

### 97. How can a system calculate distances between geographical locations using Latitude and Longitude? Explain the Haversine Formula.

Latitude indicates the angular position of a location north or south of the Equator.

Longitude indicates the angular position east or west of the Prime Meridian.

The Haversine Formula calculates the great-circle distance between two points on a spherical Earth using their latitude and longitude.

Let:
- \(\phi_1,\phi_2\) = latitudes in radians.
- \(\lambda_1,\lambda_2\) = longitudes in radians.
- \(R\) = Earth's approximate radius, commonly 6,371 km.
\[
a=\sin^2\left(\frac{\phi_2-\phi_1}{2}\right)+\cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\lambda_2-\lambda_1}{2}\right)
\]

\[
c=2\arctan2(\sqrt{a},\sqrt{1-a})
\]

\[
d=R\times c
\]

Steps:
1. Collect the latitude and longitude of both locations.
2. Convert the coordinates from degrees to radians.
3. Calculate the Haversine value \(a\).
4. Calculate the angular distance \(c\).
5. Multiply \(c\) by Earth's radius to obtain the distance.
Example:

If a system has the latitude and longitude of two locations, it can calculate their approximate straight-line surface distance using the Haversine Formula.

Applications:
- Geographic information systems.
- Distance estimation.
- Map applications.
- Location-based services.
Note: Haversine calculates an approximate great-circle distance, not a road distance. Road distances require route data and routing algorithms.

### 98. How can a Simulation System update multiple objects or entities in real time?

A Simulation System can update multiple entities using a simulation loop, event-driven processing, scheduling and appropriate data structures.

Steps:
1. Store all entities in a suitable collection.
2. Maintain the current simulation state.
3. Process events or state changes.
4. Update entity properties according to simulation rules.
5. Synchronize state when required.
6. Render or display updated state.
7. Repeat the process continuously or at scheduled intervals.
Possible approaches:
- Simulation loop.
- Event-driven architecture.
- Timer-based updates.
- Multithreading where appropriate.
- Message queues for asynchronous processing.
Example conceptual code:
while (simulationRunning)
{
    UpdateEntities();
    ProcessEvents();
    RenderSimulation();
}


Importance: It enables the system to keep the simulation state updated and provide timely visual feedback.

### 99. How would you design a Simulation System using OOP, Data Structures and Database?

I would design the system using Object-Oriented Programming, suitable data structures and a database to ensure modularity, maintainability and efficient data management.

1. OOP Design:
- Create classes for entities, locations, scenarios and events.
- Use Encapsulation to protect entity state.
- Use Abstraction to define common behaviors.
- Use Inheritance or Composition where appropriate.
- Use Polymorphism for different entity behaviors.
2. Data Structures:
- Graph: Represents connections between locations.
- Dictionary: Stores entities by unique IDs.
- Queue: Processes events in order where appropriate.
- Priority Queue: Processes scheduled events or graph search operations by priority.
- List: Stores collections of objects.
3. Database Design:

Possible tables:
- Scenarios.
- Locations.
- Connections.
- Entities.
- Events.
- Simulation Results.
- Users.
4. Application Architecture:
- Frontend for visualization and user interaction.
- Backend API for simulation logic.
- Simulation Engine for state updates.
- Database for persistence.
- Authentication and authorization for access control.
Frontend / Visualization

Backend API

Simulation Engine

Data Structures & Processing

Database


5. Testing:
- Unit Testing.
- Integration Testing.
- System Testing.
- Performance Testing.
Conclusion: This design separates responsibilities and makes the system easier to maintain, test and extend.

### 100. What is Information Security? Explain the CIA Triad and how to secure a software system.

Information Security is the practice of protecting information and systems against unauthorized access, modification, disclosure, destruction and disruption.
CIA Triad
Confidentiality
Protect information from unauthorized access.

Integrity
Protect information from unauthorized modification.

Availability
Ensure information and systems are accessible when needed.



Confidentiality: Ensures information is accessible only to authorized users.

Integrity: Ensures information is accurate and protected against unauthorized modification.

Availability: Ensures systems and information are available when required.
How to Secure a Software System
1. Authentication: Verify user identity.
2. Authorization: Restrict access based on roles and permissions.
3. Encryption: Protect sensitive data in transit and at rest where appropriate.
4. Secure Coding: Prevent common vulnerabilities such as SQL Injection and XSS.
5. Input Validation: Validate user input.
6. Password Security: Store passwords using appropriate password hashing algorithms.
7. Backup: Maintain backups and recovery procedures.
8. Logging: Record important security events.
9. Updates: Patch software and dependencies.
10. Testing: Conduct security testing and vulnerability assessment.
Conclusion: Information Security protects the confidentiality, integrity and availability of information and helps ensure the reliability and trustworthiness of software systems.
