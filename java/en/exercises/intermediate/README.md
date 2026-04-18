# Intermediate Exercises

These exercises reinforce Collections, Exceptions, Generics, File I/O, and Strings.

---

## Exercise 1 — Word Frequency Counter

Write a program that:
1. Takes a paragraph of text as input (or reads it from a file).
2. Counts the frequency of each word (case-insensitive, ignore punctuation).
3. Prints the top 10 most frequent words.

**Hint:** Use `HashMap<String, Integer>` and sort by value using streams.

---

## Exercise 2 — Custom Generic Stack

Implement a generic `Stack<T>` class with:
- `push(T item)` — add to top
- `pop()` — remove and return top item (throw `EmptyStackException` if empty)
- `peek()` — view top without removing (throw `EmptyStackException` if empty)
- `isEmpty()` — returns true if empty
- `size()` — number of elements
- `toArray()` — returns array of elements

Test with `Stack<Integer>`, `Stack<String>`, and `Stack<Double>`.

---

## Exercise 3 — CSV Reader

Write a program that:
1. Creates a CSV file with student data: `name,age,grade`
2. Reads the CSV and parses it into a `List<Student>` objects
3. Filters students with grade > 80
4. Sorts them by grade descending
5. Writes the filtered/sorted list to a new CSV file

---

## Exercise 4 — Custom Exception Hierarchy

Design an exception hierarchy for a banking application:
- `BankingException` (base class)
  - `InsufficientFundsException` (includes the shortfall amount)
  - `InvalidAmountException` (e.g., negative amount)
  - `AccountNotFoundException` (includes the account ID)
  - `DailyLimitExceededException` (includes the daily limit)

Write a `Bank` class that uses all of these exceptions appropriately.

---

## Exercise 5 — Inventory System

Create an inventory management system:
- `Product` class: `id`, `name`, `price`, `quantity`
- `Inventory` class with:
  - `addProduct(Product)` — add a new product
  - `removeProduct(String id)` — throws `ProductNotFoundException` if not found
  - `updateStock(String id, int quantity)` — update stock level
  - `getLowStockProducts(int threshold)` — returns products below threshold
  - `getTotalValue()` — sum of (price × quantity) for all products
  - `search(String keyword)` — find products by name substring
- Use appropriate collections

---

## Exercise 6 — Log File Analyzer

Write a program that:
1. Generates a sample log file with 1000 lines in format: `[LEVEL] HH:mm:ss: Message`
2. Reads the file and counts entries by level (INFO, WARN, ERROR)
3. Extracts all ERROR lines and writes them to a separate file
4. Finds the hour with the most ERROR events

**Sample log line:** `[ERROR] 14:23:05: Connection timeout to database`

---

## Exercise 7 — Generic Pair and Triple

1. Create a generic `Pair<A, B>` class with `getFirst()`, `getSecond()`, and `swap()`.
2. Create a generic `Triple<A, B, C>` class extending or composing Pair.
3. Write a method `zip(List<A> a, List<B> b): List<Pair<A,B>>` that pairs elements by index.

---

## Exercise 8 — Contacts Manager

Build a console-based contacts manager:
- `Contact`: name, phone, email
- Contacts stored in memory with file persistence (save/load to `contacts.txt`)
- Operations: add, search by name, delete, list all, save, load
- Validate phone format and email format

---

## Exercise 9 — String Transformer

Write a class `StringTransformer` with these methods:
1. `camelToSnake("helloWorldJava")` → `"hello_world_java"`
2. `snakeToCamel("hello_world_java")` → `"helloWorldJava"`
3. `titleCase("the quick brown fox")` → `"The Quick Brown Fox"`
4. `countWords(String text)` → count words
5. `longestWord(String text)` → return the longest word
6. `compress("aaabbbccddddee")` → `"a3b3c2d4e2"` (run-length encoding)

---

## Exercise 10 — Student Grade Manager

Build a grade management system:
- `Student`: name, ID, list of grades
- `GradeBook` class:
  - Add students
  - Add grades by subject
  - Calculate GPA per student
  - Print class ranking
  - Export report to a file in formatted table layout

---

[← Beginner Exercises](../beginner/README.md) | [Advanced Exercises →](../advanced/README.md)
