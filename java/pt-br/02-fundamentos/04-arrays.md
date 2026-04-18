# Aula 04 — Arrays

## 📚 O que é um Array?

Um **array** é uma coleção ordenada de tamanho fixo de elementos do **mesmo tipo**. Os arrays são indexados começando em **0**.

```
Índice:  [0]  [1]  [2]  [3]  [4]
Array:    10   20   30   40   50
```

---

## 1. Declarando e Inicializando Arrays

### Declaração
```java
int[] numeros;         // estilo Java preferido
String[] nomes;
double[] precos;
```

### Inicialização — com `new`
```java
int[] numeros = new int[5];  // cria array de 5 ints, todos inicializados com 0
```

### Inicialização — com valores
```java
int[] primos = {2, 3, 5, 7, 11};
String[] frutas = {"Maçã", "Banana", "Cereja"};
```

---

## 2. Acessando e Modificando Elementos

```java
public class AcessoArray {
    public static void main(String[] args) {
        int[] nums = {10, 20, 30, 40, 50};

        // Acesso a elementos
        System.out.println(nums[0]);   // 10 (primeiro elemento)
        System.out.println(nums[4]);   // 50 (último elemento)
        System.out.println(nums[nums.length - 1]); // 50 (forma mais segura)

        // Modificar elementos
        nums[2] = 99;
        System.out.println(nums[2]);   // 99

        // Obter o tamanho do array
        System.out.println(nums.length); // 5
    }
}
```

> ⚠️ Acessar um índice inexistente lança `ArrayIndexOutOfBoundsException`!

---

## 3. Iterando Sobre Arrays

```java
public class IteracaoArray {
    public static void main(String[] args) {
        int[] numeros = {5, 15, 25, 35, 45};

        // Método 1: laço for (permite acesso ao índice)
        for (int i = 0; i < numeros.length; i++) {
            System.out.println("Índice " + i + ": " + numeros[i]);
        }

        // Método 2: for-each aprimorado (mais limpo)
        for (int num : numeros) {
            System.out.println(num);
        }
    }
}
```

---

## 4. Operações Comuns com Arrays

### Soma e Média
```java
public class EstatisticasArray {
    public static void main(String[] args) {
        int[] notas = {85, 92, 78, 95, 88};
        int soma = 0;

        for (int nota : notas) {
            soma += nota;
        }

        double media = (double) soma / notas.length;
        System.out.println("Soma: " + soma);       // 438
        System.out.println("Média: " + media);     // 87.6
    }
}
```

### Encontrar Mínimo e Máximo
```java
public class MinMax {
    public static void main(String[] args) {
        int[] dados = {34, 78, 12, 56, 99, 23};
        int min = dados[0];
        int max = dados[0];

        for (int val : dados) {
            if (val < min) min = val;
            if (val > max) max = val;
        }

        System.out.println("Mínimo: " + min); // 12
        System.out.println("Máximo: " + max); // 99
    }
}
```

---

## 5. A Classe Utilitária `Arrays`

```java
import java.util.Arrays;

public class UtilArrays {
    public static void main(String[] args) {
        int[] a = {5, 3, 1, 4, 2};

        // Ordenar
        Arrays.sort(a);
        System.out.println(Arrays.toString(a)); // [1, 2, 3, 4, 5]

        // Busca binária (array deve estar ordenado!)
        int idx = Arrays.binarySearch(a, 3);
        System.out.println("Índice do 3: " + idx); // 2

        // Preencher com um valor
        int[] preenchido = new int[5];
        Arrays.fill(preenchido, 7);
        System.out.println(Arrays.toString(preenchido)); // [7, 7, 7, 7, 7]

        // Copiar array
        int[] copia = Arrays.copyOf(a, 3);
        System.out.println(Arrays.toString(copia)); // [1, 2, 3]
    }
}
```

---

## 6. Arrays Bidimensionais (2D)

```java
public class Array2D {
    public static void main(String[] args) {
        // Declarar e inicializar
        int[][] matriz = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };

        // Acessar elemento na linha 1, coluna 2
        System.out.println(matriz[1][2]); // 6

        // Iterar sobre array 2D
        for (int[] linha : matriz) {
            for (int val : linha) {
                System.out.printf("%4d", val);
            }
            System.out.println();
        }
    }
}
```

**Saída:**
```
   1   2   3
   4   5   6
   7   8   9
```

---

## ✅ Resumo

| Conceito | Descrição |
|---------|-----------|
| Declaração | `int[] arr;` |
| Inicialização | `new int[5]` ou `{1, 2, 3}` |
| Acesso | `arr[indice]` (começa em 0) |
| Tamanho | `arr.length` |
| Ordenar | `Arrays.sort(arr)` |
| Imprimir | `Arrays.toString(arr)` |
| Array 2D | `int[][] grade = new int[linhas][colunas]` |

---

## 🏋️ Exercícios

1. Crie um array de 10 inteiros e imprima-os em ordem inversa.
2. Escreva um programa que rotaciona um array uma posição para a direita.
3. Crie uma matriz identidade 3×3 (1s na diagonal, 0s no restante) e imprima-a.
4. Escreva um programa que mescla dois arrays ordenados em um único array ordenado.

---

[← Anterior: Controle de Fluxo](03-controle-de-fluxo.md) | [Próximo Módulo: POO →](../03-poo/README.md)
