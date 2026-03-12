# Lesson 01 — Collections Framework

## 📦 What are Collections?

The **Java Collections Framework (JCF)** is a unified architecture for storing and manipulating groups of objects. It includes:
- **Interfaces**: `Collection`, `List`, `Set`, `Map`, `Queue`
- **Implementations**: `ArrayList`, `LinkedList`, `HashSet`, `TreeSet`, `HashMap`, `TreeMap`, etc.
- **Algorithms**: `Collections.sort()`, `Collections.shuffle()`, etc.

---

## Collection Hierarchy

```
Iterable
  └── Collection
        ├── List (ordered, duplicates allowed)
        │     ├── ArrayList
        │     ├── LinkedList
        │     └── Vector
        ├── Set (no duplicates)
        │     ├── HashSet
        │     ├── LinkedHashSet
        │     └── TreeSet (sorted)
        └── Queue
              ├── PriorityQueue
              └── LinkedList

Map (key-value pairs, separate hierarchy)
  ├── HashMap
  ├── LinkedHashMap
  └── TreeMap (sorted by key)
```

---

## 1. `ArrayList` — Dynamic Array

```java
import java.util.ArrayList;
import java.util.Collections;

public class ArrayListExample {
    public static void main(String[] args) {
        ArrayList<String> fruits = new ArrayList<>();

        // Add elements
        fruits.add("Apple");
        fruits.add("Banana");
        fruits.add("Cherry");
        fruits.add(1, "Avocado"); // insert at index 1

        // Access
        System.out.println(fruits.get(0));  // Apple
        System.out.println(fruits.size());  // 4

        // Update
        fruits.set(2, "Blueberry");

        // Remove
        fruits.remove("Cherry");          // by value
        fruits.remove(0);                 // by index

        // Check
        System.out.println(fruits.contains("Banana")); // true
        System.out.println(fruits.indexOf("Banana"));  // index

        // Iterate
        for (String fruit : fruits) {
            System.out.println(fruit);
        }

        // Sort
        Collections.sort(fruits);

        // Convert to array
        String[] arr = fruits.toArray(new String[0]);
    }
}
```

---

## 2. `LinkedList` — Doubly Linked List

```java
import java.util.LinkedList;

public class LinkedListExample {
    public static void main(String[] args) {
        LinkedList<Integer> list = new LinkedList<>();

        list.add(10);
        list.add(20);
        list.add(30);

        // Deque operations
        list.addFirst(5);   // [5, 10, 20, 30]
        list.addLast(40);   // [5, 10, 20, 30, 40]

        System.out.println(list.getFirst()); // 5
        System.out.println(list.getLast());  // 40

        list.removeFirst(); // [10, 20, 30, 40]
        list.removeLast();  // [10, 20, 30]

        // Use as a stack
        list.push(100);     // adds to front
        int top = list.pop(); // removes from front
    }
}
```

---

## 3. `HashSet` — Unique Elements (Unordered)

```java
import java.util.HashSet;

public class HashSetExample {
    public static void main(String[] args) {
        HashSet<String> set = new HashSet<>();

        set.add("Apple");
        set.add("Banana");
        set.add("Apple");  // duplicate — ignored!
        set.add("Cherry");

        System.out.println(set.size());              // 3
        System.out.println(set.contains("Banana"));  // true

        // No guaranteed order in output
        for (String s : set) {
            System.out.println(s);
        }

        // Set operations
        HashSet<Integer> a = new HashSet<>(java.util.Arrays.asList(1, 2, 3, 4));
        HashSet<Integer> b = new HashSet<>(java.util.Arrays.asList(3, 4, 5, 6));

        // Union
        HashSet<Integer> union = new HashSet<>(a);
        union.addAll(b);
        System.out.println("Union: " + union); // [1, 2, 3, 4, 5, 6]

        // Intersection
        HashSet<Integer> intersection = new HashSet<>(a);
        intersection.retainAll(b);
        System.out.println("Intersection: " + intersection); // [3, 4]
    }
}
```

---

## 4. `TreeSet` — Sorted Set

```java
import java.util.TreeSet;

public class TreeSetExample {
    public static void main(String[] args) {
        TreeSet<Integer> sorted = new TreeSet<>();
        sorted.add(50);
        sorted.add(20);
        sorted.add(80);
        sorted.add(10);
        sorted.add(30);

        System.out.println(sorted);           // [10, 20, 30, 50, 80] — always sorted!
        System.out.println(sorted.first());   // 10
        System.out.println(sorted.last());    // 80
        System.out.println(sorted.headSet(40)); // [10, 20, 30] (below 40)
        System.out.println(sorted.tailSet(40)); // [50, 80] (40 and above)
    }
}
```

---

## 5. `HashMap` — Key-Value Pairs

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapExample {
    public static void main(String[] args) {
        HashMap<String, Integer> scores = new HashMap<>();

        // Add entries
        scores.put("Alice", 95);
        scores.put("Bob", 87);
        scores.put("Carol", 92);
        scores.put("Alice", 98);  // overwrites existing

        // Access
        System.out.println(scores.get("Bob"));                // 87
        System.out.println(scores.getOrDefault("Dave", 0));   // 0 (key not found)
        System.out.println(scores.containsKey("Carol"));      // true
        System.out.println(scores.containsValue(87));         // true
        System.out.println(scores.size());                    // 3

        // Iterate
        for (Map.Entry<String, Integer> entry : scores.entrySet()) {
            System.out.println(entry.getKey() + ": " + entry.getValue());
        }

        // Keys and values separately
        System.out.println(scores.keySet());   // [Alice, Bob, Carol]
        System.out.println(scores.values());   // [98, 87, 92]

        // Remove
        scores.remove("Bob");

        // Compute if absent (add only if key doesn't exist)
        scores.putIfAbsent("Dave", 75);

        // Merge
        scores.merge("Alice", 5, Integer::sum); // Alice += 5 = 103
    }
}
```

---

## 6. `TreeMap` — Sorted Map

```java
import java.util.TreeMap;

public class TreeMapExample {
    public static void main(String[] args) {
        TreeMap<String, Integer> map = new TreeMap<>();
        map.put("banana", 3);
        map.put("apple", 1);
        map.put("cherry", 5);
        map.put("date", 2);

        // Automatically sorted by key alphabetically
        System.out.println(map); // {apple=1, banana=3, cherry=5, date=2}
        System.out.println(map.firstKey()); // apple
        System.out.println(map.lastKey());  // date
    }
}
```

---

## 7. `PriorityQueue` — Min-Heap

```java
import java.util.PriorityQueue;

public class PriorityQueueExample {
    public static void main(String[] args) {
        // Min-heap: smallest element is always at the front
        PriorityQueue<Integer> pq = new PriorityQueue<>();
        pq.offer(30);
        pq.offer(10);
        pq.offer(50);
        pq.offer(20);

        while (!pq.isEmpty()) {
            System.out.print(pq.poll() + " "); // 10 20 30 50 (ascending)
        }
    }
}
```

---

## 8. The `Collections` Utility Class

```java
import java.util.*;

public class CollectionsUtils {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>(Arrays.asList(5, 2, 8, 1, 9, 3));

        Collections.sort(list);                    // [1, 2, 3, 5, 8, 9]
        Collections.sort(list, Collections.reverseOrder()); // [9, 8, 5, 3, 2, 1]
        Collections.shuffle(list);                 // random order
        System.out.println(Collections.min(list)); // smallest element
        System.out.println(Collections.max(list)); // largest element
        Collections.reverse(list);                 // reverse the list
        Collections.frequency(list, 5);            // count occurrences of 5

        // Unmodifiable list
        List<String> fixed = Collections.unmodifiableList(Arrays.asList("a", "b", "c"));
        // fixed.add("d"); ← throws UnsupportedOperationException

        // Synchronized list (thread-safe)
        List<String> synced = Collections.synchronizedList(new ArrayList<>());
    }
}
```

---

## ✅ When to Use Which Collection

| Need | Use |
|------|-----|
| Ordered list, random access | `ArrayList` |
| Ordered list, frequent insert/delete at ends | `LinkedList` |
| No duplicates, fast lookup | `HashSet` |
| No duplicates, sorted | `TreeSet` |
| Key-value pairs, fast lookup | `HashMap` |
| Key-value pairs, sorted by key | `TreeMap` |
| Priority processing | `PriorityQueue` |

---

## 🏋️ Exercises

1. Use `ArrayList` to implement a simple to-do list (add, remove, mark complete).
2. Use `HashMap` to count word frequencies in a sentence.
3. Use `HashSet` to find all unique characters in a string.
4. Use `PriorityQueue` to implement a task scheduler that processes highest-priority tasks first.

---

[← Module Overview](README.md) | [Next: Exception Handling →](02-exceptions.md)
