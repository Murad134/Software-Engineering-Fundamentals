# SOLID Principles in Object-Oriented Programming (OOP)

## Introduction to SOLID

SOLID হলো Object-Oriented Programming (OOP)-এর পাঁচটি গুরুত্বপূর্ণ Design Principle, যা maintainable, reusable, flexible, testable এবং scalable software তৈরি করতে সাহায্য করে।

SOLID-এর পাঁচটি principle হলো:

1. **S — Single Responsibility Principle (SRP)**
2. **O — Open/Closed Principle (OCP)**
3. **L — Liskov Substitution Principle (LSP)**
4. **I — Interface Segregation Principle (ISP)**
5. **D — Dependency Inversion Principle (DIP)**

এই principles অনুসরণ করলে software-এর code পরিবর্তন, testing এবং নতুন functionality যোগ করা সহজ হয়।

## Real-World Example: Train Ticket Booking System

ধরো, আমরা একটি Train Ticket Booking System তৈরি করছি।

একজন Passenger এই system ব্যবহার করে:

- Train search করতে পারবে।
- Available seat দেখতে পারবে।
- Seat select করে ticket book করতে পারবে।
- Payment করতে পারবে।
- Booking confirmation পাবে।

এই system design করার সময় SOLID principles কীভাবে ব্যবহার করা যায়, তা দেখা যাক।

---

## 1. Single Responsibility Principle (SRP)

### Definition

**A class should have only one reason to change.**

অর্থাৎ, একটি Class-এর একটি নির্দিষ্ট responsibility থাকা উচিত। একটি Class-এর মধ্যে একাধিক unrelated কাজ রাখা উচিত নয়।

### Why is SRP Needed?

ধরো, আমাদের `BookingService` class একই সঙ্গে:

- Seat availability check করে।
- Booking create করে।
- Payment process করে।
- Email notification পাঠায়।

এখন Payment system পরিবর্তন হলে `BookingService` পরিবর্তন করতে হবে। Email service পরিবর্তন হলেও একই class পরিবর্তন করতে হবে।

এভাবে একটি Class-এর ওপর অনেক দায়িত্ব চলে আসে।

ফলে:
- Code maintain করা কঠিন হয়।
- Testing জটিল হয়।
- একটি feature পরিবর্তন করলে অন্য feature-এ সমস্যা হতে পারে।

### Bad Example

```csharp
public class BookingService
{
    public void CreateBooking()
    {
        Console.WriteLine("Booking created");
    }

    public void ProcessPayment()
    {
        Console.WriteLine("Payment processed");
    }

    public void SendEmail()
    {
        Console.WriteLine("Email sent");
    }
}
```

এখানে `BookingService` তিনটি আলাদা responsibility পালন করছে।

### Good Example

প্রতিটি responsibility আলাদা Class-এ ভাগ করে দেওয়া যায়।

```csharp
public class BookingService
{
    public void CreateBooking()
    {
        Console.WriteLine("Booking created");
    }
}

public class PaymentService
{
    public void ProcessPayment()
    {
        Console.WriteLine("Payment processed");
    }
}

public class EmailService
{
    public void SendEmail()
    {
        Console.WriteLine("Email sent");
    }
}
```

এখন প্রতিটি Class-এর নির্দিষ্ট দায়িত্ব রয়েছে।

### Real-World Mapping

| Class | Responsibility |
|---|---|
| BookingService | Booking management |
| SeatService | Seat availability and selection |
| PaymentService | Payment processing |
| EmailService | Email notification |

### When to Use SRP?

যখন একটি Class-এর মধ্যে একাধিক unrelated responsibility থাকে এবং বিভিন্ন কারণে Class-টি পরিবর্তন করতে হয়, তখন SRP প্রয়োগ করতে হবে।

**Remember:** One Class = One Main Responsibility.

---

## 2. Open/Closed Principle (OCP)

### Definition

**Software entities should be open for extension but closed for modification.**

অর্থাৎ, existing code বারবার পরিবর্তন না করে নতুন functionality যোগ করার সুযোগ থাকা উচিত।

### Why is OCP Needed?

ধরো, আমাদের Train Ticket Booking System-এ বর্তমানে bKash দিয়ে payment করা যায়।

```csharp
public class PaymentService
{
    public void Pay(string method)
    {
        if (method == "bKash")
        {
            Console.WriteLine("Payment through bKash");
        }
        else if (method == "Nagad")
        {
            Console.WriteLine("Payment through Nagad");
        }
    }
}
```

এখন নতুন payment method হিসেবে Card যোগ করতে চাইলে existing `PaymentService` class পরিবর্তন করতে হবে।

পরবর্তীতে আরও payment method যোগ হলে conditional statement বাড়তে থাকবে।

এতে existing code পরিবর্তনের ঝুঁকি বাড়ে।

### Good Example

প্রথমে একটি Interface তৈরি করি।

```csharp
public interface IPaymentProcessor
{
    void Pay(decimal amount);
}
```

এখন প্রতিটি payment method এই Interface implement করবে।

```csharp
public class BkashPayment : IPaymentProcessor
{
    public void Pay(decimal amount)
    {
        Console.WriteLine("Payment through bKash");
    }
}

public class NagadPayment : IPaymentProcessor
{
    public void Pay(decimal amount)
    {
        Console.WriteLine("Payment through Nagad");
    }
}

public class CardPayment : IPaymentProcessor
{
    public void Pay(decimal amount)
    {
        Console.WriteLine("Payment through Card");
    }
}
```

এখন `PaymentService` নির্দিষ্ট payment implementation-এর ওপর নির্ভর না করে Interface-এর মাধ্যমে কাজ করবে।

```csharp
public class PaymentService
{
    public void ProcessPayment(
        IPaymentProcessor paymentProcessor,
        decimal amount)
    {
        paymentProcessor.Pay(amount);
    }
}
```

নতুন payment method যোগ করতে হলে নতুন Class তৈরি করলেই হবে। Existing `PaymentService` পরিবর্তন করতে হবে না।

### Real-World Mapping

| Existing Feature | New Extension |
|---|---|
| bKash Payment | Nagad Payment |
| Nagad Payment | Card Payment |
| Card Payment | New Payment Gateway |

### When to Use OCP?

যখন কোনো feature ভবিষ্যতে আরও implementation বা functionality দিয়ে extend হওয়ার সম্ভাবনা থাকে, তখন abstraction ও polymorphism ব্যবহার করে OCP অনুসরণ করা যায়।

**Remember:** Extend existing behavior without repeatedly modifying stable code.

---

## 3. Liskov Substitution Principle (LSP)

### Definition

**Objects of a superclass should be replaceable with objects of its subclasses without breaking the correctness of the program.**

অর্থাৎ, কোনো Parent Class-এর পরিবর্তে তার Child Class ব্যবহার করলেও program-এর expected behavior ঠিক থাকতে হবে।

### Why is LSP Needed?

ধরো, আমাদের system-এ একটি `User` Parent Class রয়েছে।

এর Child Class:

- Passenger
- Admin

দুজনেই User-এর সাধারণ বৈশিষ্ট্য ব্যবহার করতে পারবে।

কিন্তু Child Class যদি Parent Class-এর expected behavior পরিবর্তন করে বা এমন operation support না করে, যা Parent Class-এর contract-এ থাকার কথা, তাহলে সমস্যা তৈরি হবে।

### Bad Example

```csharp
public class User
{
    public virtual void BookTicket()
    {
        Console.WriteLine("Ticket booked");
    }
}

public class Passenger : User
{
    public override void BookTicket()
    {
        Console.WriteLine("Passenger booked ticket");
    }
}

public class Admin : User
{
    public override void BookTicket()
    {
        throw new NotImplementedException();
    }
}
```

এখানে `Admin`-কে `User` হিসেবে ব্যবহার করে `BookTicket()` call করলে exception হবে।

অর্থাৎ, Parent Class-এর expected behavior Child Class বজায় রাখতে পারছে না।

### Good Example

যে capability সবার জন্য প্রযোজ্য নয়, সেটিকে common Parent Class-এ রাখা উচিত নয়।

```csharp
public class User
{
    public string Name { get; set; }
}

public interface ITicketBooker
{
    void BookTicket();
}

public class Passenger : User, ITicketBooker
{
    public void BookTicket()
    {
        Console.WriteLine("Passenger booked ticket");
    }
}

public class Admin : User
{
    // Admin does not need ticket booking capability.
}
```

এখন `Passenger` ticket book করতে পারবে, কিন্তু `Admin`-কে অপ্রয়োজনীয় method implement করতে হচ্ছে না।

### Real-World Mapping

| Class | Expected Behavior |
|---|---|
| User | Common user information |
| Passenger | Can book tickets |
| Admin | Can manage system |

### When to Use LSP?

যখন inheritance ব্যবহার করা হয়, তখন নিশ্চিত করতে হবে Child Class যেন Parent Class-এর expected behavior ভঙ্গ না করে।

**Remember:** A Child Class should be safely usable wherever its Parent Class is expected.

---

## 4. Interface Segregation Principle (ISP)

### Definition

**Clients should not be forced to depend on interfaces they do not use.**

অর্থাৎ, একটি বড় Interface তৈরি করে সব ধরনের method রাখার পরিবর্তে ছোট এবং নির্দিষ্ট responsibility-ভিত্তিক Interface তৈরি করা উচিত।

### Why is ISP Needed?

ধরো, Train Ticket Booking System-এর জন্য একটি Interface তৈরি করা হলো।

```csharp
public interface IUserActions
{
    void BookTicket();
    void CancelTicket();
    void ManageUsers();
    void GenerateReport();
}
```

এখন `Passenger` এবং `Admin` উভয়কেই সব method implement করতে হবে।

কিন্তু Passenger-এর `ManageUsers()` বা `GenerateReport()` করার প্রয়োজন নেই।

আবার Admin-এর ticket booking করার প্রয়োজন নাও থাকতে পারে।

এটি unnecessary dependency তৈরি করে।

### Good Example

Interface-গুলো আলাদা করে তৈরি করি।

```csharp
public interface ITicketBooking
{
    void BookTicket();
    void CancelTicket();
}

public interface IUserManagement
{
    void ManageUsers();
}

public interface IReportGeneration
{
    void GenerateReport();
}
```

এখন প্রয়োজন অনুযায়ী Class Interface implement করবে।

```csharp
public class Passenger : ITicketBooking
{
    public void BookTicket()
    {
        Console.WriteLine("Ticket booked");
    }

    public void CancelTicket()
    {
        Console.WriteLine("Ticket cancelled");
    }
}

public class Admin : IUserManagement, IReportGeneration
{
    public void ManageUsers()
    {
        Console.WriteLine("Users managed");
    }

    public void GenerateReport()
    {
        Console.WriteLine("Report generated");
    }
}
```

এখন প্রতিটি Class শুধু প্রয়োজনীয় Interface implement করছে।

### Real-World Mapping

| Interface | Responsibility |
|---|---|
| ITicketBooking | Book and cancel tickets |
| IUserManagement | Manage users |
| IReportGeneration | Generate reports |
| IPaymentProcessor | Process payments |

### When to Use ISP?

যখন একটি Interface-এ অনেকগুলো unrelated method থাকে এবং বিভিন্ন Class-এর সব method প্রয়োজন হয় না, তখন Interface-কে ছোট ছোট অংশে ভাগ করতে হবে।

**Remember:** Small, focused interfaces are better than one large interface.

---

## 5. Dependency Inversion Principle (DIP)

### Definition

**High-level modules should not depend on low-level modules. Both should depend on abstractions.**

অর্থাৎ, High-level business logic সরাসরি কোনো конкрет implementation-এর ওপর নির্ভর করবে না। উভয়ই Interface বা abstraction-এর ওপর নির্ভর করবে।

### Why is DIP Needed?

ধরো, আমাদের `BookingService` সরাসরি `BkashPayment` Class ব্যবহার করছে।

```csharp
public class BkashPayment
{
    public void Pay(decimal amount)
    {
        Console.WriteLine("Payment through bKash");
    }
}

public class BookingService
{
    private BkashPayment payment = new BkashPayment();

    public void ConfirmBooking()
    {
        payment.Pay(1000);
        Console.WriteLine("Booking confirmed");
    }
}
```

এখানে `BookingService` সরাসরি `BkashPayment`-এর ওপর dependent।

এখন bKash-এর পরিবর্তে Nagad বা Card ব্যবহার করতে চাইলে `BookingService` পরিবর্তন করতে হবে।

এতে High-level business logic payment implementation-এর সঙ্গে tightly coupled হয়ে যায়।

### Good Example

প্রথমে একটি abstraction তৈরি করি।

```csharp
public interface IPaymentProcessor
{
    void Pay(decimal amount);
}
```

এরপর implementation তৈরি করি।

```csharp
public class BkashPayment : IPaymentProcessor
{
    public void Pay(decimal amount)
    {
        Console.WriteLine("Payment through bKash");
    }
}

public class NagadPayment : IPaymentProcessor
{
    public void Pay(decimal amount)
    {
        Console.WriteLine("Payment through Nagad");
    }
}
```

এখন `BookingService` Interface-এর ওপর depend করবে।

```csharp
public class BookingService
{
    private readonly IPaymentProcessor _paymentProcessor;

    public BookingService(IPaymentProcessor paymentProcessor)
    {
        _paymentProcessor = paymentProcessor;
    }

    public void ConfirmBooking()
    {
        _paymentProcessor.Pay(1000);
        Console.WriteLine("Booking confirmed");
    }
}
```

এখানে Constructor Injection ব্যবহার করা হয়েছে।

এখন `BookingService`-কে পরিবর্তন না করেই আলাদা payment implementation inject করা যায়।

### Real-World Mapping

| High-Level Module | Abstraction | Low-Level Module |
|---|---|---|
| BookingService | IPaymentProcessor | BkashPayment |
| BookingService | IPaymentProcessor | NagadPayment |
| NotificationService | INotificationSender | EmailSender |
| NotificationService | INotificationSender | SmsSender |

### When to Use DIP?

যখন কোনো business logic সরাসরি database, payment gateway, email service বা অন্য concrete implementation-এর ওপর নির্ভর করে, তখন Interface ও Dependency Injection ব্যবহার করে coupling কমানো যায়।

**Remember:** Depend on abstractions, not concrete implementations.

---

# SOLID Principles: Quick Comparison

| Principle | Main Idea | Main Problem It Solves |
|---|---|---|
| SRP | One responsibility per class | Too many responsibilities |
| OCP | Open for extension, closed for modification | Repeated code modification |
| LSP | Subclasses must preserve expected behavior | Incorrect inheritance |
| ISP | Small, focused interfaces | Unnecessary dependencies |
| DIP | Depend on abstractions | Tight coupling |

# How SOLID Principles Work Together

একটি বাস্তব software project-এ SOLID principles আলাদাভাবে কাজ করলেও একে অপরের সঙ্গে সম্পর্কিত।

উদাহরণ:

1. **SRP:** Booking, Payment এবং Notification-এর দায়িত্ব আলাদা রাখা।
2. **OCP:** নতুন payment method যোগ করার জন্য existing business logic পরিবর্তন না করা।
3. **LSP:** Inheritance ব্যবহার করলে Child Class-এর behavior Parent Class-এর contract বজায় রাখা।
4. **ISP:** Passenger ও Admin-এর জন্য প্রয়োজন অনুযায়ী আলাদা Interface তৈরি করা।
5. **DIP:** BookingService-কে concrete payment implementation-এর পরিবর্তে Interface-এর ওপর নির্ভরশীল করা।

## Important: SOLID Does Not Mean More Classes Everywhere

SOLID অনুসরণ করার অর্থ অপ্রয়োজনে অনেক Class, Interface বা abstraction তৈরি করা নয়।

অতিরিক্ত abstraction code-কে অকারণে complex করে তুলতে পারে।

প্রয়োজন অনুযায়ী SOLID ব্যবহার করতে হবে।


# Final Summary

SOLID Principles-এর মূল উদ্দেশ্য হলো software-কে এমনভাবে design করা, যেন ভবিষ্যতে নতুন feature যোগ করা, existing code পরিবর্তন করা, testing এবং maintenance করা সহজ হয়।

একজন Software Engineer হিসেবে শুধু code কাজ করছে কি না, সেটিই গুরুত্বপূর্ণ নয়। Code কীভাবে structured, maintainable এবং extensible হচ্ছে, সেটিও গুরুত্বপূর্ণ।

**Good code solves today's problem. Good design makes tomorrow's changes easier.**