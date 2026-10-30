# How to Use the 4 OOP Concepts in a Real-World Train Ticket Booking System

চলো, একটি Real-World Train Ticket Booking System দিয়ে OOP-এর চারটি Fundamental Concept বাস্তবে কীভাবে ব্যবহার করতে হয়, তা শিখি।

ধরো, একজন Passenger Dhaka থেকে Jashore যাওয়ার জন্য Train Ticket বুক করবে। সে Train Search করবে, Available Seat Select করবে, Payment করবে এবং Booking Confirmation পাবে।

এই পুরো System Design করার সময় আমরা C# ব্যবহার করে OOP-এর চারটি Fundamental Concept প্রয়োগ করব।

## 1. Understand the System First

প্রথমে আমাদের System-এর Requirements এবং গুরুত্বপূর্ণ Entities বুঝতে হবে।

একজন Passenger যা করতে পারবে:

1. Account তৈরি এবং Login করতে পারবে।
2. Available Trains দেখতে পারবে।
3. Train-এর Available Seats দেখতে পারবে।
4. একটি বা একাধিক Seat Select করতে পারবে।
5. 10 মিনিটের জন্য Seat Hold করতে পারবে।
6. bKash, Nagad অথবা Card দিয়ে Payment করতে পারবে।
7. Payment Successfully Verify হলে Booking Confirmation পাবে।
8. প্রয়োজনে Ticket Cancel করতে পারবে।

### Important Entities

আমাদের Train Ticket Booking System-এ কয়েকটি গুরুত্বপূর্ণ Entity থাকবে:

| Entity | Responsibility |
|---|---|
| `User` | Passenger এবং Admin-এর Common Information |
| `Passenger` | Train Ticket Search এবং Booking করবে |
| `Admin` | Train এবং Schedule Manage করবে |
| `Train` | Train-এর Information রাখবে |
| `Seat` | Seat Availability এবং Status Manage করবে |
| `Booking` | Ticket Booking Information রাখবে |
| `Payment` | Payment Information এবং Status রাখবে |
| `Notification` | Booking Confirmation পাঠাবে |

## 2. Encapsulation — Protect Booking and Seat Data

### Real-World Problem

ধরো, Train-এর A1 Seat ইতোমধ্যে একজন Passenger বুক করেছে।

এখন অন্য Passenger যেন সরাসরি Seat-এর Status পরিবর্তন করে `Available` করতে না পারে।

একইভাবে, Booking-এর Status বা Payment Amount যেন যেকেউ সরাসরি পরিবর্তন করতে না পারে।

এখানে Encapsulation ব্যবহার করতে হবে।

### Concept

Encapsulation হলো Data এবং সেই Data-এর ওপর কাজ করা Methods একই Class-এর মধ্যে রাখা এবং বাইরের Access নিয়ন্ত্রণ করা।

অর্থাৎ, Internal Data সরাসরি পরিবর্তন না করে নির্দিষ্ট Methods-এর মাধ্যমে পরিবর্তন করতে হবে।

### C# Implementation

```csharp
public class Seat
{
    public string SeatNumber { get; private set; }

    private string status = "Available";

    public Seat(string seatNumber)
    {
        SeatNumber = seatNumber;
    }

    public string GetStatus()
    {
        return status;
    }

    public bool HoldSeat()
    {
        if (status != "Available")
        {
            return false;
        }

        status = "Held";
        return true;
    }

    public void ConfirmSeat()
    {
        if (status != "Held")
        {
            throw new InvalidOperationException(
                "Seat is not held"
            );
        }

        status = "Booked";
    }

    public void ReleaseSeat()
    {
        if (status != "Held")
        {
            throw new InvalidOperationException(
                "Seat cannot be released"
            );
        }

        status = "Available";
    }
}
```

### How Does It Work?

```csharp
Seat seat = new Seat("A1");

bool isHeld = seat.HoldSeat();

if (isHeld)
{
    Console.WriteLine("Seat A1 is held");
}

Console.WriteLine(seat.GetStatus());

seat.ConfirmSeat();

Console.WriteLine(seat.GetStatus());
```

**Output:**

```text
Seat A1 is held
Held
Booked
```

### Understanding the Code

- `private status`: বাইরে থেকে সরাসরি পরিবর্তন করা যাবে না।
- `SeatNumber { get; private set; }`: বাইরে থেকে Read করা যাবে, কিন্তু সরাসরি Update করা যাবে না।
- `HoldSeat()`: শুধু Available Seat-কে Held করবে।
- `ConfirmSeat()`: শুধু Held Seat-কে Booked করবে।
- `ReleaseSeat()`: শুধু Held Seat-কে Available করবে।

### Why Use Encapsulation?

Business Rules অনুসরণ করে Data পরিবর্তন করা যায় এবং Invalid State Transition প্রতিরোধ করা যায়।

### What If We Don't Use It?

যেকোনো জায়গা থেকে Seat-এর Status পরিবর্তন করা সম্ভব হতে পারে। এতে Business Logic Maintain করা কঠিন হবে এবং Invalid Data তৈরি হতে পারে।

**Real-World Benefit:** Seat এবং Booking-এর Data Controlled Methods-এর মাধ্যমে Manage করা যায়।

## 3. Abstraction — Hide Payment Gateway Complexity

### Real-World Problem

Passenger যখন Train Ticket বুক করবে, তখন সে bKash, Nagad অথবা Card দিয়ে Payment করতে পারবে।

কিন্তু Passenger বা Booking Service-কে জানতে হবে না:

- bKash API কীভাবে কাজ করে।
- Nagad-এর Payment Request কীভাবে পাঠানো হয়।
- Card Payment Gateway কীভাবে Communicate করে।
- Gateway Response কীভাবে Handle করা হয়।

Passenger শুধু Payment করতে চাইবে।

এখানে Abstraction ব্যবহার করতে হবে।

### Concept

Abstraction হলো প্রয়োজনীয় Functionality Expose করা এবং Internal Implementation Details Hide করা।

### Step 1: Create a Common Interface

```csharp
public interface IPaymentProcessor
{
    Task<bool> ProcessPayment(decimal amount);
}
```

এই Interface বলে দিচ্ছে, প্রতিটি Payment Processor-এর `ProcessPayment()` Method থাকতে হবে।

কিন্তু Payment কীভাবে সম্পন্ন হবে, তা নির্ধারণ করছে না।

### Step 2: Implement the Interface

**bKash Payment**

```csharp
public class BkashPayment : IPaymentProcessor
{
    public async Task<bool> ProcessPayment(decimal amount)
    {
        Console.WriteLine("Processing bKash payment...");

        // Integrate bKash Payment API here.

        return true;
    }
}
```

**Nagad Payment**

```csharp
public class NagadPayment : IPaymentProcessor
{
    public async Task<bool> ProcessPayment(decimal amount)
    {
        Console.WriteLine("Processing Nagad payment...");

        // Integrate Nagad Payment API here.

        return true;
    }
}
```

**Card Payment**

```csharp
public class CardPayment : IPaymentProcessor
{
    public async Task<bool> ProcessPayment(decimal amount)
    {
        Console.WriteLine("Processing Card payment...");

        // Integrate Card Payment Gateway here.

        return true;
    }
}
```

### Why Use Abstraction?

Passenger বা Booking Service-কে Payment Provider-এর Internal Implementation জানতে হয় না। তারা শুধু Common Contract ব্যবহার করে।

### What If We Don't Use It?

প্রতিটি Payment Provider-এর Implementation আলাদাভাবে Booking Service-এ লিখতে হতে পারে। এতে Code Tightly Coupled হয়ে যাবে এবং নতুন Payment Provider যোগ করা কঠিন হবে।

**Real-World Benefit:** Payment-এর Internal Implementation Hide করে একটি Common Interface প্রদান করা যায়।

> Note: এখানে `return true` শুধু Demonstration-এর জন্য। Real Application-এ Gateway-এর Actual Response এবং Verified Payment Result ছাড়া Payment Successful ধরা যাবে না।

## 4. Inheritance — Reuse Common User Information

### Real-World Problem

Train Booking System-এ Passenger এবং Admin দুজনেই System-এর User।

তাদের কিছু Common Information রয়েছে:

- Id
- Name
- Email
- Login()
- Logout()

প্রতিটি Class-এ একই Properties এবং Methods বারবার লিখলে Code Duplication হবে।

এখানে Inheritance ব্যবহার করতে হবে।

### Concept

Inheritance হলো এমন একটি OOP Mechanism যেখানে একটি Child Class অন্য একটি Parent Class-এর Properties এবং Methods Inherit করতে পারে।

### Step 1: Create a Parent User Class

```csharp
public class User
{
    public int Id { get; set; }

    public string Name { get; set; }

    public string Email { get; set; }

    public void Login()
    {
        Console.WriteLine("User logged in");
    }

    public void Logout()
    {
        Console.WriteLine("User logged out");
    }
}
```

### Step 2: Create a Passenger Class

```csharp
public class Passenger : User
{
    public void BookTicket()
    {
        Console.WriteLine("Ticket booking requested");
    }
}
```

### Step 3: Create an Admin Class

```csharp
public class Admin : User
{
    public void ManageTrain()
    {
        Console.WriteLine("Managing train information");
    }
}
```

### How Does It Work?

```csharp
Passenger passenger = new Passenger();

passenger.Name = "Murad";

passenger.Login();
passenger.BookTicket();
```

**Output:**

```text
User logged in
Ticket booking requested
```

### Understanding the Code

- `User` হলো Parent Class।
- `Passenger` এবং `Admin` হলো Child Classes।
- উভয়েই `User`-এর Common Properties এবং Methods Reuse করছে।
- প্রত্যেক Child Class-এর নিজস্ব Functionality রয়েছে।

### Why Use Inheritance?

Common Functionality Reuse করা যায় এবং Duplicate Code কমে।

### What If We Don't Use It?

Passenger এবং Admin-এর মধ্যে Common Properties ও Methods বারবার লিখতে হবে।

**Real-World Benefit:** Common User Logic একটি Parent Class-এ রাখা যায় এবং Child Classes নিজেদের প্রয়োজনীয় Functionality Implement করতে পারে।

## 5. Polymorphism — Same Interface, Different Behavior

### Real-World Problem

Passenger বিভিন্ন Payment Method ব্যবহার করে Ticket-এর টাকা দিতে পারে।

যেমন:

- bKash
- Nagad
- Debit/Credit Card

সবগুলোর উদ্দেশ্য একই: Payment Process করা।

কিন্তু প্রতিটি Payment Gateway-এর Implementation আলাদা।

এখানে Polymorphism ব্যবহার করতে হবে।

### Concept

Polymorphism হলো একই Interface বা Method ব্যবহার করে Different Implementations Execute করা।

### Step 1: Implement Different Payment Methods

আগের Section-এ আমরা `IPaymentProcessor` Interface তৈরি করেছি।

এখন প্রতিটি Payment Class সেই Interface Implement করছে:

```csharp
public class BkashPayment : IPaymentProcessor
{
    public async Task<bool> ProcessPayment(decimal amount)
    {
        Console.WriteLine(
            $"Payment of {amount} processed via bKash"
        );

        return true;
    }
}

public class NagadPayment : IPaymentProcessor
{
    public async Task<bool> ProcessPayment(decimal amount)
    {
        Console.WriteLine(
            $"Payment of {amount} processed via Nagad"
        );

        return true;
    }
}

public class CardPayment : IPaymentProcessor
{
    public async Task<bool> ProcessPayment(decimal amount)
    {
        Console.WriteLine(
            $"Payment of {amount} processed via Card"
        );

        return true;
    }
}
```

### Step 2: Create a Booking Service

```csharp
public class BookingService
{
    public async Task MakePayment(
        IPaymentProcessor paymentProcessor,
        decimal amount)
    {
        bool isSuccessful =
            await paymentProcessor.ProcessPayment(amount);

        if (isSuccessful)
        {
            Console.WriteLine("Payment successful");
        }
        else
        {
            Console.WriteLine("Payment failed");
        }
    }
}
```

### Step 3: Use Different Payment Methods

```csharp
BookingService bookingService = new BookingService();

IPaymentProcessor payment = new BkashPayment();

await bookingService.MakePayment(payment, 1200);
```

অথবা:

```csharp
IPaymentProcessor payment = new NagadPayment();

await bookingService.MakePayment(payment, 1200);
```

অথবা:

```csharp
IPaymentProcessor payment = new CardPayment();

await bookingService.MakePayment(payment, 1200);
```

**Output:**

```text
Payment of 1200 processed via bKash
Payment successful

Payment of 1200 processed via Nagad
Payment successful

Payment of 1200 processed via Card
Payment successful
```

### Understanding the Code

- সব Payment Classes একই Interface Implement করেছে।
- প্রতিটি Class নিজের মতো করে `ProcessPayment()` Implement করেছে।
- একই Method Call হলেও Payment Method অনুযায়ী আলাদা Behavior হচ্ছে।
- `BookingService` নির্দিষ্ট কোনো Payment Class-এর ওপর নির্ভর করছে না।

### Why Use Polymorphism?

নতুন Payment Method যোগ করলেও BookingService-এর মূল Code পরিবর্তন করতে হয় না।

### What If We Don't Use It?

অনেকগুলো `if-else` বা `switch` দিয়ে Payment Provider নির্বাচন ও পরিচালনা করতে হতে পারে। এতে Code Maintain করা কঠিন হতে পারে।

**Real-World Benefit:** Common Interface-এর মাধ্যমে Multiple Payment Methods Handle করা যায়।

## 6. How All Four Concepts Work Together

এখন দেখি, একজন Passenger যখন Dhaka থেকে Jashore যাওয়ার জন্য Ticket বুক করবে, তখন চারটি OOP Concept কীভাবে একসঙ্গে কাজ করবে।

### Train Ticket Booking Workflow

1. **Passenger Login — Inheritance**

   Passenger, `User` Class-এর Login Functionality Reuse করবে।

2. **Seat Selection and Hold — Encapsulation**

   Seat-এর Status সরাসরি পরিবর্তন না করে `HoldSeat()` Method ব্যবহার করবে।

3. **Choose Payment Method — Abstraction**

   BookingService শুধু `IPaymentProcessor` Interface-এর ওপর নির্ভর করবে। Gateway-এর Internal Implementation জানার প্রয়োজন হবে না।

4. **Process Payment — Polymorphism**

   একই `ProcessPayment()` Method দিয়ে bKash, Nagad অথবা Card Payment Process করা যাবে।

5. **Booking Confirmation — Encapsulation**

   Verified Payment Success হওয়ার পর নির্দিষ্ট Business Method-এর মাধ্যমে Booking Status `CONFIRMED` করা হবে।

### Complete Workflow Diagram

```mermaid
flowchart TD
    A[Passenger Login] --> B[Search Trains]
    B --> C[Select Train and Seat]
    C --> D[Hold Seat]
    D --> E[Choose Payment Method]
    E --> F[Process Payment]
    F --> G{Payment Verified?}
    G -->|Yes| H[Confirm Booking]
    G -->|No| I[Keep Booking Pending or Mark Failed]
    H --> J[Send Confirmation Notification]
    I --> K[Release Seat After Expiration]
```

## 7. Overall Class Relationship

এই Diagram-এ দেখো, আমাদের Class-গুলোর মধ্যে কীভাবে Relationship তৈরি হয়েছে।

```mermaid
classDiagram
    User <|-- Passenger
    User <|-- Admin

    Passenger --> Booking
    Booking --> Train
    Booking --> Seat

    IPaymentProcessor <|.. BkashPayment
    IPaymentProcessor <|.. NagadPayment
    IPaymentProcessor <|.. CardPayment

    BookingService --> IPaymentProcessor

    class User {
        +Id
        +Name
        +Email
        +Login()
        +Logout()
    }

    class Passenger {
        +BookTicket()
    }

    class Admin {
        +ManageTrain()
    }

    class Train {
        +TrainNumber
        +Source
        +Destination
        +DepartureTime
    }

    class Seat {
        -status
        +HoldSeat()
        +ConfirmSeat()
        +ReleaseSeat()
    }

    class Booking {
        +BookingId
        +BookingStatus
        +ConfirmBooking()
        +CancelBooking()
    }

    class IPaymentProcessor {
        <<interface>>
        +ProcessPayment()
    }

    class BkashPayment
    class NagadPayment
    class CardPayment
```

### Understanding the Relationships

| Relationship | Meaning |
|---|---|
| `Passenger : User` | Passenger inherits User |
| `Admin : User` | Admin inherits User |
| `Booking → Train` | A Booking is associated with a Train |
| `Booking → Seat` | A Booking contains selected Seat information |
| `BookingService → IPaymentProcessor` | BookingService depends on the payment contract |
| `BkashPayment → IPaymentProcessor` | BkashPayment implements the Interface |
| `NagadPayment → IPaymentProcessor` | NagadPayment implements the Interface |
| `CardPayment → IPaymentProcessor` | CardPayment implements the Interface |

## 8. Where Should We Use Each OOP Concept in a Real-World Project?

| Project Feature | OOP Concept | Implementation |
|---|---|---|
| User Management | Inheritance | User → Passenger, Admin |
| Seat Management | Encapsulation | Private Seat Status |
| Booking Management | Encapsulation | Controlled Booking Status |
| Payment Gateway | Abstraction | IPaymentProcessor |
| Multiple Payment Methods | Polymorphism | bKash, Nagad, Card |
| Notification System | Polymorphism | Email, SMS |
| Train Management | Encapsulation | Controlled Train Information Updates |

### Additional Example: Notification System

Payment ছাড়াও Notification System-এ Polymorphism ব্যবহার করা যায়।

ধরো, Booking Confirmation পাঠানোর জন্য আমাদের Email এবং SMS—দুটি Notification Method রয়েছে।

```csharp
public interface INotificationService
{
    void Send(string message);
}
```

**Email Notification**

```csharp
public class EmailNotification : INotificationService
{
    public void Send(string message)
    {
        Console.WriteLine("Sending Email: " + message);
    }
}
```

**SMS Notification**

```csharp
public class SmsNotification : INotificationService
{
    public void Send(string message)
    {
        Console.WriteLine("Sending SMS: " + message);
    }
}
```

একই Interface ব্যবহার করে:

```csharp
INotificationService notification =
    new EmailNotification();

notification.Send("Your ticket is confirmed.");
```

অথবা:

```csharp
INotificationService notification =
    new SmsNotification();

notification.Send("Your ticket is confirmed.");
```

এখানেও একই Interface, কিন্তু Different Behavior।

## 9. Important: OOP Alone Is Not Enough

এটি একজন Junior Software Engineer-এর জন্য গুরুত্বপূর্ণ বিষয়।

ধরো, Passenger A এবং Passenger B একই সময়ে A1 Seat বুক করতে চাচ্ছে।

দুজনের Request একই সময়ে Server-এ আসতে পারে।

শুধু OOP ব্যবহার করে এই Double Booking Problem সম্পূর্ণভাবে সমাধান করা যাবে না।

এর জন্য আরও কিছু Backend Concepts প্রয়োজন।

| Problem | Required Solution | Why Needed |
|---|---|---|
| Double Booking | Database Transaction, Row Lock | একই Seat একাধিক Request-এ Book হওয়া আটকাতে |
| Temporary Seat Reservation | Seat Hold with Expiration | নির্দিষ্ট সময়ের জন্য Seat Reserve করতে |
| Duplicate Payment Request | Idempotency Key | একই Payment Request একাধিকবার Process হওয়া আটকাতে |
| Payment Verification | Verified Payment Gateway Webhook | Gateway-এর আসল Payment Result Verify করতে |
| Expired Booking | Background Worker | Expired Seat Automatically Release করতে |
| Concurrent Booking | Database Concurrency Control | Simultaneous Requests Safely Handle করতে |

### Example: 10-Minute Seat Hold

ধরো:

1. Passenger A, A1 Seat Select করল।
2. System Seat-টি `HELD` করল।
3. একটি 10-Minute Expiration Time Set করল।
4. Passenger A Payment করল।
5. Verified Payment Success হলে Booking Confirm হলো।
6. Payment না হলে Background Worker Seat আবার `AVAILABLE` করল।

### Remember

- OOP helps organize Business Logic.
- Database Transactions help maintain Data Consistency.
- Concurrency Control helps prevent Double Booking.
- Idempotency helps handle Duplicate Requests safely.
- Verified Webhooks help confirm actual Payment Results.

**Important:** `Seat` Class-এর `private status` শুধু একটি Application Object-এর Data Protect করে। এটি একাধিক Server Request বা Database Transaction-এর মধ্যে Concurrency Control নিশ্চিত করে না।

## 10. What You Should Learn Next

এই Train Ticket Booking System-কে কেন্দ্র করে তোমার Learning Sequence এমন হতে পারে:

| Step | Topic | What You Should Learn |
|---|---|---|
| 1 | Class & Object | Real-World Entity Model করা |
| 2 | Constructor | Object Initialize করা |
| 3 | Access Modifiers | `public`, `private`, `protected`, `internal` |
| 4 | Encapsulation | Data Protection |
| 5 | Inheritance | Code Reuse |
| 6 | Abstraction | Interface ও Abstract Class |
| 7 | Polymorphism | Method Overriding ও Interface Implementation |
| 8 | SOLID Principles | Maintainable OOP Design |
| 9 | Dependency Injection | Loose Coupling |
| 10 | Design Patterns | Strategy, Factory, Repository |
| 11 | Exception Handling | Application Errors Handle করা |
| 12 | Async/Await | Asynchronous Operations |
| 13 | LINQ | Data Query এবং Filtering |
| 14 | Entity Framework Core | Database Operations |
| 15 | ASP.NET Core Web API | REST API তৈরি করা |

## 11. Practical Assignment — Build a Mini Train Ticket Booking System

এবার নিজে C# দিয়ে নিচের Features Implement করার চেষ্টা করো।

### Development Checklist

- [ ] Create a `User` Parent Class.
- [ ] Create `Passenger` and `Admin` Child Classes.
- [ ] Create a `Train` Class.
- [ ] Create a `Seat` Class with private status.
- [ ] Implement `HoldSeat()`, `ConfirmSeat()` and `ReleaseSeat()`.
- [ ] Create a `Booking` Class.
- [ ] Create an `IPaymentProcessor` Interface.
- [ ] Implement `BkashPayment`, `NagadPayment` and `CardPayment`.
- [ ] Use Polymorphism to Process Different Payments.
- [ ] Confirm Booking only after Successful Payment Verification.

### Additional Challenges

Basic Features Implement করার পর এগুলো চেষ্টা করো:

1. একই Booking-এ Multiple Seats Select করা।
2. Booking-এর জন্য Unique Booking Code তৈরি করা।
3. Booking Status `PENDING_PAYMENT`, `CONFIRMED`, `CANCELLED` এবং `EXPIRED` রাখা।
4. 10-Minute Seat Hold Expiration Implement করা।
5. Duplicate Payment Request Handle করা।
6. Ticket Cancellation এবং Refund Logic Implement করা।
7. Email বা SMS Notification যোগ করা।

## 12. Recommended Project Development Path

একবারে সবকিছু Implement করার চেষ্টা না করে ধাপে ধাপে Project তৈরি করো।

### Phase 1: C# Console Application

প্রথমে শুধু C# Console Application ব্যবহার করে:

- Class and Object
- Four OOP Concepts
- Booking Logic
- Seat Management
- Payment Interface

Implement করো।

### Phase 2: ASP.NET Core Web API

এরপর Console Application-এর Business Logic ব্যবহার করে REST API তৈরি করো।

Example Endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/auth/register` | Register User |
| `POST` | `/api/auth/login` | Login |
| `GET` | `/api/trains` | Get Available Trains |
| `GET` | `/api/trains/{id}/seats` | Get Train Seats |
| `POST` | `/api/bookings` | Create Booking |
| `GET` | `/api/bookings/{id}` | Get Booking Details |
| `POST` | `/api/bookings/{id}/payment` | Initiate Payment |
| `POST` | `/api/bookings/{id}/cancel` | Cancel Booking |

### Phase 3: Database Integration

Entity Framework Core এবং PostgreSQL ব্যবহার করে Database Integration করো।

প্রাথমিকভাবে প্রয়োজন হতে পারে:

- Users
- Trains
- Seats
- Bookings
- BookingSeats
- Payments

### Phase 4: Advanced Backend Concepts

এরপর Implement করো:

- Database Transactions
- Row-Level Locking
- Idempotency
- Payment Webhooks
- Background Workers
- Logging and Exception Handling

---

## Final Takeaway

OOP-এর চারটি Fundamental Concept-এর মূল উদ্দেশ্য হলো Software-এর Code Organize করা, Data Protect করা, Code Reuse করা এবং Flexible Architecture তৈরি করা।

| OOP Concept | Main Purpose | Train Booking Example |
|---|---|---|
| Encapsulation | Protect Data | Seat Status Control |
| Abstraction | Hide Implementation | Payment Interface |
| Inheritance | Reuse Common Code | User → Passenger, Admin |
| Polymorphism | Different Behaviors | bKash, Nagad, Card |

**My Recommendation:** প্রথমে C# Console Application দিয়ে Project-টি তৈরি করো। এরপর একই Business Logic ASP.NET Core Web API, Entity Framework Core এবং PostgreSQL দিয়ে Implement করো।

এভাবে একটি ছোট Project তৈরি করতে পারলে শুধু OOP-এর Definition মুখস্থ হবে না—একটি Real-World Backend Project-এ কখন, কেন এবং কীভাবে OOP ব্যবহার করতে হয়, সেটাও বুঝতে পারবে।