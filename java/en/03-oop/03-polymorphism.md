# Lesson 03 — Polymorphism

## 🎭 What is Polymorphism?

**Polymorphism** (from Greek: "many forms") allows objects of different classes to be treated as objects of a common superclass. The correct method is selected at runtime based on the actual type.

Two types:
1. **Compile-time polymorphism** — Method Overloading
2. **Runtime polymorphism** — Method Overriding + Upcasting

---

## 1. Method Overloading (Compile-Time Polymorphism)

Same method name, different parameter lists:

```java
public class Calculator {
    // Overloaded add() methods
    public int add(int a, int b) {
        return a + b;
    }

    public double add(double a, double b) {
        return a + b;
    }

    public int add(int a, int b, int c) {
        return a + b + c;
    }

    public String add(String a, String b) {
        return a + b;
    }
}

public class Main {
    public static void main(String[] args) {
        Calculator calc = new Calculator();
        System.out.println(calc.add(2, 3));          // 5
        System.out.println(calc.add(2.5, 3.7));      // 6.2
        System.out.println(calc.add(1, 2, 3));       // 6
        System.out.println(calc.add("Hello", "!"));  // Hello!
    }
}
```

> ⚠️ Overloading is resolved at **compile time** based on the argument types.

---

## 2. Method Overriding (Runtime Polymorphism)

A subclass provides its own implementation of a method inherited from a superclass:

```java
public class Animal {
    public String speak() {
        return "...";
    }
}

public class Dog extends Animal {
    @Override
    public String speak() { return "Woof!"; }
}

public class Cat extends Animal {
    @Override
    public String speak() { return "Meow!"; }
}

public class Duck extends Animal {
    @Override
    public String speak() { return "Quack!"; }
}
```

---

## 3. Upcasting and Runtime Dispatch

When a superclass reference holds a subclass object, the **actual** type determines which method runs:

```java
public class Main {
    public static void main(String[] args) {
        // Upcasting: Animal reference holds Dog/Cat/Duck
        Animal a1 = new Dog();
        Animal a2 = new Cat();
        Animal a3 = new Duck();

        // At runtime, Java calls the ACTUAL class's method
        System.out.println(a1.speak()); // Woof!
        System.out.println(a2.speak()); // Meow!
        System.out.println(a3.speak()); // Quack!

        // Polymorphism with an array
        Animal[] animals = {new Dog(), new Cat(), new Duck()};
        for (Animal animal : animals) {
            System.out.println(animal.speak()); // Different output each iteration!
        }
    }
}
```

This is **dynamic dispatch** — the JVM decides at runtime which method to call.

---

## 4. Polymorphism with Methods

You can write methods that work for any subclass:

```java
public class Shape {
    public double area() { return 0; }
    public String name() { return "Shape"; }
}

public class Circle extends Shape {
    private double radius;
    public Circle(double r) { this.radius = r; }

    @Override
    public double area() { return Math.PI * radius * radius; }

    @Override
    public String name() { return "Circle"; }
}

public class Rectangle extends Shape {
    private double w, h;
    public Rectangle(double w, double h) { this.w = w; this.h = h; }

    @Override
    public double area() { return w * h; }

    @Override
    public String name() { return "Rectangle"; }
}

public class Triangle extends Shape {
    private double base, height;
    public Triangle(double b, double h) { base = b; height = h; }

    @Override
    public double area() { return 0.5 * base * height; }

    @Override
    public String name() { return "Triangle"; }
}

// This method works with ANY Shape subclass!
public class ShapePrinter {
    public static void printArea(Shape shape) {
        System.out.printf("%s area: %.2f%n", shape.name(), shape.area());
    }

    public static void main(String[] args) {
        Shape[] shapes = {
            new Circle(5),
            new Rectangle(4, 6),
            new Triangle(3, 8)
        };

        for (Shape s : shapes) {
            printArea(s); // Polymorphism!
        }
    }
}
```

**Output:**
```
Circle area: 78.54
Rectangle area: 24.00
Triangle area: 12.00
```

---

## 5. Downcasting

Converting from superclass reference back to the specific subclass:

```java
Animal animal = new Dog("Rex");  // upcast

// Need to check type before downcasting to avoid ClassCastException
if (animal instanceof Dog) {
    Dog dog = (Dog) animal;  // explicit downcast
    dog.bark();              // Dog-specific method
}

// Java 16+ pattern matching (cleaner)
if (animal instanceof Dog dog) {
    dog.bark();
}
```

---

## 6. Real-World Polymorphism Example

```java
// Payment system
public abstract class Payment {
    protected double amount;

    public Payment(double amount) {
        this.amount = amount;
    }

    public abstract void process(); // each type processes differently

    public void receipt() {
        System.out.printf("Payment of $%.2f processed.%n", amount);
    }
}

public class CreditCard extends Payment {
    private String cardNumber;

    public CreditCard(double amount, String cardNumber) {
        super(amount);
        this.cardNumber = cardNumber;
    }

    @Override
    public void process() {
        System.out.println("Processing credit card: " + cardNumber.substring(cardNumber.length() - 4));
        receipt();
    }
}

public class PayPal extends Payment {
    private String email;

    public PayPal(double amount, String email) {
        super(amount);
        this.email = email;
    }

    @Override
    public void process() {
        System.out.println("Processing PayPal payment for: " + email);
        receipt();
    }
}

public class Bitcoin extends Payment {
    private String walletAddress;

    public Bitcoin(double amount, String walletAddress) {
        super(amount);
        this.walletAddress = walletAddress;
    }

    @Override
    public void process() {
        System.out.println("Processing Bitcoin to wallet: " + walletAddress.substring(0, 8) + "...");
        receipt();
    }
}

public class CheckoutSystem {
    public static void checkout(Payment payment) {
        payment.process(); // works for ANY payment type!
    }

    public static void main(String[] args) {
        checkout(new CreditCard(59.99, "4111111111111234"));
        checkout(new PayPal(29.99, "user@email.com"));
        checkout(new Bitcoin(199.99, "1A2B3C4D5E6F7G8H"));
    }
}
```

---

## ✅ Summary

| Concept | When | Resolved |
|---------|------|---------|
| Overloading | Same class, different params | Compile-time |
| Overriding | Subclass redefines parent method | Runtime |
| Upcasting | Subclass → Superclass ref | Automatic (safe) |
| Downcasting | Superclass ref → Subclass | Manual, needs `instanceof` check |

---

## 🏋️ Exercises

1. Create a `Notification` class with a `send()` method. Subclass it into `EmailNotification`, `SMSNotification`, and `PushNotification`, each with its own `send()` behavior. Write a loop to send all notifications.
2. Add overloaded constructors to one of your previous classes (from Module 3 exercises).
3. Create a `MediaPlayer` class hierarchy: `Media`, `AudioFile`, `VideoFile`. `Media` has a `play()` method. Override it in subclasses.

---

[← Previous: Inheritance](02-inheritance.md) | [Next: Encapsulation →](04-encapsulation.md)
