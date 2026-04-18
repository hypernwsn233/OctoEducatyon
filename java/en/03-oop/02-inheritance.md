# Lesson 02 — Inheritance

## 🧬 What is Inheritance?

**Inheritance** allows a class (child/subclass) to **inherit fields and methods** from another class (parent/superclass). This promotes **code reuse** and creates an "is-a" relationship.

```
Animal (superclass)
  ├── Dog (subclass)
  ├── Cat (subclass)
  └── Bird (subclass)
```

---

## 1. Basic Inheritance with `extends`

```java
// Superclass (parent)
public class Animal {
    String name;
    int age;

    public Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public void eat() {
        System.out.println(name + " is eating.");
    }

    public void sleep() {
        System.out.println(name + " is sleeping.");
    }

    public String getInfo() {
        return name + " (age " + age + ")";
    }
}

// Subclass (child) — inherits from Animal
public class Dog extends Animal {
    String breed;

    public Dog(String name, int age, String breed) {
        super(name, age);  // call parent constructor
        this.breed = breed;
    }

    // New method specific to Dog
    public void bark() {
        System.out.println(name + " says: Woof! Woof!");
    }

    @Override
    public String getInfo() {
        return super.getInfo() + ", Breed: " + breed;
    }
}

public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog("Rex", 3, "German Shepherd");

        // Inherited methods from Animal
        dog.eat();    // Rex is eating.
        dog.sleep();  // Rex is sleeping.

        // Dog's own method
        dog.bark();   // Rex says: Woof! Woof!

        System.out.println(dog.getInfo()); // Rex (age 3), Breed: German Shepherd
    }
}
```

---

## 2. The `super` Keyword

`super` is used to:
1. **Call the parent constructor**: `super(args)` — must be the first statement
2. **Access parent methods**: `super.methodName()`
3. **Access parent fields**: `super.fieldName`

```java
public class Vehicle {
    String brand;
    int year;

    public Vehicle(String brand, int year) {
        this.brand = brand;
        this.year = year;
    }

    public String describe() {
        return brand + " (" + year + ")";
    }
}

public class ElectricCar extends Vehicle {
    int batteryRange; // km

    public ElectricCar(String brand, int year, int batteryRange) {
        super(brand, year); // ← MUST call parent constructor first
        this.batteryRange = batteryRange;
    }

    @Override
    public String describe() {
        return super.describe() + " [Electric, range: " + batteryRange + " km]";
    }
}

// Output: Tesla (2023) [Electric, range: 600 km]
```

---

## 3. Method Overriding

A subclass can **override** a parent method to provide its own implementation. Use `@Override` annotation (recommended):

```java
public class Shape {
    public double area() {
        return 0.0; // base implementation
    }

    public void printArea() {
        System.out.printf("Area: %.2f%n", area());
    }
}

public class Circle extends Shape {
    double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }
}

public class Rectangle extends Shape {
    double width, height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public double area() {
        return width * height;
    }
}

public class Main {
    public static void main(String[] args) {
        Shape s1 = new Circle(5.0);
        Shape s2 = new Rectangle(4.0, 6.0);

        s1.printArea(); // Area: 78.54
        s2.printArea(); // Area: 24.00
    }
}
```

> **Rules for Method Overriding:**
> - Same method name, same parameter list
> - Same or broader access modifier (not narrower)
> - Return type must be the same or a subtype
> - Cannot override `final`, `static`, or `private` methods

---

## 4. Inheritance Hierarchy

Java supports **multi-level inheritance** (but not multiple inheritance with classes):

```java
public class Animal {
    public void breathe() { System.out.println("Breathing..."); }
}

public class Mammal extends Animal {
    public void feedMilk() { System.out.println("Feeding milk..."); }
}

public class Dog extends Mammal {
    public void bark() { System.out.println("Woof!"); }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
        d.breathe();   // from Animal (grandparent)
        d.feedMilk();  // from Mammal (parent)
        d.bark();      // from Dog (self)
    }
}
```

---

## 5. The `final` Keyword with Classes and Methods

- **`final class`**: Cannot be extended (subclassed). E.g., `String` is a `final` class.
- **`final method`**: Cannot be overridden.

```java
public final class Singleton {
    // Cannot be extended
}

public class Animal {
    public final void breathe() {
        System.out.println("Breathing...");
        // Cannot be overridden
    }
}
```

---

## 6. The `Object` Class

**Every class in Java implicitly extends `Object`**, the root of the class hierarchy.

`Object` provides important methods you can (and often should) override:

```java
public class Product {
    String name;
    double price;

    public Product(String name, double price) {
        this.name = name;
        this.price = price;
    }

    // Override toString() for readable output
    @Override
    public String toString() {
        return "Product{name='" + name + "', price=" + price + "}";
    }

    // Override equals() for value-based comparison
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Product)) return false;
        Product other = (Product) obj;
        return this.name.equals(other.name) && this.price == other.price;
    }

    // Override hashCode() when you override equals()
    @Override
    public int hashCode() {
        return java.util.Objects.hash(name, price);
    }
}
```

---

## 7. `instanceof` Operator

Checks if an object is an instance of a specific class:

```java
Animal a = new Dog("Rex", 3, "Poodle");

System.out.println(a instanceof Animal); // true
System.out.println(a instanceof Dog);    // true

// Pattern matching (Java 16+)
if (a instanceof Dog d) {
    d.bark(); // Rex says: Woof! Woof!
}
```

---

## 8. Full Real-World Example

```java
// Superclass
public class Employee {
    protected String name;
    protected double baseSalary;

    public Employee(String name, double baseSalary) {
        this.name = name;
        this.baseSalary = baseSalary;
    }

    public double calculatePay() {
        return baseSalary;
    }

    @Override
    public String toString() {
        return name + " earns $" + String.format("%.2f", calculatePay());
    }
}

// Subclass
public class Manager extends Employee {
    private double bonus;

    public Manager(String name, double baseSalary, double bonus) {
        super(name, baseSalary);
        this.bonus = bonus;
    }

    @Override
    public double calculatePay() {
        return baseSalary + bonus;
    }
}

// Another subclass
public class SalesEmployee extends Employee {
    private double commission;
    private int sales;

    public SalesEmployee(String name, double baseSalary, double commission, int sales) {
        super(name, baseSalary);
        this.commission = commission;
        this.sales = sales;
    }

    @Override
    public double calculatePay() {
        return baseSalary + (commission * sales);
    }
}

public class Main {
    public static void main(String[] args) {
        Employee[] team = {
            new Employee("Alice", 3000),
            new Manager("Bob", 5000, 1500),
            new SalesEmployee("Carol", 2000, 50.0, 30)
        };

        for (Employee e : team) {
            System.out.println(e); // Polymorphism at work!
        }
        // Alice earns $3000.00
        // Bob earns $6500.00
        // Carol earns $3500.00
    }
}
```

---

## ✅ Summary

| Concept | Description |
|---------|-------------|
| `extends` | Creates a subclass |
| `super()` | Calls parent constructor |
| `super.method()` | Calls overridden parent method |
| `@Override` | Marks a method as overriding |
| `final class` | Cannot be extended |
| `final method` | Cannot be overridden |
| `instanceof` | Checks object type |
| `Object` | Root class of all Java classes |

---

## 🏋️ Exercises

1. Create a `Vehicle` superclass with `speed` and `fuel` fields, then create `Car` and `Motorcycle` subclasses.
2. Override `toString()` in all three classes to print their details.
3. Add a `refuel(double amount)` method to `Vehicle` and a specialized `turboBurst()` method to `Car`.
4. Create an array of `Vehicle` objects (mix of Cars and Motorcycles) and print each one.

---

[← Previous: Classes and Objects](01-classes-and-objects.md) | [Next: Polymorphism →](03-polymorphism.md)
