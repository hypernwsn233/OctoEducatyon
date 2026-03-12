# Aula 01 — Collections Framework

## 📦 O que são Coleções?

O **Java Collections Framework (JCF)** é uma arquitetura unificada para armazenar e manipular grupos de objetos. Inclui:
- **Interfaces**: `Collection`, `List`, `Set`, `Map`, `Queue`
- **Implementações**: `ArrayList`, `LinkedList`, `HashSet`, `TreeSet`, `HashMap`, `TreeMap`, etc.
- **Algoritmos**: `Collections.sort()`, `Collections.shuffle()`, etc.

---

## 1. `ArrayList` — Array Dinâmico

```java
import java.util.ArrayList;
import java.util.Collections;

ArrayList<String> frutas = new ArrayList<>();

// Adicionar elementos
frutas.add("Maçã");
frutas.add("Banana");
frutas.add("Cereja");
frutas.add(1, "Abacate"); // inserir no índice 1

// Acessar
System.out.println(frutas.get(0));  // Maçã
System.out.println(frutas.size());  // 4

// Atualizar
frutas.set(2, "Mirtilo");

// Remover
frutas.remove("Cereja");  // por valor
frutas.remove(0);          // por índice

// Verificar
System.out.println(frutas.contains("Banana")); // true

// Iterar
for (String fruta : frutas) {
    System.out.println(fruta);
}

// Ordenar
Collections.sort(frutas);
```

---

## 2. `HashSet` — Elementos Únicos (Sem Ordem)

```java
import java.util.HashSet;

HashSet<String> conjunto = new HashSet<>();

conjunto.add("Maçã");
conjunto.add("Banana");
conjunto.add("Maçã");  // duplicado — ignorado!
conjunto.add("Cereja");

System.out.println(conjunto.size());             // 3
System.out.println(conjunto.contains("Banana")); // true

// Operações de conjunto
HashSet<Integer> a = new HashSet<>(java.util.Arrays.asList(1, 2, 3, 4));
HashSet<Integer> b = new HashSet<>(java.util.Arrays.asList(3, 4, 5, 6));

// União
HashSet<Integer> uniao = new HashSet<>(a);
uniao.addAll(b);
System.out.println("União: " + uniao); // [1, 2, 3, 4, 5, 6]

// Interseção
HashSet<Integer> intersecao = new HashSet<>(a);
intersecao.retainAll(b);
System.out.println("Interseção: " + intersecao); // [3, 4]
```

---

## 3. `HashMap` — Pares Chave-Valor

```java
import java.util.HashMap;
import java.util.Map;

HashMap<String, Integer> pontuacoes = new HashMap<>();

// Adicionar entradas
pontuacoes.put("Alice", 95);
pontuacoes.put("Bob", 87);
pontuacoes.put("Carol", 92);
pontuacoes.put("Alice", 98);  // sobrescreve o existente

// Acessar
System.out.println(pontuacoes.get("Bob"));                      // 87
System.out.println(pontuacoes.getOrDefault("Dave", 0));         // 0 (chave não encontrada)
System.out.println(pontuacoes.containsKey("Carol"));            // true

// Iterar
for (Map.Entry<String, Integer> entrada : pontuacoes.entrySet()) {
    System.out.println(entrada.getKey() + ": " + entrada.getValue());
}

// Remover
pontuacoes.remove("Bob");

// Adicionar apenas se a chave não existir
pontuacoes.putIfAbsent("Dave", 75);
```

---

## 4. `TreeMap` — Mapa Ordenado

```java
import java.util.TreeMap;

TreeMap<String, Integer> mapa = new TreeMap<>();
mapa.put("banana", 3);
mapa.put("maçã", 1);
mapa.put("cereja", 5);
mapa.put("uva", 2);

// Automaticamente ordenado por chave alfabeticamente
System.out.println(mapa); // {banana=3, cereja=5, maçã=1, uva=2}
System.out.println(mapa.firstKey()); // banana
System.out.println(mapa.lastKey());  // uva
```

---

## 5. `PriorityQueue` — Fila de Prioridade (Min-Heap)

```java
import java.util.PriorityQueue;

PriorityQueue<Integer> fila = new PriorityQueue<>();
fila.offer(30);
fila.offer(10);
fila.offer(50);
fila.offer(20);

while (!fila.isEmpty()) {
    System.out.print(fila.poll() + " "); // 10 20 30 50 (crescente)
}
```

---

## 6. Classe Utilitária `Collections`

```java
import java.util.*;

List<Integer> lista = new ArrayList<>(Arrays.asList(5, 2, 8, 1, 9, 3));

Collections.sort(lista);                         // [1, 2, 3, 5, 8, 9]
Collections.sort(lista, Collections.reverseOrder()); // [9, 8, 5, 3, 2, 1]
Collections.shuffle(lista);                      // ordem aleatória
System.out.println(Collections.min(lista));      // menor elemento
System.out.println(Collections.max(lista));      // maior elemento
Collections.reverse(lista);                      // inverte a lista

// Lista não modificável
List<String> fixa = Collections.unmodifiableList(Arrays.asList("a", "b", "c"));
```

---

## ✅ Quando Usar Qual Coleção

| Necessidade | Use |
|-------------|-----|
| Lista ordenada, acesso aleatório | `ArrayList` |
| Lista ordenada, inserção/remoção frequente | `LinkedList` |
| Sem duplicatas, busca rápida | `HashSet` |
| Sem duplicatas, ordenado | `TreeSet` |
| Pares chave-valor, busca rápida | `HashMap` |
| Pares chave-valor, ordenado por chave | `TreeMap` |
| Processamento por prioridade | `PriorityQueue` |

---

## 🏋️ Exercícios

1. Use `ArrayList` para implementar uma lista de tarefas (adicionar, remover, marcar como concluída).
2. Use `HashMap` para contar a frequência de palavras em uma frase.
3. Use `HashSet` para encontrar todos os caracteres únicos em uma string.
4. Use `PriorityQueue` para implementar um agendador de tarefas que processa primeiro as mais prioritárias.

---

[← Visão Geral do Módulo](README.md) | [Próximo: Tratamento de Exceções →](02-excecoes.md)
