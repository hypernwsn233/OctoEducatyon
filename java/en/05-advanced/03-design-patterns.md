# Lesson 03 — Design Patterns

## 🏗️ What are Design Patterns?

**Design patterns** are reusable solutions to commonly occurring problems in software design. They are templates, not code — you adapt them to your situation.

Categories:
- **Creational** — object creation mechanisms
- **Structural** — object composition
- **Behavioral** — communication between objects

---

## 1. Singleton (Creational)

**Purpose:** Ensure a class has only one instance and provide global access to it.

**Use cases:** Logger, configuration manager, connection pool.

```java
public class AppConfig {
    // The single instance
    private static AppConfig instance;

    private String dbUrl;
    private int maxConnections;

    // Private constructor prevents external instantiation
    private AppConfig() {
        dbUrl = "jdbc:postgresql://localhost/mydb";
        maxConnections = 10;
    }

    // Thread-safe lazy initialization (Double-checked locking)
    public static AppConfig getInstance() {
        if (instance == null) {
            synchronized (AppConfig.class) {
                if (instance == null) {
                    instance = new AppConfig();
                }
            }
        }
        return instance;
    }

    public String getDbUrl() { return dbUrl; }
    public int getMaxConnections() { return maxConnections; }
}

// Usage:
AppConfig config = AppConfig.getInstance();
AppConfig sameConfig = AppConfig.getInstance();
System.out.println(config == sameConfig); // true — same object!
```

**Modern alternative (Enum Singleton — thread-safe, serialization-safe):**
```java
public enum DatabaseConnection {
    INSTANCE;

    private String url = "jdbc:postgresql://localhost/mydb";
    public String getUrl() { return url; }
}
```

---

## 2. Factory Method (Creational)

**Purpose:** Create objects without specifying the exact class.

```java
public abstract class Notification {
    public abstract void send(String message);

    // Factory method
    public static Notification create(String type) {
        return switch (type.toLowerCase()) {
            case "email" -> new EmailNotification();
            case "sms" -> new SMSNotification();
            case "push" -> new PushNotification();
            default -> throw new IllegalArgumentException("Unknown type: " + type);
        };
    }
}

public class EmailNotification extends Notification {
    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}

public class SMSNotification extends Notification {
    @Override
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}

public class PushNotification extends Notification {
    @Override
    public void send(String message) {
        System.out.println("Push: " + message);
    }
}

// Usage:
Notification n = Notification.create("email");
n.send("Your order is ready!"); // Email: Your order is ready!
```

---

## 3. Builder (Creational)

**Purpose:** Construct complex objects step by step.

**Use cases:** Objects with many optional parameters.

```java
public class Pizza {
    private final String size;        // required
    private final String crust;       // required
    private final String sauce;
    private final boolean cheese;
    private final boolean pepperoni;
    private final boolean mushrooms;
    private final boolean olives;

    // Private constructor — only Builder can create Pizza
    private Pizza(Builder builder) {
        this.size = builder.size;
        this.crust = builder.crust;
        this.sauce = builder.sauce;
        this.cheese = builder.cheese;
        this.pepperoni = builder.pepperoni;
        this.mushrooms = builder.mushrooms;
        this.olives = builder.olives;
    }

    @Override
    public String toString() {
        return String.format("Pizza[%s, %s crust, sauce=%s, cheese=%b, pepperoni=%b, mushrooms=%b]",
            size, crust, sauce, cheese, pepperoni, mushrooms);
    }

    // Static nested Builder class
    public static class Builder {
        private final String size;
        private final String crust;
        private String sauce = "tomato";
        private boolean cheese = true;
        private boolean pepperoni = false;
        private boolean mushrooms = false;
        private boolean olives = false;

        public Builder(String size, String crust) {
            this.size = size;
            this.crust = crust;
        }

        public Builder sauce(String sauce) { this.sauce = sauce; return this; }
        public Builder cheese(boolean val) { this.cheese = val; return this; }
        public Builder pepperoni() { this.pepperoni = true; return this; }
        public Builder mushrooms() { this.mushrooms = true; return this; }
        public Builder olives() { this.olives = true; return this; }

        public Pizza build() { return new Pizza(this); }
    }
}

// Usage:
Pizza pizza = new Pizza.Builder("Large", "thin")
    .sauce("bbq")
    .pepperoni()
    .mushrooms()
    .build();
System.out.println(pizza);
```

---

## 4. Observer (Behavioral)

**Purpose:** Define a one-to-many dependency between objects. When one changes, all dependents are notified.

**Use cases:** Event systems, MVC pattern, notifications.

```java
import java.util.*;

// Observer interface
public interface Observer {
    void update(String event, Object data);
}

// Subject (Observable)
public class EventBus {
    private Map<String, List<Observer>> listeners = new HashMap<>();

    public void subscribe(String eventType, Observer observer) {
        listeners.computeIfAbsent(eventType, k -> new ArrayList<>()).add(observer);
    }

    public void publish(String eventType, Object data) {
        List<Observer> eventListeners = listeners.getOrDefault(eventType, Collections.emptyList());
        for (Observer obs : eventListeners) {
            obs.update(eventType, data);
        }
    }
}

// Concrete Observers
public class EmailService implements Observer {
    @Override
    public void update(String event, Object data) {
        System.out.println("Email sent for event: " + event + " with data: " + data);
    }
}

public class LogService implements Observer {
    @Override
    public void update(String event, Object data) {
        System.out.println("LOG [" + event + "]: " + data);
    }
}

// Usage:
EventBus bus = new EventBus();
bus.subscribe("user.registered", new EmailService());
bus.subscribe("user.registered", new LogService());
bus.subscribe("order.placed", new LogService());

bus.publish("user.registered", "alice@example.com");
bus.publish("order.placed", "Order#12345");
```

---

## 5. Strategy (Behavioral)

**Purpose:** Define a family of algorithms, encapsulate each one, and make them interchangeable.

**Use cases:** Sorting algorithms, payment methods, compression strategies.

```java
// Strategy interface
public interface SortStrategy {
    void sort(int[] array);
}

// Concrete strategies
public class BubbleSort implements SortStrategy {
    @Override
    public void sort(int[] arr) {
        for (int i = 0; i < arr.length - 1; i++) {
            for (int j = 0; j < arr.length - i - 1; j++) {
                if (arr[j] > arr[j + 1]) {
                    int temp = arr[j]; arr[j] = arr[j+1]; arr[j+1] = temp;
                }
            }
        }
        System.out.println("Sorted with BubbleSort");
    }
}

public class QuickSort implements SortStrategy {
    @Override
    public void sort(int[] arr) {
        java.util.Arrays.sort(arr); // using built-in for demo
        System.out.println("Sorted with QuickSort");
    }
}

// Context — uses a strategy
public class Sorter {
    private SortStrategy strategy;

    public Sorter(SortStrategy strategy) {
        this.strategy = strategy;
    }

    public void setStrategy(SortStrategy strategy) {
        this.strategy = strategy;
    }

    public void sort(int[] array) {
        strategy.sort(array);
    }
}

// Usage:
int[] data = {64, 25, 12, 22, 11};
Sorter sorter = new Sorter(new BubbleSort());
sorter.sort(data); // Sorted with BubbleSort

sorter.setStrategy(new QuickSort());
sorter.sort(data); // Sorted with QuickSort

// Or with lambdas!
sorter.setStrategy(arr -> java.util.Arrays.sort(arr));
```

---

## 6. Decorator (Structural)

**Purpose:** Add behavior to an object dynamically without changing its class.

```java
public interface Coffee {
    String getDescription();
    double getCost();
}

public class SimpleCoffee implements Coffee {
    @Override public String getDescription() { return "Simple coffee"; }
    @Override public double getCost() { return 1.00; }
}

// Base decorator
public abstract class CoffeeDecorator implements Coffee {
    protected Coffee coffee;
    public CoffeeDecorator(Coffee coffee) { this.coffee = coffee; }
}

public class MilkDecorator extends CoffeeDecorator {
    public MilkDecorator(Coffee c) { super(c); }
    @Override public String getDescription() { return coffee.getDescription() + ", milk"; }
    @Override public double getCost() { return coffee.getCost() + 0.25; }
}

public class SugarDecorator extends CoffeeDecorator {
    public SugarDecorator(Coffee c) { super(c); }
    @Override public String getDescription() { return coffee.getDescription() + ", sugar"; }
    @Override public double getCost() { return coffee.getCost() + 0.10; }
}

public class VanillaDecorator extends CoffeeDecorator {
    public VanillaDecorator(Coffee c) { super(c); }
    @Override public String getDescription() { return coffee.getDescription() + ", vanilla"; }
    @Override public double getCost() { return coffee.getCost() + 0.50; }
}

// Usage:
Coffee myCoffee = new SimpleCoffee();
myCoffee = new MilkDecorator(myCoffee);
myCoffee = new SugarDecorator(myCoffee);
myCoffee = new VanillaDecorator(myCoffee);
System.out.println(myCoffee.getDescription() + " = $" + myCoffee.getCost());
// Simple coffee, milk, sugar, vanilla = $1.85
```

---

## ✅ Summary

| Pattern | Type | Use When |
|---------|------|----------|
| Singleton | Creational | Need exactly one instance |
| Factory Method | Creational | Need to create objects without knowing exact class |
| Builder | Creational | Complex object with many optional params |
| Observer | Behavioral | One-to-many event notification |
| Strategy | Behavioral | Swap algorithms at runtime |
| Decorator | Structural | Add behavior without subclassing |

---

## 🏋️ Exercises

1. Implement a `LoggerSingleton` that supports `log(String msg)` and stores logs in memory.
2. Use Builder pattern to create a `HttpRequest` class (url, method, headers, body, timeout).
3. Implement a simple event system using Observer: support `click` and `hover` events.
4. Implement Strategy pattern for text compression (run-length encoding vs. no compression).

---

[← Previous: Lambda and Streams](02-lambda-and-streams.md) | [Next: JVM and Memory →](04-jvm-and-memory.md)
