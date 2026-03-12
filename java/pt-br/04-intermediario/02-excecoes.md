# Aula 02 — Tratamento de Exceções

## ⚠️ O que é uma Exceção?

Uma **exceção** é um evento que interrompe o fluxo normal de um programa. Java usa exceções para sinalizar erros ou condições inesperadas em tempo de execução.

---

## 1. Hierarquia de Exceções

```
Throwable
  ├── Error (erros graves da JVM — não capture estes)
  │     ├── OutOfMemoryError
  │     └── StackOverflowError
  └── Exception
        ├── Exceções Verificadas (devem ser tratadas)
        │     ├── IOException
        │     └── SQLException
        └── RuntimeException (não-verificadas)
              ├── NullPointerException
              ├── ArrayIndexOutOfBoundsException
              ├── ClassCastException
              ├── IllegalArgumentException
              └── ArithmeticException
```

---

## 2. `try` / `catch` / `finally`

```java
public class ExcecaoBasica {
    public static void main(String[] args) {
        try {
            int resultado = 10 / 0;  // ArithmeticException
            System.out.println(resultado);
        } catch (ArithmeticException e) {
            System.out.println("Erro: " + e.getMessage()); // / by zero
        } finally {
            System.out.println("Isso SEMPRE executa (mesmo com exceção).");
        }
    }
}
```

---

## 3. Múltiplos Blocos `catch`

```java
String[] nomes = {"Alice", "Bob", null};

for (int i = 0; i <= 5; i++) {
    try {
        String maiuscula = nomes[i].toUpperCase();
        System.out.println(maiuscula);
    } catch (ArrayIndexOutOfBoundsException e) {
        System.out.println("Índice " + i + " não existe.");
    } catch (NullPointerException e) {
        System.out.println("Elemento no índice " + i + " é nulo.");
    }
}
```

### Multi-catch (Java 7+)
```java
try {
    // algum código
} catch (IOException | SQLException e) {
    System.out.println("Erro de I/O ou BD: " + e.getMessage());
}
```

---

## 4. `throw` e `throws`

### `throw` — lançar exceção manualmente
```java
public static void verificarIdade(int idade) {
    if (idade < 18) {
        throw new IllegalArgumentException("Deve ter pelo menos 18 anos. Recebido: " + idade);
    }
    System.out.println("Idade " + idade + " é válida.");
}
```

### `throws` — declarar que um método pode lançar uma exceção
```java
import java.io.*;

public static String lerArquivo(String caminho) throws IOException {
    BufferedReader leitor = new BufferedReader(new java.io.FileReader(caminho));
    // ...
}

// Ao chamar:
try {
    String conteudo = lerArquivo("dados.txt");
} catch (IOException e) {
    System.out.println("Erro no arquivo: " + e.getMessage());
}
```

---

## 5. Try-with-Resources (Java 7+)

Fecha automaticamente recursos após o bloco try:

```java
import java.io.*;

try (BufferedReader leitor = new BufferedReader(new FileReader("dados.txt"))) {
    String linha;
    while ((linha = leitor.readLine()) != null) {
        System.out.println(linha);
    }
} catch (IOException e) {
    System.out.println("Erro ao ler arquivo: " + e.getMessage());
}
// Não precisa de finally { leitor.close(); }
```

---

## 6. Exceções Personalizadas

```java
// Exceção verificada personalizada
public class SaldoInsuficienteException extends Exception {
    private double saldoDevedor;

    public SaldoInsuficienteException(double saldoDevedor) {
        super("Saldo insuficiente. Falta: R$" + String.format("%.2f", saldoDevedor));
        this.saldoDevedor = saldoDevedor;
    }

    public double getSaldoDevedor() {
        return saldoDevedor;
    }
}

// Exceção não-verificada personalizada
public class EmailInvalidoException extends RuntimeException {
    public EmailInvalidoException(String email) {
        super("Endereço de email inválido: " + email);
    }
}

// Uso:
public class ContaBancaria {
    private double saldo;

    public void sacar(double valor) throws SaldoInsuficienteException {
        if (valor > saldo) {
            throw new SaldoInsuficienteException(valor - saldo);
        }
        saldo -= valor;
    }
}
```

---

## 7. Boas Práticas

```java
// ✅ Bom: tipos específicos de exceção
catch (FileNotFoundException e) { ... }
catch (IOException e) { ... }

// ❌ Evitar: capturar genericamente
catch (Exception e) { ... }

// ❌ Nunca engolir exceções silenciosamente
catch (Exception e) { } // Caça-bugs!

// ✅ Registrar ou relançar
catch (Exception e) {
    logger.error("Erro inesperado", e);
    throw new RuntimeException("Processamento falhou", e);
}

// ✅ Use try-with-resources para tudo que precisa ser fechado
try (Connection conn = dataSource.getConnection()) { ... }
```

---

## ✅ Resumo

| Conceito | Descrição |
|---------|-----------|
| Exceção Verificada | Deve ser declarada ou tratada |
| Exceção Não-Verificada | Subclasses de `RuntimeException`; tratamento opcional |
| `throw` | Lança manualmente uma exceção |
| `throws` | Declara que método pode lançar exceção verificada |
| `finally` | Sempre executa, usado para limpeza |
| Try-with-resources | Fecha recursos automaticamente |
| Exceção Personalizada | Estende `Exception` ou `RuntimeException` |

---

## 🏋️ Exercícios

1. Escreva um método `dividir(int a, int b)` que lança `IllegalArgumentException` se b for 0.
2. Crie uma `ExcecaoValidacaoIdade` que é lançada se alguém tentar se registrar com idade < 0 ou > 150.
3. Escreva um programa que lê um inteiro do usuário e trata `InputMismatchException`.
4. Crie uma classe `LeitorArquivoSeguro` que lê um arquivo e retorna uma string vazia (em vez de lançar) se o arquivo não existir.

---

[← Anterior: Collections](01-collections.md) | [Próximo: Generics →](03-generics.md)
