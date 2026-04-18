# Lesson 02 — Operators

## ➕ What Are Operators?

**Operators** are symbols that perform operations on values (operands). Java has several categories of operators.

---

## 1. Arithmetic Operators

Used for mathematical calculations:

| Operator | Name | Example | Result |
|----------|------|---------|--------|
| `+` | Addition | `5 + 3` | `8` |
| `-` | Subtraction | `5 - 3` | `2` |
| `*` | Multiplication | `5 * 3` | `15` |
| `/` | Division | `10 / 3` | `3` (integer division) |
| `%` | Modulus (remainder) | `10 % 3` | `1` |

```java
public class ArithmeticOperators {
    public static void main(String[] args) {
        int a = 10, b = 3;

        System.out.println(a + b);  // 13
        System.out.println(a - b);  // 7
        System.out.println(a * b);  // 30
        System.out.println(a / b);  // 3  (integer division, truncates)
        System.out.println(a % b);  // 1  (remainder)

        // For decimal division, use double
        double result = (double) a / b;
        System.out.println(result); // 3.3333333333333335
    }
}
```

> ⚠️ **Integer division** drops the decimal part: `10 / 3 = 3`, not `3.33`.

---

## 2. Assignment Operators

| Operator | Equivalent | Example |
|----------|-----------|---------|
| `=` | — | `x = 5` |
| `+=` | `x = x + n` | `x += 3` |
| `-=` | `x = x - n` | `x -= 3` |
| `*=` | `x = x * n` | `x *= 3` |
| `/=` | `x = x / n` | `x /= 3` |
| `%=` | `x = x % n` | `x %= 3` |

```java
public class AssignmentOperators {
    public static void main(String[] args) {
        int x = 10;

        x += 5;  // x = 10 + 5 = 15
        System.out.println(x); // 15

        x -= 3;  // x = 15 - 3 = 12
        System.out.println(x); // 12

        x *= 2;  // x = 12 * 2 = 24
        System.out.println(x); // 24

        x /= 4;  // x = 24 / 4 = 6
        System.out.println(x); // 6

        x %= 4;  // x = 6 % 4 = 2
        System.out.println(x); // 2
    }
}
```

---

## 3. Increment and Decrement Operators

| Operator | Name | Description |
|----------|------|-------------|
| `++x` | Pre-increment | Increments x, then uses value |
| `x++` | Post-increment | Uses value, then increments x |
| `--x` | Pre-decrement | Decrements x, then uses value |
| `x--` | Post-decrement | Uses value, then decrements x |

```java
public class IncrementDecrement {
    public static void main(String[] args) {
        int a = 5;

        // Post-increment: use THEN increment
        System.out.println(a++); // prints 5, then a becomes 6
        System.out.println(a);   // 6

        // Pre-increment: increment THEN use
        System.out.println(++a); // a becomes 7, then prints 7
        System.out.println(a);   // 7

        // Same logic for decrement
        int b = 10;
        System.out.println(b--); // prints 10, then b becomes 9
        System.out.println(--b); // b becomes 8, then prints 8
    }
}
```

---

## 4. Relational (Comparison) Operators

Return a `boolean` (`true` or `false`):

| Operator | Meaning | Example | Result |
|----------|---------|---------|--------|
| `==` | Equal to | `5 == 5` | `true` |
| `!=` | Not equal to | `5 != 3` | `true` |
| `>` | Greater than | `5 > 3` | `true` |
| `<` | Less than | `5 < 3` | `false` |
| `>=` | Greater than or equal | `5 >= 5` | `true` |
| `<=` | Less than or equal | `5 <= 3` | `false` |

```java
public class RelationalOperators {
    public static void main(String[] args) {
        int x = 10, y = 20;

        System.out.println(x == y);   // false
        System.out.println(x != y);   // true
        System.out.println(x > y);    // false
        System.out.println(x < y);    // true
        System.out.println(x >= 10);  // true
        System.out.println(y <= 19);  // false
    }
}
```

> ⚠️ **Never use `==` to compare Strings!** Use `.equals()` instead:
> ```java
> String s1 = "hello";
> String s2 = "hello";
> System.out.println(s1.equals(s2)); // true (correct)
> System.out.println(s1 == s2);      // may be true or false (unreliable)
> ```

---

## 5. Logical Operators

Combine boolean expressions:

| Operator | Name | Description |
|----------|------|-------------|
| `&&` | AND | `true` if **both** are true |
| `\|\|` | OR | `true` if **at least one** is true |
| `!` | NOT | Reverses the boolean value |

```java
public class LogicalOperators {
    public static void main(String[] args) {
        boolean sunny = true;
        boolean warm = false;

        System.out.println(sunny && warm);  // false (both must be true)
        System.out.println(sunny || warm);  // true (at least one is true)
        System.out.println(!sunny);         // false (reverses true)
        System.out.println(!warm);          // true  (reverses false)

        // Practical example: check login conditions
        int age = 20;
        boolean hasID = true;
        boolean canEnter = (age >= 18) && hasID;
        System.out.println("Can enter: " + canEnter); // true
    }
}
```

### Short-Circuit Evaluation
- `&&`: If the left side is `false`, the right side is **not evaluated**.
- `||`: If the left side is `true`, the right side is **not evaluated**.

```java
int x = 0;
// Safe: the second condition is not evaluated because x == 0 is false
if (x != 0 && (10 / x > 2)) {
    System.out.println("OK");
}
// If we used & (not &&), it would evaluate both and throw ArithmeticException
```

---

## 6. Bitwise Operators

Operate on individual bits of integer values:

| Operator | Name | Example (4=0100, 5=0101) | Result |
|----------|------|--------------------------|--------|
| `&` | AND | `4 & 5` | `4` (0100) |
| `\|` | OR | `4 \| 5` | `5` (0101) |
| `^` | XOR | `4 ^ 5` | `1` (0001) |
| `~` | NOT | `~4` | `-5` |
| `<<` | Left shift | `4 << 1` | `8` |
| `>>` | Right shift | `4 >> 1` | `2` |

```java
public class BitwiseOperators {
    public static void main(String[] args) {
        int a = 4;  // binary: 0100
        int b = 5;  // binary: 0101

        System.out.println(a & b);  // 4  (0100)
        System.out.println(a | b);  // 5  (0101)
        System.out.println(a ^ b);  // 1  (0001)
        System.out.println(a << 1); // 8  (1000) — multiply by 2
        System.out.println(a >> 1); // 2  (0010) — divide by 2
    }
}
```

---

## 7. Ternary Operator

A compact `if-else` expression:

**Syntax:** `condition ? valueIfTrue : valueIfFalse`

```java
public class TernaryOperator {
    public static void main(String[] args) {
        int age = 20;
        String status = (age >= 18) ? "Adult" : "Minor";
        System.out.println(status); // Adult

        int a = 10, b = 20;
        int max = (a > b) ? a : b;
        System.out.println("Max: " + max); // Max: 20
    }
}
```

---

## 8. Operator Precedence

From highest to lowest priority:

| Priority | Operators |
|----------|-----------|
| 1 (highest) | `++`, `--` (postfix) |
| 2 | `++`, `--` (prefix), `!`, `~`, unary `-` |
| 3 | `*`, `/`, `%` |
| 4 | `+`, `-` |
| 5 | `<<`, `>>`, `>>>` |
| 6 | `<`, `>`, `<=`, `>=` |
| 7 | `==`, `!=` |
| 8 | `&` |
| 9 | `^` |
| 10 | `\|` |
| 11 | `&&` |
| 12 | `\|\|` |
| 13 (lowest) | `?:`, `=`, `+=`, etc. |

```java
int result = 2 + 3 * 4;    // 3*4 first → 2+12 = 14
int result2 = (2 + 3) * 4; // (2+3) first → 5*4 = 20
```

> **Tip:** When in doubt, use parentheses to make the order explicit!

---

## ✅ Summary

| Category | Operators |
|----------|-----------|
| Arithmetic | `+`, `-`, `*`, `/`, `%` |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `%=` |
| Increment/Decrement | `++`, `--` |
| Relational | `==`, `!=`, `>`, `<`, `>=`, `<=` |
| Logical | `&&`, `\|\|`, `!` |
| Bitwise | `&`, `\|`, `^`, `~`, `<<`, `>>` |
| Ternary | `? :` |

---

## 🏋️ Exercises

1. Write a program that calculates the area and perimeter of a rectangle (width=8, height=5).
2. Write a program using `%` to check if a number is odd or even.
3. Given two boolean variables `isRaining = true` and `hasUmbrella = false`, print whether you should stay home.
4. Use the ternary operator to return "positive", "negative", or "zero" for a given number.

---

[← Previous: Variables and Data Types](01-variables-and-data-types.md) | [Next: Control Flow →](03-control-flow.md)
