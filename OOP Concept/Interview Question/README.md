# OOP Interview Questions and Answers (C#)

## 1. What is OOP and why do we use it?

**Answer:**

OOP (Object-Oriented Programming) is a programming paradigm that organizes software around Classes and Objects rather than only functions and logic.

A Class is a blueprint, and an Object is an instance of that Class.

OOP-এর মূল চারটি Concept হলো:

1. Encapsulation
2. Abstraction
3. Inheritance
4. Polymorphism

**Why do we use OOP?**

- **Code Reusability:** Existing Code পুনরায় ব্যবহার করা যায়।
- **Maintainability:** Code পরিবর্তন ও Maintain করা সহজ হয়।
- **Data Security:** Encapsulation-এর মাধ্যমে Data-এর Access নিয়ন্ত্রণ করা যায়।
- **Flexibility:** Polymorphism-এর মাধ্যমে Flexible Code লেখা যায়।
- **Modularity:** Software-কে ছোট ছোট Class ও Object-এ ভাগ করা যায়।

**Example:**

ধরুন, আমরা একটি Banking System তৈরি করছি।

এখানে `BankAccount` নামে একটি Class থাকবে। প্রতিটি Customer-এর জন্য আলাদা Object তৈরি করা যাবে।

```csharp
class BankAccount
{
    public string AccountHolder { get; set; }

    public void Deposit(double amount)
    {
        Console.WriteLine("Money Deposited");
    }
}

// Creating Objects
BankAccount account1 = new BankAccount();
BankAccount account2 = new BankAccount();
```

**Interview Summary:**

We use OOP to make software more reusable, maintainable, secure, modular, and flexible.

---

## 2. What is the difference between Encapsulation and Abstraction?

**Answer:**

Both Encapsulation and Abstraction are fundamental OOP concepts, but they solve different problems.

- **Encapsulation:** Protects Data by restricting direct access and controlling how it is modified.
- **Abstraction:** Hides implementation complexity and exposes only the necessary functionality.

### Real-Life Example

**Encapsulation – Bank Account**

আপনার Bank Account-এর Balance সরাসরি পরিবর্তন করা যাবে না। নির্দিষ্ট Methods যেমন `Deposit()` এবং `Withdraw()` ব্যবহার করতে হবে।

**Abstraction – ATM Machine**

আপনি ATM-এ Card Insert করে টাকা Withdraw করেন। কিন্তু ভিতরে কীভাবে Bank Server-এর সঙ্গে Communication হচ্ছে, তা জানতে হয় না।

### Difference

| Encapsulation | Abstraction |
|---|---|
| Focuses on Data Protection | Focuses on Complexity Hiding |
| Controls Data Access | Hides Implementation Details |
| Achieved using Access Modifiers and Classes | Achieved using Abstract Classes and Interfaces |
| Explains How Data is Controlled | Explains What Functionality is Available |

**Interview Summary:**

Encapsulation is about protecting and controlling data, whereas Abstraction is about hiding implementation details and exposing essential functionality.

---

## 3. What is the difference between Method Overloading and Method Overriding?

**Answer:**

Method Overloading and Method Overriding are two ways to achieve Polymorphism in OOP.

### Method Overloading

Method Overloading occurs when multiple methods in the same class have the same name but different parameter lists.

Parameters can differ by:

- Number of Parameters
- Type of Parameters
- Order of Parameters

**C# Example:**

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

    public double Add(double a, double b)
    {
        return a + b;
    }
}
```

এখানে `Add()` Method-এর নাম একই, কিন্তু Parameters আলাদা।

### Method Overriding

Method Overriding occurs when a Child Class provides its own implementation of a Method inherited from the Parent Class.

In C#, the Parent Method must be marked with `virtual` or `abstract`, and the Child Class uses `override` to provide its implementation.

**C# Example:**

```csharp
class Animal
{
    public virtual void MakeSound()
    {
        Console.WriteLine("Animal makes sound");
    }
}

class Dog : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("Dog barks");
    }
}
```

এখানে `Dog` Class Parent Class-এর `MakeSound()` Method-এর নিজস্ব Implementation দিয়েছে।

### Difference

| Method Overloading | Method Overriding |
|---|---|
| Same Method Name | Same Method Signature |
| Different Parameters | Same Parameters |
| Usually within the same class | Requires Inheritance |
| Compile-Time Polymorphism | Runtime Polymorphism |
| `virtual` / `override` is not required | Uses `virtual` / `override` or abstract methods |

**Interview Summary:**

Method Overloading allows multiple methods with the same name but different parameters, whereas Method Overriding allows a Child Class to provide a different implementation of an inherited method.

---

## 4. What is the difference between an Abstract Class and an Interface?

**Answer:**

Both Abstract Classes and Interfaces are used to achieve Abstraction in C#.

However, they have different purposes and capabilities.

### Abstract Class

An Abstract Class is a class that cannot be instantiated directly. It can contain both Abstract Methods and Concrete Methods.

**Example:**

```csharp
abstract class Vehicle
{
    public abstract void Start();

    public void Stop()
    {
        Console.WriteLine("Vehicle Stopped");
    }
}

class Car : Vehicle
{
    public override void Start()
    {
        Console.WriteLine("Car Started");
    }
}
```

এখানে:

- `Vehicle` একটি Abstract Class।
- `Start()` একটি Abstract Method।
- `Stop()` একটি Normal Method।
- `Car` Class `Start()` Method Implement করেছে।

### Interface

An Interface defines a contract that implementing classes must fulfill.

**Example:**

```csharp
interface IPayment
{
    void Pay(double amount);
}

class BkashPayment : IPayment
{
    public void Pay(double amount)
    {
        Console.WriteLine("Payment using Bkash");
    }
}

class CardPayment : IPayment
{
    public void Pay(double amount)
    {
        Console.WriteLine("Payment using Card");
    }
}
```

এখানে:

- `IPayment` একটি Interface।
- `BkashPayment` এবং `CardPayment` উভয় Class-কে `Pay()` Method Implement করতে হয়েছে।
- প্রতিটি Class নিজের মতো করে Payment Process Implement করেছে।

### Difference

| Abstract Class | Interface |
|---|---|
| Used as a common base class | Used to define a contract |
| Can contain fields and constructors | Cannot contain instance fields or constructors |
| Can contain Abstract and Concrete Methods | Can define method contracts and also support default implementations in modern C# |
| A Class can inherit only one Class | A Class can implement multiple Interfaces |
| Supports shared state and behavior | Primarily defines capabilities or contracts |

**When should we use them?**

- **Abstract Class:** যখন কয়েকটি Related Class-এর মধ্যে Common Properties এবং Behaviors Share করতে হবে।
- **Interface:** যখন Different Classes-এর মধ্যে Common Contract বা Capability নিশ্চিত করতে হবে।

**Interview Summary:**

An Abstract Class provides a common base with shared state and behavior, whereas an Interface defines a contract that different classes can implement.

---

## 5. What is Inheritance and why is it useful?

**Answer:**

Inheritance is an OOP concept where a Child Class acquires the Properties and Methods of a Parent Class.

It allows us to reuse existing code and establish a relationship between classes.

### C# Example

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
```

**Object Creation:**

```csharp
Dog dog = new Dog();

dog.Eat();
dog.Bark();
```

**Output:**

```text
Animal is eating
Dog is barking
```

### Why do we use Inheritance?

- **Code Reusability:** Parent Class-এর Code পুনরায় ব্যবহার করা যায়।
- **Less Duplication:** একই Code বারবার লিখতে হয় না।
- **Maintainability:** Common Logic একটি জায়গা থেকে Maintain করা যায়।
- **Extensibility:** Existing Class-এর ওপর ভিত্তি করে নতুন Class তৈরি করা যায়।

**Types of Inheritance:**

1. Single Inheritance
2. Multilevel Inheritance
3. Hierarchical Inheritance
4. Multiple Inheritance (C# does not support multiple class inheritance, but supports multiple interface implementation)
5. Hybrid Inheritance (Can be achieved using Interfaces)

**Interview Summary:**

Inheritance allows a Child Class to reuse and extend the functionality of a Parent Class, reducing code duplication and improving maintainability.

---

## 6. What is Runtime Polymorphism?

**Answer:**

Runtime Polymorphism is a type of Polymorphism where the method implementation is determined at runtime based on the actual object type.

In C#, Runtime Polymorphism is commonly achieved through Method Overriding using `virtual` and `override`, or through Interfaces.

### C# Example

```csharp
class Animal
{
    public virtual void MakeSound()
    {
        Console.WriteLine("Animal makes sound");
    }
}

class Dog : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("Dog barks");
    }
}

class Cat : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("Cat meows");
    }
}
```

**Method Call:**

```csharp
Animal animal1 = new Dog();
Animal animal2 = new Cat();

animal1.MakeSound();
animal2.MakeSound();
```

**Output:**

```text
Dog barks
Cat meows
```

### How does it work?

- `Animal` হলো Parent Class।
- `Dog` এবং `Cat` হলো Child Classes।
- উভয় Class `MakeSound()` Method Override করেছে।
- Parent Class-এর Reference ব্যবহার করেও Child Class-এর Object তৈরি করা হয়েছে।
- Runtime-এ Actual Object-এর Method Execute হয়েছে।

**Why do we use Runtime Polymorphism?**

- Flexible and Extensible Code লিখতে।
- Common Interface দিয়ে Different Objects Handle করতে।
- Conditional Logic কমাতে।
- নতুন Implementations সহজে যোগ করতে।

**Interview Summary:**

Runtime Polymorphism allows a Parent Class reference or Interface reference to call the appropriate overridden method based on the actual object type at runtime.

---

## 7. What is the difference between `private`, `public`, and `protected`?

**Answer:**

`private`, `public`, and `protected` are Access Modifiers in C#.

They control the accessibility of Classes, Properties, Fields, and Methods.

### 1. Private

`private` members can only be accessed within the same class in which they are declared.

**Example:**

```csharp
class BankAccount
{
    private double balance = 5000;

    public void ShowBalance()
    {
        Console.WriteLine(balance);
    }
}
```

এখানে `balance` শুধু `BankAccount` Class-এর ভিতরে Access করা যাবে।

### 2. Public

`public` members can be accessed from anywhere, provided the containing type is accessible.

**Example:**

```csharp
class Student
{
    public string name = "Murad";
}
```

**Access:**

```csharp
Student student = new Student();

Console.WriteLine(student.name);
```

এখানে `name` বাইরে থেকেও Access করা যাচ্ছে।

### 3. Protected

`protected` members can be accessed within the same class and its derived (Child) classes.

**Example:**

```csharp
class Animal
{
    protected void Eat()
    {
        Console.WriteLine("Animal is eating");
    }
}

class Dog : Animal
{
    public void ShowBehavior()
    {
        Eat();
    }
}
```

এখানে `Dog` Class Parent Class-এর `protected` Method Access করতে পারছে।

### Difference

| Access Modifier | Same Class | Derived Class | Outside Class |
|---|---|---|---|
| `private` | Yes | No | No |
| `public` | Yes | Yes | Yes |
| `protected` | Yes | Yes | No |

**Interview Summary:**

- `private`: Accessible only within the declaring class.
- `public`: Accessible wherever the containing type is accessible.
- `protected`: Accessible within the declaring class and its derived classes.

---

## 8. Can we achieve Polymorphism without Inheritance?

**Answer:**

Yes, we can achieve Polymorphism without Class Inheritance.

In C#, Compile-Time Polymorphism can be achieved through Method Overloading without Inheritance.

Additionally, Runtime Polymorphism can be achieved using Interfaces, without requiring one class to inherit from another class.

### Example 1: Method Overloading

```csharp
class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}
```

এখানে একই `Add()` Method বিভিন্ন Parameter Type অনুযায়ী কাজ করছে।

এটি Compile-Time Polymorphism।

### Example 2: Interface-Based Polymorphism

```csharp
interface IPayment
{
    void Pay();
}

class BkashPayment : IPayment
{
    public void Pay()
    {
        Console.WriteLine("Paid using Bkash");
    }
}

class CardPayment : IPayment
{
    public void Pay()
    {
        Console.WriteLine("Paid using Card");
    }
}
```

**Method Call:**

```csharp
IPayment payment1 = new BkashPayment();
IPayment payment2 = new CardPayment();

payment1.Pay();
payment2.Pay();
```

**Output:**

```text
Paid using Bkash
Paid using Card
```

### How does it work?

- `IPayment` একটি Interface।
- `BkashPayment` এবং `CardPayment` আলাদাভাবে Interface Implement করেছে।
- উভয় Class-এর মধ্যে Class Inheritance নেই।
- একই Interface Reference দিয়ে Different Objects Handle করা হচ্ছে।
- Runtime-এ Actual Object-এর Implementation Execute হচ্ছে।

**Interview Summary:**

Yes, Polymorphism can be achieved without Class Inheritance. Method Overloading provides Compile-Time Polymorphism, while Interface Implementation provides Runtime Polymorphism without requiring Class Inheritance.

---

## Final Revision: Quick Interview Notes

| Question | Key Concept |
|---|---|
| What is OOP? | Programming using Classes and Objects |
| Encapsulation vs Abstraction | Data Protection vs Complexity Hiding |
| Overloading vs Overriding | Different Parameters vs Different Implementation |
| Abstract Class vs Interface | Shared Base vs Contract |
| Inheritance | Code Reusability |
| Runtime Polymorphism | Method Execution Based on Actual Object |
| Access Modifiers | Control Accessibility |
| Polymorphism without Inheritance | Overloading and Interfaces |

## Learning Advice

Interview-তে শুধু Definition বললেই হবে না। প্রতিটি Concept-এর ক্ষেত্রে নিচের বিষয়গুলো Explain করার Practice করতে হবে:

1. **What is it?** — Concept-টি কী?
2. **Why do we use it?** — কেন ব্যবহার করা হয়?
3. **How does it work?** — কীভাবে কাজ করে?
4. **Real-World Example** — বাস্তব Software Project-এ কোথায় ব্যবহার হয়?
5. **Code Example** — ছোট একটি C# Example দিয়ে বোঝানো।

এই পাঁচটি বিষয় ভালোভাবে Explain করতে পারলে OOP Fundamentals নিয়ে Junior Software Engineer Interview-তে আত্মবিশ্বাসের সঙ্গে উত্তর দিতে পারবে.