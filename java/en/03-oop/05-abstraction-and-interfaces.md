# Lesson 05 — Abstraction and Interfaces

## 🎨 Abstraction

**Abstraction** means hiding implementation complexity and exposing only what's relevant. In Java, abstraction is achieved through:
1. **Abstract classes**
2. **Interfaces**

---

## 1. Abstract Classes

An **abstract class** cannot be instantiated directly. It may contain:
- Abstract methods (no body — subclasses MUST implement them)
- Concrete methods (with body — shared default behavior)
- Fields and constructors

```java
public abstract class Shape {
    protected String color;

    // Constructor (abstract classes can have constructors!)
    public Shape(String color) {
        this.color = color;
    }

    // Abstract method: no body, must be overridden
    public abstract double area();
    public abstract double perimeter();

    // Concrete method: shared behavior
    public void printInfo() {
        System.out.printf("%s [color=%s, area=%.2f, perimeter=%.2f]%n",
            getClass().getSimpleName(), color, area(), perimeter());
    }
}

public class Circle extends Shape {
    private double radius;

    public Circle(double radius, String color) {
        super(color);
        this.radius = radius;
    }

    @Override
    public double area() {
        return Math.PI * radius * radius;
    }

    @Override
    public double perimeter() {
        return 2 * Math.PI * radius;
    }
}

public class Rectangle extends Shape {
    private double width, height;

    public Rectangle(double width, double height, String color) {
        super(color);
        this.width = width;
        this.height = height;
    }

    @Override
    public double area() { return width * height; }

    @Override
    public double perimeter() { return 2 * (width + height); }
}

public class Main {
    public static void main(String[] args) {
        // Shape s = new Shape("red");  // ❌ Cannot instantiate abstract class

        Shape c = new Circle(5.0, "red");
        Shape r = new Rectangle(4.0, 6.0, "blue");

        c.printInfo(); // Circle [color=red, area=78.54, perimeter=31.42]
        r.printInfo(); // Rectangle [color=blue, area=24.00, perimeter=20.00]
    }
}
```

---

## 2. Interfaces

An **interface** is a pure contract — it defines WHAT a class can do, not HOW.

- All methods are implicitly `public abstract` (unless `default` or `static`)
- All fields are implicitly `public static final` (constants)
- A class can implement **multiple** interfaces
- Use `implements` keyword

```java
public interface Drawable {
    void draw();  // implicitly public abstract
}

public interface Resizable {
    void resize(double factor);
}

public interface Colorable {
    String getColor();
    void setColor(String color);
}

// Implementing multiple interfaces
public class Square implements Drawable, Resizable, Colorable {
    private double side;
    private String color;

    public Square(double side, String color) {
        this.side = side;
        this.color = color;
    }

    @Override
    public void draw() {
        System.out.println("Drawing a " + color + " square with side " + side);
    }

    @Override
    public void resize(double factor) {
        this.side *= factor;
        System.out.println("Resized square to side " + side);
    }

    @Override
    public String getColor() { return color; }

    @Override
    public void setColor(String color) { this.color = color; }
}
```

---

## 3. Interface vs Abstract Class

| Feature | Interface | Abstract Class |
|---------|-----------|----------------|
| Instantiation | ❌ No | ❌ No |
| Multiple inheritance | ✅ Yes (implements many) | ❌ No (extends one) |
| Fields | Constants only | Any type |
| Constructors | ❌ No | ✅ Yes |
| Method types | abstract, default, static | abstract, concrete |
| Access modifiers | Public only (methods) | Any |
| Use when | Defining a contract/capability | Sharing base implementation |

---

## 4. Default and Static Interface Methods (Java 8+)

```java
public interface Logger {
    void log(String message); // abstract

    // Default method: provides a default implementation
    default void logInfo(String message) {
        log("[INFO] " + message);
    }

    default void logError(String message) {
        log("[ERROR] " + message);
    }

    // Static method: utility, called on the interface itself
    static String formatMessage(String level, String msg) {
        return "[" + level + "] " + msg;
    }
}

public class ConsoleLogger implements Logger {
    @Override
    public void log(String message) {
        System.out.println(message);
    }
}

public class Main {
    public static void main(String[] args) {
        Logger logger = new ConsoleLogger();
        logger.log("Custom message");      // Custom message
        logger.logInfo("App started");     // [INFO] App started
        logger.logError("File not found"); // [ERROR] File not found

        String formatted = Logger.formatMessage("DEBUG", "Test"); // static call
        System.out.println(formatted); // [DEBUG] Test
    }
}
```

---

## 5. Functional Interfaces (Java 8+)

An interface with **exactly one abstract method** is a **functional interface**, and can be used with lambdas:

```java
@FunctionalInterface
public interface MathOperation {
    int operate(int a, int b);
}

public class Main {
    public static void main(String[] args) {
        // Lambda expression implements the interface
        MathOperation add = (a, b) -> a + b;
        MathOperation multiply = (a, b) -> a * b;

        System.out.println(add.operate(5, 3));      // 8
        System.out.println(multiply.operate(5, 3)); // 15
    }
}
```

Common built-in functional interfaces (java.util.function):
- `Runnable` — `run()` — no args, no return
- `Supplier<T>` — `get()` — no args, returns T
- `Consumer<T>` — `accept(T)` — takes T, no return
- `Function<T,R>` — `apply(T)` — takes T, returns R
- `Predicate<T>` — `test(T)` — takes T, returns boolean

---

## 6. Real-World Example: Plugin Architecture

```java
public interface Plugin {
    String getName();
    void initialize();
    void execute(String input);
    void shutdown();
}

public class EncryptionPlugin implements Plugin {
    @Override
    public String getName() { return "Encryption Plugin"; }

    @Override
    public void initialize() {
        System.out.println(getName() + " initialized.");
    }

    @Override
    public void execute(String input) {
        // Simple Caesar cipher for demo
        StringBuilder sb = new StringBuilder();
        for (char c : input.toCharArray()) {
            sb.append((char)(c + 3));
        }
        System.out.println("Encrypted: " + sb);
    }

    @Override
    public void shutdown() {
        System.out.println(getName() + " shut down.");
    }
}

public class LoggingPlugin implements Plugin {
    @Override
    public String getName() { return "Logging Plugin"; }

    @Override
    public void initialize() { System.out.println("Logger ready."); }

    @Override
    public void execute(String input) {
        System.out.println("LOG: " + input);
    }

    @Override
    public void shutdown() { System.out.println("Logger closed."); }
}

public class PluginManager {
    private java.util.List<Plugin> plugins = new java.util.ArrayList<>();

    public void register(Plugin p) { plugins.add(p); p.initialize(); }

    public void runAll(String input) {
        for (Plugin p : plugins) p.execute(input);
    }

    public void shutdownAll() {
        for (Plugin p : plugins) p.shutdown();
    }
}

public class Main {
    public static void main(String[] args) {
        PluginManager manager = new PluginManager();
        manager.register(new EncryptionPlugin());
        manager.register(new LoggingPlugin());
        manager.runAll("Hello World");
        manager.shutdownAll();
    }
}
```

---

## ✅ Summary

| Concept | Key Points |
|---------|-----------|
| Abstract class | Can't instantiate; mix of abstract + concrete methods |
| Interface | Pure contract; multiple implementation possible |
| `default` method | Interface method with a body (Java 8+) |
| `static` method | Interface utility method (Java 8+) |
| Functional Interface | One abstract method; usable with lambdas |

---

## 🏋️ Exercises

1. Create a `Flyable` interface with `takeOff()`, `fly()`, and `land()`. Implement it in `Airplane` and `Bird` classes.
2. Create an abstract class `DatabaseConnection` with abstract `connect()` and `disconnect()` methods. Implement `MySQLConnection` and `PostgreSQLConnection`.
3. Create a `Sortable` functional interface with `compare(int a, int b): int`. Use a lambda to sort an integer array.

---

[← Previous: Encapsulation](04-encapsulation.md) | [Next Module: Intermediate Java →](../04-intermediate/README.md)
