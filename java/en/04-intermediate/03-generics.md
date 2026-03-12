# Lesson 03 — Generics

## 🧩 What are Generics?

**Generics** allow you to write classes, interfaces, and methods that work with **any type**, while providing compile-time type safety. They eliminate the need for casting and help catch type errors at compile time.

---

## 1. Why Generics?

**Without generics (old way, Java < 5):**
```java
ArrayList list = new ArrayList();
list.add("Hello");
list.add(42);

// Need to cast — and can get ClassCastException at runtime!
String s = (String) list.get(1); // ❌ Runtime error: Integer cannot be cast to String
```

**With generics:**
```java
ArrayList<String> list = new ArrayList<>();
list.add("Hello");
// list.add(42);  // ❌ Compile error — caught early!

String s = list.get(0); // No cast needed, type-safe!
```

---

## 2. Generic Classes

```java
// T is a type parameter — can be any type
public class Box<T> {
    private T content;

    public Box(T content) {
        this.content = content;
    }

    public T getContent() {
        return content;
    }

    public void setContent(T content) {
        this.content = content;
    }

    @Override
    public String toString() {
        return "Box[" + content + "]";
    }
}

public class Main {
    public static void main(String[] args) {
        Box<String> stringBox = new Box<>("Hello");
        Box<Integer> intBox = new Box<>(42);
        Box<Double> doubleBox = new Box<>(3.14);

        System.out.println(stringBox.getContent()); // Hello
        System.out.println(intBox.getContent());    // 42
        System.out.println(doubleBox);              // Box[3.14]

        // Type inference with diamond operator <>
        Box<String> anotherBox = new Box<>("Java"); // no need to repeat String
    }
}
```

---

## 3. Generic Methods

```java
public class GenericMethods {
    // Generic method — T is inferred from arguments
    public static <T> void printArray(T[] array) {
        for (T element : array) {
            System.out.print(element + " ");
        }
        System.out.println();
    }

    public static <T extends Comparable<T>> T findMax(T[] array) {
        T max = array[0];
        for (T item : array) {
            if (item.compareTo(max) > 0) {
                max = item;
            }
        }
        return max;
    }

    public static void main(String[] args) {
        Integer[] nums = {3, 1, 4, 1, 5, 9, 2, 6};
        String[] words = {"banana", "apple", "cherry"};
        Double[] doubles = {1.1, 3.3, 2.2};

        printArray(nums);    // 3 1 4 1 5 9 2 6
        printArray(words);   // banana apple cherry

        System.out.println(findMax(nums));    // 9
        System.out.println(findMax(words));   // cherry
        System.out.println(findMax(doubles)); // 3.3
    }
}
```

---

## 4. Multiple Type Parameters

```java
public class Pair<K, V> {
    private K key;
    private V value;

    public Pair(K key, V value) {
        this.key = key;
        this.value = value;
    }

    public K getKey() { return key; }
    public V getValue() { return value; }

    @Override
    public String toString() {
        return "(" + key + ", " + value + ")";
    }
}

public class Main {
    public static void main(String[] args) {
        Pair<String, Integer> nameAge = new Pair<>("Alice", 30);
        Pair<Integer, String> idName = new Pair<>(101, "Product A");
        Pair<String, Double> priceItem = new Pair<>("Coffee", 4.99);

        System.out.println(nameAge);   // (Alice, 30)
        System.out.println(idName);    // (101, Product A)
        System.out.println(priceItem); // (Coffee, 4.99)
    }
}
```

---

## 5. Bounded Type Parameters

Restrict what types can be used:

### Upper Bound (`extends`)
```java
// T must be Number or a subclass of Number
public class Statistics<T extends Number> {
    private T[] data;

    public Statistics(T[] data) {
        this.data = data;
    }

    public double sum() {
        double total = 0;
        for (T item : data) {
            total += item.doubleValue(); // available because T extends Number
        }
        return total;
    }

    public double average() {
        return sum() / data.length;
    }
}

// Usage:
Statistics<Integer> intStats = new Statistics<>(new Integer[]{1, 2, 3, 4, 5});
Statistics<Double> dblStats = new Statistics<>(new Double[]{1.1, 2.2, 3.3});
// Statistics<String> strStats = new Statistics<>(...); // ❌ String doesn't extend Number
```

---

## 6. Wildcards

Wildcards (`?`) are used when the type is unknown or when you need flexibility:

### Unbounded Wildcard `<?>`
```java
public static void printList(List<?> list) {
    for (Object item : list) {
        System.out.print(item + " ");
    }
    System.out.println();
}

// Works with any type of list:
printList(new ArrayList<>(Arrays.asList(1, 2, 3)));       // integers
printList(new ArrayList<>(Arrays.asList("a", "b", "c"))); // strings
```

### Upper Bounded Wildcard `<? extends T>` — read-only
```java
// Accepts List<Integer>, List<Double>, List<Number>, etc.
public static double sumList(List<? extends Number> list) {
    double sum = 0;
    for (Number n : list) {
        sum += n.doubleValue();
    }
    return sum;
}
```

### Lower Bounded Wildcard `<? super T>` — write-safe
```java
// Accepts List<Integer>, List<Number>, List<Object>
public static void addNumbers(List<? super Integer> list) {
    for (int i = 1; i <= 5; i++) {
        list.add(i);
    }
}
```

---

## 7. Generic Interfaces

```java
public interface Repository<T, ID> {
    T findById(ID id);
    void save(T entity);
    void delete(ID id);
    List<T> findAll();
}

public class UserRepository implements Repository<User, Integer> {
    private Map<Integer, User> storage = new HashMap<>();

    @Override
    public User findById(Integer id) { return storage.get(id); }

    @Override
    public void save(User user) { storage.put(user.getId(), user); }

    @Override
    public void delete(Integer id) { storage.remove(id); }

    @Override
    public List<User> findAll() { return new ArrayList<>(storage.values()); }
}
```

---

## 8. Type Erasure

At runtime, generic type information is **erased** (replaced with `Object` or the bound). This is for backward compatibility:

```java
Box<String> stringBox = new Box<>("Hello");
Box<Integer> intBox = new Box<>(42);

// At runtime, both are just Box (type info is gone!)
System.out.println(stringBox.getClass() == intBox.getClass()); // true

// You CANNOT do:
// if (list instanceof List<String>) { }  // ❌ Compile error
// T t = new T();                         // ❌ Cannot create generic instances
// T[] array = new T[10];                 // ❌ Cannot create generic arrays
```

---

## ✅ Summary

| Concept | Syntax | Purpose |
|---------|--------|---------|
| Generic class | `class Box<T>` | Type-safe class |
| Generic method | `<T> void method(T t)` | Type-safe method |
| Bounded type | `<T extends Number>` | Restrict allowed types |
| Wildcard | `List<?>` | Unknown type |
| Upper bounded wildcard | `List<? extends Number>` | Read elements safely |
| Lower bounded wildcard | `List<? super Integer>` | Write elements safely |

---

## 🏋️ Exercises

1. Create a generic `Stack<T>` class with `push()`, `pop()`, `peek()`, and `isEmpty()` methods.
2. Write a generic method `swap(T[] arr, int i, int j)` that swaps two elements.
3. Create a generic `Pair<A, B>` class and a method that swaps the key and value.
4. Write a generic `filter` method that takes a `List<T>` and a `Predicate<T>`, and returns a new list with only matching elements.

---

[← Previous: Exception Handling](02-exceptions.md) | [Next: File I/O →](04-file-io.md)
