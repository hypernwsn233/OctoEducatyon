# Exercícios para Iniciantes

Domine os fundamentos do Java através destes desafios práticos.

---

## Exercício 1 — Conversor de Temperatura

Escreva um programa que converte temperatura entre Celsius, Fahrenheit e Kelvin.

**Requisitos:**
- Aceitar um valor de temperatura e a unidade de origem como entrada.
- Exibir a temperatura nas três unidades.

**Fórmulas:**
- `F = (C × 9/5) + 32`
- `K = C + 273.15`

**Saída esperada:**
```
Digite a temperatura: 100
Digite a unidade (C/F/K): C
100.0°C = 212.0°F = 373.15K
```

<details>
<summary>💡 Dica</summary>
Converta tudo para Celsius primeiro, depois para as outras unidades.
</details>

---

## Exercício 2 — FizzBuzz Aprimorado

Escreva FizzBuzz de 1 a 100, mas com uma variação:
- Múltiplos de 3 → "Fizz"
- Múltiplos de 5 → "Buzz"
- Múltiplos de 7 → "Jazz"
- Combinações (ex.: 15 → "FizzBuzz", 21 → "FizzJazz", 105 → "FizzBuzzJazz")

---

## Exercício 3 — Jogo de Adivinhação

Escreva um jogo de adivinhação de número:
1. Gere um número aleatório entre 1 e 100.
2. Peça ao usuário para adivinhar.
3. Diga "Mais alto" ou "Mais baixo" após cada tentativa.
4. Conte as tentativas e mostre a contagem quando vencer.

```java
// Dica: gerar número aleatório
int segredo = (int)(Math.random() * 100) + 1;
```

---

## Exercício 4 — Notas de Estudantes

Escreva um programa que:
1. Armazena nomes e notas de 5 estudantes.
2. Calcula a média da turma.
3. Imprime as maiores e menores notas.
4. Imprime cada estudante com seu conceito (A/B/C/D/F).

---

## Exercício 5 — Números Primos

Escreva um método `ehPrimo(int n)` que retorna `true` se `n` é primo.
Use-o para imprimir todos os números primos de 2 a 50.

Saída esperada: `2 3 5 7 11 13 17 19 23 29 31 37 41 43 47`

---

## Exercício 6 — Impressão de Padrões

Imprima os seguintes padrões usando laços:

**Padrão 1 (n=5):**
```
*
**
***
****
*****
```

**Padrão 2 (n=5):**
```
    *
   ***
  *****
 *******
*********
```

---

## Exercício 7 — Classe Calculadora Simples

Crie uma classe `Calculadora` com:
- Métodos: `somar(double a, double b)`, `subtrair`, `multiplicar`, `dividir`
- `dividir` deve lançar `ArithmeticException` se o divisor for 0.
- Uma lista `historico` que armazena os últimos 5 resultados.
- Um método `getHistorico()`.

---

## Exercício 8 — Estatísticas de Array

Dado um array de inteiros `{23, 45, 12, 67, 89, 34, 56, 78, 90, 11}`:
1. Encontre a soma.
2. Encontre a média.
3. Encontre o mínimo e máximo.
4. Ordene o array e imprima-o.
5. Conte quantos números estão acima da média.

---

## Exercício 9 — Inversão de String e Palíndromo

Escreva uma classe `UtilStrings` com:
1. `inverter(String s)` — retorna a string invertida.
2. `ehPalindromo(String s)` — retorna `true` se a string é um palíndromo (ignorando maiúsculas e espaços).
3. `contarVogais(String s)` — conta o número de vogais.

**Teste:**
- `"racecar"` → palíndromo
- `"A man a plan a canal Panama"` → palíndromo
- `"olá"` → não é palíndromo

---

## Exercício 10 — Conta Bancária

Crie uma classe `ContaBancaria` com:
- `titular` (final), `numeroConta` (final), `saldo` (privado)
- `depositar(double valor)` — valida valor > 0
- `sacar(double valor)` — valida fundos suficientes
- `transferir(ContaBancaria destino, double valor)` — transfere fundos entre contas
- `toString()` — imprime informações da conta

Escreva um método main que cria duas contas e realiza várias transações.

---

[← Visão Geral dos Exercícios](../README.md) | [Exercícios Intermediários →](../intermediario/README.md)
