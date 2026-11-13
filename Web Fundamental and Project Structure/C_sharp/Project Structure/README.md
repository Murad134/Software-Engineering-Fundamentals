# C# & .NET Backend Development Interview Preparation
## Project Folder Structure, Architecture & Interview Questions

**Technology Stack:**
- Language: C#
- Platform: .NET
- Framework: ASP.NET Core Web API
- ORM: Entity Framework Core (EF Core)
- Database: SQL Server / PostgreSQL
- Authentication: JWT
- API Testing: Postman
- Documentation: Swagger / OpenAPI

---

# 1. Complete .NET Project Folder Structure

.NET projects can use different folder structures depending on their size and architecture.

For a professional backend application, Clean Architecture is a useful approach because it separates business rules, application logic, infrastructure, and API concerns.

### Recommended Clean Architecture Structure

```text
MyDotNetProject/
│
├── MyProject.sln
│
├── src/
│   │
│   ├── MyProject.API/
│   │   ├── Controllers/
│   │   ├── Middlewares/
│   │   ├── Filters/
│   │   ├── Extensions/
│   │   ├── Properties/
│   │   ├── appsettings.json
│   │   ├── appsettings.Development.json
│   │   └── Program.cs
│   │
│   ├── MyProject.Application/
│   │   ├── Interfaces/
│   │   ├── DTOs/
│   │   ├── Services/
│   │   ├── Features/
│   │   ├── Validators/
│   │   ├── Mappings/
│   │   └── Exceptions/
│   │
│   ├── MyProject.Domain/
│   │   ├── Entities/
│   │   ├── Enums/
│   │   ├── Interfaces/
│   │   ├── ValueObjects/
│   │   └── Common/
│   │
│   └── MyProject.Infrastructure/
│       ├── Persistence/
│       │   ├── ApplicationDbContext.cs
│       │   ├── Configurations/
│       │   └── Migrations/
│       │
│       ├── Repositories/
│       ├── Services/
│       ├── Identity/
│       └── DependencyInjection.cs
│
├── tests/
│   ├── MyProject.UnitTests/
│   └── MyProject.IntegrationTests/
│
├── .gitignore
└── README.md
```

## 2. Understanding Each Project

### 2.1 MyProject.API

**English:**

The API project is the entry point of the application. It handles HTTP requests, controllers, middleware, routing, and API configuration. It communicates with the Application layer to execute business operations.

**বাংলা:**

API project হলো application-এর entry point। এখানে HTTP request, Controller, Middleware, Routing এবং API configuration পরিচালনা করা হয়। এটি Application layer-এর সঙ্গে যোগাযোগ করে।

### 2.2 MyProject.Application

**English:**

The Application layer contains application-specific business workflows and use cases. It defines service interfaces, DTOs, validators, and application services. It coordinates operations between the API, Domain, and Infrastructure layers.

**বাংলা:**

Application layer-এ application-এর বিভিন্ন use case ও workflow থাকে। এখানে DTO, Service Interface, Validator এবং Application Service রাখা হয়। এটি বিভিন্ন layer-এর কাজ coordinate করে।

### 2.3 MyProject.Domain

**English:**

The Domain layer contains the core business rules of the application. It includes entities, enums, value objects, and domain interfaces. It should remain independent of frameworks and infrastructure details.

**বাংলা:**

Domain layer হলো application-এর মূল business logic-এর জায়গা। এখানে Entity, Enum, Value Object এবং Domain Interface থাকে। এটি framework ও database-এর implementation থেকে independent রাখা হয়।

### 2.4 MyProject.Infrastructure

**English:**

The Infrastructure layer handles external technical implementations such as database access, repositories, authentication providers, and external services. It implements interfaces defined by the inner layers.

**বাংলা:**

Infrastructure layer-এ database connection, Repository implementation, authentication provider এবং external service integration থাকে। এটি Application বা Domain layer-এর প্রয়োজনীয় interface implement করে।

---

# 3. Important Folder Responsibilities

## API Layer

| Folder/File | Responsibility |
|---|---|
| Controllers/ | HTTP request and response handling |
| Middlewares/ | Request pipeline processing |
| Filters/ | Action-level cross-cutting operations |
| Extensions/ | Reusable configuration methods |
| Program.cs | Application startup and DI configuration |
| appsettings.json | Application configuration |

## Application Layer

| Folder | Responsibility |
|---|---|
| Interfaces/ | Service and repository contracts |
| DTOs/ | Data Transfer Objects |
| Services/ | Application use-case implementation |
| Features/ | Feature-based application logic |
| Validators/ | Input validation rules |
| Mappings/ | Object-to-object mapping |
| Exceptions/ | Application-specific exceptions |

## Domain Layer

| Folder | Responsibility |
|---|---|
| Entities/ | Core business objects |
| Enums/ | Fixed sets of values |
| Interfaces/ | Domain contracts |
| ValueObjects/ | Objects defined by their values |
| Common/ | Shared domain base classes |

## Infrastructure Layer

| Folder | Responsibility |
|---|---|
| Persistence/ | Database context and configuration |
| Configurations/ | EF Core entity configurations |
| Migrations/ | Database schema changes |
| Repositories/ | Database access implementations |
| Services/ | External service implementations |
| Identity/ | Authentication-related infrastructure |
| DependencyInjection.cs | Infrastructure service registration |

---

# 4. Important .NET Concepts

### 1. What is C#?

**English Answer:**

C# is a modern, object-oriented, strongly typed programming language developed by Microsoft. It runs on the .NET platform and supports features such as inheritance, interfaces, generics, asynchronous programming, and LINQ.

**বাংলা ব্যাখ্যা:**

C# হলো Microsoft-এর তৈরি একটি modern, object-oriented এবং strongly typed programming language। এটি .NET platform-এ চলে এবং OOP, Generics, LINQ ও Asynchronous Programming support করে।

### 2. What is .NET?

**English Answer:**

.NET is a free, open-source, cross-platform development platform. It provides a runtime, libraries, SDK, and tools for building web applications, APIs, desktop applications, and cloud services.

**বাংলা ব্যাখ্যা:**

.NET হলো একটি free, open-source এবং cross-platform development platform। এটি Runtime, Libraries, SDK ও Tools সরবরাহ করে। এর মাধ্যমে Web API, Desktop ও Cloud Application তৈরি করা যায়।

### 3. What is ASP.NET Core?

**English Answer:**

ASP.NET Core is a cross-platform web framework built on .NET. It is used to build REST APIs, web applications, and backend services. It supports middleware, dependency injection, routing, and authentication.

**বাংলা ব্যাখ্যা:**

ASP.NET Core হলো .NET-এর উপর তৈরি cross-platform web framework। এটি দিয়ে REST API, Web Application এবং Backend Service তৈরি করা হয়।

### 4. What is the difference between C#, .NET, and ASP.NET Core?

**English Answer:**

C# is the programming language used to write application code. .NET is the platform that provides the runtime and libraries to execute applications. ASP.NET Core is a framework within .NET for building web applications and APIs.

**বাংলা ব্যাখ্যা:**

C# হলো programming language। .NET হলো application run ও develop করার platform। ASP.NET Core হলো .NET-এর framework, যা Web Application ও API তৈরি করতে ব্যবহৃত হয়।

### 5. What is CLR?

**English Answer:**

CLR stands for Common Language Runtime. It is the execution engine of .NET that manages memory, garbage collection, exceptions, and type safety. It provides a managed execution environment for .NET applications.

**বাংলা ব্যাখ্যা:**

CLR-এর পূর্ণরূপ Common Language Runtime। এটি .NET application execute করে এবং Memory Management, Garbage Collection ও Exception Handling পরিচালনা করে।

### 6. What is Garbage Collection?

**English Answer:**

Garbage Collection is an automatic memory management mechanism in .NET. It identifies objects that are no longer reachable and reclaims their memory. It reduces the need for manual memory management.

**বাংলা ব্যাখ্যা:**

Garbage Collection হলো .NET-এর automatic memory management system। যেসব object আর ব্যবহার হচ্ছে না, সেগুলোর memory reclaim করে। এতে manually memory free করার প্রয়োজন কমে।

### 7. What is NuGet?

**English Answer:**

NuGet is the package manager for .NET. It allows developers to install and manage external libraries and dependencies. For example, Entity Framework Core and authentication libraries can be installed through NuGet.

**বাংলা ব্যাখ্যা:**

NuGet হলো .NET-এর package manager। এর মাধ্যমে external library ও dependency install এবং manage করা যায়। যেমন Entity Framework Core।

### 8. What is the difference between .NET Framework and modern .NET?

**English Answer:**

.NET Framework is the older Windows-focused implementation of .NET. Modern .NET is cross-platform and supports Windows, Linux, and macOS. New application development generally uses modern .NET.

**বাংলা ব্যাখ্যা:**

.NET Framework মূলত পুরোনো Windows-focused platform। Modern .NET Windows, Linux ও macOS-এ কাজ করে। নতুন project-এর জন্য সাধারণত modern .NET ব্যবহার করা হয়।

---

# 5. C# Object-Oriented Programming (OOP)

### 1. What are the four pillars of OOP?

**English Answer:**

The four pillars are Encapsulation, Abstraction, Inheritance, and Polymorphism. They help organize code, protect data, and support reusability. These principles make applications easier to maintain and extend.

**বাংলা ব্যাখ্যা:**

OOP-এর চারটি pillar হলো Encapsulation, Abstraction, Inheritance এবং Polymorphism। এগুলো code reusable, secure এবং maintainable করতে সাহায্য করে।

### 2. What is Encapsulation?

**English Answer:**

Encapsulation means combining data and methods inside a class while controlling access to internal data. C# uses access modifiers such as private, public, and protected to control access.

**বাংলা ব্যাখ্যা:**

Encapsulation হলো class-এর মধ্যে data ও method একসঙ্গে রাখা এবং data access control করা। C#-এ private, public ও protected ব্যবহার করা হয়।

### 3. What is Abstraction?

**English Answer:**

Abstraction hides implementation details and exposes only essential functionality. In C#, interfaces and abstract classes are commonly used to implement abstraction.

**বাংলা ব্যাখ্যা:**

Abstraction হলো implementation-এর জটিলতা লুকিয়ে শুধু প্রয়োজনীয় functionality প্রকাশ করা। C#-এ Interface ও Abstract Class ব্যবহার করা হয়।

### 4. What is Inheritance?

**English Answer:**

Inheritance allows a class to reuse properties and methods from another class. It helps reduce code duplication and supports hierarchical relationships between classes.

**বাংলা ব্যাখ্যা:**

Inheritance-এর মাধ্যমে একটি class অন্য class-এর properties ও methods ব্যবহার করতে পারে। এতে code duplication কমে এবং class-এর relationship তৈরি হয়।

### 5. What is Polymorphism?

**English Answer:**

Polymorphism allows the same method or interface to represent different behaviors. In C#, method overloading provides compile-time polymorphism, while method overriding supports runtime polymorphism.

**বাংলা ব্যাখ্যা:**

Polymorphism-এর মাধ্যমে একই method বা interface বিভিন্নভাবে কাজ করতে পারে। Overloading compile-time এবং Overriding runtime polymorphism-এর উদাহরণ।

### 6. What is the difference between Abstract Class and Interface?

**English Answer:**

An abstract class can contain fields, constructors, abstract methods, and implemented methods. An interface defines a contract that classes implement. A C# class can inherit only one class but implement multiple interfaces.

**বাংলা ব্যাখ্যা:**

Abstract Class-এ field, constructor এবং normal ও abstract method থাকতে পারে। Interface একটি contract নির্ধারণ করে। C#-এ একটি class একটিমাত্র class inherit করতে পারে, কিন্তু একাধিক interface implement করতে পারে।

### 7. What is the difference between Value Type and Reference Type?

**English Answer:**

Value types directly contain their values, while reference types contain references to objects. Examples of value types include int, bool, and struct. Examples of reference types include class, array, and string.

**বাংলা ব্যাখ্যা:**

Value Type সরাসরি value ধারণ করে। Reference Type object-এর reference ধারণ করে। যেমন int ও bool হলো Value Type, আর class ও array হলো Reference Type।

### 8. What is the difference between `const` and `readonly`?

**English Answer:**

A const field must be assigned a compile-time constant value. A readonly field can be assigned at declaration or inside a constructor. Readonly is useful when a value is determined at runtime but should not change afterward.

**বাংলা ব্যাখ্যা:**

const-এর value compile time-এ নির্ধারিত থাকতে হয়। readonly declaration অথবা constructor-এ assign করা যায়। Constructor-এর মাধ্যমে runtime-এ value নির্ধারণ করতে readonly ব্যবহার করা যায়।

### 9. What is the difference between `ref`, `out`, and `in`?

**English Answer:**

ref passes a variable by reference and requires initialization before the call. out passes a variable by reference but requires the method to assign it. in passes a reference that the method cannot use to modify the argument.

**বাংলা ব্যাখ্যা:**

ref-এ method-এর আগে variable initialize করতে হয়। out-এ method-এর ভিতরে value assign করতে হয়। in-এ reference pass হয়, কিন্তু method argument-টি modify করতে পারে না।

### 10. What is Exception Handling in C#?

**English Answer:**

Exception handling manages runtime errors using try, catch, finally, and throw. It allows applications to handle unexpected situations without abruptly terminating. Proper exception handling improves reliability.

**বাংলা ব্যাখ্যা:**

C#-এ try, catch, finally এবং throw দিয়ে Exception Handling করা হয়। এর মাধ্যমে runtime error handle করা যায় এবং application reliable রাখা যায়।

---

# 6. ASP.NET Core Web API

### 1. What is REST API?

**English Answer:**

REST is an architectural style for designing APIs around resources. ASP.NET Core allows developers to create REST APIs using HTTP methods such as GET, POST, PUT, PATCH, and DELETE.

**বাংলা ব্যাখ্যা:**

REST হলো resource-based API design করার architectural style। ASP.NET Core দিয়ে GET, POST, PUT, PATCH ও DELETE method ব্যবহার করে REST API তৈরি করা যায়।

### 2. What is a Controller in ASP.NET Core?

**English Answer:**

A Controller handles incoming HTTP requests and returns HTTP responses. It defines action methods that map to API endpoints. Controllers commonly delegate business operations to application services.

**বাংলা ব্যাখ্যা:**

Controller HTTP request গ্রহণ করে এবং response return করে। এর Action Method-গুলো API endpoint হিসেবে কাজ করে। সাধারণত business logic Service-এর কাছে পাঠায়।

### 3. What is Routing?

**English Answer:**

Routing maps incoming HTTP requests to the appropriate controller action or endpoint. ASP.NET Core supports attribute-based routing and conventional routing. Routes can include parameters and constraints.

**বাংলা ব্যাখ্যা:**

Routing incoming HTTP request-কে নির্দিষ্ট Controller বা Action Method-এর সঙ্গে connect করে। ASP.NET Core-এ Attribute Routing ও Conventional Routing ব্যবহার করা যায়।

### 4. What is Middleware in ASP.NET Core?

**English Answer:**

Middleware is software that runs in the HTTP request pipeline. Each middleware can process a request, pass control to the next middleware, or return a response directly. Examples include authentication, authorization, and exception handling.

**বাংলা ব্যাখ্যা:**

Middleware হলো HTTP request pipeline-এর অংশ। এটি request process করতে পারে, পরবর্তী middleware-এ পাঠাতে পারে অথবা response return করতে পারে। Authentication ও Authorization middleware-এর উদাহরণ।

### 5. What is Dependency Injection (DI)?

**English Answer:**

Dependency Injection is a design technique where a class receives its dependencies from an external container instead of creating them directly. ASP.NET Core has built-in dependency injection support. It improves loose coupling and testability.

**বাংলা ব্যাখ্যা:**

Dependency Injection হলো এমন technique যেখানে class নিজের dependency নিজে তৈরি না করে বাইরে থেকে গ্রহণ করে। ASP.NET Core-এ built-in DI container রয়েছে। এতে loose coupling ও testability বাড়ে।

### 6. What are the three DI lifetimes in ASP.NET Core?

**English Answer:**

Transient creates a new instance every time it is requested. Scoped creates one instance per HTTP request. Singleton creates one instance for the application lifetime.

**বাংলা ব্যাখ্যা:**

Transient প্রতিবার নতুন instance তৈরি করে। Scoped একটি HTTP request-এর মধ্যে একই instance ব্যবহার করে। Singleton পুরো application lifetime-এ একই instance ব্যবহার করে।

### 7. What is the difference between Authentication and Authorization?

**English Answer:**

Authentication verifies the identity of a user. Authorization checks whether the authenticated user has permission to perform a specific action. ASP.NET Core supports both through its security middleware.

**বাংলা ব্যাখ্যা:**

Authentication যাচাই করে user কে। Authorization যাচাই করে user কোন কাজ করার permission রাখে। ASP.NET Core-এ দুটোই security middleware-এর মাধ্যমে implement করা যায়।

### 8. What is Model Binding?

**English Answer:**

Model Binding automatically maps incoming HTTP request data to action method parameters or model objects. Data can come from route values, query strings, headers, and request bodies.

**বাংলা ব্যাখ্যা:**

Model Binding HTTP request-এর data automatically Controller-এর parameter বা model object-এ map করে। Data route, query string এবং request body থেকে আসতে পারে।

### 9. What is Model Validation?

**English Answer:**

Model Validation checks whether incoming data satisfies defined validation rules. ASP.NET Core supports attributes such as Required, StringLength, and Range. Invalid requests can return a 400 Bad Request response.

**বাংলা ব্যাখ্যা:**

Model Validation incoming data-এর validity check করে। Required, StringLength ও Range attribute ব্যবহার করা যায়। Invalid data হলে 400 Bad Request return করা যায়।

### 10. What is Swagger?

**English Answer:**

Swagger and OpenAPI tools describe and document HTTP APIs. In ASP.NET Core, OpenAPI documentation can be generated and viewed through compatible tools such as Swagger UI. Developers can inspect and test endpoints.

**বাংলা ব্যাখ্যা:**

Swagger/OpenAPI দিয়ে API documentation তৈরি ও দেখা যায়। এর মাধ্যমে developer endpoint, request, response এবং API testing সম্পর্কে জানতে পারে।

---

# 7. Entity Framework Core (EF Core)

### 1. What is Entity Framework Core?

**English Answer:**

Entity Framework Core is an Object-Relational Mapper (ORM) for .NET. It allows developers to interact with relational databases using C# objects instead of writing every SQL query manually. It supports LINQ, migrations, and change tracking.

**বাংলা ব্যাখ্যা:**

EF Core হলো .NET-এর ORM। এর মাধ্যমে C# object ব্যবহার করে relational database-এর সঙ্গে কাজ করা যায়। এটি LINQ, Migration ও Change Tracking support করে।

### 2. What is ORM?

**English Answer:**

ORM stands for Object-Relational Mapping. It maps application objects to relational database tables. It reduces repetitive SQL operations and makes database interaction more object-oriented.

**বাংলা ব্যাখ্যা:**

ORM-এর পূর্ণরূপ Object-Relational Mapping। এটি application-এর object-কে database table-এর সঙ্গে map করে। ফলে database operation সহজ হয়।

### 3. What is DbContext?

**English Answer:**

DbContext represents a session with the database in EF Core. It manages entity tracking, database queries, and saving changes. It commonly acts as the main bridge between application code and the database.

**বাংলা ব্যাখ্যা:**

DbContext হলো EF Core-এ database-এর সঙ্গে কাজ করার প্রধান class। এটি Entity Tracking, Query এবং Save Changes পরিচালনা করে।

### 4. What is DbSet?

**English Answer:**

DbSet represents a collection of entities of a particular type. It provides methods for querying and saving entities. It usually corresponds to a database table.

**বাংলা ব্যাখ্যা:**

DbSet একটি নির্দিষ্ট Entity-এর collection represent করে। এর মাধ্যমে database থেকে data query এবং save করা যায়। সাধারণত এটি database table-এর সঙ্গে সম্পর্কিত।

### 5. What is Migration in EF Core?

**English Answer:**

Migration tracks changes made to the application's data model and generates database schema updates. It helps keep the database structure synchronized with the code. Developers can apply migrations to update the database.

**বাংলা ব্যাখ্যা:**

Migration হলো model-এর পরিবর্তন অনুযায়ী database schema update করার process। এটি code ও database structure synchronize রাখতে সাহায্য করে।

### 6. What is LINQ?

**English Answer:**

LINQ stands for Language Integrated Query. It allows developers to query collections and data sources using C# syntax. EF Core translates supported LINQ expressions into database queries.

**বাংলা ব্যাখ্যা:**

LINQ-এর পূর্ণরূপ Language Integrated Query। C# syntax ব্যবহার করে collection ও database-এর data query করা যায়। EF Core supported LINQ expression-কে SQL query-তে convert করতে পারে।

### 7. What is the difference between `IEnumerable` and `IQueryable`?

**English Answer:**

IEnumerable is used to enumerate data in memory or through an iterator. IQueryable represents a query that can be composed and translated by a provider, such as EF Core. With EF Core, filtering on IQueryable can execute at the database level.

**বাংলা ব্যাখ্যা:**

IEnumerable সাধারণত data enumerate করতে ব্যবহৃত হয়। IQueryable query compose করে database provider-এর মাধ্যমে execute করতে পারে। EF Core-এ IQueryable ব্যবহার করে database level-এ filtering করা যায়।

### 8. What is the difference between Eager Loading and Lazy Loading?

**English Answer:**

Eager Loading retrieves related data as part of the initial query, commonly using Include(). Lazy Loading retrieves related data when the navigation property is accessed, if configured. Eager Loading gives more predictable query behavior.

**বাংলা ব্যাখ্যা:**

Eager Loading-এ মূল query-এর সঙ্গে related data আনা হয়, সাধারণত Include() দিয়ে। Lazy Loading-এ navigation property access করার সময় related data load হয়।

### 9. What is Change Tracking?

**English Answer:**

Change Tracking is an EF Core feature that monitors modifications made to tracked entities. When SaveChanges is called, EF Core generates the necessary database operations. It helps manage inserts, updates, and deletes.

**বাংলা ব্যাখ্যা:**

Change Tracking হলো EF Core-এর feature, যা Entity-এর পরিবর্তন track করে। SaveChanges() call করলে প্রয়োজনীয় Insert, Update ও Delete operation execute করে।

### 10. What is the difference between Code First and Database First?

**English Answer:**

In Code First, developers define entity classes and configurations in code, then generate database schema using migrations. In Database First, an existing database schema is used to generate entity classes and a DbContext.

**বাংলা ব্যাখ্যা:**

Code First-এ আগে C# Entity ও configuration তৈরি করে Migration-এর মাধ্যমে database তৈরি করা হয়। Database First-এ existing database থেকে Entity ও DbContext generate করা হয়।

---

# 8. Repository Pattern & Clean Architecture

### 1. What is Repository Pattern?

**English Answer:**

Repository Pattern abstracts data access logic behind an interface. It separates business operations from database implementation details. It can improve testability, although EF Core's DbContext already provides repository-like and unit-of-work capabilities.

**বাংলা ব্যাখ্যা:**

Repository Pattern database access logic-কে interface-এর আড়ালে রাখে। এতে business logic সরাসরি database implementation-এর ওপর নির্ভর করে না। তবে EF Core DbContext নিজেও repository ও unit-of-work-এর মতো সুবিধা দেয়।

### 2. What is Clean Architecture?

**English Answer:**

Clean Architecture organizes an application into layers with clear responsibilities and dependency rules. Business rules remain independent of external frameworks and databases. This improves maintainability and testability.

**বাংলা ব্যাখ্যা:**

Clean Architecture application-কে আলাদা responsibility-সহ layer-এ ভাগ করে। Business logic-কে database ও framework থেকে independent রাখা হয়। এতে maintainability ও testability বাড়ে।

### 3. What is Separation of Concerns?

**English Answer:**

Separation of Concerns means dividing an application into components with distinct responsibilities. For example, controllers handle HTTP communication, services handle application logic, and repositories handle data access.

**বাংলা ব্যাখ্যা:**

Separation of Concerns হলো application-এর কাজগুলো আলাদা responsibility অনুযায়ী ভাগ করা। যেমন Controller HTTP request, Service business logic এবং Repository data access handle করে।

### 4. What is DTO?

**English Answer:**

DTO stands for Data Transfer Object. It carries selected data between application layers or across API boundaries. DTOs help avoid exposing internal database entities directly to API clients.

**বাংলা ব্যাখ্যা:**

DTO-এর পূর্ণরূপ Data Transfer Object। এটি application-এর বিভিন্ন layer বা API-এর মধ্যে data transfer করে। Database Entity সরাসরি client-কে expose না করতে সাহায্য করে।

### 5. What is the difference between Entity and DTO?

**English Answer:**

An Entity represents a domain object and may be mapped to a database table. A DTO represents the data required for a particular request or response. They serve different purposes and should not always have the same structure.

**বাংলা ব্যাখ্যা:**

Entity application-এর domain object represent করে এবং database-এর সঙ্গে map হতে পারে। DTO নির্দিষ্ট request বা response-এর প্রয়োজনীয় data বহন করে। দুটির structure এক হওয়া বাধ্যতামূলক নয়।

### 6. What is AutoMapper?

**English Answer:**

AutoMapper is a library that maps properties between different object types. It is commonly used to convert entities into DTOs and vice versa. It reduces repetitive mapping code.

**বাংলা ব্যাখ্যা:**

AutoMapper একটি library, যা এক ধরনের object থেকে অন্য ধরনের object-এ property map করে। Entity থেকে DTO এবং DTO থেকে Entity convert করতে ব্যবহার করা হয়।

---

# 9. Authentication & Security in .NET

### 1. What is JWT Authentication in ASP.NET Core?

**English Answer:**

JWT authentication uses signed tokens to verify user identity across API requests. ASP.NET Core validates the token through authentication middleware. Authorization policies then determine which resources the user can access.

**বাংলা ব্যাখ্যা:**

JWT Authentication-এ signed token ব্যবহার করে user-এর identity verify করা হয়। ASP.NET Core authentication middleware token যাচাই করে। এরপর authorization policy access control করে।

### 2. What is the difference between Access Token and Refresh Token?

**English Answer:**

An Access Token is used to access protected resources and usually has a short lifetime. A Refresh Token is used to obtain a new Access Token without requiring the user to log in again. Refresh tokens need secure storage, rotation, and revocation controls.

**বাংলা ব্যাখ্যা:**

Access Token protected API access করতে ব্যবহৃত হয় এবং সাধারণত এর lifetime কম। Refresh Token দিয়ে নতুন Access Token পাওয়া যায়। Refresh Token secure রাখা ও revoke করার ব্যবস্থা থাকতে হয়।

### 3. What is Role-Based Authorization?

**English Answer:**

Role-Based Authorization controls access based on assigned user roles. ASP.NET Core supports role-based authorization using attributes such as Authorize(Roles = "Admin"). It prevents users from accessing operations outside their permissions.

**বাংলা ব্যাখ্যা:**

Role-Based Authorization-এ user-এর role অনুযায়ী permission নির্ধারণ করা হয়। ASP.NET Core-এ Authorize attribute দিয়ে Admin, User ইত্যাদি role-based access control করা যায়।

### 4. What is Password Hashing?

**English Answer:**

Password hashing converts a password into a one-way cryptographic hash. Secure password storage should use a password-hashing algorithm such as PBKDF2, bcrypt, or Argon2 with appropriate parameters. Passwords should never be stored in plain text.

**বাংলা ব্যাখ্যা:**

Password Hashing হলো password-কে one-way hash-এ convert করা। PBKDF2, bcrypt বা Argon2-এর মতো algorithm ব্যবহার করা যায়। Database-এ কখনো plain-text password রাখা উচিত নয়।

### 5. How do you secure an ASP.NET Core Web API?

**English Answer:**

I use authentication and authorization, validate incoming data, and enforce HTTPS. I also protect secrets, apply appropriate CORS policies, and use parameterized database operations through EF Core. Logging and rate limiting can further improve security.

**বাংলা ব্যাখ্যা:**

ASP.NET Core API secure করতে Authentication, Authorization, Input Validation ও HTTPS ব্যবহার করি। Secrets secure রাখি, CORS configure করি এবং প্রয়োজন অনুযায়ী rate limiting ও logging ব্যবহার করি।

---

# 10. Database & SQL Interview Questions

### 1. What is SQL Server?

**English Answer:**

Microsoft SQL Server is a relational database management system developed by Microsoft. It stores structured data in tables and supports SQL queries, transactions, indexing, and security features.

**বাংলা ব্যাখ্যা:**

SQL Server হলো Microsoft-এর relational database management system। এটি table আকারে structured data সংরক্ষণ করে এবং SQL query, transaction ও indexing support করে।

### 2. What is the difference between SQL Server and PostgreSQL?

**English Answer:**

Both are relational database systems that support SQL and transactions. SQL Server is developed by Microsoft, while PostgreSQL is an open-source database known for extensibility and standards compliance. The choice depends on application requirements and infrastructure.

**বাংলা ব্যাখ্যা:**

SQL Server ও PostgreSQL দুটোই relational database। SQL Server Microsoft-এর এবং PostgreSQL open-source। Project-এর requirements ও infrastructure অনুযায়ী নির্বাচন করতে হয়।

### 3. What is a Primary Key?

**English Answer:**

A Primary Key uniquely identifies each row in a database table. It must contain unique, non-null values. A table generally has one primary key, which can consist of multiple columns.

**বাংলা ব্যাখ্যা:**

Primary Key table-এর প্রতিটি row uniquely identify করে। এতে duplicate বা NULL value থাকতে পারে না। একাধিক column মিলেও composite primary key তৈরি করা যায়।

### 4. What is a Foreign Key?

**English Answer:**

A Foreign Key creates a relationship between two tables by referencing a candidate key, commonly a primary key, in another table. It helps maintain referential integrity between related records.

**বাংলা ব্যাখ্যা:**

Foreign Key একটি table-এর সঙ্গে অন্য table-এর relationship তৈরি করে। এটি অন্য table-এর Primary Key বা candidate key reference করে।

### 5. What are ACID Properties?

**English Answer:**

ACID stands for Atomicity, Consistency, Isolation, and Durability. These properties ensure reliable database transactions. They help prevent incomplete or inconsistent data updates.

**বাংলা ব্যাখ্যা:**

ACID হলো Atomicity, Consistency, Isolation এবং Durability। এগুলো database transaction-কে reliable রাখে এবং data consistency নিশ্চিত করে।

### 6. What is Database Indexing?

**English Answer:**

Indexing improves data retrieval performance by creating an additional data structure for faster lookups. It reduces the need for full table scans. However, indexes require storage and increase write overhead.

**বাংলা ব্যাখ্যা:**

Indexing data দ্রুত খুঁজে পেতে সাহায্য করে। এতে Full Table Scan-এর প্রয়োজন কমে। তবে index storage নেয় এবং write operation-এর খরচ বাড়ায়।

---

# 11. Asynchronous Programming in C#

### 1. What is Asynchronous Programming?

**English Answer:**

Asynchronous programming allows an application to perform operations without blocking the current thread while waiting for completion. It is particularly useful for I/O operations such as database and HTTP requests.

**বাংলা ব্যাখ্যা:**

Asynchronous Programming-এর মাধ্যমে কোনো operation শেষ হওয়ার অপেক্ষায় thread block না করে অন্য কাজ করা যায়। Database ও HTTP request-এর মতো I/O operation-এ এটি গুরুত্বপূর্ণ।

### 2. What are async and await?

**English Answer:**

async and await are C# keywords used to write asynchronous code in a readable way. The await keyword asynchronously waits for a Task to complete without blocking the current thread. It is commonly used for database and API operations.

**বাংলা ব্যাখ্যা:**

async ও await ব্যবহার করে asynchronous code সহজভাবে লেখা যায়। await কোনো Task complete হওয়ার জন্য asynchronously অপেক্ষা করে, current thread block না করে।

### 3. What is Task in C#?

**English Answer:**

Task represents an asynchronous operation that may complete in the future. Task can represent an operation without a result, while Task<T> represents an operation that returns a value of type T.

**বাংলা ব্যাখ্যা:**

Task হলো asynchronous operation-এর representation। Task result ছাড়া operation বোঝায় এবং Task<T> নির্দিষ্ট type-এর result return করে।

### 4. What is the difference between async and multithreading?

**English Answer:**

Asynchronous programming allows operations to progress without blocking a thread while waiting. Multithreading involves using multiple threads to execute work. Asynchronous I/O does not necessarily require creating a new thread.

**বাংলা ব্যাখ্যা:**

Asynchronous programming অপেক্ষার সময় thread block হওয়া এড়ায়। Multithreading-এ একাধিক thread ব্যবহার করা হয়। Asynchronous I/O করার জন্য সবসময় নতুন thread তৈরি করতে হয় না।

---

# 12. Testing & API Development

### 1. What is Unit Testing?

**English Answer:**

Unit Testing verifies individual methods or small components in isolation. It helps identify bugs early and ensures that code behaves as expected. xUnit, NUnit, and MSTest are common .NET testing frameworks.

**বাংলা ব্যাখ্যা:**

Unit Testing-এ ছোট method বা component আলাদাভাবে test করা হয়। এতে bug দ্রুত ধরা যায়। .NET-এ xUnit, NUnit ও MSTest ব্যবহার করা হয়।

### 2. What is Integration Testing?

**English Answer:**

Integration Testing verifies whether multiple components work correctly together. For example, an API endpoint can be tested with its database interactions and authentication pipeline. It helps identify integration issues.

**বাংলা ব্যাখ্যা:**

Integration Testing-এ একাধিক component একসঙ্গে ঠিকভাবে কাজ করছে কি না পরীক্ষা করা হয়। যেমন API, Database ও Authentication pipeline একসঙ্গে test করা।

### 3. What is Dependency Injection useful for in Unit Testing?

**English Answer:**

Dependency Injection allows dependencies to be replaced with mocks or test implementations. This helps test a service without relying on actual external systems. It makes unit tests more isolated and predictable.

**বাংলা ব্যাখ্যা:**

Dependency Injection-এর মাধ্যমে actual dependency-এর পরিবর্তে mock বা test implementation ব্যবহার করা যায়। এতে external system ছাড়াই service test করা সহজ হয়।

### 4. What is HTTP Status Code 200, 201, 400, 401, 403, 404, and 500?

**English Answer:**

200 means OK, 201 means Created, and 400 means Bad Request. 401 means Unauthorized, 403 means Forbidden, 404 means Not Found, and 500 means Internal Server Error.

**বাংলা ব্যাখ্যা:**

200 মানে সফল request, 201 মানে resource তৈরি হয়েছে, 400 মানে ভুল request, 401 মানে authentication প্রয়োজন বা invalid, 403 মানে permission নেই, 404 মানে resource পাওয়া যায়নি এবং 500 মানে server error।

