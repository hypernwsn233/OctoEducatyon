# Lesson 03 — Control Flow

## 🔀 What is Control Flow?

Control flow determines the **order** in which statements are executed in a program. By default, code runs from top to bottom, but control flow statements let you:
- **Branch** — execute different code based on conditions
- **Loop** — repeat code multiple times

---

## 1. `if` / `else if` / `else`

```java
public class IfElse {
    public static void main(String[] args) {
        int score = 75;

        if (score >= 90) {
            System.out.println("Grade: A");
        } else if (score >= 80) {
            System.out.println("Grade: B");
        } else if (score >= 70) {
            System.out.println("Grade: C");
        } else if (score >= 60) {
            System.out.println("Grade: D");
        } else {
            System.out.println("Grade: F");
        }
    }
}
```

**Output:** `Grade: C`

### Single-line `if` (no braces — use with care)
```java
int x = 5;
if (x > 0) System.out.println("Positive");  // works but use braces for clarity
```

---

## 2. `switch` Statement

`switch` is useful when testing a variable against many **exact values**:

```java
public class SwitchStatement {
    public static void main(String[] args) {
        int day = 3;

        switch (day) {
            case 1:
                System.out.println("Monday");
                break;
            case 2:
                System.out.println("Tuesday");
                break;
            case 3:
                System.out.println("Wednesday");
                break;
            case 4:
                System.out.println("Thursday");
                break;
            case 5:
                System.out.println("Friday");
                break;
            case 6:
            case 7:
                System.out.println("Weekend");
                break;
            default:
                System.out.println("Invalid day");
        }
    }
}
```

> ⚠️ Always include `break` to prevent **fall-through** (executing the next case).

### Switch Expression (Java 14+)

```java
public class SwitchExpression {
    public static void main(String[] args) {
        int day = 3;

        String dayName = switch (day) {
            case 1 -> "Monday";
            case 2 -> "Tuesday";
            case 3 -> "Wednesday";
            case 4 -> "Thursday";
            case 5 -> "Friday";
            case 6, 7 -> "Weekend";
            default -> "Invalid";
        };

        System.out.println(dayName); // Wednesday
    }
}
```

---

## 3. `for` Loop

Best when you know **how many times** to repeat:

```java
public class ForLoop {
    public static void main(String[] args) {
        // Standard for loop: init; condition; update
        for (int i = 1; i <= 5; i++) {
            System.out.println("Iteration: " + i);
        }

        // Counting down
        for (int i = 10; i >= 0; i -= 2) {
            System.out.print(i + " ");
        }
        System.out.println();

        // Nested loops — multiplication table
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= 3; j++) {
                System.out.printf("%4d", i * j);
            }
            System.out.println();
        }
    }
}
```

**Output:**
```
Iteration: 1
Iteration: 2
Iteration: 3
Iteration: 4
Iteration: 5
10 8 6 4 2 0 
   1   2   3
   2   4   6
   3   6   9
```

---

## 4. Enhanced `for-each` Loop

Simplified loop for iterating over arrays and collections:

```java
public class ForEachLoop {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30, 40, 50};

        for (int num : numbers) {
            System.out.println(num);
        }

        String[] fruits = {"Apple", "Banana", "Cherry"};
        for (String fruit : fruits) {
            System.out.println(fruit);
        }
    }
}
```

> ⚠️ You cannot modify the array elements directly inside a for-each loop (use regular `for` for that).

---

## 5. `while` Loop

Repeats **while** a condition is true. Best when you don't know in advance how many iterations are needed:

```java
public class WhileLoop {
    public static void main(String[] args) {
        int count = 1;

        while (count <= 5) {
            System.out.println("Count: " + count);
            count++;
        }

        // Reading input until a sentinel value
        java.util.Scanner scanner = new java.util.Scanner(System.in);
        System.out.println("Enter numbers (0 to stop):");
        int sum = 0;
        int input = scanner.nextInt();

        while (input != 0) {
            sum += input;
            input = scanner.nextInt();
        }
        System.out.println("Sum: " + sum);
        scanner.close();
    }
}
```

---

## 6. `do-while` Loop

Like `while`, but executes the body **at least once** before checking the condition:

```java
public class DoWhileLoop {
    public static void main(String[] args) {
        int i = 0;

        do {
            System.out.println("i = " + i);
            i++;
        } while (i < 5);

        // Classic use: menu that must show at least once
        java.util.Scanner scanner = new java.util.Scanner(System.in);
        int choice;

        do {
            System.out.println("Menu: 1=Start, 2=Help, 0=Exit");
            choice = scanner.nextInt();
        } while (choice != 0);

        System.out.println("Goodbye!");
        scanner.close();
    }
}
```

---

## 7. `break` and `continue`

### `break` — exit the loop immediately
```java
public class BreakExample {
    public static void main(String[] args) {
        for (int i = 1; i <= 10; i++) {
            if (i == 6) {
                System.out.println("Stopping at " + i);
                break; // exits the loop
            }
            System.out.println(i);
        }
        // Prints: 1 2 3 4 5  then "Stopping at 6"
    }
}
```

### `continue` — skip to the next iteration
```java
public class ContinueExample {
    public static void main(String[] args) {
        for (int i = 1; i <= 10; i++) {
            if (i % 2 == 0) {
                continue; // skip even numbers
            }
            System.out.print(i + " ");
        }
        // Output: 1 3 5 7 9
    }
}
```

### Labeled break (for nested loops)
```java
public class LabeledBreak {
    public static void main(String[] args) {
        outer:
        for (int i = 0; i < 5; i++) {
            for (int j = 0; j < 5; j++) {
                if (i == 2 && j == 3) {
                    System.out.println("Breaking outer loop at i=" + i + ", j=" + j);
                    break outer; // breaks out of the outer loop
                }
            }
        }
    }
}
```

---

## 8. Practical Examples

### Find the Largest Number in an Array
```java
public class FindMax {
    public static void main(String[] args) {
        int[] numbers = {34, 78, 12, 56, 99, 23};
        int max = numbers[0];

        for (int num : numbers) {
            if (num > max) {
                max = num;
            }
        }

        System.out.println("Largest number: " + max); // 99
    }
}
```

### FizzBuzz (Classic Interview Problem)
```java
public class FizzBuzz {
    public static void main(String[] args) {
        for (int i = 1; i <= 20; i++) {
            if (i % 15 == 0) {
                System.out.println("FizzBuzz");
            } else if (i % 3 == 0) {
                System.out.println("Fizz");
            } else if (i % 5 == 0) {
                System.out.println("Buzz");
            } else {
                System.out.println(i);
            }
        }
    }
}
```

---

## ✅ Summary

| Statement | Use When |
|-----------|----------|
| `if/else if/else` | Testing conditions (ranges, complex logic) |
| `switch` | Testing one variable against exact values |
| `for` | Known number of iterations |
| `for-each` | Iterating over arrays/collections |
| `while` | Unknown iterations, check condition before |
| `do-while` | Unknown iterations, execute at least once |
| `break` | Exit a loop early |
| `continue` | Skip current iteration |

---

## 🏋️ Exercises

1. Write a program that prints all even numbers from 1 to 50 using a `for` loop.
2. Use a `while` loop to compute the factorial of 7 (7! = 5040).
3. Write a program that uses `switch` to print the season for a given month number.
4. Write a program that finds all **prime numbers** from 2 to 50 using nested loops.
5. Implement a simple number guessing game: generate a fixed number (42) and keep asking the user to guess until they get it right.

---

[← Previous: Operators](02-operators.md) | [Next: Arrays →](04-arrays.md)
