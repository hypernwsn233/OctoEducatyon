# Aula 01 — Multithreading e Concorrência

## ⚡ O que é Multithreading?

**Multithreading** permite que um programa execute múltiplas threads **simultaneamente**, melhorando desempenho, responsividade e utilização de recursos.

- Uma **thread** é uma unidade leve de execução dentro de um processo.
- Java suporta multithreading nativamente via `java.lang.Thread` e `java.util.concurrent`.

---

## 1. Criando Threads

### Método 1: Extendendo `Thread`
```java
public class MinhaThread extends Thread {
    private String nome;

    public MinhaThread(String nome) { this.nome = nome; }

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(nome + " - iteração " + i);
            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
    }
}

MinhaThread t1 = new MinhaThread("Thread-A");
MinhaThread t2 = new MinhaThread("Thread-B");
t1.start();
t2.start(); // t1 e t2 executam concorrentemente!
```

### Método 2: Implementando `Runnable` (Preferido)
```java
// Com classe anônima
Thread t1 = new Thread(new Runnable() {
    @Override
    public void run() {
        System.out.println("Tarefa executando em " + Thread.currentThread().getName());
    }
});

// Com lambda (mais limpo)
Thread t2 = new Thread(() -> System.out.println("Thread Lambda!"));
t1.start();
t2.start();
```

---

## 2. Sincronização

Quando múltiplas threads compartilham dados, **condições de corrida** podem ocorrer. Use `synchronized` para evitar isso:

```java
public class Contador {
    private int contagem = 0;

    // Método sincronizado: apenas uma thread executa por vez
    public synchronized void incrementar() {
        contagem++;
    }

    public synchronized int getContagem() {
        return contagem;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Contador contador = new Contador();

        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 1000; i++) contador.incrementar();
        });
        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 1000; i++) contador.incrementar();
        });

        t1.start();
        t2.start();
        t1.join(); // aguarda t1 terminar
        t2.join(); // aguarda t2 terminar

        System.out.println("Contagem final: " + contador.getContagem()); // 2000 (sempre!)
    }
}
```

---

## 3. `ExecutorService` (Forma Moderna)

Gerenciar threads manualmente é propenso a erros. O **framework Executor** é a abordagem moderna:

```java
import java.util.concurrent.*;

ExecutorService executor = Executors.newFixedThreadPool(4);

for (int i = 1; i <= 10; i++) {
    final int tarefaId = i;
    executor.submit(() -> {
        System.out.println("Tarefa " + tarefaId + " em " + Thread.currentThread().getName());
        return null;
    });
}

executor.shutdown();
executor.awaitTermination(5, TimeUnit.SECONDS);
System.out.println("Todas as tarefas concluídas.");
```

---

## 4. `Future` e `Callable`

`Callable` é como `Runnable`, mas pode **retornar um resultado** e **lançar exceções**:

```java
import java.util.concurrent.*;

ExecutorService executor = Executors.newFixedThreadPool(2);

Future<Integer> futuro = executor.submit(() -> {
    Thread.sleep(1000); // simula computação longa
    return 42;
});

System.out.println("Aguardando resultado...");
int resultado = futuro.get(); // bloqueia até o resultado estar pronto
System.out.println("Resultado: " + resultado); // 42

executor.shutdown();
```

---

## 5. `CompletableFuture` (Java 8+)

Programação assíncrona com callbacks:

```java
import java.util.concurrent.*;

CompletableFuture<String> futuro = CompletableFuture
    .supplyAsync(() -> "Olá")
    .thenApply(s -> s + " Mundo")
    .thenApply(String::toUpperCase);

System.out.println(futuro.get()); // OLÁ MUNDO
```

---

## 6. `AtomicInteger` — Segurança de Thread sem Bloqueio

```java
import java.util.concurrent.atomic.*;

public class ExemploAtomic {
    private AtomicInteger contador = new AtomicInteger(0);

    public void incrementar() {
        contador.incrementAndGet(); // operação atômica, sem sincronização
    }

    public int getContagem() {
        return contador.get();
    }
}
```

---

## ✅ Resumo

| Conceito | Caso de Uso |
|---------|------------|
| `Thread` / `Runnable` | Criação básica de threads |
| `synchronized` | Proteger dados compartilhados |
| `volatile` | Visibilidade de variável entre threads |
| `ExecutorService` | Gerenciar um pool de threads |
| `Future` / `Callable` | Obter resultados de tarefas assíncronas |
| `AtomicInteger` | Contadores sem bloqueio |
| `CompletableFuture` | Pipelines assíncronos com callbacks |

---

## 🏋️ Exercícios

1. Escreva um programa que usa duas threads para contar de 1 a 10, alternando entre as threads.
2. Crie uma `ContaBancaria` thread-safe que suporta depósito e saque concorrentes.
3. Use `ExecutorService` para "baixar" 5 URLs concorrentemente (simule com `Thread.sleep`).
4. Implemente um padrão Produtor-Consumidor usando `BlockingQueue`.

---

[← Visão Geral do Módulo](README.md) | [Próximo: Lambda e Streams →](02-lambda-e-streams.md)
