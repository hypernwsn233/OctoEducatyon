# Lesson 04 — JVM and Memory Model

## 🖥️ The Java Virtual Machine (JVM)

The **JVM** is the runtime environment that executes Java bytecode. It provides:
- **Platform independence** (WORA — Write Once Run Anywhere)
- **Automatic memory management** (garbage collection)
- **JIT compilation** (Just-In-Time compilation for performance)

---

## 1. JVM Architecture

```
┌─────────────────────────────────────────┐
│              Class Loader               │
│  (loads .class files into JVM memory)   │
├─────────────────────────────────────────┤
│              Runtime Data Areas          │
│  ┌──────────┐  ┌──────┐  ┌──────────┐  │
│  │  Heap    │  │Stack │  │ Method   │  │
│  │ (objects)│  │(each │  │  Area    │  │
│  │          │  │thread│  │ (classes)│  │
│  └──────────┘  └──────┘  └──────────┘  │
│  ┌──────────┐  ┌──────────────────────┐ │
│  │   PC     │  │  Native Method Stack │ │
│  │Register  │  │                      │ │
│  └──────────┘  └──────────────────────┘ │
├─────────────────────────────────────────┤
│       Execution Engine                  │
│  ┌──────────────┐  ┌─────────────────┐  │
│  │  Interpreter │  │   JIT Compiler  │  │
│  └──────────────┘  └─────────────────┘  │
│  ┌──────────────┐                        │
│  │ GC (Garbage  │                        │
│  │  Collector)  │                        │
│  └──────────────┘                        │
└─────────────────────────────────────────┘
```

---

## 2. Memory Areas

### Heap
- Stores **all objects** and arrays
- Shared among all threads
- Managed by the Garbage Collector
- Divided into:
  - **Young Generation** (new objects): Eden + Survivor spaces
  - **Old Generation** (long-lived objects)
  - **Metaspace** (class metadata — Java 8+, replaces PermGen)

### Stack
- One per thread
- Stores **local variables** and **method call frames**
- Automatically allocated/deallocated with each method call/return
- `StackOverflowError` if it grows too large (e.g., infinite recursion)

### Method Area (Metaspace)
- Stores **class definitions**, static fields, method bytecode

---

## 3. Garbage Collection (GC)

Java automatically reclaims memory for objects that are no longer reachable.

### GC Process (Mark and Sweep)
1. **Mark** — traverse all references from GC roots, mark reachable objects
2. **Sweep** — reclaim memory for unmarked (unreachable) objects
3. **Compact** — (optional) move live objects together to reduce fragmentation

### GC Roots
- Local variables in active stack frames
- Static fields
- JNI references

### GC Algorithms

| GC | JVM Flag | Best For |
|----|---------|---------|
| Serial GC | `-XX:+UseSerialGC` | Single-CPU, small apps |
| Parallel GC | `-XX:+UseParallelGC` | Throughput-focused |
| G1 GC | `-XX:+UseG1GC` | Low-latency, large heaps (default Java 9+) |
| ZGC | `-XX:+UseZGC` | Sub-millisecond pauses (Java 15+) |
| Shenandoah | `-XX:+UseShenandoahGC` | Very low latency |

---

## 4. Memory Tuning Flags

```bash
# Set initial heap size
java -Xms512m MyApp

# Set maximum heap size
java -Xmx2g MyApp

# Set both initial and max
java -Xms1g -Xmx1g MyApp  # good for production (prevents resizing)

# Set stack size
java -Xss512k MyApp

# Enable GC logging (Java 9+)
java -Xlog:gc*:file=gc.log MyApp
```

---

## 5. Memory Leaks in Java

Even with GC, memory leaks can occur when references are held unnecessarily:

```java
// ❌ Memory leak: static collection that grows indefinitely
public class UserCache {
    private static List<User> cache = new ArrayList<>();

    public void addUser(User user) {
        cache.add(user); // never removed → memory leak!
    }
}

// ✅ Use WeakReference or clear the collection
import java.lang.ref.WeakReference;

public class UserCache {
    private List<WeakReference<User>> cache = new ArrayList<>();

    public void addUser(User user) {
        cache.add(new WeakReference<>(user));
    }
}
```

Common causes of memory leaks:
- Static collections that grow without bounds
- Unclosed resources (streams, connections)
- Listeners not removed
- Long-lived caches with hard references

---

## 6. JIT Compilation

The JIT compiler converts **frequently executed** bytecode into **native machine code** at runtime for maximum performance.

- Interpretation (slow): JVM interprets bytecode one line at a time
- JIT compilation (fast): Hot paths compiled to native code and cached

```
Bytecode
    ↓ (JVM counts method invocations)
    ↓ (method becomes "hot" after ~10,000 calls)
    ↓ JIT compilation
Native Machine Code (fast execution!)
```

### Helpful JVM Flags for JIT
```bash
-XX:+PrintCompilation         # print methods as they are JIT-compiled
-XX:CompileThreshold=5000     # compile after 5000 invocations (default 10000)
-XX:-TieredCompilation        # disable tiered compilation (for debugging)
```

---

## 7. Profiling and Monitoring

### `jconsole` and `jvisualvm`
```bash
# Start with your application
jconsole
jvisualvm
```

### Java Flight Recorder (JFR) — low overhead profiling
```bash
java -XX:+FlightRecorder -XX:StartFlightRecording=duration=60s,filename=app.jfr MyApp
jfr print --events jdk.GarbageCollection app.jfr
```

### Useful `jvm` commands
```bash
# List running JVM processes
jps -l

# Take heap dump
jmap -dump:format=b,file=heap.hprof <pid>

# Print heap stats
jmap -heap <pid>

# Thread dump
jstack <pid>
```

---

## 8. String Pool

Strings are stored in a special **String Pool** in the heap (Metaspace in Java 7+):

```java
String a = "hello";       // stored in pool
String b = "hello";       // reuses pool entry
String c = new String("hello"); // creates new object outside pool

System.out.println(a == b); // true  (same pool object)
System.out.println(a == c); // false (c is outside pool)

// Intern: add to pool (or retrieve existing)
String d = c.intern();
System.out.println(a == d); // true (d now points to pool entry)
```

---

## ✅ Summary

| Concept | Key Point |
|---------|-----------|
| Heap | All objects; managed by GC |
| Stack | Local vars + call frames; one per thread |
| GC | Automatic memory reclamation |
| JIT | Hot code compiled to native for speed |
| `-Xms` / `-Xmx` | Set initial/max heap size |
| Memory leak | Unwanted references preventing GC |
| String Pool | Shared pool of string literals |

---

## 🏋️ Exercises

1. Create a program that intentionally causes `StackOverflowError` with infinite recursion. Understand the stack trace.
2. Create a program that allocates many objects and uses `System.gc()` to request GC. Observe with print statements.
3. Research and compare `WeakReference`, `SoftReference`, and `PhantomReference` in Java.

---

[← Previous: Design Patterns](03-design-patterns.md) | [Next: Best Practices →](05-best-practices.md)
