# Aula 05 — Manipulação de Strings

## 📝 Strings em Java

`String` é um dos tipos mais usados em Java. Diferente dos primitivos, `String` é um **objeto** (instância de `java.lang.String`). Strings são **imutáveis** — uma vez criadas, não podem ser alteradas.

---

## 1. Criando Strings

```java
// Literais de String (armazenados no String Pool)
String s1 = "Olá";
String s2 = "Olá";
System.out.println(s1 == s2);  // true (mesmo objeto do pool)

// Usando new (cria novo objeto na heap)
String s3 = new String("Olá");
System.out.println(s1 == s3);       // false (objetos diferentes)
System.out.println(s1.equals(s3));  // true (mesmo conteúdo)
```

> **Sempre use `.equals()` para comparar conteúdo de Strings, nunca `==`.**

---

## 2. Métodos Comuns de String

```java
String s = "  Olá, Mundo!  ";

// Tamanho
System.out.println(s.length());              // 16

// Maiúsculas/Minúsculas
System.out.println(s.toUpperCase());         // "  OLÁ, MUNDO!  "
System.out.println(s.toLowerCase());         // "  olá, mundo!  "

// Remover espaços
System.out.println(s.trim());                // "Olá, Mundo!"
System.out.println(s.strip());               // "Olá, Mundo!" (Java 11+)

// Pesquisa
System.out.println(s.contains("Mundo"));     // true
System.out.println(s.indexOf("o"));          // 4
System.out.println(s.startsWith("  Olá"));  // true
System.out.println(s.endsWith("!  "));       // true

// Acesso a caractere
System.out.println(s.charAt(4));             // 'O'
System.out.println(s.substring(4));          // "Olá, Mundo!  "
System.out.println(s.substring(4, 7));       // "Olá"

// Substituir
System.out.println(s.replace("Mundo", "Java"));    // "  Olá, Java!  "
System.out.println(s.replaceAll("\\s+", " "));     // substitui múltiplos espaços

// Dividir
String csv = "maçã,banana,cereja";
String[] partes = csv.split(",");
for (String p : partes) System.out.println(p);

// Juntar
String unido = String.join(" | ", "a", "b", "c");
System.out.println(unido); // a | b | c

// Verificações (Java 11+)
System.out.println("".isEmpty());   // true
System.out.println("  ".isBlank()); // true

// Repetir (Java 11+)
System.out.println("ab".repeat(3)); // ababab
```

---

## 3. Concatenação de Strings

```java
// Usando operador +
String nome = "Alice";
int idade = 30;
String resultado = "Nome: " + nome + ", Idade: " + idade;

// Usando String.format()
String formatado = String.format("Nome: %s, Idade: %d, IRA: %.2f", nome, idade, 3.75);

// Java 15+ Text Blocks
String json = """
        {
          "nome": "%s",
          "idade": %d
        }
        """.formatted(nome, idade);
```

---

## 4. `StringBuilder` — Strings Mutáveis

Quando precisar construir strings dinamicamente, use `StringBuilder` para desempenho:

```java
// ❌ Ineficiente (cria muitos objetos String)
String resultado = "";
for (int i = 0; i < 5; i++) {
    resultado += i;  // cria um novo String a cada iteração!
}

// ✅ Eficiente com StringBuilder
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 5; i++) {
    sb.append(i);
}
System.out.println(sb.toString()); // 01234

// Métodos do StringBuilder
StringBuilder sb2 = new StringBuilder("Olá");
sb2.append(" Mundo");          // Olá Mundo
sb2.insert(3, ",");            // Olá, Mundo
sb2.delete(3, 4);              // Olá Mundo (remove a vírgula)
sb2.reverse();                 // odnuM álO
sb2.replace(0, 5, "JAVA");    // JAVA álO
System.out.println(sb2.length());
```

---

## 5. Comparação de Strings

```java
String a = "olá";
String b = "OLÁ";

System.out.println(a.equals(b));              // false (sensível a maiúsculas)
System.out.println(a.equalsIgnoreCase(b));    // true
System.out.println(a.compareTo("mundo"));     // negativo (a vem antes de m)
System.out.println("z".compareTo("a"));       // positivo (z vem depois de a)

// Comparação segura com null (Java 7+)
System.out.println(java.util.Objects.equals(a, null)); // false
System.out.println(java.util.Objects.equals(null, null)); // true
```

---

## 6. Formatação de Strings

```java
// Especificadores de formato printf
// %s = String, %d = inteiro, %f = float, %n = nova linha

System.out.printf("Nome: %-15s Idade: %3d%n", "Alice", 30);
System.out.printf("Preço: R$%8.2f%n", 9.99);
System.out.printf("Progresso: %d%%%n", 75);

// String.format() retorna uma string
String relatorio = String.format("%-10s %5d %8.2f", "Alice", 30, 1500.00);
System.out.println(relatorio);

// formatted() (Java 15+)
String msg = "Olá, %s! Você tem %d mensagens.".formatted("Bob", 3);
System.out.println(msg);
```

---

## 7. Expressões Regulares (Regex)

```java
import java.util.regex.*;

String texto = "Contato: joao@email.com ou maria123@teste.org";

// Testar se string corresponde a um padrão
System.out.println("olá123".matches("[a-z]+\\d+")); // true

// Encontrar todos os emails
Pattern padraEmail = Pattern.compile("[a-zA-Z0-9._%+\\-]+@[a-zA-Z0-9.\\-]+\\.[a-zA-Z]{2,}");
Matcher matcher = padraEmail.matcher(texto);

while (matcher.find()) {
    System.out.println("Email encontrado: " + matcher.group());
}

// Substituir usando regex
String limpo = texto.replaceAll("\\d+", "#");

// Dividir por regex
String[] palavras = "uma  duas   três".split("\\s+");
System.out.println(palavras.length); // 3
```

---

## ✅ Resumo

| Categoria | Métodos Principais |
|-----------|-------------------|
| Informação | `length()`, `charAt()`, `isEmpty()`, `isBlank()` |
| Pesquisa | `contains()`, `indexOf()`, `startsWith()`, `endsWith()` |
| Modificar | `toUpperCase()`, `toLowerCase()`, `trim()`, `replace()` |
| Extrair | `substring()`, `split()` |
| Construir | `String.format()`, `StringBuilder`, `String.join()` |
| Comparar | `equals()`, `equalsIgnoreCase()`, `compareTo()` |

---

## 🏋️ Exercícios

1. Escreva um método que verifica se uma string é um **palíndromo**, ignorando maiúsculas/minúsculas e espaços.
2. Escreva um método que conta o número de vogais em uma string.
3. Escreva um programa que inverte as palavras de uma frase (ex.: `"Olá Mundo"` → `"Mundo Olá"`).
4. Use regex para validar um CPF no formato `XXX.XXX.XXX-XX`.
5. Escreva um método que capitaliza a primeira letra de cada palavra em uma frase.

---

[← Anterior: Arquivos](04-arquivos.md) | [Próximo Módulo: Avançado →](../05-avancado/README.md)
