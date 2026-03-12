# Lesson 01 — Classes and Objects

## 🏗️ What is a Class?

A **class** is a blueprint (template) for creating objects. It defines:
- **Fields** (attributes/data): what the object *has*
- **Methods** (behavior): what the object *does*
- **Constructors**: how the object is *created*

## 🔵 What is an Object?

An **object** is an instance of a class — a specific entity created from the blueprint.

```
Class (Blueprint):  Person
Objects (Instances): person1 = Person("Alice"), person2 = Person("Bob")
```

---

## 1. Defining a Class

```java
public class Person {
    // Fields (instance variables)
    String name;
    int age;
    String email;

    // Constructor
    public Person(String name, int age, String email) {
        this.name = name;
        this.age = age;
        this.email = email;
    }

    // Method
    public void introduce() {
        System.out.println("Hi! I'm " + name + ", age " + age + ".");
    }

    // Method with return value
    public boolean isAdult() {
        return age >= 18;
    }
}
```

---

## 2. Creating Objects

```java
public class Main {
    public static void main(String[] args) {
        // Create objects using the constructor
        Person alice = new Person("Alice", 30, "alice@example.com");
        Person bob = new Person("Bob", 16, "bob@example.com");

        // Access fields
        System.out.println(alice.name);   // Alice
        System.out.println(bob.age);      // 16

        // Call methods
        alice.introduce();               // Hi! I'm Alice, age 30.
        bob.introduce();                 // Hi! I'm Bob, age 16.

        System.out.println(alice.isAdult()); // true
        System.out.println(bob.isAdult());   // false
    }
}
```

---

## 3. Constructors

A **constructor** is a special method that initializes an object. It has:
- The **same name** as the class
- **No return type** (not even `void`)

### Default Constructor
If you don't define one, Java provides a default constructor with no parameters:
```java
public class Dog {
    String name;
    // Java provides: public Dog() { }  ← default constructor
}

Dog d = new Dog(); // works fine, name will be null
```

### Parameterized Constructor
```java
public class Car {
    String brand;
    int year;
    double price;

    // Parameterized constructor
    public Car(String brand, int year, double price) {
        this.brand = brand;
        this.year = year;
        this.price = price;
    }
}
```

### Constructor Overloading
A class can have **multiple constructors** with different parameter lists:
```java
public class Rectangle {
    double width;
    double height;

    // No-arg constructor (creates a unit square)
    public Rectangle() {
        this.width = 1.0;
        this.height = 1.0;
    }

    // Square constructor
    public Rectangle(double side) {
        this.width = side;
        this.height = side;
    }

    // Full constructor
    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    public double area() {
        return width * height;
    }
}
```

---

## 4. The `this` Keyword

`this` refers to the **current object** (the instance the method is called on):

```java
public class Student {
    String name;
    int grade;

    public Student(String name, int grade) {
        this.name = name;   // 'this.name' is the field; 'name' is the parameter
        this.grade = grade;
    }

    // Calling another constructor from a constructor
    public Student(String name) {
        this(name, 0);  // calls Student(String, int) with grade = 0
    }

    public void printInfo() {
        System.out.println("Student: " + this.name + ", Grade: " + this.grade);
    }
}
```

---

## 5. Methods

### Instance Methods
Operate on the object's data:
```java
public class BankAccount {
    String owner;
    double balance;

    public BankAccount(String owner, double initialBalance) {
        this.owner = owner;
        this.balance = initialBalance;
    }

    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.printf("Deposited $%.2f. New balance: $%.2f%n", amount, balance);
        }
    }

    public boolean withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            System.out.printf("Withdrew $%.2f. New balance: $%.2f%n", amount, balance);
            return true;
        }
        System.out.println("Insufficient funds or invalid amount.");
        return false;
    }

    public double getBalance() {
        return balance;
    }
}
```

### Static Methods
Belong to the **class** itself, not to any instance. Called via `ClassName.method()`:
```java
public class MathHelper {
    // Static method — no object needed
    public static int square(int n) {
        return n * n;
    }

    public static double circleArea(double radius) {
        return Math.PI * radius * radius;
    }
}

// Usage:
int sq = MathHelper.square(5);      // 25
double area = MathHelper.circleArea(3.0); // 28.274...
```

---

## 6. Full Working Example

```java
// File: BankAccount.java
public class BankAccount {
    private String owner;
    private double balance;
    private static int totalAccounts = 0; // shared across all instances

    public BankAccount(String owner, double initialBalance) {
        this.owner = owner;
        this.balance = initialBalance;
        totalAccounts++;
    }

    public void deposit(double amount) {
        if (amount > 0) balance += amount;
    }

    public boolean withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            return true;
        }
        return false;
    }

    public String getOwner() { return owner; }
    public double getBalance() { return balance; }
    public static int getTotalAccounts() { return totalAccounts; }

    @Override
    public String toString() {
        return String.format("Account[%s, $%.2f]", owner, balance);
    }
}

// File: Main.java
public class Main {
    public static void main(String[] args) {
        BankAccount acc1 = new BankAccount("Alice", 1000.0);
        BankAccount acc2 = new BankAccount("Bob", 500.0);

        acc1.deposit(250.0);
        acc1.withdraw(100.0);
        acc2.withdraw(600.0); // should fail

        System.out.println(acc1); // Account[Alice, $1150.00]
        System.out.println(acc2); // Account[Bob, $500.00]
        System.out.println("Total accounts: " + BankAccount.getTotalAccounts()); // 2
    }
}
```

---

## ✅ Summary

| Concept | Description |
|---------|-------------|
| Class | Blueprint for objects |
| Object | Instance of a class |
| Field | Data stored in an object |
| Method | Behavior of an object |
| Constructor | Initializes a new object |
| `this` | Reference to the current object |
| `static` | Belongs to the class, not an instance |

---

## 🏋️ Exercises

1. Create a `Circle` class with a `radius` field. Add methods `area()` and `perimeter()`.
2. Create a `Book` class with `title`, `author`, and `pages`. Add a method `summary()` that prints all info.
3. Add constructor overloading to `Book`: one that requires all fields, and one that only requires `title` and `author` (setting pages to 0).
4. Create a `Counter` class with a static `count` field that tracks how many `Counter` objects have been created.

---

[← Module Overview](README.md) | [Next: Inheritance →](02-inheritance.md)
