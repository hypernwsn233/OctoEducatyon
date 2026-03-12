# Lesson 01 — Variables and Data Types

## 📦 Variables

A **variable** is a named container that holds a value. In Java, you must declare a variable's type before using it.

**Syntax:**
```java
type variableName = value;
```

**Examples:**
```java
int age = 25;
double price = 19.99;
String name = "Alice";
boolean isActive = true;
```

---

## 🔢 Primitive Data Types

Java has **8 primitive data types** built into the language:

| Type | Size | Range | Example |
|------|------|-------|---------|
| `byte` | 8 bits | -128 to 127 | `byte b = 100;` |
| `short` | 16 bits | -32,768 to 32,767 | `short s = 1000;` |
| `int` | 32 bits | ~-2.1 billion to ~2.1 billion | `int i = 42;` |
| `long` | 64 bits | Very large range | `long l = 10000000000L;` |
| `float` | 32 bits | ~6-7 decimal digits | `float f = 3.14f;` |
| `double` | 64 bits | ~15-16 decimal digits | `double d = 3.14159;` |
| `char` | 16 bits | Unicode character | `char c = 'A';` |
| `boolean` | 1 bit | `true` or `false` | `boolean flag = true;` |

> ⚠️ Note: `long` literals need an `L` suffix. `float` literals need an `f` suffix.

---

## 💡 Code Examples

### Integer Types
```java
public class IntegerTypes {
    public static void main(String[] args) {
        byte small = 100;
        short medium = 32000;
        int standard = 2_000_000;      // underscores for readability
        long big = 9_000_000_000L;     // L suffix required

        System.out.println("byte: " + small);
        System.out.println("short: " + medium);
        System.out.println("int: " + standard);
        System.out.println("long: " + big);
    }
}
```

### Floating Point Types
```java
public class FloatTypes {
    public static void main(String[] args) {
        float pi_float = 3.14f;        // f suffix required
        double pi_double = 3.14159265; // more precise

        System.out.println("float:  " + pi_float);
        System.out.println("double: " + pi_double);

        // Be careful with floating-point precision!
        System.out.println(0.1 + 0.2);  // Outputs: 0.30000000000000004
    }
}
```

### Character and Boolean
```java
public class CharAndBoolean {
    public static void main(String[] args) {
        char letter = 'J';
        char unicodeChar = '\u0041';  // Unicode for 'A'
        
        boolean isJavaFun = true;
        boolean isProgrammingHard = false;

        System.out.println("Char: " + letter);
        System.out.println("Unicode char: " + unicodeChar);
        System.out.println("Is Java fun? " + isJavaFun);
    }
}
```

---

## 📝 Reference Types

Everything else in Java is a **reference type** (objects). The most important one for beginners is `String`.

```java
public class ReferenceTypes {
    public static void main(String[] args) {
        // String is an object (reference type)
        String greeting = "Hello, Java!";
        String empty = "";          // empty string
        String fromNull = null;     // no reference (null)

        System.out.println(greeting);
        System.out.println(greeting.length());   // 12
        System.out.println(greeting.toUpperCase()); // HELLO, JAVA!
    }
}
```

---

## 🔄 Type Casting

### Widening (Implicit) — safe, no data loss
```java
int myInt = 100;
long myLong = myInt;    // int → long (automatic)
double myDouble = myInt; // int → double (automatic)

System.out.println(myLong);   // 100
System.out.println(myDouble); // 100.0
```

### Narrowing (Explicit) — may lose data
```java
double price = 9.99;
int truncated = (int) price;  // explicit cast, loses .99

System.out.println(truncated); // 9

long bigNum = 1234567890123L;
int smaller = (int) bigNum;   // data loss possible!
System.out.println(smaller);   // unpredictable result
```

---

## 📌 `var` — Local Variable Type Inference (Java 10+)

From Java 10 onwards, you can use `var` to let the compiler infer the type:

```java
public class VarExample {
    public static void main(String[] args) {
        var message = "Hello!";   // inferred as String
        var count = 42;           // inferred as int
        var price = 9.99;         // inferred as double

        System.out.println(message);
        System.out.println(count);
        System.out.println(price);
    }
}
```

> ⚠️ `var` can only be used for **local variables** (inside methods). It cannot be used for fields or method parameters.

---

## 📏 Constants (`final`)

Use `final` to declare a constant — its value cannot be changed after assignment.

```java
public class Constants {
    // Convention: UPPER_SNAKE_CASE for constants
    static final double PI = 3.14159265;
    static final int MAX_USERS = 1000;

    public static void main(String[] args) {
        System.out.println("PI = " + PI);
        System.out.println("Max users: " + MAX_USERS);

        // PI = 3.0; // ❌ Compile error: cannot assign to final variable
    }
}
```

---

## 🔑 Variable Naming Rules

**Rules (must follow):**
- Must start with a letter, `$`, or `_`
- Cannot use Java reserved keywords (`int`, `class`, `public`, etc.)
- Case-sensitive (`age` ≠ `Age`)

**Conventions (should follow):**
- Use `camelCase` for variables and methods: `myVariableName`
- Use `PascalCase` for classes: `MyClassName`
- Use `UPPER_SNAKE_CASE` for constants: `MAX_VALUE`

```java
// ✅ Good names
int studentAge = 20;
String firstName = "John";
double accountBalance = 1500.75;

// ❌ Bad names
int x = 20;         // not descriptive
String fn = "John"; // abbreviation unclear
int 1stNum = 5;     // starts with digit (invalid!)
```

---

## ✅ Summary

| Concept | Key Point |
|---------|-----------|
| Primitive types | 8 types: byte, short, int, long, float, double, char, boolean |
| Reference types | Objects (String, arrays, custom classes) |
| Type casting | Widening is automatic; narrowing requires explicit cast |
| `var` | Type inference for local variables (Java 10+) |
| `final` | Declares a constant (value cannot change) |

---

## 🏋️ Exercises

1. Declare variables of each primitive type and print them.
2. Convert a `double` value of `7.85` to an `int` and print both values.
3. Create a program that calculates the area of a circle (area = π × r²) using `final` for π.
4. Use `var` to declare three variables of different types.

---

[← Module Overview](README.md) | [Next: Operators →](02-operators.md)
