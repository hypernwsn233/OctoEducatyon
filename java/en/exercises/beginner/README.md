# Beginner Exercises

Master the Java fundamentals through these hands-on challenges.

---

## Exercise 1 — Temperature Converter

Write a program that converts temperature between Celsius, Fahrenheit, and Kelvin.

**Requirements:**
- Accept a temperature value and the source unit as input.
- Output the temperature in all three units.

**Formulas:**
- `F = (C × 9/5) + 32`
- `K = C + 273.15`

**Expected output:**
```
Enter temperature: 100
Enter unit (C/F/K): C
100.0°C = 212.0°F = 373.15K
```

<details>
<summary>💡 Hint</summary>
Convert everything to Celsius first, then to the other units.
</details>

---

## Exercise 2 — FizzBuzz Enhanced

Write FizzBuzz from 1 to 100, but with a twist:
- Multiples of 3 → "Fizz"
- Multiples of 5 → "Buzz"
- Multiples of 7 → "Jazz"
- Combinations (e.g., 15 → "FizzBuzz", 21 → "FizzJazz", 105 → "FizzBuzzJazz")

---

## Exercise 3 — Number Guessing Game

Write a number guessing game:
1. Generate a random number between 1 and 100.
2. Prompt the user to guess.
3. Tell them "Higher" or "Lower" after each guess.
4. Count attempts and show the count when they win.

```java
// Hint: generate random number
int secret = (int)(Math.random() * 100) + 1;
```

---

## Exercise 4 — Student Grades

Write a program that:
1. Stores names and grades for 5 students.
2. Calculates the class average.
3. Prints the highest and lowest grades.
4. Prints each student with their letter grade (A/B/C/D/F).

---

## Exercise 5 — Prime Numbers

Write a method `isPrime(int n)` that returns `true` if `n` is prime.
Use it to print all prime numbers from 2 to 50.

Expected output: `2 3 5 7 11 13 17 19 23 29 31 37 41 43 47`

---

## Exercise 6 — Pattern Printing

Print the following patterns using loops:

**Pattern 1 (n=5):**
```
*
**
***
****
*****
```

**Pattern 2 (n=5):**
```
    *
   ***
  *****
 *******
*********
```

**Pattern 3 (n=5):**
```
*****
****
***
**
*
```

---

## Exercise 7 — Simple Calculator Class

Create a `Calculator` class with:
- Methods: `add(double a, double b)`, `subtract`, `multiply`, `divide`
- `divide` should throw `ArithmeticException` if divisor is 0.
- A `history` list that stores the last 5 results.
- A `getHistory()` method.

---

## Exercise 8 — Array Statistics

Given an array of integers `{23, 45, 12, 67, 89, 34, 56, 78, 90, 11}`:
1. Find the sum.
2. Find the average.
3. Find the min and max.
4. Sort the array and print it.
5. Count how many numbers are above average.

---

## Exercise 9 — String Reversal and Palindrome

Write a class `StringUtils` with:
1. `reverse(String s)` — returns the reversed string.
2. `isPalindrome(String s)` — returns `true` if the string reads the same forward and backward (ignore case and spaces).
3. `countVowels(String s)` — counts the number of vowels.

**Test:**
- `"racecar"` → palindrome
- `"A man a plan a canal Panama"` → palindrome
- `"hello"` → not a palindrome

---

## Exercise 10 — Bank Account

Create a `BankAccount` class with:
- `owner` (final), `accountNumber` (final), `balance` (private)
- `deposit(double amount)` — validates amount > 0
- `withdraw(double amount)` — validates sufficient funds
- `transfer(BankAccount target, double amount)` — transfers funds between accounts
- `toString()` — prints account info

Write a main method that creates two accounts and performs several transactions.

---

[← Exercises Overview](../README.md) | [Intermediate Exercises →](../intermediate/README.md)
