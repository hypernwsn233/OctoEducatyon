# Lesson 01 — Multithreading and Concurrency

## ⚡ What is Multithreading?

**Multithreading** allows a program to execute multiple threads **simultaneously**, improving performance, responsiveness, and resource utilization.

- A **process** is an independent program (e.g., your Java app).
- A **thread** is a lightweight unit of execution within a process.
- Java supports multithreading natively via `java.lang.Thread` and `java.util.concurrent`.

---

## 1. Creating Threads

### Method 1: Extending `Thread`
```java
public class MyThread extends Thread {
    private String name;

    public MyThread(String name) {
        this.name = name;
    }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(name + " - iteration " + i);
            try {
                Thread.sleep(100); // pause for 100ms
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
    }
}

public class Main {
    public static void main(String[] args) {
        MyThread t1 = new MyThread("Thread-A");
        MyThread t2 = new MyThread("Thread-B");

        t1.start(); // start() creates a new thread and calls run()
        t2.start(); // t1 and t2 run concurrently!
    }
}
```

### Method 2: Implementing `Runnable` (Preferred)
```java
public class Task implements Runnable {
    private String taskName;

    public Task(String taskName) {
        this.taskName = taskName;
    }

    @Override
    public void run() {
        System.out.println(taskName + " running on " + Thread.currentThread().getName());
    }
}

public class Main {
    public static void main(String[] args) {
        Thread t1 = new Thread(new Task("Database Backup"));
        Thread t2 = new Thread(new Task("Email Sender"));

        t1.start();
        t2.start();

        // Or using lambda (since Runnable is a functional interface)
        Thread t3 = new Thread(() -> System.out.println("Lambda thread!"));
        t3.start();
    }
}
```

---

## 2. Thread Lifecycle

```
NEW → RUNNABLE → RUNNING → (BLOCKED/WAITING/TIMED_WAITING) → TERMINATED
```

| State | Description |
|-------|-------------|
| `NEW` | Thread created, not started yet |
| `RUNNABLE` | Ready to run or running |
| `BLOCKED` | Waiting to acquire a lock |
| `WAITING` | Waiting indefinitely (e.g., `wait()`) |
| `TIMED_WAITING` | Waiting for a time period (`sleep()`, `join(timeout)`) |
| `TERMINATED` | Execution finished |

---

## 3. Synchronization

When multiple threads share data, **race conditions** can occur. Use `synchronized` to prevent this:

```java
public class Counter {
    private int count = 0;

    // Synchronized method: only one thread can execute this at a time
    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Counter counter = new Counter();

        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 1000; i++) counter.increment();
        });
        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 1000; i++) counter.increment();
        });

        t1.start();
        t2.start();
        t1.join(); // wait for t1 to finish
        t2.join(); // wait for t2 to finish

        System.out.println("Final count: " + counter.getCount()); // 2000 (always!)
    }
}
```

### Synchronized Block (finer-grained control)
```java
public void addItem(String item) {
    synchronized (this) { // lock on this object
        items.add(item);
    }
}
```

---

## 4. `volatile` Keyword

Ensures a variable's value is always read from and written to **main memory** (not thread-local cache):

```java
public class FlagExample {
    private volatile boolean running = true;

    public void stop() {
        running = false; // visible to other threads immediately
    }

    public void run() {
        while (running) {
            // do work
        }
        System.out.println("Stopped.");
    }
}
```

---

## 5. `ExecutorService` (Modern Way)

Managing threads manually is error-prone. The **Executor framework** is the modern approach:

```java
import java.util.concurrent.*;

public class ExecutorExample {
    public static void main(String[] args) throws Exception {
        // Fixed thread pool with 4 threads
        ExecutorService executor = Executors.newFixedThreadPool(4);

        // Submit tasks
        for (int i = 1; i <= 10; i++) {
            final int taskId = i;
            executor.submit(() -> {
                System.out.println("Task " + taskId + " running on " +
                    Thread.currentThread().getName());
                Thread.sleep(200);
                return null;
            });
        }

        executor.shutdown();                        // no new tasks
        executor.awaitTermination(5, TimeUnit.SECONDS); // wait for completion
        System.out.println("All tasks done.");
    }
}
```

### Types of Executors

```java
// Fixed pool — N threads
ExecutorService fixed = Executors.newFixedThreadPool(4);

// Single thread — tasks execute sequentially
ExecutorService single = Executors.newSingleThreadExecutor();

// Cached pool — creates new threads as needed, reuses idle ones
ExecutorService cached = Executors.newCachedThreadPool();

// Scheduled — for delayed or periodic tasks
ScheduledExecutorService scheduled = Executors.newScheduledThreadPool(2);
scheduled.scheduleAtFixedRate(() -> System.out.println("Heartbeat"), 0, 1, TimeUnit.SECONDS);
```

---

## 6. `Future` and `Callable`

`Callable` is like `Runnable` but can **return a result** and **throw exceptions**:

```java
import java.util.concurrent.*;

public class FutureExample {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(2);

        // Submit a Callable that returns a value
        Future<Integer> future = executor.submit(() -> {
            Thread.sleep(1000); // simulate long computation
            return 42;
        });

        System.out.println("Waiting for result...");
        int result = future.get(); // blocks until the result is ready
        System.out.println("Result: " + result); // 42

        // With timeout
        Future<String> futureStr = executor.submit(() -> {
            Thread.sleep(500);
            return "Done!";
        });
        String str = futureStr.get(2, TimeUnit.SECONDS); // throws TimeoutException if too slow
        System.out.println(str);

        executor.shutdown();
    }
}
```

---

## 7. `AtomicInteger` — Lock-Free Thread Safety

```java
import java.util.concurrent.atomic.*;

public class AtomicExample {
    private AtomicInteger counter = new AtomicInteger(0);

    public void increment() {
        counter.incrementAndGet(); // atomic operation, no synchronization needed
    }

    public int getCount() {
        return counter.get();
    }
}
```

---

## 8. `CompletableFuture` (Java 8+)

Async programming with callbacks:

```java
import java.util.concurrent.*;

public class CompletableFutureExample {
    public static void main(String[] args) throws Exception {
        CompletableFuture<String> future = CompletableFuture
            .supplyAsync(() -> {
                // Async computation
                return "Hello";
            })
            .thenApply(s -> s + " World")
            .thenApply(String::toUpperCase);

        System.out.println(future.get()); // HELLO WORLD

        // Chain multiple async operations
        CompletableFuture.supplyAsync(() -> fetchUserFromDB(1))
            .thenApply(user -> fetchOrdersForUser(user))
            .thenAccept(orders -> System.out.println("Orders: " + orders))
            .exceptionally(ex -> {
                System.out.println("Error: " + ex.getMessage());
                return null;
            });
    }

    static String fetchUserFromDB(int id) { return "User#" + id; }
    static String fetchOrdersForUser(String user) { return "Orders for " + user; }
}
```

---

## ✅ Summary

| Concept | Use Case |
|---------|----------|
| `Thread` / `Runnable` | Basic thread creation |
| `synchronized` | Protect shared data |
| `volatile` | Visibility of single variable across threads |
| `ExecutorService` | Manage a pool of threads |
| `Future` / `Callable` | Get results from async tasks |
| `AtomicInteger` | Lock-free counters |
| `CompletableFuture` | Async pipelines with callbacks |

---

## 🏋️ Exercises

1. Write a program that uses two threads to count from 1 to 10, alternating between threads.
2. Create a thread-safe `BankAccount` that supports concurrent deposit and withdrawal.
3. Use `ExecutorService` to download 5 URLs concurrently (simulate with `Thread.sleep`).
4. Implement a Producer-Consumer pattern using `BlockingQueue`.

---

[← Module Overview](README.md) | [Next: Lambda and Streams →](02-lambda-and-streams.md)
