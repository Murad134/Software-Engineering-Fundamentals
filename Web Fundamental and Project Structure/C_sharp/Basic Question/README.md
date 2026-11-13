# C# Interview Questions and Answers (Basic to Intermediate)

A collection of essential **C# interview questions and answers**, covering fundamental programming concepts, Object-Oriented Programming (OOP), data types, collections, exception handling, memory concepts, and asynchronous programming.

This README is designed for **Junior Software Engineer / Trainee Software Engineer** interview preparation.

## Table of Contents

1. [C# Fundamentals](#1-c-fundamentals)
2. [Control Flow and Methods](#2-control-flow-and-methods)
3. [Object-Oriented Programming (OOP)](#3-object-oriented-programming-oop)
4. [Access Modifiers and Keywords](#4-access-modifiers-and-keywords)
5. [Data Types and Memory Concepts](#5-data-types-and-memory-concepts)
6. [Collections and String Handling](#6-collections-and-string-handling)
7. [Exception and Resource Management](#7-exception-and-resource-management)
8. [Advanced C# Concepts](#8-advanced-c-concepts)
9. [Multithreading and Asynchronous Programming](#9-multithreading-and-asynchronous-programming)

---

# 1. C# Fundamentals

### Q1. What is C#?

**Answer:**

C# (pronounced C-Sharp) is a modern, object-oriented, type-safe programming language developed by Microsoft.

It is primarily used with the .NET platform to build different types of applications, such as:

- Web applications using ASP.NET Core.
- Desktop applications.
- Mobile applications.
- RESTful APIs.
- Cloud-based applications.
- Game development using Unity.

**Example:**

```csharp
Console.WriteLine("Hello, World!");
```

### Q2. What is the difference between a Class and an Object?

**Answer:**

- **Class:** A blueprint or template that defines properties and behaviors.
- **Object:** An instance of a class that contains actual data and can use the class's methods.

**Example:**

```csharp
class Car
{
    public string Brand = "Toyota";

    public void Start()
    {
        Console.WriteLine("Car started");
    }
}

// Creating an object
Car myCar = new Car();

Console.WriteLine(myCar.Brand);
myCar.Start();
```

Here, `Car` is a class, and `myCar` is an object.

### Q3. What are the different data types in C#?

**Answer:**

C# data types are mainly divided into two categories:

**1. Value Types**

Store their data directly.

Examples:

- `int` – Whole numbers.
- `float` – Single-precision decimal numbers.
- `double` – Double-precision decimal numbers.
- `decimal` – High-precision decimal numbers, commonly used for financial calculations.
- `char` – A single character.
- `bool` – True or false.
- `struct` – User-defined value type.

**2. Reference Types**

Store references to objects.

Examples:

- `string`
- `object`
- `class`
- `array`
- `interface`
- `delegate`

**Example:**

```csharp
int age = 25;
double price = 99.50;
decimal balance = 1500.75m;
char grade = 'A';
bool isActive = true;
string name = "Murad";
```

### Q4. What is the difference between `=` and `==` in C#?

**Answer:**

- `=` is an assignment operator. It assigns a value to a variable.
- `==` is an equality operator. It checks whether two operands are equal.

**Example:**

```csharp
int x = 10;

if (x == 10)
{
    Console.WriteLine("Equal");
}
```

### Q5. What is the difference between `==` and `.Equals()` in C#?

**Answer:**

Both are used to compare values or objects, but their behavior depends on the type.

- `==` is an equality operator. Its behavior can be overloaded by a type.
- `.Equals()` is a method that checks equality according to the type's implementation.

For example, strings compare their contents using both `==` and `.Equals()`.

**Example:**

```csharp
string a = "Hello";
string b = "Hello";

Console.WriteLine(a == b);       // True
Console.WriteLine(a.Equals(b));  // True
```

For a custom class that does not override equality behavior, the default `Equals()` implementation generally checks reference identity.

**Important:** Do not assume `==` always compares memory addresses for reference types. For example, `string` overloads `==` to compare content.

---

# 2. Control Flow and Methods

### Q6. What are loops in C# and why do we use them?

**Answer:**

Loops are used to execute a block of code repeatedly while a particular condition is satisfied.

C# provides several types of loops:

1. `for` loop – Used when the number of iterations is known.
2. `while` loop – Executes while a condition is true.
3. `do-while` loop – Executes at least once before checking the condition.
4. `foreach` loop – Iterates through elements of a collection.

**Example:**

```csharp
for (int i = 1; i <= 5; i++)
{
    Console.WriteLine(i);
}
```

Output:

```text
1
2
3
4
5
```

### Q7. What is an if statement?

**Answer:**

An `if` statement is a conditional statement that executes a block of code when a specified condition is true.

C# supports:

- `if`
- `if-else`
- `else-if`
- Nested `if`

**Example:**

```csharp
int age = 18;

if (age >= 18)
{
    Console.WriteLine("You can vote.");
}
else
{
    Console.WriteLine("You cannot vote yet.");
}
```

### Q8. What is an array in C#?

**Answer:**

An array is a collection that stores multiple elements of the same data type in a fixed-size structure.

Array indexing starts from `0`.

**Example:**

```csharp
int[] numbers = { 10, 20, 30, 40, 50 };

Console.WriteLine(numbers[0]); // 10
Console.WriteLine(numbers.Length); // 5
```

### Q9. What is a method in C#?

**Answer:**

A method is a reusable block of code that performs a specific task.

A method can accept parameters and return a value.

**Example:**

```csharp
class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }
}

Calculator calculator = new Calculator();

int result = calculator.Add(10, 20);

Console.WriteLine(result); // 30
```

### Q10. What is the difference between `break` and `continue`?

**Answer:**

- `break` terminates the entire loop.
- `continue` skips the current iteration and moves to the next iteration.

**Example:**

```csharp
for (int i = 1; i <= 5; i++)
{
    if (i == 3)
    {
        continue;
    }

    Console.WriteLine(i);
}
```

Output:

```text
1
2
4
5
```

---

# 3. Object-Oriented Programming (OOP)

### Q11. What is Object-Oriented Programming (OOP)?

**Answer:**

Object-Oriented Programming (OOP) is a programming paradigm that organizes software around objects and classes.

It helps developers write reusable, maintainable, and modular code.

There are four main principles of OOP:

1. **Encapsulation:** Hiding internal data and controlling access through methods or properties.
2. **Abstraction:** Hiding implementation details and exposing essential functionality.
3. **Inheritance:** Allowing one class to reuse and extend another class's functionality.
4. **Polymorphism:** Allowing the same interface or method name to represent different behaviors.

**Example:**

```csharp
class Animal
{
    public void Eat()
    {
        Console.WriteLine("Animal is eating");
    }
}

class Dog : Animal
{
    public void Bark()
    {
        Console.WriteLine("Dog is barking");
    }
}

Dog dog = new Dog();

dog.Eat();
dog.Bark();
```

Here, `Dog` inherits the `Eat()` method from `Animal`.

### Q12. What is a constructor in C#?

**Answer:**

A constructor is a special member of a class that is automatically executed when an object is created.

Its primary purpose is to initialize an object's data.

**Example:**

```csharp
class Car
{
    public string Brand;

    public Car()
    {
        Brand = "Toyota";
        Console.WriteLine("Car object created");
    }
}

Car car = new Car();

Console.WriteLine(car.Brand);
```

**Types of Constructors:**

- Default Constructor
- Parameterized Constructor
- Copy Constructor (user-defined pattern in C#)
- Static Constructor
- Private Constructor

### Q13. What is Encapsulation, and how does it improve security in financial applications?

**Answer:**

Encapsulation is an OOP principle that combines data and related methods inside a class while restricting direct access to internal data.

It helps protect sensitive information by allowing controlled access through properties and methods.

**Real-world example:**

In a banking application, an account balance should not be modified directly.

**Example:**

```csharp
class BankAccount
{
    private decimal balance;

    public decimal GetBalance()
    {
        return balance;
    }

    public void Deposit(decimal amount)
    {
        if (amount > 0)
        {
            balance += amount;
        }
    }
}
```

Here:

- `balance` is private.
- Users cannot directly modify the balance.
- Deposits are controlled through the `Deposit()` method.

This helps enforce business rules and prevent invalid balance updates.

### Q14. What is the difference between an Abstract Class and an Interface?

**Answer:**

Both abstract classes and interfaces are used to achieve abstraction in C#.

| Abstract Class | Interface |
|---|---|
| Can contain abstract and implemented methods | Can define method contracts and default implementations |
| Can have fields and constructors | Cannot have instance fields or instance constructors |
| A class can inherit only one class | A class can implement multiple interfaces |
| Can contain access modifiers for members | Interface members are generally public contracts; modern C# supports additional member forms |
| Useful for shared base functionality | Useful for defining common capabilities |

**Abstract Class Example:**

```csharp
abstract class Animal
{
    public abstract void Speak();

    public void Eat()
    {
        Console.WriteLine("Animal is eating");
    }
}

class Dog : Animal
{
    public override void Speak()
    {
        Console.WriteLine("Bark");
    }
}
```

**Interface Example:**

```csharp
interface IPayment
{
    void Pay(decimal amount);
}

class BkashPayment : IPayment
{
    public void Pay(decimal amount)
    {
        Console.WriteLine($"Paid {amount} using bKash");
    }
}
```

**When to use:**

- Use an abstract class when related classes need shared state or common implementation.
- Use an interface when different classes need to follow the same contract.

---

# 4. Access Modifiers and Keywords

### Q15. What is the difference between public, private, and protected in C#?

**Answer:**

Access modifiers control the accessibility of classes and their members.

| Modifier | Accessibility |
|---|---|
| `public` | Accessible from anywhere allowed by the type's visibility |
| `private` | Accessible only within the containing type |
| `protected` | Accessible within the containing type and derived types |

**Example:**

```csharp
class Car
{
    public string Brand = "Toyota";

    private string color = "Red";

    protected int speed = 100;
}
```

### Q16. What is the `static` keyword in C#?

**Answer:**

The `static` keyword defines members that belong to the type itself rather than individual objects.

Static members can be accessed without creating an object.

**Example:**

```csharp
class MathHelper
{
    public static int Add(int a, int b)
    {
        return a + b;
    }
}

Console.WriteLine(MathHelper.Add(10, 20));
```

Output:

```text
30
```

### Q17. What is the difference between `ref` and `out` parameters?

**Answer:**

Both `ref` and `out` are used to pass arguments by reference.

| ref | out |
|---|---|
| Variable must be initialized before passing | Variable does not need initialization before passing |
| Method can read and modify the value | Method must assign a value before returning |
| Used when an existing value needs modification | Used when a method needs to return additional output |

**ref Example:**

```csharp
void UpdateValue(ref int number)
{
    number = 100;
}

int value = 10;

UpdateValue(ref value);

Console.WriteLine(value); // 100
```

**out Example:**

```csharp
void GetValues(out int number)
{
    number = 100;
}

int value;

GetValues(out value);

Console.WriteLine(value); // 100
```

### Q18. What are nullable types in C#?

**Answer:**

Nullable value types allow value types such as `int`, `double`, and `bool` to store `null`.

Normally, value types cannot contain null values.

They are useful when a value is optional or not yet available.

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

Another way to check:

```csharp
int? age = null;

Console.WriteLine(age ?? 0);
```

Output:

```text
0
```

---

# 5. Data Types and Memory Concepts

### Q19. What is the difference between Value Types and Reference Types?

**Answer:**

C# data types are categorized into value types and reference types.

**Value Types:**

- Store their values directly.
- Assignment generally copies the value.
- Examples: `int`, `double`, `bool`, `struct`, `enum`.

**Reference Types:**

- Variables hold references to objects.
- Assignment copies the reference, so multiple variables can refer to the same object.
- Examples: `class`, `string`, `array`, `delegate`.

**Example: Value Type**

```csharp
int a = 10;
int b = a;

b = 20;

Console.WriteLine(a); // 10
Console.WriteLine(b); // 20
```

**Example: Reference Type**

```csharp
class Person
{
    public string Name;
}

Person p1 = new Person();

p1.Name = "Murad";

Person p2 = p1;

p2.Name = "Rahim";

Console.WriteLine(p1.Name); // Rahim
```

Both `p1` and `p2` refer to the same object.

---

# 6. Collections and String Handling

### Q20. What is the best collection to store multiple customers' transaction histories?

**Answer:**

A suitable collection depends on how we need to access and manage the transaction data.

For example:

`Dictionary<string, List<decimal>>` can be used when we want to store transactions grouped by customer account number.

- Key: Customer account number.
- Value: List of transaction amounts.

**Example:**

```csharp
Dictionary<string, List<decimal>> transactions = new()
{
    { "ACC101", new List<decimal> { 1000m, 500m, 200m } },
    { "ACC102", new List<decimal> { 300m, 700m } }
};

foreach (var customer in transactions)
{
    Console.WriteLine($"Account: {customer.Key}");

    foreach (var amount in customer.Value)
    {
        Console.WriteLine(amount);
    }
}
```

**Important:** For a real banking application, storing only transaction amounts is insufficient. A transaction should generally have its own entity containing transaction ID, amount, type, timestamp, status, and other relevant details.

### Q21. What is the difference between String and StringBuilder in C#?

**Answer:**

**String:**

- Immutable: Once created, its content cannot be modified.
- Operations that change a string create a new string instance.

**StringBuilder:**

- Mutable: Its content can be modified.
- More efficient for repeated string modifications.

**String Example:**

```csharp
string text = "Hello";

text += " World";

Console.WriteLine(text);
```

**StringBuilder Example:**

```csharp
using System.Text;

StringBuilder sb = new StringBuilder("Hello");

sb.Append(" World");

Console.WriteLine(sb.ToString());
```

**When to use:**

- Use `string` for normal text operations.
- Use `StringBuilder` when performing many repeated modifications, especially inside loops.

---

# 7. Exception and Resource Management

### Q22. What is Exception Handling in C#?

**Answer:**

Exception handling is a mechanism used to handle runtime errors without abruptly terminating the application.

C# provides three important keywords:

- `try`: Contains code that may throw an exception.
- `catch`: Handles the exception.
- `finally`: Executes after the try/catch process, typically for cleanup.

**Example:**

```csharp
try
{
    int a = 10;
    int b = 0;

    int result = a / b;
}
catch (DivideByZeroException ex)
{
    Console.WriteLine("Cannot divide by zero");
}
finally
{
    Console.WriteLine("Execution completed");
}
```

### Q23. What is the purpose of the `using` statement in C#?

**Answer:**

The `using` statement helps manage resources that implement `IDisposable`.

It ensures that the `Dispose()` method is called when the resource is no longer needed, even if an exception occurs.

Common examples:

- File streams.
- Database connections.
- Network resources.

**Example:**

```csharp
using (StreamWriter writer = new StreamWriter("file.txt"))
{
    writer.WriteLine("Hello, World!");
}
```

After execution leaves the using block, the writer is automatically disposed.

Modern C# also supports:

```csharp
using StreamWriter writer = new StreamWriter("file.txt");

writer.WriteLine("Hello, World!");
```

---

# 8. Advanced C# Concepts

### Q24. What is a Delegate in C#?

**Answer:**

A delegate is a type-safe reference to a method.

It allows methods to be passed as parameters, stored in variables, and invoked indirectly.

Delegates are commonly used in:

- Event handling.
- Callback functions.
- LINQ.
- Asynchronous programming.

**Example:**

```csharp
delegate void MyDelegate(string message);

void ShowMessage(string message)
{
    Console.WriteLine(message);
}

MyDelegate del = ShowMessage;

del("Hello, Delegate!");
```

Output:

```text
Hello, Delegate!
```

### Q25. What is the difference between Abstract Class and Interface?

**Answer:**

An abstract class is a base class that can provide shared implementation and state.

An interface defines a contract that a class can implement.

A class can inherit from only one class but can implement multiple interfaces.

See [Q14](#q14-what-is-the-difference-between-an-abstract-class-and-an-interface) for code examples.

### Q26. What is the purpose of the `static` keyword?

**Answer:**

The `static` keyword is used for members that belong to a class or type rather than an individual object.

See [Q16](#q16-what-is-the-static-keyword-in-c) for the code example.

### Q27. What is a `try-catch` block in C#?

**Answer:**

A `try-catch` block handles exceptions that occur during program execution.

The `try` block contains potentially problematic code, while the `catch` block handles specific exceptions.

**Example:**

```csharp
try
{
    int x = 10;
    int y = 0;

    int result = x / y;
}
catch (DivideByZeroException ex)
{
    Console.WriteLine("Error: Cannot divide by zero.");
}
```

**Best Practice:** Catch specific exceptions whenever possible instead of catching every exception with a generic `Exception` handler.

### Q28. What is the difference between `continue` and `break`?

**Answer:**

- `continue` skips the current iteration.
- `break` exits the loop completely.

See [Q10](#q10-what-is-the-difference-between-break-and-continue) for examples.

---

# 9. Multithreading and Asynchronous Programming

### Q29. Why are Threads important in financial applications?

**Answer:**

Threads allow multiple execution paths within an application.

They are useful for:

- Processing multiple independent requests.
- Performing background operations.
- Updating live stock prices.
- Handling concurrent operations.

However, multiple threads accessing shared data can create race conditions.

For example, two banking requests attempting to withdraw money from the same account must be handled safely.

**Important:** Threads alone do not guarantee transaction safety. Financial systems need proper synchronization and database transaction management.

### Q30. What is the difference between Task and Thread in C#?

**Answer:**

Both `Task` and `Thread` are related to concurrent execution, but they work at different abstraction levels.

**Thread:**

- Represents an actual execution thread.
- Provides low-level control over execution.
- Can be created using the `Thread` class.
- Useful when explicit thread management is required.

**Task:**

- Represents an asynchronous operation or unit of work.
- Part of the Task Parallel Library (TPL).
- Supports `async` and `await`.
- Can use thread-pool threads for CPU-bound work.
- Does not necessarily create a new thread.

**Thread Example:**

```csharp
using System.Threading;

Thread thread = new Thread(() =>
{
    Console.WriteLine("Thread is running");
});

thread.Start();
```

**Task Example:**

```csharp
using System.Threading.Tasks;

Task task = Task.Run(() =>
{
    Console.WriteLine("Task is running");
});

await task;
```

**Key Differences:**

| Thread | Task |
|---|---|
| Lower-level abstraction | Higher-level abstraction |
| Represents an execution thread | Represents an operation |
| Provides explicit thread control | Provides easier operation management |
| Requires more manual management | Supports continuations and composition |
| Suitable for dedicated thread scenarios | Suitable for asynchronous and parallel operations |

**Important Interview Point:**

`async/await` does not automatically create a new thread.

For example, I/O-bound operations such as database queries or HTTP requests can be awaited without blocking a thread while waiting for the operation to complete.

---

# Additional Learning Resources

To improve your C# and .NET fundamentals, follow these official learning resources.

1. [C# Documentation — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/)
2. [C# Fundamentals — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/)
3. [.NET Documentation](https://learn.microsoft.com/en-us/dotnet/)
4. [Object-Oriented Programming in C#](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/oop)
5. [C# Type System](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/)
6. [Asynchronous Programming in C#](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)
7. [Collections in C#](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/collections)

---

## Interview Preparation Tips

For a Junior Software Engineer or Trainee Software Engineer interview, focus on:

- Understanding the fundamentals instead of memorizing answers.
- Practicing OOP concepts with real-world examples.
- Writing small C# programs regularly.
- Understanding collections and their use cases.
- Learning exception handling and debugging.
- Understanding `async/await`, Task, and Thread.
- Practicing basic SQL and database concepts.
- Learning how C# works with ASP.NET Core Web APIs.

**Learning Goal:** Build a strong foundation in C# before moving into ASP.NET Core, Entity Framework Core, REST API development, and database integration.

---

**Credits:** Some initial question ideas and graphics are sourced from CodeQuotient. Explanations and examples have been organized and refined for learning purposes.