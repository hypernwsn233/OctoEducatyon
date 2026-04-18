# Lesson 04 — Encapsulation

## 🔒 What is Encapsulation?

**Encapsulation** is the practice of:
1. **Hiding** the internal state of an object (making fields `private`)
2. **Exposing** controlled access through **public methods** (getters/setters)

Think of it like a capsule: the medicine is inside, protected; you interact with the outer shell.

---

## 1. Access Modifiers

| Modifier | Same Class | Same Package | Subclass | Everywhere |
|----------|-----------|--------------|---------|-----------|
| `private` | ✅ | ❌ | ❌ | ❌ |
| (default) | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

---

## 2. Basic Encapsulation

**Without encapsulation (bad practice):**
```java
public class Person {
    public String name;
    public int age;  // anyone can set age = -500!
}

Person p = new Person();
p.age = -500;  // No validation, invalid data!
```

**With encapsulation (good practice):**
```java
public class Person {
    private String name;   // private: hidden from outside
    private int age;

    // Constructor
    public Person(String name, int age) {
        this.name = name;
        setAge(age);  // use setter for validation
    }

    // Getter
    public String getName() { return name; }
    public int getAge() { return age; }

    // Setter with validation
    public void setName(String name) {
        if (name != null && !name.isEmpty()) {
            this.name = name;
        }
    }

    public void setAge(int age) {
        if (age >= 0 && age <= 150) {
            this.age = age;
        } else {
            throw new IllegalArgumentException("Age must be between 0 and 150");
        }
    }
}
```

---

## 3. Getters and Setters Naming Convention

Java follows the **JavaBeans convention**:
- **Getter**: `getFieldName()` (for boolean: `isFieldName()`)
- **Setter**: `setFieldName(value)`

```java
public class Product {
    private String name;
    private double price;
    private boolean available;
    private int stock;

    // Getters
    public String getName() { return name; }
    public double getPrice() { return price; }
    public boolean isAvailable() { return available; }  // boolean uses 'is'
    public int getStock() { return stock; }

    // Setters with validation
    public void setName(String name) {
        if (name != null && !name.isBlank()) {
            this.name = name;
        }
    }

    public void setPrice(double price) {
        if (price >= 0) {
            this.price = price;
        }
    }

    public void setAvailable(boolean available) {
        this.available = available;
    }

    public void setStock(int stock) {
        this.stock = Math.max(0, stock); // can't be negative
    }
}
```

---

## 4. Read-Only and Write-Only Fields

**Read-only** (getter only, no setter):
```java
public class Circle {
    private final double radius;  // can't change after construction
    
    public Circle(double radius) {
        this.radius = radius;
    }

    public double getRadius() { return radius; }
    // No setRadius — radius is read-only
    
    public double getArea() { return Math.PI * radius * radius; }
}
```

**Write-only** (setter only, no getter — rare, e.g., for passwords):
```java
public class Account {
    private String hashedPassword;

    public void setPassword(String plaintext) {
        this.hashedPassword = hash(plaintext); // store only hashed
    }

    private String hash(String password) {
        // (use a real library in production!)
        return Integer.toHexString(password.hashCode());
    }
    // No getPassword getter — security!
}
```

---

## 5. Real-World Encapsulation Example

```java
public class BankAccount {
    private final String accountNumber;
    private final String owner;
    private double balance;
    private static final double MIN_BALANCE = 0.0;
    private static final double MAX_WITHDRAWAL = 10_000.0;

    public BankAccount(String accountNumber, String owner, double initialDeposit) {
        if (initialDeposit < 0) {
            throw new IllegalArgumentException("Initial deposit cannot be negative.");
        }
        this.accountNumber = accountNumber;
        this.owner = owner;
        this.balance = initialDeposit;
    }

    // Read-only (no setter for accountNumber and owner)
    public String getAccountNumber() {
        return "****" + accountNumber.substring(accountNumber.length() - 4);
    }

    public String getOwner() { return owner; }
    public double getBalance() { return balance; }

    // Controlled operations
    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Deposit must be positive.");
        balance += amount;
        System.out.printf("Deposited $%.2f. Balance: $%.2f%n", amount, balance);
    }

    public void withdraw(double amount) {
        if (amount <= 0) throw new IllegalArgumentException("Withdrawal must be positive.");
        if (amount > MAX_WITHDRAWAL) throw new IllegalArgumentException("Exceeds max withdrawal.");
        if (balance - amount < MIN_BALANCE) throw new IllegalStateException("Insufficient funds.");
        balance -= amount;
        System.out.printf("Withdrew $%.2f. Balance: $%.2f%n", amount, balance);
    }

    @Override
    public String toString() {
        return String.format("Account[%s, owner=%s, balance=$%.2f]",
            getAccountNumber(), owner, balance);
    }
}

public class Main {
    public static void main(String[] args) {
        BankAccount account = new BankAccount("9876543210", "Alice", 1000.0);
        account.deposit(500.0);
        account.withdraw(200.0);
        System.out.println(account);

        // account.balance = 999999;  ← ❌ Not possible! balance is private.
    }
}
```

---

## 6. Java Records (Java 16+)

For simple immutable data classes, Java has **records** which auto-generate getters, `equals()`, `hashCode()`, and `toString()`:

```java
// Equivalent to a full immutable class
public record Point(double x, double y) {
    // auto-generates: getX(), getY(), equals(), hashCode(), toString()
}

// Custom record with compact constructor for validation
public record Temperature(double celsius) {
    public Temperature {
        if (celsius < -273.15) {
            throw new IllegalArgumentException("Temperature below absolute zero!");
        }
    }

    public double toFahrenheit() {
        return celsius * 9 / 5 + 32;
    }
}

public class Main {
    public static void main(String[] args) {
        Point p = new Point(3.0, 4.0);
        System.out.println(p.x());  // 3.0  (note: no 'get' prefix in records)
        System.out.println(p);      // Point[x=3.0, y=4.0]

        Temperature t = new Temperature(100.0);
        System.out.println(t.toFahrenheit()); // 212.0
    }
}
```

---

## ✅ Summary

| Concept | Description |
|---------|-------------|
| `private` | Hides field from outside the class |
| Getter | Returns the value of a field (`getX()`) |
| Setter | Sets the value with optional validation (`setX(val)`) |
| `final` field | Cannot be changed after assignment |
| Records | Immutable data classes with auto-generated methods (Java 16+) |

---

## 🏋️ Exercises

1. Create a `Student` class with private fields `name`, `gpa` (0.0–4.0), and `studentId`. Add validation in setters.
2. Make `studentId` read-only (set only in constructor, no setter).
3. Create a `Temperature` class with a `celsius` field. Add `toFahrenheit()` and `toKelvin()` methods.
4. Rewrite `Temperature` as a Java `record` (Java 16+).

---

[← Previous: Polymorphism](03-polymorphism.md) | [Next: Abstraction and Interfaces →](05-abstraction-and-interfaces.md)
