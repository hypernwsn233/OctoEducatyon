# Lesson 03 — Your First Java Program

## 🎉 Hello, World!

The traditional first program in any language prints "Hello, World!" to the screen. Here it is in Java:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

---

## 🔍 Understanding the Code — Line by Line

### `public class Main`
- Every Java program lives inside a **class**.
- The class name (`Main`) must match the filename (`Main.java`).
- `public` means this class is accessible from anywhere.

### `public static void main(String[] args)`
- This is the **entry point** of any Java application.
- The JVM looks for this exact method signature to start your program.
- **`public`** — accessible from anywhere.
- **`static`** — belongs to the class itself, not to an instance.
- **`void`** — this method returns nothing.
- **`String[] args`** — accepts command-line arguments.

### `System.out.println("Hello, World!");`
- `System` — a built-in Java class.
- `out` — the standard output stream (your terminal/console).
- `println` — a method that prints text and adds a newline at the end.
- The string `"Hello, World!"` is what gets printed.
- The semicolon `;` ends every statement in Java.

---

## 🛠️ Writing, Compiling, and Running

### Method 1: Command Line

**Step 1 — Create the file:**
Create a file named `Main.java` with the code above.

**Step 2 — Compile:**
```bash
javac Main.java
```
This produces a file called `Main.class` containing bytecode.

**Step 3 — Run:**
```bash
java Main
```

**Expected Output:**
```
Hello, World!
```

### Method 2: IntelliJ IDEA
1. Create a new Java class named `Main`.
2. Paste the code.
3. Click the green ▶️ **Run** button (or press `Shift+F10`).

---

## 📝 Printing Text

### `println` vs `print` vs `printf`

```java
public class PrintingExamples {
    public static void main(String[] args) {
        // println: prints text + newline
        System.out.println("Line 1");
        System.out.println("Line 2");

        // print: prints text WITHOUT newline
        System.out.print("Same ");
        System.out.print("Line");
        System.out.println(); // just a newline

        // printf: formatted output (like C)
        String name = "Alice";
        int age = 30;
        System.out.printf("Name: %s, Age: %d%n", name, age);
    }
}
```

**Output:**
```
Line 1
Line 2
Same Line
Name: Alice, Age: 30
```

---

## 💬 Comments

Comments are notes in the source code that the compiler ignores.

```java
public class CommentsExample {
    public static void main(String[] args) {
        // This is a single-line comment

        /*
         * This is a
         * multi-line comment
         */

        /**
         * This is a Javadoc comment.
         * Used to generate API documentation.
         * @param args command-line arguments
         */

        System.out.println("Comments don't affect execution!");
    }
}
```

---

## 📦 Understanding Java File Structure

A Java source file follows this structure:

```java
// 1. Package declaration (optional)
package com.example.myapp;

// 2. Import statements (optional)
import java.util.Scanner;

// 3. Class declaration
public class MyClass {

    // 4. Fields (class-level variables)
    private String name;

    // 5. Constructor
    public MyClass(String name) {
        this.name = name;
    }

    // 6. Methods
    public void greet() {
        System.out.println("Hello, " + name + "!");
    }

    // 7. Main method (entry point)
    public static void main(String[] args) {
        MyClass obj = new MyClass("Java Learner");
        obj.greet();
    }
}
```

---

## 🧪 Practice: Interactive Hello World

Let's make it interactive using the `Scanner` class to read user input:

```java
import java.util.Scanner;

public class InteractiveHello {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter your name: ");
        String name = scanner.nextLine();

        System.out.println("Hello, " + name + "! Welcome to Java!");

        scanner.close();
    }
}
```

**Sample Run:**
```
Enter your name: Maria
Hello, Maria! Welcome to Java!
```

---

## 🔑 Common Mistakes for Beginners

| Mistake | Example | Fix |
|---------|---------|-----|
| Missing semicolon | `System.out.println("Hi")` | `System.out.println("Hi");` |
| Wrong class name | File `Hello.java`, class `Main` | Class name must match filename |
| Case sensitivity | `system.out.println` | `System.out.println` |
| Missing quotes | `System.out.println(Hello)` | `System.out.println("Hello")` |
| Missing `main` signature | `public void main(...)` | `public static void main(String[] args)` |

---

## ✅ Summary

- Every Java program has at least one **class** and a **`main` method**.
- The filename must **match the class name** (case-sensitive).
- Use `javac` to **compile** and `java` to **run**.
- `System.out.println()` prints output to the console.
- Comments use `//` (single line) or `/* */` (multi-line).

---

## 🏋️ Exercise

Write a Java program that:
1. Prints your name on the first line.
2. Prints your age on the second line.
3. Prints "I am learning Java!" on the third line.

> **Solution hint:** Use `System.out.println()` three times.

---

[← Previous: Setting Up the Environment](02-setup-environment.md) | [Next Module: Fundamentals →](../02-fundamentals/README.md)
