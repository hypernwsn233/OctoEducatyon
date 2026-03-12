# Lesson 05 — Best Practices and Clean Code

## 🧹 Why Clean Code Matters

> "Any fool can write code that a computer can understand. Good programmers write code that humans can understand." — Martin Fowler

Clean code is:
- **Readable** — easy to understand at a glance
- **Maintainable** — easy to change without breaking things
- **Testable** — easy to verify correctness
- **Performant** — efficient without sacrificing clarity

---

## 1. Naming Conventions

```java
// ✅ Descriptive, pronounceable names
int daysSinceLastLogin;
List<Customer> activeCustomers;
boolean isEmailVerified;

// ❌ Single letters, abbreviations, misleading names
int d;
List<Customer> lst;
boolean flag;

// Classes: PascalCase, noun
class OrderProcessor { }
class UserRepository { }

// Methods: camelCase, verb
public void processPayment() { }
public boolean isValidEmail(String email) { }

// Constants: UPPER_SNAKE_CASE
static final int MAX_RETRY_COUNT = 3;
static final String DEFAULT_CURRENCY = "USD";

// Packages: lowercase
package com.company.userservice;
```

---

## 2. SOLID Principles

### S — Single Responsibility Principle
A class should have **one reason to change**:

```java
// ❌ Bad: one class does everything
public class UserManager {
    public void createUser(String email) { /* ... */ }
    public void sendWelcomeEmail(String email) { /* ... */ }  // email logic?
    public void saveToDatabase(User user) { /* ... */ }       // DB logic?
    public void logActivity(String action) { /* ... */ }      // logging?
}

// ✅ Good: separated responsibilities
public class UserService {
    public void createUser(String email) { /* user creation logic */ }
}

public class EmailService {
    public void sendWelcomeEmail(String email) { /* email logic */ }
}

public class UserRepository {
    public void save(User user) { /* database logic */ }
}
```

### O — Open/Closed Principle
Open for extension, closed for modification:

```java
// ✅ New discount types without modifying existing code
public interface DiscountStrategy {
    double apply(double price);
}

public class SeasonalDiscount implements DiscountStrategy {
    @Override
    public double apply(double price) { return price * 0.9; }
}

public class LoyaltyDiscount implements DiscountStrategy {
    @Override
    public double apply(double price) { return price * 0.85; }
}
```

### L — Liskov Substitution Principle
Subclasses should be substitutable for their parent:

```java
// ✅ Bird → FlyingBird → Parrot is OK
// ❌ Bird → Penguin (can't fly) violates LSP if Bird has fly()
public abstract class Bird {
    public abstract void eat();
}

public interface Flyable {
    void fly();
}

public class Parrot extends Bird implements Flyable {
    @Override public void eat() { /* ... */ }
    @Override public void fly() { /* ... */ }
}

public class Penguin extends Bird {
    @Override public void eat() { /* ... */ }
    // No fly() — correct! Penguins don't fly.
}
```

### I — Interface Segregation Principle
Don't force clients to implement methods they don't use:

```java
// ❌ Bad: one big interface
public interface Worker {
    void work();
    void eat();
    void sleep();
}

// ✅ Good: segregated interfaces
public interface Workable { void work(); }
public interface Eatable   { void eat(); }
public interface Sleepable { void sleep(); }

public class Human implements Workable, Eatable, Sleepable { /* ... */ }
public class Robot implements Workable { /* Robots don't eat or sleep */ }
```

### D — Dependency Inversion Principle
Depend on abstractions, not concrete implementations:

```java
// ❌ Bad: tightly coupled
public class OrderService {
    private MySQLDatabase db = new MySQLDatabase(); // hardcoded dependency!
}

// ✅ Good: depends on interface
public class OrderService {
    private final Database db;  // abstract

    public OrderService(Database db) { // injected from outside
        this.db = db;
    }
}

// Switch databases without changing OrderService!
OrderService serviceWithMySQL = new OrderService(new MySQLDatabase());
OrderService serviceWithMongo = new OrderService(new MongoDatabase());
```

---

## 3. Clean Methods

```java
// ✅ Short, focused methods (do one thing)
public boolean isValidEmail(String email) {
    return email != null && email.contains("@") && email.contains(".");
}

// ❌ Long methods doing many things
public void processOrder(Order order) {
    // validate order
    // calculate price
    // apply discounts
    // update inventory
    // send email
    // log activity
    // ... 200 lines ...
}

// ✅ Decompose into focused methods
public void processOrder(Order order) {
    validateOrder(order);
    double finalPrice = calculateFinalPrice(order);
    updateInventory(order);
    notifyCustomer(order, finalPrice);
    auditLog.record("Order processed: " + order.getId());
}
```

---

## 4. Avoid Magic Numbers and Strings

```java
// ❌ Magic numbers
if (age > 18) { ... }
if (status == 2) { ... }

// ✅ Named constants
static final int LEGAL_AGE = 18;
static final int STATUS_APPROVED = 2;

if (age > LEGAL_AGE) { ... }
if (status == STATUS_APPROVED) { ... }

// ✅ Even better: use enums
public enum OrderStatus { PENDING, APPROVED, SHIPPED, DELIVERED, CANCELLED }
if (order.getStatus() == OrderStatus.APPROVED) { ... }
```

---

## 5. Exception Handling Best Practices

```java
// ❌ Don't catch generic Exception silently
try {
    process();
} catch (Exception e) {
    // nothing here — BAD!
}

// ✅ Catch specific exceptions and handle meaningfully
try {
    processOrder(order);
} catch (InsufficientStockException e) {
    notifySupplier(e.getProduct());
    throw new OrderException("Out of stock: " + e.getProduct(), e);
} catch (PaymentDeclinedException e) {
    notifyCustomer("Payment failed. Please update your card.");
    throw e; // re-throw to let caller know
} finally {
    auditLog.record("Order processing attempted: " + order.getId());
}
```

---

## 6. Use Optional to Avoid Null

```java
import java.util.Optional;

// ❌ Method that returns null — callers must remember to check!
public User findUser(int id) {
    return database.get(id); // might return null
}
// Caller: User user = findUser(5); user.getName(); // NullPointerException!

// ✅ Return Optional — forces caller to handle absence
public Optional<User> findUser(int id) {
    return Optional.ofNullable(database.get(id));
}

// Usage
Optional<User> user = findUser(5);
user.ifPresent(u -> System.out.println("Found: " + u.getName()));
String name = user.map(User::getName).orElse("Unknown");
User u = user.orElseThrow(() -> new UserNotFoundException("User not found: " + id));
```

---

## 7. Effective Java Tips

```java
// ✅ Prefer composition over inheritance
// ✅ Use interfaces for defining types
// ✅ Minimize mutability (prefer immutable objects)
// ✅ Override equals() and hashCode() together
// ✅ Override toString() for meaningful output
// ✅ Use varargs judiciously
// ✅ Return empty collections, not null

// Return empty list, never null
public List<Order> getOrders() {
    return orders != null ? orders : Collections.emptyList();
}

// ✅ Close resources with try-with-resources
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    // use resources
}

// ✅ Use StringBuilder for string concatenation in loops
StringBuilder sb = new StringBuilder();
for (String item : items) {
    sb.append(item).append(", ");
}
```

---

## 8. Code Smells to Avoid

| Smell | Description | Fix |
|-------|-------------|-----|
| Long method | Method > 20 lines doing multiple things | Extract methods |
| Large class | Class with too many responsibilities | Split into smaller classes |
| Duplicate code | Copy-pasted code blocks | Extract to shared method |
| Long parameter list | Method with > 3-4 parameters | Use a parameter object |
| Primitive obsession | Using primitives instead of objects for complex concepts | Create value objects |
| Nested ternaries | `x ? y ? a : b : c ? d : e` | Use if-else or extract method |

---

## ✅ Summary

| Principle | Takeaway |
|-----------|---------|
| Good naming | Code reads like prose |
| SOLID | Well-designed, maintainable classes |
| Small methods | Each method does one thing |
| No magic values | Use constants and enums |
| Proper exceptions | Handle errors explicitly |
| Optional | Avoid null pointer issues |

---

## 🏋️ Exercises

1. Refactor this method that violates multiple principles:
   ```java
   public void doStuff(int x, String s, boolean b) {
       if (x > 18 && !s.equals("admin") && b == true) {
           // 50 lines of mixed logic...
       }
   }
   ```
2. Apply SOLID to design a simple e-commerce order system.
3. Find 3 code smells in open-source Java code and propose refactors.

---

[← Previous: JVM and Memory](04-jvm-and-memory.md) | [Exercises →](../exercises/README.md)
