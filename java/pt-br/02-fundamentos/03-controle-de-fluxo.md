# Aula 03 — Controle de Fluxo

## 🔀 O que é Controle de Fluxo?

O controle de fluxo determina a **ordem** em que as instruções são executadas em um programa. Por padrão, o código executa de cima para baixo, mas as instruções de controle de fluxo permitem:
- **Ramificação** — executar código diferente baseado em condições
- **Laços** — repetir código várias vezes

---

## 1. `if` / `else if` / `else`

```java
public class IfElse {
    public static void main(String[] args) {
        int nota = 75;

        if (nota >= 90) {
            System.out.println("Conceito: A");
        } else if (nota >= 80) {
            System.out.println("Conceito: B");
        } else if (nota >= 70) {
            System.out.println("Conceito: C");
        } else if (nota >= 60) {
            System.out.println("Conceito: D");
        } else {
            System.out.println("Conceito: F");
        }
    }
}
```

**Saída:** `Conceito: C`

---

## 2. Instrução `switch`

`switch` é útil quando se testa uma variável contra muitos **valores exatos**:

```java
public class Switch {
    public static void main(String[] args) {
        int dia = 3;

        switch (dia) {
            case 1:
                System.out.println("Segunda-feira");
                break;
            case 2:
                System.out.println("Terça-feira");
                break;
            case 3:
                System.out.println("Quarta-feira");
                break;
            case 4:
                System.out.println("Quinta-feira");
                break;
            case 5:
                System.out.println("Sexta-feira");
                break;
            case 6:
            case 7:
                System.out.println("Fim de semana");
                break;
            default:
                System.out.println("Dia inválido");
        }
    }
}
```

### Expressão Switch (Java 14+)

```java
String nomeDia = switch (dia) {
    case 1 -> "Segunda-feira";
    case 2 -> "Terça-feira";
    case 3 -> "Quarta-feira";
    case 4 -> "Quinta-feira";
    case 5 -> "Sexta-feira";
    case 6, 7 -> "Fim de semana";
    default -> "Inválido";
};
```

---

## 3. Laço `for`

Melhor quando você sabe **quantas vezes** repetir:

```java
public class LacoFor {
    public static void main(String[] args) {
        // Laço for padrão: init; condição; atualização
        for (int i = 1; i <= 5; i++) {
            System.out.println("Iteração: " + i);
        }

        // Contagem regressiva
        for (int i = 10; i >= 0; i -= 2) {
            System.out.print(i + " ");
        }
        System.out.println();

        // Laços aninhados — tabuada
        for (int i = 1; i <= 3; i++) {
            for (int j = 1; j <= 3; j++) {
                System.out.printf("%4d", i * j);
            }
            System.out.println();
        }
    }
}
```

---

## 4. Laço `for-each` Aprimorado

Laço simplificado para iterar sobre arrays e coleções:

```java
public class LacoForEach {
    public static void main(String[] args) {
        int[] numeros = {10, 20, 30, 40, 50};

        for (int num : numeros) {
            System.out.println(num);
        }

        String[] frutas = {"Maçã", "Banana", "Cereja"};
        for (String fruta : frutas) {
            System.out.println(fruta);
        }
    }
}
```

---

## 5. Laço `while`

Repete **enquanto** uma condição é verdadeira:

```java
public class LacoWhile {
    public static void main(String[] args) {
        int contador = 1;

        while (contador <= 5) {
            System.out.println("Contador: " + contador);
            contador++;
        }
    }
}
```

---

## 6. Laço `do-while`

Como `while`, mas executa o corpo **pelo menos uma vez**:

```java
public class LacoDoWhile {
    public static void main(String[] args) {
        int i = 0;

        do {
            System.out.println("i = " + i);
            i++;
        } while (i < 5);
    }
}
```

---

## 7. `break` e `continue`

```java
// break: sai do laço imediatamente
for (int i = 1; i <= 10; i++) {
    if (i == 6) break;
    System.out.print(i + " "); // 1 2 3 4 5
}

// continue: pula para a próxima iteração
for (int i = 1; i <= 10; i++) {
    if (i % 2 == 0) continue; // pula números pares
    System.out.print(i + " "); // 1 3 5 7 9
}
```

---

## 8. Exemplo Prático — FizzBuzz

```java
public class FizzBuzz {
    public static void main(String[] args) {
        for (int i = 1; i <= 20; i++) {
            if (i % 15 == 0) {
                System.out.println("FizzBuzz");
            } else if (i % 3 == 0) {
                System.out.println("Fizz");
            } else if (i % 5 == 0) {
                System.out.println("Buzz");
            } else {
                System.out.println(i);
            }
        }
    }
}
```

---

## ✅ Resumo

| Instrução | Use Quando |
|-----------|-----------|
| `if/else if/else` | Testando condições (intervalos, lógica complexa) |
| `switch` | Testando uma variável contra valores exatos |
| `for` | Número de iterações conhecido |
| `for-each` | Iterando sobre arrays/coleções |
| `while` | Iterações desconhecidas, verifica condição antes |
| `do-while` | Iterações desconhecidas, executa ao menos uma vez |
| `break` | Sair de um laço antecipadamente |
| `continue` | Pular a iteração atual |

---

## 🏋️ Exercícios

1. Escreva um programa que imprima todos os números pares de 1 a 50 usando um laço `for`.
2. Use um laço `while` para calcular o fatorial de 7 (7! = 5040).
3. Escreva um programa que usa `switch` para imprimir a estação do ano para um dado número de mês.
4. Encontre todos os **números primos** de 2 a 50 usando laços aninhados.

---

[← Anterior: Operadores](02-operadores.md) | [Próximo: Arrays →](04-arrays.md)
