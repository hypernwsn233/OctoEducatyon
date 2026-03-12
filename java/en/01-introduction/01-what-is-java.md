# Lesson 01 — What is Java?

## 🌐 Overview

Java is a **high-level, class-based, object-oriented programming language** designed to have as few implementation dependencies as possible. It was created by **James Gosling** at Sun Microsystems and first released in **1995**.

Java follows the principle of **"Write Once, Run Anywhere" (WORA)** — meaning compiled Java code (bytecode) can run on any device with a Java Virtual Machine (JVM) installed, regardless of the underlying operating system.

---

## 📜 Brief History

| Year | Event |
|------|-------|
| 1991 | Project "Oak" started at Sun Microsystems |
| 1995 | Java 1.0 officially released |
| 2006 | Java open-sourced under GPL |
| 2010 | Oracle acquires Sun Microsystems |
| 2014 | Java 8 released (major update: Lambda, Streams) |
| 2018+ | Java moves to 6-month release cycle |
| 2021 | Java 17 (Long-Term Support) |
| 2023 | Java 21 (Long-Term Support) |

---

## ✨ Key Features of Java

### 1. Platform Independent
Java code is compiled into **bytecode** that runs on the JVM. The JVM is available for Windows, macOS, Linux, and more.

```
Source Code (.java)
        ↓  javac (compiler)
   Bytecode (.class)
        ↓  JVM
   Runs Anywhere!
```

### 2. Object-Oriented
Everything in Java revolves around **objects** and **classes**. The four pillars of OOP are all supported:
- Encapsulation
- Inheritance
- Polymorphism
- Abstraction

### 3. Strongly Typed
Java enforces strict type checking at compile time, which helps catch errors early.

```java
int age = 25;       // correct
int age = "hello";  // compile error!
```

### 4. Automatic Memory Management
Java uses a **Garbage Collector (GC)** that automatically reclaims memory no longer in use, preventing memory leaks.

### 5. Multithreaded
Java has built-in support for running multiple threads simultaneously, enabling concurrent programs.

### 6. Secure
Java has a robust security model including a bytecode verifier, security manager, and sandboxed execution.

### 7. Rich Standard Library
Java comes with a huge standard library (Java API) covering:
- Data structures (List, Map, Set, …)
- Networking
- File I/O
- Cryptography
- GUI frameworks
- …and much more

---

## 🏢 Where is Java Used?

Java is one of the most popular languages in the world. It is used in:

| Domain | Examples |
|--------|---------|
| **Enterprise Applications** | Banking systems, ERP, CRM |
| **Android Development** | Android apps (historically primary language) |
| **Web Back-End** | Spring Boot, Jakarta EE |
| **Big Data** | Apache Hadoop, Apache Spark |
| **Scientific Computing** | Research tools |
| **Embedded Systems** | Smart cards, set-top boxes |

---

## ☕ Java vs Other Languages

| Feature | Java | Python | C++ |
|---------|------|--------|-----|
| Type System | Static | Dynamic | Static |
| Memory Management | Automatic (GC) | Automatic (GC) | Manual |
| Platform | JVM | Interpreter | Native |
| Performance | High | Moderate | Very High |
| Learning Curve | Moderate | Easy | Hard |
| Use Case | Enterprise, Android | Data Science, Scripts | Systems, Games |

---

## 🔑 Key Terms

| Term | Meaning |
|------|---------|
| **JDK** | Java Development Kit — tools for writing and compiling Java |
| **JRE** | Java Runtime Environment — tools for running Java programs |
| **JVM** | Java Virtual Machine — the engine that executes bytecode |
| **Bytecode** | Intermediate compiled form of Java code |
| **Classpath** | Location where Java looks for class files |

---

## ✅ Summary

- Java was created in 1995 and is maintained by Oracle.
- It is **platform-independent** via the JVM.
- It is **object-oriented**, **strongly typed**, and **garbage-collected**.
- Java is widely used in enterprise, mobile (Android), and web development.

---

[← Module Overview](README.md) | [Next: Setting Up the Environment →](02-setup-environment.md)
