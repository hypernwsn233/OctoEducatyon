# Aula 01 — Variáveis e Tipos de Dados

## 📦 Variáveis

Uma **variável** é um contêiner nomeado que armazena um valor. Em Java, você deve declarar o tipo de uma variável antes de usá-la.

**Sintaxe:**
```java
tipo nomeVariavel = valor;
```

**Exemplos:**
```java
int idade = 25;
double preco = 19.99;
String nome = "Alice";
boolean ativo = true;
```

---

## 🔢 Tipos de Dados Primitivos

Java tem **8 tipos de dados primitivos** embutidos na linguagem:

| Tipo | Tamanho | Intervalo | Exemplo |
|------|---------|-----------|---------|
| `byte` | 8 bits | -128 a 127 | `byte b = 100;` |
| `short` | 16 bits | -32.768 a 32.767 | `short s = 1000;` |
| `int` | 32 bits | ~-2,1 bilhões a ~2,1 bilhões | `int i = 42;` |
| `long` | 64 bits | Intervalo muito grande | `long l = 10000000000L;` |
| `float` | 32 bits | ~6-7 casas decimais | `float f = 3.14f;` |
| `double` | 64 bits | ~15-16 casas decimais | `double d = 3.14159;` |
| `char` | 16 bits | Caractere Unicode | `char c = 'A';` |
| `boolean` | 1 bit | `true` ou `false` | `boolean flag = true;` |

> ⚠️ Atenção: literais `long` precisam do sufixo `L`. Literais `float` precisam do sufixo `f`.

---

## 💡 Exemplos de Código

### Tipos Inteiros
```java
public class TiposInteiros {
    public static void main(String[] args) {
        byte pequeno = 100;
        short medio = 32000;
        int padrao = 2_000_000;       // sublinhados para legibilidade
        long grande = 9_000_000_000L; // sufixo L obrigatório

        System.out.println("byte: " + pequeno);
        System.out.println("short: " + medio);
        System.out.println("int: " + padrao);
        System.out.println("long: " + grande);
    }
}
```

### Tipos de Ponto Flutuante
```java
public class TiposDecimais {
    public static void main(String[] args) {
        float pi_float = 3.14f;         // sufixo f obrigatório
        double pi_double = 3.14159265;  // mais preciso

        System.out.println("float:  " + pi_float);
        System.out.println("double: " + pi_double);

        // Cuidado com precisão de ponto flutuante!
        System.out.println(0.1 + 0.2);  // Imprime: 0.30000000000000004
    }
}
```

---

## 📝 Tipos de Referência

Tudo mais em Java é um **tipo de referência** (objetos). O mais importante para iniciantes é `String`.

```java
public class TiposReferencia {
    public static void main(String[] args) {
        // String é um objeto (tipo de referência)
        String saudacao = "Olá, Java!";
        String vazia = "";          // string vazia
        String nula = null;         // sem referência (nulo)

        System.out.println(saudacao);
        System.out.println(saudacao.length());      // 10
        System.out.println(saudacao.toUpperCase()); // OLÁ, JAVA!
    }
}
```

---

## 🔄 Conversão de Tipos (Type Casting)

### Widening (Implícita) — segura, sem perda de dados
```java
int meuInt = 100;
long meuLong = meuInt;     // int → long (automático)
double meuDouble = meuInt; // int → double (automático)

System.out.println(meuLong);   // 100
System.out.println(meuDouble); // 100.0
```

### Narrowing (Explícita) — pode perder dados
```java
double preco = 9.99;
int truncado = (int) preco;  // cast explícito, perde .99

System.out.println(truncado); // 9

long numGrande = 1234567890123L;
int menor = (int) numGrande;   // possível perda de dados!
System.out.println(menor);      // resultado imprevisível
```

---

## 📌 `var` — Inferência de Tipo Local (Java 10+)

A partir do Java 10, você pode usar `var` para deixar o compilador inferir o tipo:

```java
public class ExemploVar {
    public static void main(String[] args) {
        var mensagem = "Olá!";  // inferido como String
        var contador = 42;      // inferido como int
        var preco = 9.99;       // inferido como double

        System.out.println(mensagem);
        System.out.println(contador);
        System.out.println(preco);
    }
}
```

> ⚠️ `var` só pode ser usado para **variáveis locais** (dentro de métodos). Não pode ser usado para campos ou parâmetros de métodos.

---

## 📏 Constantes (`final`)

Use `final` para declarar uma constante — seu valor não pode ser alterado após a atribuição.

```java
public class Constantes {
    // Convenção: UPPER_SNAKE_CASE para constantes
    static final double PI = 3.14159265;
    static final int MAX_USUARIOS = 1000;

    public static void main(String[] args) {
        System.out.println("PI = " + PI);
        System.out.println("Máx. usuários: " + MAX_USUARIOS);

        // PI = 3.0; // ❌ Erro de compilação: não pode atribuir à variável final
    }
}
```

---

## 🔑 Regras de Nomenclatura de Variáveis

**Regras (obrigatórias):**
- Deve começar com uma letra, `$`, ou `_`
- Não pode usar palavras reservadas do Java (`int`, `class`, `public`, etc.)
- Sensível a maiúsculas (`idade` ≠ `Idade`)

**Convenções (recomendadas):**
- Use `camelCase` para variáveis e métodos: `meuNomeVariavel`
- Use `PascalCase` para classes: `MinhaClasse`
- Use `UPPER_SNAKE_CASE` para constantes: `VALOR_MAXIMO`

```java
// ✅ Bons nomes
int idadeEstudante = 20;
String primeiroNome = "João";
double saldoConta = 1500.75;

// ❌ Nomes ruins
int x = 20;           // não descritivo
String pn = "João";   // abreviação pouco clara
int 1oNumero = 5;     // começa com dígito (inválido!)
```

---

## ✅ Resumo

| Conceito | Ponto Chave |
|---------|-------------|
| Tipos primitivos | 8 tipos: byte, short, int, long, float, double, char, boolean |
| Tipos de referência | Objetos (String, arrays, classes personalizadas) |
| Conversão de tipos | Widening é automática; narrowing requer cast explícito |
| `var` | Inferência de tipo para variáveis locais (Java 10+) |
| `final` | Declara uma constante (valor não pode mudar) |

---

## 🏋️ Exercícios

1. Declare variáveis de cada tipo primitivo e imprima-as.
2. Converta um valor `double` de `7.85` para `int` e imprima ambos os valores.
3. Crie um programa que calcula a área de um círculo (área = π × r²) usando `final` para π.
4. Use `var` para declarar três variáveis de tipos diferentes.

---

[← Visão Geral do Módulo](README.md) | [Próximo: Operadores →](02-operadores.md)
