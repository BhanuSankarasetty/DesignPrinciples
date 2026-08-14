# Software Design Principles in C#

Software Design Principles are general guidelines that help developers build software that is:

- Easy to understand
- Easy to maintain
- Easy to test
- Easy to modify
- Easy to extend

The goal is not only to write code that works today, but to write code that can evolve when requirements change.

---

# Why Do We Need Design Principles?

Imagine a team working on a large food-delivery application.

Different developers work on:

- Orders
- Payments
- Restaurants
- Delivery
- Notifications

Everything works correctly.

Now suppose a developer makes a small change in the payment functionality.

Suddenly:

- Order confirmation stops working
- Notifications fail
- Another feature starts throwing errors

Why?

The problem may not be incorrect code. The problem can be poor software design.

Different components may be:

- Too tightly coupled
- Responsible for too many things
- Dependent on concrete implementations
- Repeating the same logic
- More complicated than necessary

Design principles help us reduce these problems.

> Good software is not only software that works today.  
> Good software is software that can continue to evolve when requirements change tomorrow.

---

# 1. Single Responsibility Principle (SRP)

> A class should have one clear responsibility.

## Without SRP

```csharp
class Order
{
    public void CalculateTotal()
    {
        Console.WriteLine("Calculating order total...");
    }

    public void SaveToDatabase()
    {
        Console.WriteLine("Saving order to database...");
    }

    public void SendNotification()
    {
        Console.WriteLine("Sending notification...");
    }

    public void GenerateInvoice()
    {
        Console.WriteLine("Generating invoice...");
    }
}
```

### Problem

The `Order` class has four different responsibilities:

```text
Order
 ├── Calculate order total
 ├── Save order to database
 ├── Send notification
 └── Generate invoice
```

If the notification system changes, the `Order` class must also change.

That means one class has too many reasons to change.

## With SRP

```csharp
class OrderCalculator
{
    public void CalculateTotal()
    {
        Console.WriteLine("Calculating order total...");
    }
}

class OrderRepository
{
    public void SaveOrder()
    {
        Console.WriteLine("Saving order to database...");
    }
}

class NotificationService
{
    public void SendNotification()
    {
        Console.WriteLine("Sending notification...");
    }
}

class InvoiceService
{
    public void GenerateInvoice()
    {
        Console.WriteLine("Generating invoice...");
    }
}
```

Now each class has one responsibility:

```text
OrderCalculator
    → Calculates order total

OrderRepository
    → Saves order

NotificationService
    → Sends notifications

InvoiceService
    → Generates invoices
```

### Benefit

If the notification system changes, only `NotificationService` needs to change.

---

# 2. Open/Closed Principle (OCP)

> Software entities should be open for extension but closed for modification.

Suppose our food-delivery application supports different payment methods.

## Without OCP

```csharp
class PaymentService
{
    public void Pay(string paymentMethod)
    {
        if (paymentMethod == "UPI")
        {
            Console.WriteLine("Processing UPI payment");
        }
        else if (paymentMethod == "CreditCard")
        {
            Console.WriteLine("Processing Credit Card payment");
        }
    }
}
```

Now suppose we add PayPal:

```csharp
class PaymentService
{
    public void Pay(string paymentMethod)
    {
        if (paymentMethod == "UPI")
        {
            Console.WriteLine("Processing UPI payment");
        }
        else if (paymentMethod == "CreditCard")
        {
            Console.WriteLine("Processing Credit Card payment");
        }
        else if (paymentMethod == "PayPal")
        {
            Console.WriteLine("Processing PayPal payment");
        }
    }
}
```

### Problem

Every new payment method requires modifying the existing class.

As the number of payment methods increases, the class becomes larger and more difficult to maintain.

## With OCP

Create an abstraction:

```csharp
interface IPayment
{
    void Pay();
}
```

UPI:

```csharp
class UpiPayment : IPayment
{
    public void Pay()
    {
        Console.WriteLine("Processing UPI payment");
    }
}
```

Credit Card:

```csharp
class CreditCardPayment : IPayment
{
    public void Pay()
    {
        Console.WriteLine("Processing Credit Card payment");
    }
}
```

PayPal:

```csharp
class PayPalPayment : IPayment
{
    public void Pay()
    {
        Console.WriteLine("Processing PayPal payment");
    }
}
```

Adding PayPal does not require modifying the UPI or Credit Card classes.

### Benefit

The system is:

```text
Open for extension
        +
Closed for modification
```

New functionality can be added through new implementations.

---

# 3. Liskov Substitution Principle (LSP)

> A child class should be usable wherever its parent class is expected without causing unexpected behavior.

## Without LSP

Suppose we create a `Bird` class with a `Fly()` method.

```csharp
class Bird
{
    public virtual void Fly()
    {
        Console.WriteLine("Bird is flying");
    }
}
```

Now we create a Penguin:

```csharp
class Penguin : Bird
{
    public override void Fly()
    {
        throw new Exception("Penguins cannot fly!");
    }
}
```

Now:

```csharp
Bird bird = new Penguin();

bird.Fly();
```

This causes an exception.

### Problem

`Penguin` is a `Bird`, but it cannot perform the behavior promised by the parent class.

The problem is the abstraction.

## With LSP

Separate general bird behavior from flying behavior.

```csharp
class Bird
{
    public void Eat()
    {
        Console.WriteLine("Bird is eating");
    }
}
```

Create a separate flying interface:

```csharp
interface IFlyingBird
{
    void Fly();
}
```

Eagle:

```csharp
class Eagle : Bird, IFlyingBird
{
    public void Fly()
    {
        Console.WriteLine("Eagle is flying");
    }
}
```

Penguin:

```csharp
class Penguin : Bird
{
    // Penguin does not implement IFlyingBird
}
```

### Benefit

We don't force a child class to support behavior that it cannot perform.

---

# 4. Interface Segregation Principle (ISP)

> A class should not be forced to implement methods that it does not need.

## Without ISP

Create one large interface:

```csharp
interface IWorker
{
    void Work();
    void Eat();
    void Sleep();
}
```

Now a robot is forced to implement all methods:

```csharp
class Robot : IWorker
{
    public void Work()
    {
        Console.WriteLine("Robot is working");
    }

    public void Eat()
    {
        throw new NotImplementedException();
    }

    public void Sleep()
    {
        throw new NotImplementedException();
    }
}
```

### Problem

A robot can work, but it does not eat or sleep.

The interface forces the class to implement methods that are irrelevant to it.

## With ISP

Split the large interface into smaller interfaces:

```csharp
interface IWorkable
{
    void Work();
}

interface IEatable
{
    void Eat();
}

interface ISleepable
{
    void Sleep();
}
```

Human:

```csharp
class Human : IWorkable, IEatable, ISleepable
{
    public void Work()
    {
        Console.WriteLine("Human is working");
    }

    public void Eat()
    {
        Console.WriteLine("Human is eating");
    }

    public void Sleep()
    {
        Console.WriteLine("Human is sleeping");
    }
}
```

Robot:

```csharp
class Robot : IWorkable
{
    public void Work()
    {
        Console.WriteLine("Robot is working");
    }
}
```

### Benefit

Each class implements only the functionality it actually needs.

---

# 5. Dependency Inversion Principle (DIP)

> High-level modules should not directly depend on low-level modules. Both should depend on abstractions.

## Without DIP

Concrete database:

```csharp
class MySQLDatabase
{
    public void SaveOrder()
    {
        Console.WriteLine("Order saved in MySQL");
    }
}
```

`OrderService` directly creates the database:

```csharp
class OrderService
{
    private MySQLDatabase database = new MySQLDatabase();

    public void PlaceOrder()
    {
        database.SaveOrder();
    }
}
```

Dependency:

```text
OrderService
     |
     v
MySQLDatabase
```

### Problem

`OrderService` is tightly coupled to MySQL.

If we switch to MongoDB, `OrderService` has to change.

## With DIP

Create an abstraction:

```csharp
interface IOrderDatabase
{
    void SaveOrder();
}
```

MySQL:

```csharp
class MySQLDatabase : IOrderDatabase
{
    public void SaveOrder()
    {
        Console.WriteLine("Order saved in MySQL");
    }
}
```

MongoDB:

```csharp
class MongoDatabase : IOrderDatabase
{
    public void SaveOrder()
    {
        Console.WriteLine("Order saved in MongoDB");
    }
}
```

`OrderService` now depends on the abstraction:

```csharp
class OrderService
{
    private readonly IOrderDatabase database;

    public OrderService(IOrderDatabase database)
    {
        this.database = database;
    }

    public void PlaceOrder()
    {
        database.SaveOrder();
    }
}
```

Using MySQL:

```csharp
IOrderDatabase database = new MySQLDatabase();

OrderService service = new OrderService(database);

service.PlaceOrder();
```

Switching to MongoDB:

```csharp
IOrderDatabase database = new MongoDatabase();

OrderService service = new OrderService(database);

service.PlaceOrder();
```

### Benefit

`OrderService` does not care which database implementation is being used.

This gives us:

- Loose coupling
- Easier testing
- Easier replacement of implementations
- Better maintainability

---

# SOLID Summary

```text
S → Single Responsibility Principle
    One class should have one clear responsibility.

O → Open/Closed Principle
    Extend functionality without unnecessarily modifying existing code.

L → Liskov Substitution Principle
    Child classes should behave correctly as their parent type.

I → Interface Segregation Principle
    Prefer small, focused interfaces.

D → Dependency Inversion Principle
    Depend on abstractions rather than concrete implementations.
```

---

# 6. DRY — Don't Repeat Yourself

> Avoid duplicating the same logic in multiple places.

## Without DRY

The same tax calculation exists in multiple classes.

```csharp
class OrderService
{
    public double CalculateTotal(double price)
    {
        double tax = price * 0.18;

        return price + tax;
    }
}
```

Another class repeats the same logic:

```csharp
class InvoiceService
{
    public double CalculateTotal(double price)
    {
        double tax = price * 0.18;

        return price + tax;
    }
}
```

### Problem

If the tax changes from 18% to 20%, we have to update multiple places.

There is also a chance that we update one place and forget another.

## With DRY

Create one reusable component:

```csharp
class TaxCalculator
{
    public double CalculateTax(double price)
    {
        return price * 0.18;
    }
}
```

Use it from `OrderService`:

```csharp
class OrderService
{
    private readonly TaxCalculator taxCalculator = new TaxCalculator();

    public double CalculateTotal(double price)
    {
        return price + taxCalculator.CalculateTax(price);
    }
}
```

Use it from `InvoiceService`:

```csharp
class InvoiceService
{
    private readonly TaxCalculator taxCalculator = new TaxCalculator();

    public double CalculateTotal(double price)
    {
        return price + taxCalculator.CalculateTax(price);
    }
}
```

### Benefit

The tax calculation exists in one place.

If the tax changes, we change it once.

---

# 7. KISS — Keep It Simple

> Prefer a simple solution over unnecessary complexity.

Suppose the business requirement is:

```text
Order > ₹500 → Free delivery
Order <= ₹500 → ₹50 delivery
```

## Without KISS

```csharp
class DeliveryCalculator
{
    public int CalculateDeliveryCharge(double orderAmount)
    {
        bool isEligibleForFreeDelivery = false;

        if (orderAmount > 500)
        {
            isEligibleForFreeDelivery = true;
        }

        if (isEligibleForFreeDelivery == true)
        {
            return 0;
        }
        else
        {
            return 50;
        }
    }
}
```

The code works, but the implementation is unnecessarily complicated.

## With KISS

```csharp
class DeliveryCalculator
{
    public int CalculateDeliveryCharge(double orderAmount)
    {
        return orderAmount > 500 ? 0 : 50;
    }
}
```

### Benefit

The second implementation is easier to read and understand.

KISS does not mean:

```text
"Always write the shortest code."
```

It means:

```text
"Do not introduce unnecessary complexity."
```

---

# 8. YAGNI — You Aren't Gonna Need It

> Do not implement functionality simply because you think you might need it in the future.

Suppose the current application only requires:

```text
UPI
Credit Card
```

## Without YAGNI

A developer might implement many future possibilities:

```csharp
class PaymentService
{
    public void ProcessUPI()
    {
    }

    public void ProcessCreditCard()
    {
    }

    public void ProcessPayPal()
    {
    }

    public void ProcessBitcoin()
    {
    }

    public void ProcessCrypto()
    {
    }

    public void ProcessInternationalCard()
    {
    }

    public void ProcessGiftCard()
    {
    }
}
```

### Problem

We are building features that are not currently required.

This increases:

- Development effort
- Testing effort
- Maintenance effort
- Code complexity

## With YAGNI

Implement only what is currently required:

```csharp
class PaymentService
{
    public void ProcessUPI()
    {
        Console.WriteLine("Processing UPI payment");
    }

    public void ProcessCreditCard()
    {
        Console.WriteLine("Processing Credit Card payment");
    }
}
```

If PayPal becomes a real requirement later, we can add it then.

### Benefit

The codebase remains smaller and easier to maintain.

---

# 9. Coupling

> Coupling describes how strongly different components depend on each other.

Generally, we prefer:

```text
LOW COUPLING
```

## Without Low Coupling

```csharp
class OrderService
{
    private MySQLDatabase database = new MySQLDatabase();

    private EmailService email = new EmailService();

    private PaymentService payment = new PaymentService();

    public void PlaceOrder()
    {
        payment.ProcessPayment();

        database.SaveOrder();

        email.SendEmail();
    }
}
```

Dependency structure:

```text
              MySQLDatabase
                   ^
                   |
PaymentService <-- OrderService --> EmailService
```

### Problem

`OrderService` directly depends on several concrete implementations.

Changing the database, payment system, or notification system may require modifying `OrderService`.

## With Low Coupling

Use abstractions:

```csharp
interface IDatabase
{
    void SaveOrder();
}

interface IPayment
{
    void ProcessPayment();
}

interface INotification
{
    void SendNotification();
}
```

Now:

```csharp
class OrderService
{
    private readonly IDatabase database;

    private readonly IPayment payment;

    private readonly INotification notification;

    public OrderService(
        IDatabase database,
        IPayment payment,
        INotification notification)
    {
        this.database = database;
        this.payment = payment;
        this.notification = notification;
    }

    public void PlaceOrder()
    {
        payment.ProcessPayment();

        database.SaveOrder();

        notification.SendNotification();
    }
}
```

### Benefit

`OrderService` depends on abstractions rather than specific implementations.

This makes components easier to replace and test.

---

# 10. Cohesion

> Cohesion describes how closely related the responsibilities inside a component are.

Generally, we prefer:

```text
HIGH COHESION
```

## Without High Cohesion

```csharp
class FoodDeliveryManager
{
    public void CalculateSalary()
    {
        // Salary logic
    }

    public void ProcessPayment()
    {
        // Payment logic
    }

    public void PrepareFood()
    {
        // Restaurant logic
    }

    public void SendEmail()
    {
        // Notification logic
    }

    public void TrackDelivery()
    {
        // Delivery logic
    }
}
```

### Problem

The class contains unrelated responsibilities.

```text
FoodDeliveryManager
 ├── Salary
 ├── Payment
 ├── Food preparation
 ├── Email
 └── Delivery
```

These responsibilities do not belong together.

## With High Cohesion

Separate related functionality:

```csharp
class PaymentService
{
    public void ProcessPayment()
    {
        // Payment-related logic
    }
}

class RestaurantService
{
    public void PrepareFood()
    {
        // Restaurant-related logic
    }
}

class NotificationService
{
    public void SendEmail()
    {
        // Notification-related logic
    }
}

class DeliveryService
{
    public void TrackDelivery()
    {
        // Delivery-related logic
    }
}
```

### Benefit

Each class contains functionality that is closely related.

This makes the application easier to understand, test, and maintain.

---

# How These Principles Work Together

A simplified food-delivery application could look like:

```text
                    Food Delivery Application

                           API Layer
                              |
          ┌───────────────────┼───────────────────┐
          |                   |                   |
          v                   v                   v
    OrderService       PaymentService      RestaurantService
          |                   |                   |
          v                   v                   v
   OrderRepository       IPayment          RestaurantRepository
          |                   |                   |
          v                   v                   v
      Database          UPI / Card         Restaurant Database

                              |
                              v
                     NotificationService
```

The principles work together:

```text
SRP
→ Each service has a clear responsibility.

OCP
→ New payment methods can be added without modifying existing implementations.

LSP
→ Implementations should correctly follow the behavior expected from their abstractions.

ISP
→ Interfaces should contain only related operations.

DIP
→ Services should depend on abstractions.

DRY
→ Common logic should not be duplicated.

KISS
→ Avoid unnecessary complexity.

YAGNI
→ Don't build features before they are actually required.

Low Coupling
→ Components should have minimal unnecessary dependencies.

High Cohesion
→ Related functionality should stay together.
```

---

# Principles Are Guidelines, Not Absolute Rules

Design principles should not be applied blindly.

For example:

```text
More abstractions
        ↓
Lower coupling
        ↓
But potentially more complexity
```

Another example:

```text
More classes
        ↓
Better separation of responsibilities
        ↓
But potentially harder to understand
```

Therefore, software design requires trade-offs.

---

# Software Design Trade-offs

This is similar to DSA.

```text
DSA

Time Complexity
       ↕
Space Complexity
```

Sometimes we use more memory to make an algorithm faster.

Similarly:

```text
Software Design

Simplicity
       ↕
Flexibility

Performance
       ↕
Maintainability

Abstraction
       ↕
Complexity

Development Speed
       ↕
Future Extensibility
```

The goal is not to maximize everything.

The goal is to choose what makes the most sense for the specific problem.

```text
Understand the Principle
          ↓
Understand the Problem
          ↓
Understand the Trade-off
          ↓
Choose the Appropriate Design
```

> Be pragmatic. Design principles are tools, not laws.

---

# Final Takeaway

Good software design is about:

```text
Clear Responsibilities
        +
Low Coupling
        +
High Cohesion
        +
Less Duplication
        +
Appropriate Abstraction
        +
Simple Design
        +
Only Necessary Features
        =
Maintainable Software
```

The most important lesson is:

> **Good software design is not about blindly following every principle.**

It is about understanding:

- What problem we are solving
- What can change in the future
- Which principle helps us
- What trade-off that principle introduces
- Whether the added complexity is justified

Just like DSA requires balancing time and space complexity, software design requires balancing simplicity, flexibility, performance, maintainability, and development effort.

> **Understand the principle → Understand the trade-off → Make a pragmatic decision.**

---

# Quick Reference

| Principle | Without | With |
|---|---|---|
| **SRP** | One class does many jobs | One clear responsibility |
| **OCP** | Modify existing code for new features | Extend through new implementations |
| **LSP** | Child breaks parent expectations | Child behaves correctly as parent |
| **ISP** | Large interface with unnecessary methods | Small, focused interfaces |
| **DIP** | Direct dependency on concrete classes | Dependency on abstractions |
| **DRY** | Repeated logic | Reusable logic |
| **KISS** | Unnecessary complexity | Simple solution |
| **YAGNI** | Build hypothetical features | Build actual requirements |
| **Coupling** | Strong dependencies | Weak dependencies |
| **Cohesion** | Unrelated responsibilities together | Related responsibilities together |

---

# Conclusion

> **The goal of software design is not to create the most complicated architecture.**

> **The goal is to create the simplest design that can satisfy the current requirements while remaining reasonably easy to change in the future.**
