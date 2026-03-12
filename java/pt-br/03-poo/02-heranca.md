# Aula 02 — Herança

## 🧬 O que é Herança?

**Herança** permite que uma classe (filha/subclasse) **herde campos e métodos** de outra classe (pai/superclasse). Isso promove **reutilização de código** e cria um relacionamento "é-um".

```
Animal (superclasse)
  ├── Cachorro (subclasse)
  ├── Gato (subclasse)
  └── Pássaro (subclasse)
```

---

## 1. Herança Básica com `extends`

```java
// Superclasse (pai)
public class Animal {
    String nome;
    int idade;

    public Animal(String nome, int idade) {
        this.nome = nome;
        this.idade = idade;
    }

    public void comer() {
        System.out.println(nome + " está comendo.");
    }

    public void dormir() {
        System.out.println(nome + " está dormindo.");
    }
}

// Subclasse (filho) — herda de Animal
public class Cachorro extends Animal {
    String raca;

    public Cachorro(String nome, int idade, String raca) {
        super(nome, idade);  // chama o construtor do pai
        this.raca = raca;
    }

    // Novo método específico de Cachorro
    public void latir() {
        System.out.println(nome + " diz: Au! Au!");
    }
}

public class Main {
    public static void main(String[] args) {
        Cachorro rex = new Cachorro("Rex", 3, "Pastor Alemão");

        // Métodos herdados de Animal
        rex.comer();   // Rex está comendo.
        rex.dormir();  // Rex está dormindo.

        // Método próprio de Cachorro
        rex.latir();   // Rex diz: Au! Au!
    }
}
```

---

## 2. A Palavra-chave `super`

`super` é usada para:
1. **Chamar o construtor do pai**: `super(args)` — deve ser a primeira instrução
2. **Acessar métodos do pai**: `super.nomeMetodo()`

```java
public class Veiculo {
    String marca;
    int ano;

    public Veiculo(String marca, int ano) {
        this.marca = marca;
        this.ano = ano;
    }

    public String descrever() {
        return marca + " (" + ano + ")";
    }
}

public class CarroEletrico extends Veiculo {
    int autonomia; // km

    public CarroEletrico(String marca, int ano, int autonomia) {
        super(marca, ano); // ← DEVE chamar o construtor do pai primeiro
        this.autonomia = autonomia;
    }

    @Override
    public String descrever() {
        return super.descrever() + " [Elétrico, autonomia: " + autonomia + " km]";
    }
}
```

---

## 3. Sobrescrita de Método (Method Overriding)

Uma subclasse pode **sobrescrever** um método do pai para fornecer sua própria implementação. Use a anotação `@Override` (recomendado):

```java
public class Forma {
    public double area() {
        return 0.0;
    }

    public void imprimirArea() {
        System.out.printf("Área: %.2f%n", area());
    }
}

public class Circulo extends Forma {
    double raio;

    public Circulo(double raio) {
        this.raio = raio;
    }

    @Override
    public double area() {
        return Math.PI * raio * raio;
    }
}

public class Retangulo extends Forma {
    double largura, altura;

    public Retangulo(double largura, double altura) {
        this.largura = largura;
        this.altura = altura;
    }

    @Override
    public double area() {
        return largura * altura;
    }
}

public class Main {
    public static void main(String[] args) {
        Forma f1 = new Circulo(5.0);
        Forma f2 = new Retangulo(4.0, 6.0);

        f1.imprimirArea(); // Área: 78.54
        f2.imprimirArea(); // Área: 24.00
    }
}
```

---

## 4. Exemplo do Mundo Real — Sistema de Funcionários

```java
public class Funcionario {
    protected String nome;
    protected double salarioBase;

    public Funcionario(String nome, double salarioBase) {
        this.nome = nome;
        this.salarioBase = salarioBase;
    }

    public double calcularPagamento() {
        return salarioBase;
    }

    @Override
    public String toString() {
        return nome + " recebe R$" + String.format("%.2f", calcularPagamento());
    }
}

public class Gerente extends Funcionario {
    private double bonus;

    public Gerente(String nome, double salarioBase, double bonus) {
        super(nome, salarioBase);
        this.bonus = bonus;
    }

    @Override
    public double calcularPagamento() {
        return salarioBase + bonus;
    }
}

public class Vendedor extends Funcionario {
    private double comissao;
    private int vendas;

    public Vendedor(String nome, double salarioBase, double comissao, int vendas) {
        super(nome, salarioBase);
        this.comissao = comissao;
        this.vendas = vendas;
    }

    @Override
    public double calcularPagamento() {
        return salarioBase + (comissao * vendas);
    }
}

public class Main {
    public static void main(String[] args) {
        Funcionario[] equipe = {
            new Funcionario("Alice", 3000),
            new Gerente("Bob", 5000, 1500),
            new Vendedor("Carol", 2000, 50.0, 30)
        };

        for (Funcionario f : equipe) {
            System.out.println(f); // Polimorfismo em ação!
        }
    }
}
```

---

## ✅ Resumo

| Conceito | Descrição |
|---------|-----------|
| `extends` | Cria uma subclasse |
| `super()` | Chama o construtor do pai |
| `@Override` | Marca um método como sobrescrito |
| `final class` | Não pode ser estendida |
| `final method` | Não pode ser sobrescrito |
| `instanceof` | Verifica o tipo do objeto |

---

## 🏋️ Exercícios

1. Crie uma superclasse `Veiculo` com campos `velocidade` e `combustivel`, depois crie `Carro` e `Moto`.
2. Sobrescreva `toString()` em todas as três classes para imprimir seus detalhes.
3. Crie um array de objetos `Veiculo` (mistura de Carros e Motos) e imprima cada um.

---

[← Anterior: Classes e Objetos](01-classes-e-objetos.md) | [Próximo: Polimorfismo →](03-polimorfismo.md)
