# Lesson 04 — Arrays

## 📚 What is an Array?

An **array** is a fixed-size, ordered collection of elements of the **same type**. Arrays are indexed starting at **0**.

```
Index:  [0]  [1]  [2]  [3]  [4]
Array:   10   20   30   40   50
```

---

## 1. Declaring and Initializing Arrays

### Declaration
```java
int[] numbers;         // preferred Java style
String[] names;
double[] prices;
```

### Initialization — with `new`
```java
int[] numbers = new int[5];  // creates array of 5 ints, all initialized to 0
```

### Initialization — with values
```java
int[] primes = {2, 3, 5, 7, 11};
String[] fruits = {"Apple", "Banana", "Cherry"};
```

### Declaration then initialization
```java
int[] scores;
scores = new int[]{85, 92, 78, 95, 88};
```

---

## 2. Accessing and Modifying Elements

```java
public class ArrayAccess {
    public static void main(String[] args) {
        int[] nums = {10, 20, 30, 40, 50};

        // Access elements
        System.out.println(nums[0]);   // 10 (first element)
        System.out.println(nums[4]);   // 50 (last element)
        System.out.println(nums[nums.length - 1]); // 50 (safer way to get last)

        // Modify elements
        nums[2] = 99;
        System.out.println(nums[2]);   // 99

        // Get array length
        System.out.println(nums.length); // 5
    }
}
```

> ⚠️ Accessing an index that doesn't exist throws `ArrayIndexOutOfBoundsException`:
> ```java
> int[] arr = {1, 2, 3};
> System.out.println(arr[5]); // ❌ Exception!
> ```

---

## 3. Iterating Over Arrays

```java
public class ArrayIteration {
    public static void main(String[] args) {
        int[] numbers = {5, 15, 25, 35, 45};

        // Method 1: for loop (allows index access)
        System.out.println("--- for loop ---");
        for (int i = 0; i < numbers.length; i++) {
            System.out.println("Index " + i + ": " + numbers[i]);
        }

        // Method 2: enhanced for-each (cleaner, no index needed)
        System.out.println("--- for-each ---");
        for (int num : numbers) {
            System.out.println(num);
        }
    }
}
```

---

## 4. Common Array Operations

### Find Sum and Average
```java
public class ArrayStats {
    public static void main(String[] args) {
        int[] grades = {85, 92, 78, 95, 88};

        int sum = 0;
        for (int grade : grades) {
            sum += grade;
        }

        double average = (double) sum / grades.length;
        System.out.println("Sum: " + sum);         // 438
        System.out.println("Average: " + average); // 87.6
    }
}
```

### Find Minimum and Maximum
```java
public class MinMax {
    public static void main(String[] args) {
        int[] data = {34, 78, 12, 56, 99, 23};

        int min = data[0];
        int max = data[0];

        for (int val : data) {
            if (val < min) min = val;
            if (val > max) max = val;
        }

        System.out.println("Min: " + min); // 12
        System.out.println("Max: " + max); // 99
    }
}
```

### Search (Linear Search)
```java
public class LinearSearch {
    public static void main(String[] args) {
        int[] numbers = {10, 25, 37, 42, 55};
        int target = 37;
        int foundIndex = -1;

        for (int i = 0; i < numbers.length; i++) {
            if (numbers[i] == target) {
                foundIndex = i;
                break;
            }
        }

        if (foundIndex != -1) {
            System.out.println("Found " + target + " at index " + foundIndex);
        } else {
            System.out.println(target + " not found.");
        }
    }
}
```

### Sort an Array
```java
import java.util.Arrays;

public class SortArray {
    public static void main(String[] args) {
        int[] numbers = {64, 25, 12, 22, 11};

        // Using Java built-in sort
        Arrays.sort(numbers);

        System.out.println(Arrays.toString(numbers)); // [11, 12, 22, 25, 64]
    }
}
```

---

## 5. The `Arrays` Utility Class

`java.util.Arrays` provides many helpful methods:

```java
import java.util.Arrays;

public class ArraysUtility {
    public static void main(String[] args) {
        int[] a = {5, 3, 1, 4, 2};
        int[] b = {5, 3, 1, 4, 2};

        // Sort
        Arrays.sort(a);
        System.out.println(Arrays.toString(a)); // [1, 2, 3, 4, 5]

        // Binary search (array must be sorted first!)
        int idx = Arrays.binarySearch(a, 3);
        System.out.println("Index of 3: " + idx); // 2

        // Compare two arrays
        System.out.println(Arrays.equals(a, b));  // false (a is sorted, b is not)
        Arrays.sort(b);
        System.out.println(Arrays.equals(a, b));  // true (both sorted now)

        // Fill array with a value
        int[] filled = new int[5];
        Arrays.fill(filled, 7);
        System.out.println(Arrays.toString(filled)); // [7, 7, 7, 7, 7]

        // Copy array
        int[] copy = Arrays.copyOf(a, 3);          // first 3 elements
        System.out.println(Arrays.toString(copy));  // [1, 2, 3]

        int[] rangeCopy = Arrays.copyOfRange(a, 1, 4); // indices 1 to 3
        System.out.println(Arrays.toString(rangeCopy)); // [2, 3, 4]
    }
}
```

---

## 6. Multidimensional Arrays (2D Arrays)

A 2D array is an array of arrays — useful for grids, matrices, tables:

```java
public class TwoDArray {
    public static void main(String[] args) {
        // Declare and initialize
        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };

        // Access element at row 1, column 2
        System.out.println(matrix[1][2]); // 6

        // Iterate over 2D array
        for (int row = 0; row < matrix.length; row++) {
            for (int col = 0; col < matrix[row].length; col++) {
                System.out.printf("%4d", matrix[row][col]);
            }
            System.out.println();
        }

        // Or using for-each
        for (int[] row : matrix) {
            for (int val : row) {
                System.out.printf("%4d", val);
            }
            System.out.println();
        }
    }
}
```

**Output:**
```
   1   2   3
   4   5   6
   7   8   9
```

### Matrix Addition Example
```java
public class MatrixAddition {
    public static void main(String[] args) {
        int[][] a = {{1, 2}, {3, 4}};
        int[][] b = {{5, 6}, {7, 8}};
        int[][] result = new int[2][2];

        for (int i = 0; i < 2; i++) {
            for (int j = 0; j < 2; j++) {
                result[i][j] = a[i][j] + b[i][j];
            }
        }

        for (int[] row : result) {
            System.out.println(java.util.Arrays.toString(row));
        }
        // Output:
        // [6, 8]
        // [10, 12]
    }
}
```

---

## 7. Jagged Arrays

Arrays where rows have different lengths:

```java
public class JaggedArray {
    public static void main(String[] args) {
        int[][] jagged = new int[3][];
        jagged[0] = new int[]{1};
        jagged[1] = new int[]{2, 3};
        jagged[2] = new int[]{4, 5, 6};

        for (int[] row : jagged) {
            System.out.println(java.util.Arrays.toString(row));
        }
        // [1]
        // [2, 3]
        // [4, 5, 6]
    }
}
```

---

## ✅ Summary

| Concept | Description |
|---------|-------------|
| Declaration | `int[] arr;` |
| Initialization | `new int[5]` or `{1, 2, 3}` |
| Access | `arr[index]` (0-based) |
| Length | `arr.length` |
| Sort | `Arrays.sort(arr)` |
| Print | `Arrays.toString(arr)` |
| 2D Array | `int[][] grid = new int[rows][cols]` |

---

## 🏋️ Exercises

1. Create an array of 10 integers and print them in reverse order.
2. Write a program that removes all duplicate values from an array (hint: use a second array or sorting).
3. Write a program that rotates an array to the right by one position (last element moves to first).
4. Create a 3×3 identity matrix (1s on the diagonal, 0s elsewhere) and print it.
5. Write a program that merges two sorted arrays into a single sorted array.

---

[← Previous: Control Flow](03-control-flow.md) | [Next Module: OOP →](../03-oop/README.md)
