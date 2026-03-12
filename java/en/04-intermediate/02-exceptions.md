# Lesson 02 — Exception Handling

## ⚠️ What is an Exception?

An **exception** is an event that disrupts the normal flow of a program. Java uses exceptions to signal errors or unexpected conditions at runtime.

---

## 1. The Exception Hierarchy

```
Throwable
  ├── Error (serious JVM errors — don't catch these)
  │     ├── OutOfMemoryError
  │     └── StackOverflowError
  └── Exception
        ├── Checked Exceptions (must be handled)
        │     ├── IOException
        │     ├── SQLException
        │     └── ClassNotFoundException
        └── RuntimeException (unchecked — can happen anytime)
              ├── NullPointerException
              ├── ArrayIndexOutOfBoundsException
              ├── ClassCastException
              ├── IllegalArgumentException
              └── ArithmeticException
```

---

## 2. `try` / `catch` / `finally`

```java
public class BasicExceptions {
    public static void main(String[] args) {
        try {
            int result = 10 / 0;  // ArithmeticException
            System.out.println(result);
        } catch (ArithmeticException e) {
            System.out.println("Error: " + e.getMessage()); // / by zero
        } finally {
            System.out.println("This ALWAYS runs (even if exception occurred).");
        }
    }
}
```

---

## 3. Multiple `catch` Blocks

```java
public class MultiCatch {
    public static void main(String[] args) {
        String[] names = {"Alice", "Bob", null};

        for (int i = 0; i <= 5; i++) {
            try {
                String upper = names[i].toUpperCase();
                System.out.println(upper);
            } catch (ArrayIndexOutOfBoundsException e) {
                System.out.println("Index " + i + " doesn't exist.");
            } catch (NullPointerException e) {
                System.out.println("Element at index " + i + " is null.");
            }
        }
    }
}
```

### Multi-catch (Java 7+)
```java
try {
    // some code
} catch (IOException | SQLException e) {
    System.out.println("IO or DB error: " + e.getMessage());
}
```

---

## 4. `throw` and `throws`

### `throw` — manually throw an exception
```java
public class ValidateAge {
    public static void checkAge(int age) {
        if (age < 18) {
            throw new IllegalArgumentException("Must be at least 18. Got: " + age);
        }
        System.out.println("Age " + age + " is valid.");
    }

    public static void main(String[] args) {
        checkAge(21); // valid
        checkAge(15); // throws IllegalArgumentException
    }
}
```

### `throws` — declare that a method may throw an exception
```java
import java.io.*;

public class FileReader {
    // Declares that this method may throw IOException
    public static String readFile(String path) throws IOException {
        BufferedReader reader = new BufferedReader(new java.io.FileReader(path));
        StringBuilder sb = new StringBuilder();
        String line;
        while ((line = reader.readLine()) != null) {
            sb.append(line).append("\n");
        }
        reader.close();
        return sb.toString();
    }

    public static void main(String[] args) {
        try {
            String content = readFile("test.txt");
            System.out.println(content);
        } catch (IOException e) {
            System.out.println("File error: " + e.getMessage());
        }
    }
}
```

---

## 5. Try-with-Resources (Java 7+)

Automatically closes resources (files, connections, etc.) after the try block:

```java
import java.io.*;

public class TryWithResources {
    public static void main(String[] args) {
        // Resource is automatically closed after try block
        try (BufferedReader reader = new BufferedReader(new FileReader("data.txt"))) {
            String line;
            while ((line = reader.readLine()) != null) {
                System.out.println(line);
            }
        } catch (IOException e) {
            System.out.println("Error reading file: " + e.getMessage());
        }
        // No need for finally { reader.close(); }
    }
}
```

Any class that implements `AutoCloseable` or `Closeable` can be used here.

---

## 6. Custom Exceptions

You can create your own exception classes:

```java
// Checked custom exception
public class InsufficientFundsException extends Exception {
    private double shortfall;

    public InsufficientFundsException(double shortfall) {
        super("Insufficient funds. Shortfall: $" + String.format("%.2f", shortfall));
        this.shortfall = shortfall;
    }

    public double getShortfall() {
        return shortfall;
    }
}

// Unchecked custom exception
public class InvalidEmailException extends RuntimeException {
    public InvalidEmailException(String email) {
        super("Invalid email address: " + email);
    }
}

// Using the custom exceptions
public class BankAccount {
    private double balance;

    public BankAccount(double balance) {
        this.balance = balance;
    }

    public void withdraw(double amount) throws InsufficientFundsException {
        if (amount > balance) {
            throw new InsufficientFundsException(amount - balance);
        }
        balance -= amount;
    }
}

public class UserService {
    public void register(String email) {
        if (!email.contains("@")) {
            throw new InvalidEmailException(email); // unchecked, no throws needed
        }
        System.out.println("Registered: " + email);
    }
}
```

---

## 7. Exception Chaining

Wrap one exception in another to preserve the original cause:

```java
public class DataService {
    public String loadData(String url) throws ServiceException {
        try {
            // Simulate a connection error
            throw new java.net.ConnectException("Connection refused");
        } catch (java.io.IOException e) {
            // Wrap in a more meaningful exception
            throw new ServiceException("Failed to load data from " + url, e);
        }
    }
}

public class ServiceException extends Exception {
    public ServiceException(String message, Throwable cause) {
        super(message, cause);
    }
}

public class Main {
    public static void main(String[] args) {
        DataService service = new DataService();
        try {
            service.loadData("https://api.example.com/data");
        } catch (ServiceException e) {
            System.out.println("Error: " + e.getMessage());
            System.out.println("Caused by: " + e.getCause().getMessage());
        }
    }
}
```

---

## 8. Best Practices

```java
// ✅ Good: specific exception types
catch (FileNotFoundException e) { ... }
catch (IOException e) { ... }

// ❌ Avoid: catching everything generically
catch (Exception e) { ... }

// ❌ Never swallow exceptions silently
catch (Exception e) { } // Bug magnet!

// ✅ Log or rethrow
catch (Exception e) {
    logger.error("Unexpected error", e);
    throw new RuntimeException("Processing failed", e);
}

// ✅ Use custom exceptions for business logic
throw new InvalidOrderException("Order total cannot be negative");

// ✅ Use try-with-resources for anything that needs closing
try (Connection conn = dataSource.getConnection()) { ... }
```

---

## ✅ Summary

| Concept | Description |
|---------|-------------|
| Checked Exception | Must be declared or handled (compile error otherwise) |
| Unchecked Exception | `RuntimeException` subclasses; optional handling |
| `throw` | Manually throw an exception |
| `throws` | Declare method may throw checked exception |
| `finally` | Always executes, used for cleanup |
| Try-with-resources | Auto-close resources |
| Custom Exception | Extend `Exception` or `RuntimeException` |

---

## 🏋️ Exercises

1. Write a method `divide(int a, int b)` that throws `IllegalArgumentException` if b is 0.
2. Create a custom `AgeValidationException` that is thrown if someone tries to register with age < 0 or > 150.
3. Write a program that reads an integer from the user and handles `InputMismatchException`.
4. Create a `SafeFileReader` class that reads a file and returns an empty string (instead of throwing) if the file doesn't exist, using try-with-resources.

---

[← Previous: Collections](01-collections.md) | [Next: Generics →](03-generics.md)
