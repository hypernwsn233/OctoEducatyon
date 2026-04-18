# Lesson 05 — String Manipulation

## 📝 Strings in Java

`String` is one of the most-used types in Java. Unlike primitives, `String` is an **object** (instance of `java.lang.String`). Strings are **immutable** — once created, they cannot be changed.

---

## 1. Creating Strings

```java
// String literals (stored in the String Pool)
String s1 = "Hello";
String s2 = "Hello";
System.out.println(s1 == s2);  // true (same pool object)

// Using new (creates a new object in heap)
String s3 = new String("Hello");
System.out.println(s1 == s3);       // false (different objects)
System.out.println(s1.equals(s3));  // true (same content)
```

> **Always use `.equals()` to compare String content, never `==`.**

---

## 2. Common String Methods

```java
public class StringMethods {
    public static void main(String[] args) {
        String s = "  Hello, World!  ";

        // Length
        System.out.println(s.length());              // 18

        // Case
        System.out.println(s.toUpperCase());         // "  HELLO, WORLD!  "
        System.out.println(s.toLowerCase());         // "  hello, world!  "

        // Trim whitespace
        System.out.println(s.trim());                // "Hello, World!"
        System.out.println(s.strip());               // "Hello, World!" (Unicode-aware, Java 11+)
        System.out.println(s.stripLeading());        // "Hello, World!  "
        System.out.println(s.stripTrailing());       // "  Hello, World!"

        // Search
        System.out.println(s.contains("World"));     // true
        System.out.println(s.indexOf("o"));          // 6
        System.out.println(s.lastIndexOf("o"));      // 10
        System.out.println(s.startsWith("  Hello")); // true
        System.out.println(s.endsWith("!  "));       // true

        // Character access
        System.out.println(s.charAt(7));             // 'H'
        System.out.println(s.substring(7));          // "Hello, World!  "
        System.out.println(s.substring(7, 12));      // "Hello"

        // Replace
        System.out.println(s.replace("World", "Java"));  // "  Hello, Java!  "
        System.out.println(s.replaceAll("\\s+", " "));   // replace multiple spaces
        System.out.println(s.replaceFirst("[A-Z]", "X")); // first uppercase → X

        // Split
        String csv = "apple,banana,cherry";
        String[] parts = csv.split(",");
        for (String p : parts) System.out.println(p);

        // Join
        String joined = String.join(" | ", "a", "b", "c");
        System.out.println(joined); // a | b | c

        // Empty/Blank checks (Java 11+)
        System.out.println("".isEmpty());   // true
        System.out.println("  ".isBlank()); // true

        // Repeat (Java 11+)
        System.out.println("ab".repeat(3)); // ababab
    }
}
```

---

## 3. String Concatenation

```java
// Using + operator
String name = "Alice";
int age = 30;
String result = "Name: " + name + ", Age: " + age;

// Using concat()
String s = "Hello".concat(" World");

// Using String.format()
String formatted = String.format("Name: %s, Age: %d, GPA: %.2f", name, age, 3.75);

// Java 15+ Text Blocks
String json = """
        {
          "name": "%s",
          "age": %d
        }
        """.formatted(name, age);
System.out.println(json);
```

---

## 4. `StringBuilder` — Mutable Strings

When you need to build strings dynamically, use `StringBuilder` (not `String`) for performance:

```java
public class StringBuilderExample {
    public static void main(String[] args) {
        // ❌ Inefficient (creates many String objects)
        String result = "";
        for (int i = 0; i < 5; i++) {
            result += i;  // creates a new String each iteration!
        }

        // ✅ Efficient with StringBuilder
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 5; i++) {
            sb.append(i);
        }
        System.out.println(sb.toString()); // 01234

        // StringBuilder methods
        StringBuilder sb2 = new StringBuilder("Hello");
        sb2.append(" World");       // Hello World
        sb2.insert(5, ",");         // Hello, World
        sb2.delete(5, 6);           // Hello World (remove the comma)
        sb2.reverse();              // dlroW olleH
        sb2.replace(0, 5, "JAVA"); // JAVA olleH
        System.out.println(sb2.length()); // current length
        System.out.println(sb2.charAt(0)); // J

        System.out.println(sb2); // JAVA olleH
    }
}
```

---

## 5. String Comparison

```java
public class StringComparison {
    public static void main(String[] args) {
        String a = "hello";
        String b = "HELLO";
        String c = new String("hello");

        // Content comparison
        System.out.println(a.equals(b));              // false (case-sensitive)
        System.out.println(a.equalsIgnoreCase(b));    // true
        System.out.println(a.equals(c));              // true

        // Alphabetical comparison
        System.out.println(a.compareTo("world"));     // negative (a comes before w)
        System.out.println("z".compareTo("a"));       // positive (z comes after a)
        System.out.println(a.compareToIgnoreCase(b)); // 0 (equal ignoring case)

        // Null-safe comparison (Java 7+)
        System.out.println(java.util.Objects.equals(a, null)); // false
        System.out.println(java.util.Objects.equals(null, null)); // true
    }
}
```

---

## 6. String Formatting

```java
public class StringFormatting {
    public static void main(String[] args) {
        // printf-style format specifiers
        // %s = String, %d = integer, %f = float, %n = newline, %b = boolean

        System.out.printf("Name: %-15s Age: %3d%n", "Alice", 30);
        System.out.printf("Price: $%8.2f%n", 9.99);
        System.out.printf("Progress: %d%%%n", 75);

        // String.format() returns a string
        String report = String.format("%-10s %5d %8.2f", "Alice", 30, 1500.00);
        System.out.println(report);

        // formatted() method (Java 15+)
        String msg = "Hello, %s! You have %d messages.".formatted("Bob", 3);
        System.out.println(msg);
    }
}
```

---

## 7. Regular Expressions (Regex)

```java
import java.util.regex.*;

public class RegexExamples {
    public static void main(String[] args) {
        String text = "Contact: john@email.com or jane123@test.org";

        // Test if a string matches a pattern
        System.out.println("hello123".matches("[a-z]+\\d+")); // true
        System.out.println("123abc".matches("[a-z]+\\d+"));   // false

        // Find all email addresses
        Pattern emailPattern = Pattern.compile("[a-zA-Z0-9._%+\\-]+@[a-zA-Z0-9.\\-]+\\.[a-zA-Z]{2,}");
        Matcher matcher = emailPattern.matcher(text);

        while (matcher.find()) {
            System.out.println("Found email: " + matcher.group());
        }

        // Replace using regex
        String cleaned = text.replaceAll("\\d+", "#");
        System.out.println(cleaned); // replaces all digits with #

        // Split by regex
        String[] words = "one  two   three".split("\\s+");
        System.out.println(words.length); // 3
    }
}
```

---

## 8. `String.valueOf()` and Parsing

```java
public class Conversions {
    public static void main(String[] args) {
        // Primitives to String
        String s1 = String.valueOf(42);       // "42"
        String s2 = String.valueOf(3.14);     // "3.14"
        String s3 = String.valueOf(true);     // "true"
        String s4 = Integer.toString(255, 16); // "ff" (hex)

        // String to primitives
        int i = Integer.parseInt("42");
        double d = Double.parseDouble("3.14");
        boolean b = Boolean.parseBoolean("true");
        long l = Long.parseLong("10000000000");

        System.out.println(i + d); // 45.14
    }
}
```

---

## ✅ Summary

| Category | Key Methods |
|----------|-------------|
| Info | `length()`, `charAt()`, `isEmpty()`, `isBlank()` |
| Search | `contains()`, `indexOf()`, `startsWith()`, `endsWith()` |
| Modify | `toUpperCase()`, `toLowerCase()`, `trim()`, `replace()` |
| Extract | `substring()`, `split()` |
| Build | `String.format()`, `StringBuilder`, `String.join()` |
| Compare | `equals()`, `equalsIgnoreCase()`, `compareTo()` |

---

## 🏋️ Exercises

1. Write a method that checks if a string is a **palindrome** (reads the same forward and backward), ignoring case and spaces.
2. Write a method that counts the number of vowels in a string.
3. Write a program that reverses the words in a sentence (e.g., `"Hello World"` → `"World Hello"`).
4. Use regex to validate if a string is a valid phone number in the format `(XXX) XXX-XXXX`.
5. Write a method that capitalizes the first letter of each word in a sentence.

---

[← Previous: File I/O](04-file-io.md) | [Next Module: Advanced Java →](../05-advanced/README.md)
