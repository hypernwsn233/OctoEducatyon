# Aula 02 — Operadores

## ➕ O que são Operadores?

**Operadores** são símbolos que realizam operações em valores (operandos). Java tem várias categorias de operadores.

---

## 1. Operadores Aritméticos

Usados para cálculos matemáticos:

| Operador | Nome | Exemplo | Resultado |
|----------|------|---------|-----------|
| `+` | Adição | `5 + 3` | `8` |
| `-` | Subtração | `5 - 3` | `2` |
| `*` | Multiplicação | `5 * 3` | `15` |
| `/` | Divisão | `10 / 3` | `3` (divisão inteira) |
| `%` | Módulo (resto) | `10 % 3` | `1` |

```java
public class OperadoresAritmeticos {
    public static void main(String[] args) {
        int a = 10, b = 3;

        System.out.println(a + b);  // 13
        System.out.println(a - b);  // 7
        System.out.println(a * b);  // 30
        System.out.println(a / b);  // 3  (divisão inteira, trunca)
        System.out.println(a % b);  // 1  (resto)

        // Para divisão decimal, use double
        double resultado = (double) a / b;
        System.out.println(resultado); // 3.3333333333333335
    }
}
```

> ⚠️ **Divisão inteira** descarta a parte decimal: `10 / 3 = 3`, não `3.33`.

---

## 2. Operadores de Atribuição

| Operador | Equivalente | Exemplo |
|----------|-------------|---------|
| `=` | — | `x = 5` |
| `+=` | `x = x + n` | `x += 3` |
| `-=` | `x = x - n` | `x -= 3` |
| `*=` | `x = x * n` | `x *= 3` |
| `/=` | `x = x / n` | `x /= 3` |
| `%=` | `x = x % n` | `x %= 3` |

```java
public class OperadoresAtribuicao {
    public static void main(String[] args) {
        int x = 10;

        x += 5;  // x = 10 + 5 = 15
        System.out.println(x); // 15

        x -= 3;  // x = 15 - 3 = 12
        System.out.println(x); // 12

        x *= 2;  // x = 12 * 2 = 24
        System.out.println(x); // 24
    }
}
```

---

## 3. Operadores de Incremento e Decremento

| Operador | Nome | Descrição |
|----------|------|-----------|
| `++x` | Pré-incremento | Incrementa x, depois usa o valor |
| `x++` | Pós-incremento | Usa o valor, depois incrementa x |
| `--x` | Pré-decremento | Decrementa x, depois usa o valor |
| `x--` | Pós-decremento | Usa o valor, depois decrementa x |

```java
public class IncrementoDecremento {
    public static void main(String[] args) {
        int a = 5;

        // Pós-incremento: usa DEPOIS incrementa
        System.out.println(a++); // imprime 5, depois a vira 6
        System.out.println(a);   // 6

        // Pré-incremento: incrementa DEPOIS usa
        System.out.println(++a); // a vira 7, depois imprime 7
        System.out.println(a);   // 7
    }
}
```

---

## 4. Operadores Relacionais (Comparação)

Retornam um `boolean` (`true` ou `false`):

| Operador | Significado | Exemplo | Resultado |
|----------|-------------|---------|-----------|
| `==` | Igual a | `5 == 5` | `true` |
| `!=` | Diferente de | `5 != 3` | `true` |
| `>` | Maior que | `5 > 3` | `true` |
| `<` | Menor que | `5 < 3` | `false` |
| `>=` | Maior ou igual | `5 >= 5` | `true` |
| `<=` | Menor ou igual | `5 <= 3` | `false` |

> ⚠️ **Nunca use `==` para comparar Strings!** Use `.equals()`:
> ```java
> String s1 = "olá";
> String s2 = "olá";
> System.out.println(s1.equals(s2)); // true (correto)
> ```

---

## 5. Operadores Lógicos

Combinam expressões booleanas:

| Operador | Nome | Descrição |
|----------|------|-----------|
| `&&` | E (AND) | `true` se **ambos** forem verdadeiros |
| `\|\|` | OU (OR) | `true` se **pelo menos um** for verdadeiro |
| `!` | NÃO (NOT) | Inverte o valor booleano |

```java
public class OperadoresLogicos {
    public static void main(String[] args) {
        boolean ensolarado = true;
        boolean quente = false;

        System.out.println(ensolarado && quente);  // false
        System.out.println(ensolarado || quente);  // true
        System.out.println(!ensolarado);           // false

        // Exemplo prático
        int idade = 20;
        boolean temDocumento = true;
        boolean podeEntrar = (idade >= 18) && temDocumento;
        System.out.println("Pode entrar: " + podeEntrar); // true
    }
}
```

---

## 6. Operador Ternário

Uma expressão compacta `if-else`:

**Sintaxe:** `condicao ? valorSeVerdadeiro : valorSeFalso`

```java
public class OperadorTernario {
    public static void main(String[] args) {
        int idade = 20;
        String status = (idade >= 18) ? "Adulto" : "Menor";
        System.out.println(status); // Adulto

        int a = 10, b = 20;
        int maior = (a > b) ? a : b;
        System.out.println("Maior: " + maior); // Maior: 20
    }
}
```

---

## ✅ Resumo

| Categoria | Operadores |
|-----------|-----------|
| Aritméticos | `+`, `-`, `*`, `/`, `%` |
| Atribuição | `=`, `+=`, `-=`, `*=`, `/=`, `%=` |
| Incremento/Decremento | `++`, `--` |
| Relacionais | `==`, `!=`, `>`, `<`, `>=`, `<=` |
| Lógicos | `&&`, `\|\|`, `!` |
| Ternário | `? :` |

---

## 🏋️ Exercícios

1. Escreva um programa que calcula a área e o perímetro de um retângulo (largura=8, altura=5).
2. Use `%` para verificar se um número é par ou ímpar.
3. Dados `estaChuvendo = true` e `temGuardaChuva = false`, imprima se você deve ficar em casa.
4. Use o operador ternário para retornar "positivo", "negativo" ou "zero" para um dado número.

---

[← Anterior: Variáveis e Tipos de Dados](01-variaveis-e-tipos.md) | [Próximo: Controle de Fluxo →](03-controle-de-fluxo.md)
