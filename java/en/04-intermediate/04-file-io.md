# Lesson 04 — File I/O

## 📂 File Input and Output

Java provides multiple APIs for working with files. The modern approach uses **NIO.2** (`java.nio.file`), introduced in Java 7.

---

## 1. File Paths with `Path` and `Paths`

```java
import java.nio.file.Path;
import java.nio.file.Paths;

public class PathExamples {
    public static void main(String[] args) {
        // Create paths
        Path absolute = Paths.get("/home/user/documents/report.txt");
        Path relative = Paths.get("data", "input.csv");
        Path combined = Paths.get("C:", "Users", "Alice", "file.txt");

        System.out.println(absolute.getFileName()); // report.txt
        System.out.println(absolute.getParent());   // /home/user/documents
        System.out.println(relative.toAbsolutePath()); // full path

        // Java 11+ shorthand
        Path modern = Path.of("config", "settings.json");
    }
}
```

---

## 2. Checking if a File Exists (`Files`)

```java
import java.nio.file.Files;
import java.nio.file.Path;

public class FileChecks {
    public static void main(String[] args) throws Exception {
        Path path = Path.of("myfile.txt");

        System.out.println(Files.exists(path));       // true/false
        System.out.println(Files.isDirectory(path));  // is it a folder?
        System.out.println(Files.isReadable(path));   // can we read?
        System.out.println(Files.isWritable(path));   // can we write?
        System.out.println(Files.size(path));         // file size in bytes
    }
}
```

---

## 3. Writing to a File

### Write a String (all at once)
```java
import java.nio.file.*;
import java.nio.charset.StandardCharsets;

public class WriteFile {
    public static void main(String[] args) throws Exception {
        Path path = Path.of("output.txt");

        // Write (creates or overwrites)
        Files.writeString(path, "Hello, File!\n", StandardCharsets.UTF_8);

        // Append to existing file
        Files.writeString(path, "Second line.\n",
            StandardCharsets.UTF_8,
            StandardOpenOption.APPEND);

        System.out.println("Written!");
    }
}
```

### Write Multiple Lines
```java
import java.nio.file.*;
import java.util.List;

public class WriteLines {
    public static void main(String[] args) throws Exception {
        List<String> lines = List.of("Line 1", "Line 2", "Line 3", "Line 4");

        Files.write(Path.of("lines.txt"), lines, StandardCharsets.UTF_8);
        System.out.println("File written with " + lines.size() + " lines.");
    }
}
```

### Buffered Writer (for large files / streaming)
```java
import java.io.*;
import java.nio.file.*;

public class BufferedWriterExample {
    public static void main(String[] args) throws Exception {
        try (BufferedWriter writer = Files.newBufferedWriter(Path.of("large.txt"))) {
            for (int i = 1; i <= 10000; i++) {
                writer.write("Record " + i);
                writer.newLine();
            }
        }
        System.out.println("Done writing 10,000 lines.");
    }
}
```

---

## 4. Reading from a File

### Read All Content (small files)
```java
import java.nio.file.*;
import java.nio.charset.StandardCharsets;

public class ReadFile {
    public static void main(String[] args) throws Exception {
        // Read entire file as string
        String content = Files.readString(Path.of("output.txt"), StandardCharsets.UTF_8);
        System.out.println(content);

        // Read all lines into a list
        List<String> lines = Files.readAllLines(Path.of("output.txt"), StandardCharsets.UTF_8);
        for (String line : lines) {
            System.out.println(line);
        }
        System.out.println("Total lines: " + lines.size());
    }
}
```

### Buffered Reader (large files)
```java
import java.io.*;
import java.nio.file.*;

public class BufferedReaderExample {
    public static void main(String[] args) throws Exception {
        try (BufferedReader reader = Files.newBufferedReader(Path.of("large.txt"))) {
            String line;
            int count = 0;
            while ((line = reader.readLine()) != null) {
                // Process each line
                count++;
            }
            System.out.println("Read " + count + " lines.");
        }
    }
}
```

### Stream Lines (Java 8+, lazy evaluation)
```java
import java.nio.file.*;
import java.util.stream.*;

public class StreamLines {
    public static void main(String[] args) throws Exception {
        try (Stream<String> lines = Files.lines(Path.of("data.txt"))) {
            lines.filter(l -> l.startsWith("ERROR"))
                 .forEach(System.out::println);
        }
    }
}
```

---

## 5. Creating and Deleting Files/Directories

```java
import java.nio.file.*;

public class FileOperations {
    public static void main(String[] args) throws Exception {
        // Create a file
        Path file = Path.of("newfile.txt");
        Files.createFile(file);

        // Create a directory
        Path dir = Path.of("myFolder");
        Files.createDirectory(dir);

        // Create nested directories
        Path nested = Path.of("a", "b", "c");
        Files.createDirectories(nested);

        // Copy file
        Files.copy(Path.of("source.txt"), Path.of("destination.txt"),
            StandardCopyOption.REPLACE_EXISTING);

        // Move / Rename file
        Files.move(Path.of("old.txt"), Path.of("new.txt"),
            StandardCopyOption.REPLACE_EXISTING);

        // Delete file
        Files.delete(Path.of("newfile.txt"));

        // Delete if exists (no exception if not found)
        Files.deleteIfExists(Path.of("maybe.txt"));
    }
}
```

---

## 6. Listing Directory Contents

```java
import java.nio.file.*;
import java.util.stream.*;

public class ListDirectory {
    public static void main(String[] args) throws Exception {
        Path dir = Path.of("myFolder");

        // List immediate children
        try (Stream<Path> entries = Files.list(dir)) {
            entries.forEach(System.out::println);
        }

        // Walk entire directory tree
        try (Stream<Path> walk = Files.walk(dir)) {
            walk.filter(Files::isRegularFile)
                .filter(p -> p.toString().endsWith(".txt"))
                .forEach(System.out::println);
        }
    }
}
```

---

## 7. Working with `Properties` Files

```java
import java.util.Properties;
import java.io.*;

public class PropertiesExample {
    public static void main(String[] args) throws Exception {
        // Write properties file
        Properties props = new Properties();
        props.setProperty("db.host", "localhost");
        props.setProperty("db.port", "5432");
        props.setProperty("db.name", "myapp");

        try (FileOutputStream fos = new FileOutputStream("config.properties")) {
            props.store(fos, "Database Configuration");
        }

        // Read properties file
        Properties loaded = new Properties();
        try (FileInputStream fis = new FileInputStream("config.properties")) {
            loaded.load(fis);
        }

        System.out.println(loaded.getProperty("db.host")); // localhost
        System.out.println(loaded.getProperty("db.port")); // 5432
    }
}
```

---

## 8. Serialization (Object → File)

```java
import java.io.*;

public class SerializationExample {
    // Class must implement Serializable
    static class Student implements Serializable {
        private static final long serialVersionUID = 1L;
        String name;
        int grade;

        Student(String name, int grade) {
            this.name = name;
            this.grade = grade;
        }
    }

    public static void main(String[] args) throws Exception {
        Student student = new Student("Alice", 95);

        // Serialize (write object to file)
        try (ObjectOutputStream oos = new ObjectOutputStream(
                new FileOutputStream("student.ser"))) {
            oos.writeObject(student);
        }

        // Deserialize (read object from file)
        try (ObjectInputStream ois = new ObjectInputStream(
                new FileInputStream("student.ser"))) {
            Student loaded = (Student) ois.readObject();
            System.out.println(loaded.name + ": " + loaded.grade);
        }
    }
}
```

---

## ✅ Summary

| Task | Method |
|------|--------|
| Read all text | `Files.readString(path)` |
| Read all lines | `Files.readAllLines(path)` |
| Write text | `Files.writeString(path, text)` |
| Write lines | `Files.write(path, lines)` |
| Large file reading | `BufferedReader` |
| Large file writing | `BufferedWriter` |
| Create file/dir | `Files.createFile()`, `Files.createDirectories()` |
| Copy / Move | `Files.copy()`, `Files.move()` |
| Delete | `Files.delete()`, `Files.deleteIfExists()` |

---

## 🏋️ Exercises

1. Write a program that creates a `log.txt` file and appends a timestamped log entry every time it runs.
2. Write a program that reads a CSV file and prints each row as a formatted table.
3. Create a simple file-based "database": store `Person` objects in a text file, one per line in `name,age` format. Write methods to add and search persons.
4. Write a program that counts the number of words in a text file.

---

[← Previous: Generics](03-generics.md) | [Next: String Manipulation →](05-strings.md)
