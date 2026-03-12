# Aula 02 — Expressões Lambda e Streams

## 🔧 Programação Funcional em Java

Java 8 introduziu **expressões lambda** e a **Stream API**, possibilitando um estilo funcional de programação que torna o código mais conciso e expressivo.

---

## 1. Expressões Lambda

Uma **lambda** é uma função anônima (sem nome, sem classe) que pode ser passada como valor.

**Sintaxe:**
```
(parâmetros) -> expressão
(parâmetros) -> { instruções; }
```

```java
// Classe anônima tradicional
Runnable modoAntigo = new Runnable() {
    @Override
    public void run() { System.out.println("Modo antigo!"); }
};

// Lambda equivalente
Runnable lambda = () -> System.out.println("Lambda!");

// Com parâmetros
java.util.Comparator<Integer> comparar = (a, b) -> a - b;
```

---

## 2. Interfaces Funcionais Embutidas

```java
import java.util.function.*;

Predicate<String> vazio = s -> s.isEmpty();
Function<String, Integer> tamanho = s -> s.length();
Consumer<String> impressor = s -> System.out.println(s);
Supplier<String> saudacao = () -> "Olá!";
BiFunction<Integer, Integer, Integer> somar = (a, b) -> a + b;
UnaryOperator<String> maiuscula = s -> s.toUpperCase();

System.out.println(vazio.test(""));           // true
System.out.println(tamanho.apply("Java"));    // 4
impressor.accept("Olá!");                     // Olá!
System.out.println(saudacao.get());           // Olá!
System.out.println(somar.apply(3, 4));        // 7
System.out.println(maiuscula.apply("oi"));    // OI
```

---

## 3. Referências de Método

Abreviação para lambdas que chamam métodos existentes:

```java
import java.util.*;

List<String> nomes = Arrays.asList("Bob", "Alice", "Carol", "Dave");

// Lambda
nomes.forEach(s -> System.out.println(s));

// Referência de método (equivalente)
nomes.forEach(System.out::println);

// Referência de método estático
nomes.sort(String::compareToIgnoreCase);

// Referência de construtor
Function<String, StringBuilder> fábrica = StringBuilder::new;
```

---

## 4. A Stream API

Uma **Stream** é uma sequência de elementos suportando operações agregadas sequenciais ou paralelas.

```
Fonte → Operações Intermediárias → Operação Terminal
```

---

## 5. Criando Streams

```java
import java.util.stream.*;
import java.util.*;

// A partir de uma coleção
List<Integer> lista = Arrays.asList(1, 2, 3, 4, 5);
Stream<Integer> stream1 = lista.stream();

// A partir de um array
int[] arr = {1, 2, 3};
IntStream stream2 = Arrays.stream(arr);

// A partir de valores
Stream<String> stream3 = Stream.of("a", "b", "c");

// Streams infinitas
Stream<Integer> infinita = Stream.iterate(0, n -> n + 2); // 0, 2, 4, 6...

// Intervalo
IntStream intervalo = IntStream.rangeClosed(1, 10); // 1 a 10
```

---

## 6. Operações Intermediárias

```java
List<Integer> numeros = Arrays.asList(5, 3, 8, 1, 9, 2, 7, 4, 6);

// filter — manter elementos que correspondem a um predicado
List<Integer> pares = numeros.stream()
    .filter(n -> n % 2 == 0)
    .collect(Collectors.toList());
System.out.println(pares); // [8, 2, 4, 6]

// map — transformar cada elemento
List<Integer> dobrado = numeros.stream()
    .map(n -> n * 2)
    .collect(Collectors.toList());

// sorted — ordenar a stream
List<Integer> ordenado = numeros.stream()
    .sorted()
    .collect(Collectors.toList());
System.out.println(ordenado); // [1, 2, 3, 4, 5, 6, 7, 8, 9]

// distinct — remover duplicatas
List<Integer> comDups = Arrays.asList(1, 2, 2, 3, 3, 3, 4);
List<Integer> distintos = comDups.stream().distinct().collect(Collectors.toList());

// limit / skip
List<Integer> primeiros3 = numeros.stream().limit(3).collect(Collectors.toList());
List<Integer> pula3 = numeros.stream().skip(3).collect(Collectors.toList());

// flatMap — achatar estruturas aninhadas
List<List<Integer>> aninhado = Arrays.asList(
    Arrays.asList(1, 2, 3),
    Arrays.asList(4, 5, 6)
);
List<Integer> plano = aninhado.stream()
    .flatMap(Collection::stream)
    .collect(Collectors.toList());
System.out.println(plano); // [1, 2, 3, 4, 5, 6]
```

---

## 7. Operações Terminais

```java
List<Integer> numeros = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// reduce — combinar todos os elementos
int soma = numeros.stream().reduce(0, Integer::sum);
System.out.println("Soma: " + soma); // 55

// count
long contagem = numeros.stream().filter(n -> n % 2 == 0).count();
System.out.println("Qtd pares: " + contagem); // 5

// min / max
Optional<Integer> min = numeros.stream().min(Integer::compareTo);
System.out.println("Mín: " + min.get()); // 1

// anyMatch / allMatch / noneMatch
System.out.println(numeros.stream().anyMatch(n -> n > 9));   // true
System.out.println(numeros.stream().allMatch(n -> n > 0));   // true

// findFirst
Optional<Integer> primeiro = numeros.stream().filter(n -> n > 5).findFirst();
System.out.println("Primeiro > 5: " + primeiro.get()); // 6

// forEach
numeros.stream().limit(3).forEach(System.out::println); // 1 2 3
```

---

## 8. Collectors

```java
import java.util.*;
import java.util.stream.*;

List<String> palavras = Arrays.asList("olá", "mundo", "java", "stream", "api");

// Juntar em string
String unido = palavras.stream().collect(Collectors.joining(", ", "[", "]"));
System.out.println(unido); // [olá, mundo, java, stream, api]

// Agrupar por primeira letra
Map<Character, List<String>> agrupado = palavras.stream()
    .collect(Collectors.groupingBy(w -> w.charAt(0)));
System.out.println(agrupado);

// Estatísticas
IntSummaryStatistics stats = palavras.stream()
    .mapToInt(String::length)
    .summaryStatistics();
System.out.println("Tamanho médio: " + stats.getAverage());
```

---

## ✅ Resumo

| Conceito | Propósito |
|---------|-----------|
| Lambda | Função anônima (`(x) -> x * 2`) |
| Referência de método | Abreviação de lambda (`String::toUpperCase`) |
| `Stream` | Pipeline para processar coleções |
| `filter()` | Manter elementos que correspondem a predicado |
| `map()` | Transformar elementos |
| `reduce()` | Combinar elementos em valor único |
| `collect()` | Coletar resultados |
| `parallelStream()` | Processamento paralelo |

---

## 🏋️ Exercícios

1. Dada uma lista de estudantes com nomes e notas, use streams para:
   - Encontrar todos os estudantes com nota > 80
   - Calcular a média
   - Ordenar por nota decrescente
2. Use `Stream.generate()` para criar uma stream de 10 inteiros aleatórios entre 1 e 100.
3. Dada uma lista de frases, use `flatMap` para obter uma lista de todas as palavras individuais.
4. Agrupe uma lista de transações por tipo (DÉBITO/CRÉDITO) e some o total de cada grupo.

---

[← Anterior: Multithreading](01-multithreading.md) | [Próximo: Padrões de Projeto →](03-padroes-de-projeto.md)
