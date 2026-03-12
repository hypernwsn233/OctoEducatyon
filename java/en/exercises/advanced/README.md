# Advanced Exercises

These exercises challenge your knowledge of concurrency, streams, design patterns, and system design.

---

## Exercise 1 — Parallel File Processor

Write a program that:
1. Has a directory with 10+ text files.
2. Processes all files **in parallel** using `ExecutorService`.
3. Counts total words across all files.
4. Reports which file has the most words.

**Hint:** Use `Callable<Integer>` for each file task and `Future` to gather results.

---

## Exercise 2 — Stream-Based Data Analysis

Given a list of `Employee` objects (name, department, salary, years):
Use the Stream API to:
1. Find average salary per department.
2. Find the top-3 highest-paid employees.
3. Find employees with > 5 years who earn below department average.
4. Group employees by department sorted by salary descending.
5. Create a salary report string using `Collectors.joining()`.

---

## Exercise 3 — Observer Pattern: Stock Market

Implement a stock market simulation:
- `Stock`: symbol, price
- `StockMarket`: manages stocks, notifies observers on price changes
- Observers: `Portfolio` (tracks invested stocks), `AlertService` (notifies if change > 5%), `Logger`

The simulation should randomly fluctuate prices every second.

---

## Exercise 4 — Builder Pattern: SQL Query Builder

Implement a fluent `QueryBuilder` for SQL:
```java
String query = new QueryBuilder()
    .select("name", "email", "age")
    .from("users")
    .where("age > 18")
    .and("active = true")
    .orderBy("name")
    .limit(10)
    .build();
// SELECT name, email, age FROM users WHERE age > 18 AND active = true ORDER BY name LIMIT 10
```

---

## Exercise 5 — Thread-Safe Bounded Cache

Implement a thread-safe `LRUCache<K, V>`:
- Maximum capacity (set in constructor)
- When full, evict the Least Recently Used entry
- Thread-safe for concurrent reads and writes
- Operations: `get(K)`, `put(K, V)`, `size()`, `containsKey(K)`

**Hint:** Use `LinkedHashMap` with `accessOrder=true` or implement with `ConcurrentHashMap` + `LinkedList`.

---

## Exercise 6 — Reactive Event Pipeline

Build a simple event processing pipeline using `CompletableFuture`:
1. `EventProducer` generates events asynchronously.
2. Events go through a **filter** (keep only type "PURCHASE").
3. Filtered events go through an **enricher** (add user info from a "database").
4. Final events are saved by a **consumer** (write to a file).

All steps should run asynchronously.

---

## Exercise 7 — Command Pattern: Text Editor

Implement a simple text editor with undo/redo support using the **Command pattern**:
- Commands: `InsertText`, `DeleteText`, `ReplaceText`, `MoveCursor`
- `Editor` maintains the text and a command history
- `undo()` reverses the last command
- `redo()` re-applies an undone command

---

## Exercise 8 — Generic Repository Pattern

Implement a generic, in-memory repository:
```java
public interface Repository<T, ID> {
    void save(T entity);
    Optional<T> findById(ID id);
    List<T> findAll();
    List<T> findBy(Predicate<T> filter);
    void delete(ID id);
    long count();
}
```

Implement `InMemoryRepository<T, ID>` and use it with at least two different entity types.

---

## Exercise 9 — Multithreaded Web Scraper (Simulated)

Simulate web scraping:
1. A list of 20 URLs (use local files or `Thread.sleep` to simulate latency).
2. Download up to 5 URLs concurrently.
3. Extract "title" from each (a line starting with `#` in the file).
4. Sort results by URL.
5. Save to a summary file.

Use `ExecutorService`, `Future`, and proper error handling for failures.

---

## Exercise 10 — Mini Rule Engine

Build a rule engine using Strategy + Chain of Responsibility:
- `Rule<T>` interface: `boolean matches(T input)`, `T apply(T input)`
- `RuleEngine<T>`: applies a list of rules in order
- Support: `stopOnFirst` mode (apply first matching rule) and `applyAll` mode (apply all matching rules)

Test with order pricing rules: free shipping over $50, 10% discount for members, double points on weekends, etc.

---

[← Intermediate Exercises](../intermediate/README.md) | [Back to EN Index](../../README.md)
