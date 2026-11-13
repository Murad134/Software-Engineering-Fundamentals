# C# and .NET Interview Preparation (Basic to Intermediate)

A structured collection of **C# and .NET interview questions and answers**, covering fundamental programming concepts, Object-Oriented Programming (OOP), intermediate C# features, .NET fundamentals, ASP.NET Core Web API, and Entity Framework Core.

Designed for **Junior Software Engineers, Trainee Software Engineers, and Entry-Level Backend Developers**.

---

## Table of Contents

1. [C# Fundamentals](#1-c-fundamentals)
2. [Object-Oriented Programming (OOP)](#2-object-oriented-programming-oop)
3. [Intermediate C# Concepts](#3-intermediate-c-concepts)
4. [.NET Fundamentals](#4-net-fundamentals)
5. [ASP.NET Core Fundamentals](#5-aspnet-core-fundamentals)
6. [Entity Framework Core](#6-entity-framework-core)
7. [Authentication and API Concepts](#7-authentication-and-api-concepts)
8. [Practical Interview Questions](#8-practical-interview-questions)
9. [Important Documentation & Learning Resources](#9-important-documentation--learning-resources)

---

# 1. C# Fundamentals

## Q1. What is C#?

**Answer:**

C# (pronounced C-Sharp) is a modern, object-oriented, type-safe programming language developed by Microsoft.

It is commonly used for:

- Web Application Development
- Desktop Application Development
- REST API Development
- Enterprise Applications
- Game Development

C# commonly runs on the .NET platform.

**Example:**

```csharp
using System;

class Program
{
    static void Main()
    {
        Console.WriteLine("Hello World");
    }
}
```

**Documentation:** [Introduction to C#](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/)

## Q2. What is the difference between C# and .NET?

**Answer:**

- **C#:** A programming language used to write application code.
- **.NET:** A development platform that provides runtime, libraries, tools, and frameworks to build and execute applications.

For example, we write business logic using C# and use .NET to execute the application.

## Q3. What are the main data types in C#?

**Answer:**

C# data types are mainly divided into two categories:

| Value Types | Reference Types |
|---|---|
| int | string |
| float | object |
| double | class |
| bool | array |
| char | interface |
| struct | delegate |

**Example:**

```csharp
int age = 25;
double salary = 25000.50;
char grade = 'A';
bool isActive = true;
string name = "Murad";
```

## Q4. What is the difference between var, dynamic, and object?

**Answer:**

| Feature | var | dynamic | object |
|---|---|---|---|
| Type determination | Compile time | Runtime | Compile time |
| Type safety | Strongly typed | Less compile-time checking | Strongly typed |
| Casting | Usually not required | Usually not required | Often required |
| Can change type? | No | Yes | Yes |

**Example:**

```csharp
var age = 25;
// age = "Hello"; // Compile-time error

dynamic value = 25;
value = "Hello"; // Allowed

object data = 25;
int number = (int)data; // Explicit casting
```

## Q5. What is the difference between == and .Equals()?

**Answer:**

- `==` is an equality operator. Its behavior depends on the type and operator overload.
- `.Equals()` is a method used to check equality according to the type's equality implementation.

**Example:**

```csharp
string a = "Hello";
string b = "Hello";

Console.WriteLine(a == b);      // True
Console.WriteLine(a.Equals(b)); // True
```

For ordinary classes, `==` generally compares references unless overloaded. `Equals()` can be overridden to compare object values.

## Q6. What is the difference between Value Type and Reference Type?

**Answer:**

**Value Type:**

- Stores its value directly.
- Assignment copies the value.
- Examples: `int`, `double`, `bool`, `struct`.

**Reference Type:**

- Stores a reference to an object.
- Assignment copies the reference.
- Examples: `class`, `array`, `delegate`.

**Value Type Example:**

```csharp
int a = 10;
int b = a;

b = 20;

Console.WriteLine(a); // 10
```

**Reference Type Example:**

```csharp
class Student
{
    public string Name;
}

Student s1 = new Student();
s1.Name = "Murad";

Student s2 = s1;
s2.Name = "Rahim";

Console.WriteLine(s1.Name); // Rahim
```

## Q7. What is the difference between const and readonly?

**Answer:**

- `const`: Value must be assigned at declaration and is a compile-time constant.
- `readonly`: Can be assigned at declaration or inside a constructor.

**Example:**

```csharp
class Student
{
    public const double Pi = 3.1416;

    public readonly int Age;

    public Student(int age)
    {
        Age = age;
    }
}
```

## Q8. What is the difference between break and continue?

**Answer:**

- `break`: Terminates the entire loop.
- `continue`: Skips the current iteration and moves to the next iteration.

**Example:**

```csharp
for (int i = 1; i <= 5; i++)
{
    if (i == 3)
        continue;

    Console.WriteLine(i);
}
```

**Output:** `1 2 4 5`

## Q9. What are Access Modifiers in C#?

**Answer:**

Access modifiers control the accessibility of classes and their members.

| Modifier | Accessibility |
|---|---|
| public | Accessible wherever permitted by the containing type |
| private | Only inside the containing type |
| protected | Inside the containing type and derived types |
| internal | Within the same assembly |
| protected internal | Same assembly OR derived types |
| private protected | Same assembly AND derived types |

## Q10. What is a Constructor in C#?

**Answer:**

A constructor is a special class member that is called when an object is created. It is generally used to initialize object data.

**Example:**

```csharp
class Student
{
    public string Name;

    public Student(string name)
    {
        Name = name;
    }
}

Student student = new Student("Murad");
```

## Q11. What is the difference between Static and Non-Static Members?

**Answer:**

- Static members belong to the class itself.
- Non-static members belong to individual objects.

**Example:**

```csharp
class Calculator
{
    public static int Add(int a, int b)
    {
        return a + b;
    }
}

int result = Calculator.Add(10, 20);
```

## Q12. What is Exception Handling in C#?

**Answer:**

Exception handling is used to handle runtime errors without abruptly terminating normal program execution.

C# provides:

- `try`: Contains code that may throw an exception.
- `catch`: Handles the exception.
- `finally`: Executes when control leaves the try/catch structure.
- `throw`: Throws or rethrows an exception.

**Example:**

```csharp
try
{
    int result = 10 / 0;
}
catch (DivideByZeroException ex)
{
    Console.WriteLine(ex.Message);
}
finally
{
    Console.WriteLine("Execution completed");
}
```

## Q13. What is the difference between ref and out?

**Answer:**

Both pass arguments by reference.

| ref | out |
|---|---|
| Variable must be initialized before passing | Initialization before passing is not required |
| Method can read and modify it | Method must assign it before returning |
| Used for input and output | Commonly used for output |

**Example:**

```csharp
void Update(ref int number)
{
    number += 10;
}

void GetValue(out int number)
{
    number = 100;
}
```

## Q14. What is Nullable Type in C#?

**Answer:**

Nullable value types allow value types to represent `null`.

**Example:**

```csharp
int? age = null;

if (age.HasValue)
{
    Console.WriteLine(age.Value);
}
else
{
    Console.WriteLine("Age is not provided");
}
```

Useful when a database field or user input may not contain a value.

## Q15. What is the difference between String and StringBuilder?

**Answer:**

- `string` is immutable.
- `StringBuilder` is mutable.

When repeatedly modifying strings, `StringBuilder` can reduce unnecessary intermediate string allocations.

**Example:**

```csharp
using System.Text;

StringBuilder sb = new StringBuilder("Hello");

sb.Append(" World");

Console.WriteLine(sb);
```

**Documentation:** [StringBuilder](https://learn.microsoft.com/en-us/dotnet/api/system.text.stringbuilder)

---

# 2. Object-Oriented Programming (OOP)

## Q16. What is Object-Oriented Programming (OOP)?

**Answer:**

OOP is a programming paradigm that organizes code around objects and classes.

The four main principles are:

1. Encapsulation
2. Abstraction
3. Inheritance
4. Polymorphism

## Q17. What is Encapsulation?

**Answer:**

Encapsulation means hiding internal data and providing controlled access through methods or properties.

**Real-world example:** A bank account balance should not be modified directly. Instead, we use deposit and withdrawal methods.

**Example:**

```csharp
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
```

**Why use it?**

- Protects data.
- Controls access.
- Maintains business rules.

## Q18. What is Abstraction?

**Answer:**

Abstraction means hiding implementation details and exposing only essential functionality.

It can be implemented using abstract classes and interfaces.

**Example:**

```csharp
interface IPayment
{
    void Pay(decimal amount);
}

class BkashPayment : IPayment
{
    public void Pay(decimal amount)
    {
        Console.WriteLine("Payment through bKash");
    }
}
```

The user of `IPayment` does not need to know the internal payment implementation.

## Q19. What is Inheritance?

**Answer:**

Inheritance allows one class to reuse the properties and methods of another class.

**Example:**

```csharp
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
```

```csharp
Dog dog = new Dog();

dog.Eat();
dog.Bark();
```

## Q20. What is Polymorphism?

**Answer:**

Polymorphism means one interface or method name can represent different behaviors.

There are two commonly discussed forms:

**Compile-Time Polymorphism (Method Overloading):**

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

**Runtime Polymorphism (Method Overriding):**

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
        Console.WriteLine("Bark");
    }
}
```

## Q21. What is the difference between Method Overloading and Overriding?

| Method Overloading | Method Overriding |
|---|---|
| Same method name | Same method signature |
| Different parameter lists | Redefines inherited virtual behavior |
| Compile-time polymorphism | Runtime polymorphism |
| Usually within the same class | Requires inheritance |

## Q22. What is the difference between Abstract Class and Interface?

**Answer:**

Both are used to achieve abstraction, but they serve different purposes.

| Abstract Class | Interface |
|---|---|
| Can have abstract and implemented methods | Defines a contract and can also have default implementations |
| Can have instance fields | Cannot have instance fields |
| Can have constructors | Cannot have instance constructors |
| A class can inherit only one class | A class can implement multiple interfaces |
| Can contain access modifiers on members | Contract members are generally public; interfaces support other member forms too |

**Example:**

```csharp
abstract class Vehicle
{
    public abstract void Start();

    public void Stop()
    {
        Console.WriteLine("Vehicle stopped");
    }
}

interface IRechargeable
{
    void Recharge();
}

class ElectricCar : Vehicle, IRechargeable
{
    public override void Start()
    {
        Console.WriteLine("Car started");
    }

    public void Recharge()
    {
        Console.WriteLine("Battery charging");
    }
}
```

**Interview follow-up:** When should you use an interface?

When different, potentially unrelated classes need to follow the same contract.

## Q23. What is the difference between virtual, override, and new?

**Answer:**

- `virtual`: Allows a derived class to override a method.
- `override`: Provides a new implementation of an inherited virtual or abstract member.
- `new`: Hides an inherited member instead of overriding it.

**Example:**

```csharp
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
```

## Q24. What is a Sealed Class?

**Answer:**

A sealed class cannot be inherited by another class.

**Example:**

```csharp
sealed class SecurityService
{
    public void Authenticate()
    {
        Console.WriteLine("Authenticated");
    }
}
```

It can be useful when you want to prevent further inheritance.

## Q25. What is a Property in C#?

**Answer:**

A property provides controlled access to a class's fields through `get` and `set` accessors.

**Example:**

```csharp
class Student
{
    public string Name { get; set; }

    public int Age { get; private set; }
}
```

Properties are commonly used instead of exposing fields directly.

---

# 3. Intermediate C# Concepts

## Q26. What are Collections in C#?

**Answer:**

Collections are used to store and manage groups of objects.

Common collections:

| Collection | Purpose |
|---|---|
| Array | Fixed-size collection |
| List | Dynamic-size collection |
| Dictionary | Key-value pairs |
| HashSet | Unique elements |
| Queue | FIFO |
| Stack | LIFO |

**Example:**

```csharp
List<string> students = new List<string>();

students.Add("Murad");
students.Add("Rahim");

foreach (string student in students)
{
    Console.WriteLine(student);
}
```

## Q27. What is the difference between Array and List?

| Array | List |
|---|---|
| Fixed size | Dynamic size |
| Stores elements of one declared type | Stores elements of one declared type |
| Uses Length | Uses Count |
| Less flexible | More flexible |

**Example:**

```csharp
int[] numbers = { 1, 2, 3 };

List<int> values = new List<int>();

values.Add(10);
values.Add(20);
```

## Q28. What is Dictionary in C#?

**Answer:**

A Dictionary stores data in key-value pairs. Each key must be unique.

**Example:**

```csharp
Dictionary<int, string> students = new Dictionary<int, string>();

students.Add(1, "Murad");
students.Add(2, "Rahim");

Console.WriteLine(students[1]);
```

**Output:** `Murad`

**Real-world example:** Store student information using student IDs as keys.

## Q29. What are Generics in C#?

**Answer:**

Generics allow us to create reusable classes, methods, and interfaces that work with different data types while maintaining type safety.

**Example:**

```csharp
class Repository<T>
{
    public void Add(T item)
    {
        Console.WriteLine(item);
    }
}
```

Usage:

```csharp
Repository<string> repo = new Repository<string>();

repo.Add("Murad");

Repository<int> numberRepo = new Repository<int>();

numberRepo.Add(100);
```

**Why use Generics?**

- Code reusability.
- Compile-time type safety.
- Less unnecessary casting.

## Q30. What is LINQ in C#?

**Answer:**

LINQ (Language Integrated Query) allows developers to query and manipulate data from collections, databases, and other supported data sources.

**Example:**

```csharp
List<int> numbers = new List<int>
{
    1, 2, 3, 4, 5, 6
};

var result = numbers
    .Where(n => n % 2 == 0)
    .ToList();

foreach (var number in result)
{
    Console.WriteLine(number);
}
```

**Output:** `2 4 6`

Common LINQ methods:

| Method | Purpose |
|---|---|
| Where() | Filtering |
| Select() | Projection |
| FirstOrDefault() | First matching element or default |
| SingleOrDefault() | Zero or one matching element |
| OrderBy() | Sorting |
| GroupBy() | Grouping |
| Any() | Checks whether any element matches |
| All() | Checks whether all elements match |
| Count() | Counts elements |
| ToList() | Converts to a list |

**Interview follow-up: FirstOrDefault() vs SingleOrDefault()**

- `FirstOrDefault()` returns the first matching item.
- `SingleOrDefault()` expects zero or one matching item and throws an exception if multiple matching items exist.

## Q31. What is the difference between IEnumerable and IQueryable?

**Answer:**

Both are used to represent sequences of data, but they have different query execution characteristics.

| IEnumerable | IQueryable |
|---|---|
| Works with in-memory or enumerable data | Designed for query providers |
| Uses delegates for LINQ operations | Uses expression trees |
| Often processes filtering in application memory | Can translate queries to database operations |
| Commonly used with collections | Commonly used with Entity Framework Core |

**Example:**

```csharp
IEnumerable<Student> students = studentList;

IQueryable<Student> query = dbContext.Students
    .Where(s => s.Age > 18);
```

Important: `IQueryable` does not automatically guarantee database execution; the query provider determines how the expression is executed.

## Q32. What is a Delegate in C#?

**Answer:**

A delegate is a type-safe reference to a method. It allows methods to be passed as parameters or invoked indirectly.

**Example:**

```csharp
delegate int Operation(int a, int b);

int Add(int a, int b)
{
    return a + b;
}

Operation operation = Add;

Console.WriteLine(operation(10, 20));
```

## Q33. What are Events in C#?

**Answer:**

Events provide a mechanism for one object to notify other objects when something happens.

They are based on delegates.

**Example:**

```csharp
class Order
{
    public event Action OrderCompleted;

    public void Complete()
    {
        Console.WriteLine("Order completed");

        OrderCompleted?.Invoke();
    }
}
```

Usage:

```csharp
Order order = new Order();

order.OrderCompleted += () =>
{
    Console.WriteLine("Send notification");
};

order.Complete();
```

**Real-world example:** When an order is completed, notify the customer.

## Q34. What is the difference between Func, Action, and Predicate?

**Answer:**

These are built-in generic delegate types.

| Delegate | Return Type | Purpose |
|---|---|---|
| Func | Returns a value | Represents a function |
| Action | void | Represents an operation |
| Predicate | bool | Represents a condition |

**Example:**

```csharp
Func<int, int, int> add = (a, b) => a + b;

Action<string> print = message =>
    Console.WriteLine(message);

Predicate<int> isEven = number =>
    number % 2 == 0;
```

## Q35. What is Async and Await in C#?

**Answer:**

`async` and `await` are used to write asynchronous code.

They allow a method to wait for an asynchronous operation without blocking the calling thread while that operation is pending.

**Example:**

```csharp
public async Task<string> GetDataAsync()
{
    await Task.Delay(2000);

    return "Data loaded";
}
```

Usage:

```csharp
string result = await GetDataAsync();

Console.WriteLine(result);
```

**Why use it?**

- Improves application responsiveness.
- Helps handle I/O-bound operations efficiently.
- Useful for database queries, HTTP requests, and file operations.

## Q36. What is the difference between Task and Thread?

**Answer:**

| Thread | Task |
|---|---|
| Lower-level execution mechanism | Higher-level abstraction |
| Represents an OS thread | Represents an asynchronous operation |
| Requires more manual management | Supports easier composition and continuation |
| Direct thread management | Often uses ThreadPool for scheduled work |

**Example:**

```csharp
Task.Run(() =>
{
    Console.WriteLine("Task is running");
});
```

**Important interview point:** A Task is not necessarily a separate thread. Asynchronous I/O operations may complete without occupying a thread while waiting.

## Q37. What is the difference between Synchronous and Asynchronous Programming?

**Answer:**

**Synchronous:**

- Operations execute in sequence.
- The caller waits for the operation to complete.

**Asynchronous:**

- The caller can continue doing other work while an operation is pending.
- Particularly useful for I/O-bound operations.

Real-world example: When an API calls a database, asynchronous database access allows the server thread to handle other requests while waiting for the database response.

## Q38. What is IDisposable and the using Statement?

**Answer:**

`IDisposable` provides a standard way to release resources explicitly.

The `using` statement ensures that `Dispose()` is called when execution leaves its scope.

**Example:**

```csharp
using (StreamWriter writer = new StreamWriter("data.txt"))
{
    writer.WriteLine("Hello World");
}
```

Modern syntax:

```csharp
using var writer = new StreamWriter("data.txt");

writer.WriteLine("Hello World");
```

Useful for file streams, database connections, and other disposable resources.

## Q39. What is Garbage Collection in C#?

**Answer:**

Garbage Collection (GC) is the automatic memory management mechanism in .NET.

It identifies objects that are no longer reachable and reclaims their managed memory.

**Generations:**

- Generation 0: Short-lived objects.
- Generation 1: Intermediate-lived objects.
- Generation 2: Long-lived objects.

**Interview follow-up: Does Garbage Collection release all resources?**

No. Unmanaged resources such as file handles and database connections should be released using `IDisposable` and `Dispose()`.

## Q40. What is Boxing and Unboxing?

**Answer:**

- Boxing converts a value type into an object reference.
- Unboxing extracts the value type from a boxed object.

**Example:**

```csharp
int number = 100;

// Boxing
object obj = number;

// Unboxing
int result = (int)obj;
```

Boxing can cause additional memory allocations, so unnecessary boxing should be avoided.

---

# 4. .NET Fundamentals

## Q41. What is .NET?

**Answer:**

.NET is a free, open-source, cross-platform development platform developed by Microsoft.

It provides:

- Runtime environment.
- Base Class Libraries (BCL).
- Garbage Collection.
- Exception Handling.
- Security features.
- Development tools.

It supports languages such as C#, F#, and Visual Basic.

## Q42. What is CLR?

**Answer:**

CLR (Common Language Runtime) is the execution engine of .NET.

It is responsible for:

- Memory management.
- Garbage Collection.
- Exception Handling.
- Type Safety.
- JIT Compilation.
- Thread Management.

**How does C# code execute?**

```text
C# Source Code
      |
      v
C# Compiler (Roslyn)
      |
      v
CIL / IL Code
      |
      v
CLR + JIT Compiler
      |
      v
Machine Code Execution
```

## Q43. What is CTS?

**Answer:**

CTS (Common Type System) defines how types are declared, used, and managed in the .NET runtime.

It ensures that different .NET languages can work with compatible types.

## Q44. What is CLS?

**Answer:**

CLS (Common Language Specification) defines a set of rules that .NET languages should follow to support interoperability with other CLS-compliant languages.

**Difference:**

| CTS | CLS |
|---|---|
| Defines the overall type system | Defines common language compatibility rules |
| Broader specification | Subset of CTS |
| Supports type interoperability | Supports language interoperability |

## Q45. What is the difference between .NET Framework and Modern .NET?

**Answer:**

| .NET Framework | Modern .NET |
|---|---|
| Primarily Windows-focused | Cross-platform |
| Older implementation | Modern, actively developed platform |
| Commonly used in legacy applications | Used for modern application development |
| Windows-specific ecosystem | Supports Windows, Linux, macOS |

For new ASP.NET Core projects, modern .NET is generally the preferred choice.

## Q46. What is the difference between CLR, CTS, and CLS?

**Answer:**

- **CLR:** Executes .NET applications.
- **CTS:** Defines the type system.
- **CLS:** Defines common language interoperability rules.

Remember:

```text
CLR = Runtime Execution
CTS = Type System
CLS = Language Compatibility
```

---

# 5. ASP.NET Core Fundamentals

## Q47. What is ASP.NET Core?

**Answer:**

ASP.NET Core is a cross-platform, open-source framework built on .NET for developing web applications and APIs.

It supports:

- REST APIs.
- MVC applications.
- Razor Pages.
- Real-time applications using SignalR.
- Middleware.
- Dependency Injection.

## Q48. What is Middleware in ASP.NET Core?

**Answer:**

Middleware is software that is assembled into an HTTP request-processing pipeline.

Each middleware component can:

- Process an incoming request.
- Pass the request to the next middleware.
- Process the outgoing response.
- Stop further request processing.

**Example:**

```csharp
var builder = WebApplication.CreateBuilder(args);

var app = builder.Build();

app.Use(async (context, next) =>
{
    Console.WriteLine("Before Request");

    await next();

    Console.WriteLine("After Request");
});

app.MapGet("/", () => "Hello World");

app.Run();
```

**Real-world middleware examples:**

- Authentication.
- Authorization.
- Logging.
- Exception Handling.
- CORS.

## Q49. What is Dependency Injection (DI)?

**Answer:**

Dependency Injection is a design pattern where a class receives its dependencies from an external source rather than creating them itself.

It reduces tight coupling and improves testability.

**Without DI:**

```csharp
class OrderService
{
    private EmailService emailService =
        new EmailService();
}
```

Here, `OrderService` is tightly coupled with `EmailService`.

**With DI:**

```csharp
public interface IEmailService
{
    void SendEmail();
}

public class EmailService : IEmailService
{
    public void SendEmail()
    {
        Console.WriteLine("Email sent");
    }
}

public class OrderService
{
    private readonly IEmailService _emailService;

    public OrderService(IEmailService emailService)
    {
        _emailService = emailService;
    }
}
```

Registering services:

```csharp
builder.Services.AddScoped<IEmailService, EmailService>();
```

## Q50. What are the different DI Service Lifetimes in ASP.NET Core?

**Answer:**

There are three main service lifetimes:

| Lifetime | Description |
|---|---|
| Transient | New instance every time requested |
| Scoped | One instance per request scope |
| Singleton | One instance for the application lifetime |

**Example:**

```csharp
builder.Services.AddTransient<IEmailService, EmailService>();

builder.Services.AddScoped<IOrderService, OrderService>();

builder.Services.AddSingleton<ICacheService, CacheService>();
```

**Real-world example:**

- Transient: Lightweight services.
- Scoped: Entity Framework Core `DbContext`.
- Singleton: Shared thread-safe configuration or cache services.

**Interview follow-up: Why should we not directly inject a Scoped service into a Singleton?**

Because the Scoped service could effectively live longer than its intended scope, causing lifetime and state-management problems.

## Q51. What is ASP.NET Core Web API?

**Answer:**

ASP.NET Core Web API is used to develop HTTP-based APIs that allow different applications to communicate with each other.

For example:

```text
React Frontend
      |
      v
ASP.NET Core Web API
      |
      v
PostgreSQL Database
```

Common HTTP methods:

| HTTP Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create data |
| PUT | Replace/update a resource |
| PATCH | Partially update a resource |
| DELETE | Delete data |

## Q52. What is the difference between Controller and Service?

**Answer:**

**Controller:**

- Receives HTTP requests.
- Validates request-level information.
- Calls service methods.
- Returns HTTP responses.

**Service:**

- Contains business logic.
- Applies business rules.
- Coordinates operations and repositories when used.

**Example:**

```csharp
[ApiController]
[Route("api/[controller]")]
public class StudentsController : ControllerBase
{
    private readonly IStudentService _service;

    public StudentsController(IStudentService service)
    {
        _service = service;
    }

    [HttpGet]
    public IActionResult GetStudents()
    {
        var students = _service.GetStudents();

        return Ok(students);
    }
}
```

---

# 6. Entity Framework Core

## Q53. What is Entity Framework Core?

**Answer:**

Entity Framework Core (EF Core) is an Object-Relational Mapper (ORM) for .NET.

It allows developers to work with databases using C# objects instead of writing SQL for every database operation.

**Example:**

```csharp
public class Student
{
    public int Id { get; set; }

    public string Name { get; set; }
}
```

Query:

```csharp
var students = await _context.Students
    .Where(s => s.Name == "Murad")
    .ToListAsync();
```

**Benefits:**

- LINQ-based queries.
- Database migrations.
- Change tracking.
- CRUD operations.
- Relationships between entities.

## Q54. What is DbContext in EF Core?

**Answer:**

`DbContext` represents a session with the database.

It is responsible for:

- Querying data.
- Tracking changes.
- Saving changes.
- Managing database operations.

**Example:**

```csharp
public class AppDbContext : DbContext
{
    public AppDbContext(
        DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }

    public DbSet<Student> Students { get; set; }
}
```

## Q55. What are Migrations in EF Core?

**Answer:**

Migrations help keep the database schema synchronized with changes in the application's entity models.

Common commands:

```bash
dotnet ef migrations add InitialCreate

dotnet ef database update
```

When you add a new property to a model, a migration can generate the corresponding database schema changes.

---

# 7. Authentication and API Concepts

## Q56. What is Authentication vs Authorization?

**Answer:**

**Authentication:** Determines who the user is.

**Authorization:** Determines what the authenticated user is allowed to do.

Example:

- Authentication: A user logs in using email and password.
- Authorization: Only an Admin can delete another user's account.

## Q57. What is JWT?

**Answer:**

JWT (JSON Web Token) is a compact token format commonly used to transmit claims between parties.

In web applications, JWT is frequently used for API authentication.

**Typical Flow:**

1. User sends login credentials.
2. Server verifies credentials.
3. Server issues a signed JWT.
4. Client sends the token in the Authorization header.
5. API validates the token and checks authorization.

**Example:**

```http
Authorization: Bearer <access_token>
```

## Q58. What is CORS?

**Answer:**

CORS (Cross-Origin Resource Sharing) is a browser security mechanism that controls whether a web page from one origin can access resources from another origin.

Example:

React Frontend:

```text
http://localhost:5173
```

ASP.NET Core API:

```text
http://localhost:5000
```

The backend needs an appropriate CORS policy to allow the frontend origin.

## Q59. What is the difference between PUT and PATCH?

**Answer:**

- PUT: Generally replaces the target resource with the supplied representation.
- PATCH: Applies partial modifications to a resource.

**Example:**

Existing student:

```json
{
  "name": "Murad",
  "age": 25,
  "department": "CSE"
}
```

PATCH request:

```json
{
  "age": 26
}
```

Only the age needs to be updated.

## Q60. What is Model Validation in ASP.NET Core?

**Answer:**

Model validation checks whether incoming request data satisfies predefined validation rules.

**Example:**

```csharp
public class StudentDto
{
    [Required]
    public string Name { get; set; }

    [Range(1, 100)]
    public int Age { get; set; }
}
```

With `[ApiController]`, invalid model state automatically produces an HTTP 400 response under the default behavior.

## Q61. What is the difference between HTTP 401 and 403?

**Answer:**

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized: authentication is missing or invalid |
| 403 | Forbidden: access is not permitted |
| 404 | Not Found |
| 409 | Conflict |
| 500 | Internal Server Error |

---

# 8. Practical Interview Questions

These questions help you move beyond memorized definitions.

| No. | Interview Question | What You Should Understand |
|---|---|---|
| 62 | Why do we use interfaces in real projects? | Loose coupling and abstraction |
| 63 | Why do we use Dependency Injection? | Testability and maintainability |
| 64 | Why should DbContext usually be Scoped? | Request-based lifetime |
| 65 | Why use async database operations? | Efficient I/O handling |
| 66 | Why use DTOs? | Separate API contracts from entities |
| 67 | What happens if an API throws an exception? | Exception middleware and error responses |
| 68 | How do you prevent duplicate API requests? | Idempotency |
| 69 | How do you prevent two users from booking the same seat? | Transactions and concurrency control |
| 70 | Why do we use database indexes? | Query performance |
| 71 | What is SOLID? | Maintainable object-oriented design |

### Practical Example: School Admission System

Use your School Admission System to explain these concepts during interviews.

| Concept | Practical Implementation |
|---|---|
| Interface | `IAdmissionService` |
| Dependency Injection | Injecting admission services into controllers |
| Middleware | Global exception handling |
| EF Core | Student and admission entities |
| LINQ | Filtering available seats |
| Async/Await | Database operations |
| Transactions | Preventing duplicate seat reservations |
| DTO | Separating API request/response models from database entities |
| PostgreSQL | Persistent data storage |
| Row-Level Locking | Preventing concurrent overbooking |

---

# 9. Important Documentation & Learning Resources

Official Microsoft documentation is recommended for learning and verifying C# and .NET concepts.

| Topic | Learning Resource |
|---|---|
| C# Fundamentals | [C# Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/) |
| C# Tutorials | [C# Tutorials](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/tutorials/) |
| .NET Fundamentals | [.NET Documentation](https://learn.microsoft.com/en-us/dotnet/) |
| CLR & Runtime | [.NET Runtime](https://learn.microsoft.com/en-us/dotnet/standard/clr) |
| ASP.NET Core | [ASP.NET Core Documentation](https://learn.microsoft.com/en-us/aspnet/core/) |
| Web API | [Create Web APIs](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-web-api) |
| Dependency Injection | [Dependency Injection](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection) |
| Entity Framework Core | [EF Core Documentation](https://learn.microsoft.com/en-us/ef/core/) |
| LINQ | [LINQ Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/linq/) |
| Async/Await | [Asynchronous Programming](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/) |
| Garbage Collection | [Garbage Collection](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/) |

---

# 10. Recommended Interview Preparation Roadmap

For an Entry-Level Software Engineer interview, follow this preparation order:

| Priority | Topics | Preparation Goal |
|---|---|---|
| High | C# Fundamentals and OOP | Understand and explain |
| High | Collections, LINQ and Generics | Write code |
| High | Interface, Abstract Class and SOLID | Explain with examples |
| High | Async/Await, Task and Exception Handling | Understand practical usage |
| High | Dependency Injection and Middleware | Implement in a project |
| Medium | CLR, CTS, CLS and Garbage Collection | Understand fundamentals |
| Medium | ASP.NET Core Web API | Build CRUD APIs |
| Medium | EF Core and SQL | Practice database operations |
| Medium | JWT and Authentication | Understand request flow |
| Medium | Transactions and Concurrency | Explain real-world scenarios |

## Final Preparation Advice

Don't just memorize interview answers. Try to understand:

1. What is this concept?
2. Why do we use it?
3. How does it work internally?
4. What happens if we don't use it?
5. Where have we used it in a real project?

**Recommended practice:** Explain each concept using your own School Admission System built with ASP.NET Core, React, TypeScript, and PostgreSQL.

This will help you handle both theoretical and practical questions in Junior Software Engineer interviews.

---

**Target:** Junior Software Engineer | Trainee Software Engineer | Entry-Level .NET Developer

**Level:** Basic to Intermediate

**Focus:** C# | OOP | .NET | ASP.NET Core | Web API | EF Core | SQL | Backend Development