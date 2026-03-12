# Aula 01 — Classes e Objetos

## 🏗️ O que é uma Classe?

Uma **classe** é um modelo (template) para criar objetos. Ela define:
- **Campos** (atributos/dados): o que o objeto *tem*
- **Métodos** (comportamento): o que o objeto *faz*
- **Construtores**: como o objeto é *criado*

## 🔵 O que é um Objeto?

Um **objeto** é uma instância de uma classe — uma entidade específica criada a partir do modelo.

---

## 1. Definindo uma Classe

```java
public class Pessoa {
    // Campos (variáveis de instância)
    String nome;
    int idade;
    String email;

    // Construtor
    public Pessoa(String nome, int idade, String email) {
        this.nome = nome;
        this.idade = idade;
        this.email = email;
    }

    // Método
    public void apresentar() {
        System.out.println("Olá! Sou " + nome + ", tenho " + idade + " anos.");
    }

    // Método com valor de retorno
    public boolean ehAdulto() {
        return idade >= 18;
    }
}
```

---

## 2. Criando Objetos

```java
public class Main {
    public static void main(String[] args) {
        // Criar objetos usando o construtor
        Pessoa alice = new Pessoa("Alice", 30, "alice@exemplo.com");
        Pessoa bob = new Pessoa("Bob", 16, "bob@exemplo.com");

        // Acessar campos
        System.out.println(alice.nome);   // Alice
        System.out.println(bob.idade);    // 16

        // Chamar métodos
        alice.apresentar();  // Olá! Sou Alice, tenho 30 anos.
        bob.apresentar();    // Olá! Sou Bob, tenho 16 anos.

        System.out.println(alice.ehAdulto()); // true
        System.out.println(bob.ehAdulto());   // false
    }
}
```

---

## 3. Construtores

Um **construtor** é um método especial que inicializa um objeto. Ele tem:
- O **mesmo nome** da classe
- **Sem tipo de retorno** (nem `void`)

### Sobrecarga de Construtores
Uma classe pode ter **múltiplos construtores** com listas de parâmetros diferentes:

```java
public class Retangulo {
    double largura;
    double altura;

    // Construtor sem argumentos (cria um quadrado unitário)
    public Retangulo() {
        this.largura = 1.0;
        this.altura = 1.0;
    }

    // Construtor para quadrado
    public Retangulo(double lado) {
        this.largura = lado;
        this.altura = lado;
    }

    // Construtor completo
    public Retangulo(double largura, double altura) {
        this.largura = largura;
        this.altura = altura;
    }

    public double area() {
        return largura * altura;
    }
}
```

---

## 4. A Palavra-chave `this`

`this` refere-se ao **objeto atual**:

```java
public class Estudante {
    String nome;
    int nota;

    public Estudante(String nome, int nota) {
        this.nome = nome;   // 'this.nome' é o campo; 'nome' é o parâmetro
        this.nota = nota;
    }

    // Chamando outro construtor a partir de um construtor
    public Estudante(String nome) {
        this(nome, 0);  // chama Estudante(String, int) com nota = 0
    }
}
```

---

## 5. Métodos Estáticos

Pertencem à **classe** em si, não a uma instância:

```java
public class Matematica {
    // Método estático — não precisa de objeto
    public static int quadrado(int n) {
        return n * n;
    }

    public static double areaCirculo(double raio) {
        return Math.PI * raio * raio;
    }
}

// Uso:
int q = Matematica.quadrado(5);      // 25
double area = Matematica.areaCirculo(3.0); // 28.274...
```

---

## 6. Exemplo Completo — Conta Bancária

```java
public class ContaBancaria {
    private String titular;
    private double saldo;
    private static int totalContas = 0;

    public ContaBancaria(String titular, double saldoInicial) {
        this.titular = titular;
        this.saldo = saldoInicial;
        totalContas++;
    }

    public void depositar(double valor) {
        if (valor > 0) saldo += valor;
    }

    public boolean sacar(double valor) {
        if (valor > 0 && valor <= saldo) {
            saldo -= valor;
            return true;
        }
        return false;
    }

    public String getTitular() { return titular; }
    public double getSaldo() { return saldo; }
    public static int getTotalContas() { return totalContas; }

    @Override
    public String toString() {
        return String.format("Conta[%s, R$%.2f]", titular, saldo);
    }
}

public class Main {
    public static void main(String[] args) {
        ContaBancaria c1 = new ContaBancaria("Alice", 1000.0);
        ContaBancaria c2 = new ContaBancaria("Bob", 500.0);

        c1.depositar(250.0);
        c1.sacar(100.0);

        System.out.println(c1); // Conta[Alice, R$1150.00]
        System.out.println(c2); // Conta[Bob, R$500.00]
        System.out.println("Total de contas: " + ContaBancaria.getTotalContas()); // 2
    }
}
```

---

## ✅ Resumo

| Conceito | Descrição |
|---------|-----------|
| Classe | Modelo para objetos |
| Objeto | Instância de uma classe |
| Campo | Dado armazenado em um objeto |
| Método | Comportamento de um objeto |
| Construtor | Inicializa um novo objeto |
| `this` | Referência ao objeto atual |
| `static` | Pertence à classe, não a uma instância |

---

## 🏋️ Exercícios

1. Crie uma classe `Circulo` com um campo `raio`. Adicione métodos `area()` e `perimetro()`.
2. Crie uma classe `Livro` com `titulo`, `autor` e `paginas`. Adicione um método `resumo()`.
3. Adicione sobrecarga de construtor ao `Livro`: um com todos os campos, outro apenas com `titulo` e `autor`.
4. Crie uma classe `Contador` com um campo estático que rastreia quantos objetos foram criados.

---

[← Visão Geral do Módulo](README.md) | [Próximo: Herança →](02-heranca.md)
