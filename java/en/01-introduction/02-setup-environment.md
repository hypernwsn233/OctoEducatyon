# Lesson 02 — Setting Up the Environment

## 🛠️ What You Need

To write and run Java programs, you need:

1. **JDK** (Java Development Kit) — includes the compiler and JVM
2. **A text editor or IDE** — where you write your code

---

## Step 1: Install the JDK

### Option A — Download from Oracle (official)
1. Go to: https://www.oracle.com/java/technologies/downloads/
2. Download the **LTS (Long-Term Support)** version (Java 21 is the current LTS).
3. Run the installer and follow the instructions.

### Option B — Install via Package Manager

**macOS (Homebrew):**
```bash
brew install openjdk@21
```

**Ubuntu / Debian:**
```bash
sudo apt update
sudo apt install openjdk-21-jdk
```

**Windows (Chocolatey):**
```powershell
choco install openjdk21
```

### Option C — Use OpenJDK (free, open-source alternative)
Download from: https://adoptium.net/ (Eclipse Temurin builds)

---

## Step 2: Verify Installation

Open a terminal (Command Prompt / PowerShell on Windows) and run:

```bash
java -version
```

Expected output (version may vary):
```
openjdk version "21.0.2" 2024-01-16
OpenJDK Runtime Environment (build 21.0.2+13)
OpenJDK 64-Bit Server VM (build 21.0.2+13, mixed mode, sharing)
```

Also verify the compiler:
```bash
javac -version
```

Expected output:
```
javac 21.0.2
```

> ⚠️ If these commands fail, you may need to add Java to your PATH environment variable.

---

## Step 3: Set JAVA_HOME (Optional but Recommended)

**Windows:**
1. Search "Environment Variables" in the Start menu.
2. Under "System Variables", click **New**.
3. Variable name: `JAVA_HOME`
4. Variable value: path to your JDK, e.g., `C:\Program Files\Java\jdk-21`
5. Find the `Path` variable → Edit → Add `%JAVA_HOME%\bin`

**macOS / Linux:**
Add to `~/.bashrc` or `~/.zshrc`:
```bash
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```
Then run `source ~/.bashrc` (or `~/.zshrc`).

---

## Step 4: Choose an IDE

An **Integrated Development Environment (IDE)** makes coding much easier with features like autocomplete, debugging, and project management.

### 🏆 Recommended IDEs

| IDE | Description | Best For |
|-----|------------|---------|
| **IntelliJ IDEA Community** | Most popular Java IDE, free | All levels |
| **Eclipse** | Long-standing, feature-rich, free | Enterprise |
| **VS Code** | Lightweight, free, needs extensions | Quick projects |
| **NetBeans** | Official Apache IDE for Java, free | Beginners |

### Installing IntelliJ IDEA (Recommended)
1. Go to: https://www.jetbrains.com/idea/download/
2. Download the **Community Edition** (free).
3. Install and open it.
4. Go to **File → Project Structure → SDKs** and add your JDK.

### Installing the Java Extension Pack in VS Code
1. Install VS Code: https://code.visualstudio.com/
2. Open VS Code.
3. Press `Ctrl+Shift+X` to open Extensions.
4. Search for **"Extension Pack for Java"** by Microsoft.
5. Install it.

---

## Step 5: Create Your First Project

### In IntelliJ IDEA:
1. Click **New Project**
2. Select **Java**
3. Choose your JDK from the SDK dropdown
4. Click **Next → Finish**
5. Right-click `src` → **New → Java Class** → name it `Main`

### From the Command Line:
```bash
# Create a directory for your project
mkdir HelloJava
cd HelloJava

# Create a Java file
nano Main.java   # or use any text editor
```

---

## ✅ Summary

| Step | Task |
|------|------|
| 1 | Download and install JDK 21 |
| 2 | Verify with `java -version` and `javac -version` |
| 3 | Set JAVA_HOME (optional) |
| 4 | Install an IDE (IntelliJ IDEA recommended) |

---

[← Previous: What is Java?](01-what-is-java.md) | [Next: Your First Java Program →](03-first-program.md)
