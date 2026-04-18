# Lesson 02 — Lambda Expressions and Streams

## 🔧 Functional Programming in Java

Java 8 introduced **lambda expressions** and the **Stream API**, enabling a functional style of programming that makes code more concise and expressive.

---

## 1. Lambda Expressions

A **lambda** is an anonymous function (no name, no class) that can be passed as a value.

**Syntax:**
```
(parameters) -> expression
(parameters) -> { statements; }
```

```java
// Traditional anonymous class
Runnable oldWay = new Runnable() {
    @Override
    public void run() {
        System.out.println("Old way!");
    }
};

// Lambda equivalent
Runnable lambda = () -> System.out.println("Lambda way!");

// With parameters
java.util.Comparator<Integer> compare = (a, b) -> a - b;
```

---

## 2. Functional Interfaces

A **functional interface** has exactly one abstract method. They enable lambdas.

```java
import java.util.function.*;

// Key built-in functional interfaces
Predicate<String> isEmpty = s -> s.isEmpty();
Function<String, Integer> length = s -> s.length();
Consumer<String> printer = s -> System.out.println(s);
Supplier<String> greeting = () -> "Hello!";
BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;
UnaryOperator<String> toUpper = s -> s.toUpperCase();
BinaryOperator<Integer> multiply = (a, b) -> a * b;

System.out.println(isEmpty.test(""));        // true
System.out.println(length.apply("Java"));    // 4
printer.accept("Hello!");                    // Hello!
System.out.println(greeting.get());          // Hello!
System.out.println(add.apply(3, 4));         // 7
System.out.println(toUpper.apply("hello"));  // HELLO
```

---

## 3. Method References

A shorthand for lambdas that call existing methods:

```java
import java.util.*;

public class MethodReferences {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("Bob", "Alice", "Carol", "Dave");

        // Lambda
        names.forEach(s -> System.out.println(s));

        // Method reference (equivalent)
        names.forEach(System.out::println);

        // Static method reference
        names.sort(String::compareToIgnoreCase);

        // Instance method reference
        String prefix = "Hello, ";
        Function<String, String> greeter = prefix::concat;

        // Constructor reference
        Function<String, StringBuilder> sbFactory = StringBuilder::new;
        StringBuilder sb = sbFactory.apply("initial");
    }
}
```

---

## 4. The Stream API

A **Stream** is a sequence of elements supporting sequential or parallel aggregate operations.

**Key concept:** Streams are **lazy** — operations only run when a terminal operation is invoked.

```
Source → Intermediate Operations → Terminal Operation
```

---

## 5. Creating Streams

```java
import java.util.stream.*;
import java.util.*;

// From a collection
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
Stream<Integer> stream1 = list.stream();

// From an array
int[] arr = {1, 2, 3, 4, 5};
IntStream stream2 = Arrays.stream(arr);

// From values
Stream<String> stream3 = Stream.of("a", "b", "c");

// Infinite streams
Stream<Integer> infinite = Stream.iterate(0, n -> n + 2); // 0, 2, 4, 6, ...
Stream<Double> randoms = Stream.generate(Math::random);   // random numbers

// Range streams
IntStream range = IntStream.rangeClosed(1, 10); // 1 to 10 inclusive
```

---

## 6. Intermediate Operations (return a Stream)

```java
import java.util.*;
import java.util.stream.*;

public class StreamOperations {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(5, 3, 8, 1, 9, 2, 7, 4, 6);

        // filter — keep elements matching a predicate
        List<Integer> evens = numbers.stream()
            .filter(n -> n % 2 == 0)
            .collect(Collectors.toList());
        System.out.println(evens); // [8, 2, 4, 6]

        // map — transform each element
        List<Integer> doubled = numbers.stream()
            .map(n -> n * 2)
            .collect(Collectors.toList());
        System.out.println(doubled); // [10, 6, 16, 2, 18, 4, 14, 8, 12]

        // sorted — sort the stream
        List<Integer> sorted = numbers.stream()
            .sorted()
            .collect(Collectors.toList());
        System.out.println(sorted); // [1, 2, 3, 4, 5, 6, 7, 8, 9]

        // distinct — remove duplicates
        List<Integer> withDups = Arrays.asList(1, 2, 2, 3, 3, 3, 4);
        List<Integer> distinct = withDups.stream()
            .distinct()
            .collect(Collectors.toList());
        System.out.println(distinct); // [1, 2, 3, 4]

        // limit / skip
        List<Integer> first3 = numbers.stream().limit(3).collect(Collectors.toList());
        List<Integer> skip3  = numbers.stream().skip(3).collect(Collectors.toList());

        // peek — inspect without modifying (useful for debugging)
        numbers.stream()
            .filter(n -> n > 5)
            .peek(n -> System.out.println("Filtered: " + n))
            .map(n -> n * 10)
            .forEach(System.out::println);

        // flatMap — flatten nested structures
        List<List<Integer>> nested = Arrays.asList(
            Arrays.asList(1, 2, 3),
            Arrays.asList(4, 5, 6)
        );
        List<Integer> flat = nested.stream()
            .flatMap(Collection::stream)
            .collect(Collectors.toList());
        System.out.println(flat); // [1, 2, 3, 4, 5, 6]
    }
}
```

---

## 7. Terminal Operations (produce a result)

```java
import java.util.*;
import java.util.stream.*;

public class TerminalOperations {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        // collect
        List<Integer> list = numbers.stream().filter(n -> n > 5).collect(Collectors.toList());

        // reduce — combine all elements
        int sum = numbers.stream().reduce(0, Integer::sum);
        System.out.println("Sum: " + sum); // 55

        Optional<Integer> max = numbers.stream().reduce(Integer::max);
        System.out.println("Max: " + max.get()); // 10

        // count
        long count = numbers.stream().filter(n -> n % 2 == 0).count();
        System.out.println("Even count: " + count); // 5

        // min / max
        Optional<Integer> min = numbers.stream().min(Integer::compareTo);
        System.out.println("Min: " + min.get()); // 1

        // anyMatch / allMatch / noneMatch
        System.out.println(numbers.stream().anyMatch(n -> n > 9));   // true
        System.out.println(numbers.stream().allMatch(n -> n > 0));   // true
        System.out.println(numbers.stream().noneMatch(n -> n > 10)); // true

        // findFirst / findAny
        Optional<Integer> first = numbers.stream().filter(n -> n > 5).findFirst();
        System.out.println("First > 5: " + first.get()); // 6

        // forEach (terminal — consumes the stream)
        numbers.stream().limit(3).forEach(System.out::println); // 1 2 3

        // toArray
        int[] arr = numbers.stream().mapToInt(Integer::intValue).toArray();
    }
}
```

---

## 8. Collectors

```java
import java.util.*;
import java.util.stream.*;

public class CollectorsExample {
    public static void main(String[] args) {
        List<String> words = Arrays.asList("hello", "world", "java", "stream", "api");

        // Collect to different types
        List<String> toList = words.stream().collect(Collectors.toList());
        Set<String> toSet = words.stream().collect(Collectors.toSet());
        String joined = words.stream().collect(Collectors.joining(", ", "[", "]"));
        System.out.println(joined); // [hello, world, java, stream, api]

        // Group by first letter
        Map<Character, List<String>> grouped = words.stream()
            .collect(Collectors.groupingBy(w -> w.charAt(0)));
        System.out.println(grouped); // {h=[hello], w=[world], j=[java], s=[stream, api]...}

        // Count by length
        Map<Integer, Long> countByLength = words.stream()
            .collect(Collectors.groupingBy(String::length, Collectors.counting()));
        System.out.println(countByLength); // {4=[java], 5=[hello, world, ...], ...}

        // Statistics
        IntSummaryStatistics stats = words.stream()
            .mapToInt(String::length)
            .summaryStatistics();
        System.out.println("Count: " + stats.getCount());
        System.out.println("Sum: " + stats.getSum());
        System.out.println("Min: " + stats.getMin());
        System.out.println("Max: " + stats.getMax());
        System.out.println("Avg: " + stats.getAverage());
    }
}
```

---

## 9. Parallel Streams

```java
import java.util.*;
import java.util.stream.*;

public class ParallelStreams {
    public static void main(String[] args) {
        List<Integer> numbers = new ArrayList<>();
        for (int i = 1; i <= 1_000_000; i++) numbers.add(i);

        // Sequential
        long start = System.currentTimeMillis();
        long sum1 = numbers.stream()
            .mapToLong(Integer::longValue)
            .sum();
        System.out.println("Sequential: " + (System.currentTimeMillis() - start) + "ms");

        // Parallel — uses multiple CPU cores
        start = System.currentTimeMillis();
        long sum2 = numbers.parallelStream()
            .mapToLong(Integer::longValue)
            .sum();
        System.out.println("Parallel: " + (System.currentTimeMillis() - start) + "ms");

        System.out.println(sum1 == sum2); // true
    }
}
```

> ⚠️ Parallel streams are not always faster — use them for large datasets with CPU-intensive operations.

---

## ✅ Summary

| Concept | Purpose |
|---------|---------|
| Lambda | Anonymous function (`(x) -> x * 2`) |
| Method reference | Shorthand for lambda (`String::toUpperCase`) |
| `Stream` | Pipeline for processing collections |
| `filter()` | Keep elements matching predicate |
| `map()` | Transform elements |
| `reduce()` | Combine elements into single value |
| `collect()` | Gather results into collection |
| `parallelStream()` | Parallel processing |

---

## 🏋️ Exercises

1. Given a list of students with names and grades, use streams to:
   - Find all students with grade > 80
   - Calculate the average grade
   - Sort by grade descending
2. Use `Stream.generate()` to create a stream of 10 random integers between 1 and 100.
3. Given a list of sentences, use `flatMap` to get a list of all individual words.
4. Group a list of transactions by type (DEBIT/CREDIT) and sum each group's total.

---

[← Previous: Multithreading](01-multithreading.md) | [Next: Design Patterns →](03-design-patterns.md)
