# Aula 04 — Leitura e Escrita de Arquivos

## 📂 Entrada e Saída de Arquivos

Java fornece várias APIs para trabalhar com arquivos. A abordagem moderna usa **NIO.2** (`java.nio.file`), introduzida no Java 7.

---

## 1. Caminhos com `Path`

```java
import java.nio.file.Path;
import java.nio.file.Paths;

Path absoluto = Paths.get("/home/usuario/documentos/relatorio.txt");
Path relativo = Paths.get("dados", "entrada.csv");

System.out.println(absoluto.getFileName()); // relatorio.txt
System.out.println(absoluto.getParent());   // /home/usuario/documentos

// Java 11+
Path moderno = Path.of("config", "configuracoes.json");
```

---

## 2. Verificar se um Arquivo Existe

```java
import java.nio.file.Files;
import java.nio.file.Path;

Path caminho = Path.of("meuarquivo.txt");

System.out.println(Files.exists(caminho));       // true/false
System.out.println(Files.isDirectory(caminho));  // é uma pasta?
System.out.println(Files.isReadable(caminho));   // podemos ler?
System.out.println(Files.size(caminho));         // tamanho em bytes
```

---

## 3. Escrevendo em um Arquivo

```java
import java.nio.file.*;
import java.nio.charset.StandardCharsets;

Path caminho = Path.of("saida.txt");

// Escrever (cria ou sobrescreve)
Files.writeString(caminho, "Olá, Arquivo!\n", StandardCharsets.UTF_8);

// Adicionar ao final
Files.writeString(caminho, "Segunda linha.\n",
    StandardCharsets.UTF_8,
    StandardOpenOption.APPEND);

// Escrever múltiplas linhas
import java.util.List;
List<String> linhas = List.of("Linha 1", "Linha 2", "Linha 3");
Files.write(Path.of("linhas.txt"), linhas, StandardCharsets.UTF_8);
```

---

## 4. Lendo de um Arquivo

```java
import java.nio.file.*;
import java.nio.charset.StandardCharsets;
import java.util.List;

// Ler arquivo inteiro como string
String conteudo = Files.readString(Path.of("saida.txt"), StandardCharsets.UTF_8);
System.out.println(conteudo);

// Ler todas as linhas em uma lista
List<String> linhas = Files.readAllLines(Path.of("saida.txt"), StandardCharsets.UTF_8);
for (String linha : linhas) {
    System.out.println(linha);
}
System.out.println("Total de linhas: " + linhas.size());
```

### Leitura com BufferedReader (arquivos grandes)
```java
import java.io.*;
import java.nio.file.*;

try (BufferedReader leitor = Files.newBufferedReader(Path.of("grande.txt"))) {
    String linha;
    int contador = 0;
    while ((linha = leitor.readLine()) != null) {
        contador++;
    }
    System.out.println("Lidas " + contador + " linhas.");
}
```

---

## 5. Criando e Deletando Arquivos/Diretórios

```java
import java.nio.file.*;

// Criar arquivo
Files.createFile(Path.of("novoarquivo.txt"));

// Criar diretório
Files.createDirectory(Path.of("minhaPasta"));

// Criar diretórios aninhados
Files.createDirectories(Path.of("a", "b", "c"));

// Copiar arquivo
Files.copy(Path.of("origem.txt"), Path.of("destino.txt"),
    StandardCopyOption.REPLACE_EXISTING);

// Mover / Renomear
Files.move(Path.of("antigo.txt"), Path.of("novo.txt"),
    StandardCopyOption.REPLACE_EXISTING);

// Deletar
Files.delete(Path.of("novoarquivo.txt"));
Files.deleteIfExists(Path.of("talvez.txt"));
```

---

## 6. Listando Conteúdo de Diretórios

```java
import java.nio.file.*;
import java.util.stream.*;

Path dir = Path.of("minhaPasta");

// Listar filhos imediatos
try (Stream<Path> entradas = Files.list(dir)) {
    entradas.forEach(System.out::println);
}

// Percorrer toda a árvore de diretórios
try (Stream<Path> caminhada = Files.walk(dir)) {
    caminhada.filter(Files::isRegularFile)
             .filter(p -> p.toString().endsWith(".txt"))
             .forEach(System.out::println);
}
```

---

## 7. Streams de Linhas (Java 8+, avaliação preguiçosa)

```java
import java.nio.file.*;
import java.util.stream.*;

try (Stream<String> linhas = Files.lines(Path.of("log.txt"))) {
    linhas.filter(l -> l.startsWith("ERRO"))
          .forEach(System.out::println);
}
```

---

## ✅ Resumo

| Tarefa | Método |
|--------|--------|
| Ler todo o texto | `Files.readString(path)` |
| Ler todas as linhas | `Files.readAllLines(path)` |
| Escrever texto | `Files.writeString(path, texto)` |
| Escrever linhas | `Files.write(path, linhas)` |
| Leitura de arquivo grande | `BufferedReader` |
| Criar arquivo/dir | `Files.createFile()`, `Files.createDirectories()` |
| Copiar / Mover | `Files.copy()`, `Files.move()` |
| Deletar | `Files.delete()`, `Files.deleteIfExists()` |

---

## 🏋️ Exercícios

1. Escreva um programa que cria um arquivo `log.txt` e adiciona uma entrada de log com timestamp toda vez que é executado.
2. Escreva um programa que lê um arquivo CSV e imprime cada linha como uma tabela formatada.
3. Crie um programa que conta o número de palavras em um arquivo de texto.
4. Escreva um programa que lê um arquivo de texto e escreve em outro arquivo apenas as linhas que contêm uma palavra específica.

---

[← Anterior: Generics](03-generics.md) | [Próximo: Manipulação de Strings →](05-strings.md)
