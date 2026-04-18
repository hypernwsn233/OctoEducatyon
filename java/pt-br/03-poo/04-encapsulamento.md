# Aula 04 — Encapsulamento

## 🔒 O que é Encapsulamento?

**Encapsulamento** é a prática de:
1. **Ocultar** o estado interno de um objeto (tornando campos `private`)
2. **Expor** acesso controlado através de **métodos públicos** (getters/setters)

Pense nisso como uma cápsula: o medicamento está dentro, protegido; você interage com a casca externa.

---

## 1. Modificadores de Acesso

| Modificador | Mesma Classe | Mesmo Pacote | Subclasse | Em Qualquer Lugar |
|-------------|-------------|--------------|-----------|-------------------|
| `private` | ✅ | ❌ | ❌ | ❌ |
| (padrão) | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

---

## 2. Encapsulamento Básico

**Sem encapsulamento (má prática):**
```java
public class Pessoa {
    public String nome;
    public int idade;  // qualquer um pode definir idade = -500!
}

Pessoa p = new Pessoa();
p.idade = -500;  // Sem validação, dados inválidos!
```

**Com encapsulamento (boa prática):**
```java
public class Pessoa {
    private String nome;   // privado: oculto de fora
    private int idade;

    public Pessoa(String nome, int idade) {
        this.nome = nome;
        setIdade(idade);  // usa setter para validação
    }

    // Getter
    public String getNome() { return nome; }
    public int getIdade() { return idade; }

    // Setter com validação
    public void setNome(String nome) {
        if (nome != null && !nome.isEmpty()) {
            this.nome = nome;
        }
    }

    public void setIdade(int idade) {
        if (idade >= 0 && idade <= 150) {
            this.idade = idade;
        } else {
            throw new IllegalArgumentException("Idade deve estar entre 0 e 150");
        }
    }
}
```

---

## 3. Convenção de Nomenclatura de Getters e Setters

Java segue a **convenção JavaBeans**:
- **Getter**: `getNomeCampo()` (para boolean: `isNomeCampo()`)
- **Setter**: `setNomeCampo(valor)`

```java
public class Produto {
    private String nome;
    private double preco;
    private boolean disponivel;
    private int estoque;

    // Getters
    public String getNome() { return nome; }
    public double getPreco() { return preco; }
    public boolean isDisponivel() { return disponivel; }  // boolean usa 'is'
    public int getEstoque() { return estoque; }

    // Setters com validação
    public void setNome(String nome) {
        if (nome != null && !nome.isBlank()) {
            this.nome = nome;
        }
    }

    public void setPreco(double preco) {
        if (preco >= 0) {
            this.preco = preco;
        }
    }

    public void setEstoque(int estoque) {
        this.estoque = Math.max(0, estoque); // não pode ser negativo
    }
}
```

---

## 4. Exemplo Completo — Conta Bancária Encapsulada

```java
public class ContaBancaria {
    private final String numeroConta;
    private final String titular;
    private double saldo;
    private static final double SALDO_MINIMO = 0.0;

    public ContaBancaria(String numeroConta, String titular, double depositoInicial) {
        if (depositoInicial < 0) {
            throw new IllegalArgumentException("Depósito inicial não pode ser negativo.");
        }
        this.numeroConta = numeroConta;
        this.titular = titular;
        this.saldo = depositoInicial;
    }

    // Somente leitura (sem setter para numeroConta e titular)
    public String getNumeroConta() {
        return "****" + numeroConta.substring(numeroConta.length() - 4);
    }

    public String getTitular() { return titular; }
    public double getSaldo() { return saldo; }

    // Operações controladas
    public void depositar(double valor) {
        if (valor <= 0) throw new IllegalArgumentException("Depósito deve ser positivo.");
        saldo += valor;
        System.out.printf("Depositado R$%.2f. Saldo: R$%.2f%n", valor, saldo);
    }

    public void sacar(double valor) {
        if (valor <= 0) throw new IllegalArgumentException("Saque deve ser positivo.");
        if (saldo - valor < SALDO_MINIMO) throw new IllegalStateException("Saldo insuficiente.");
        saldo -= valor;
        System.out.printf("Sacado R$%.2f. Saldo: R$%.2f%n", valor, saldo);
    }

    @Override
    public String toString() {
        return String.format("Conta[%s, titular=%s, saldo=R$%.2f]",
            getNumeroConta(), titular, saldo);
    }
}

public class Main {
    public static void main(String[] args) {
        ContaBancaria conta = new ContaBancaria("9876543210", "Alice", 1000.0);
        conta.depositar(500.0);
        conta.sacar(200.0);
        System.out.println(conta);

        // conta.saldo = 999999;  ← ❌ Não é possível! saldo é privado.
    }
}
```

---

## 5. Java Records (Java 16+)

Para classes de dados simples imutáveis, Java tem **records** que geram automaticamente getters, `equals()`, `hashCode()` e `toString()`:

```java
public record Ponto(double x, double y) {
    // gera automaticamente: x(), y(), equals(), hashCode(), toString()
}

public record Temperatura(double celsius) {
    // Construtor compacto para validação
    public Temperatura {
        if (celsius < -273.15) {
            throw new IllegalArgumentException("Temperatura abaixo do zero absoluto!");
        }
    }

    public double paraFahrenheit() {
        return celsius * 9 / 5 + 32;
    }
}

Ponto p = new Ponto(3.0, 4.0);
System.out.println(p.x());    // 3.0
System.out.println(p);        // Ponto[x=3.0, y=4.0]
```

---

## ✅ Resumo

| Conceito | Descrição |
|---------|-----------|
| `private` | Oculta campo de fora da classe |
| Getter | Retorna o valor de um campo (`getX()`) |
| Setter | Define o valor com validação opcional (`setX(val)`) |
| Campo `final` | Não pode ser alterado após a atribuição |
| Records | Classes de dados imutáveis com métodos gerados automaticamente (Java 16+) |

---

## 🏋️ Exercícios

1. Crie uma classe `Estudante` com campos privados `nome`, `ira` (0.0–4.0) e `matricula`. Adicione validação nos setters.
2. Torne `matricula` somente leitura (definida apenas no construtor, sem setter).
3. Crie uma classe `Temperatura` com campo `celsius`. Adicione `paraFahrenheit()` e `paraKelvin()`.
4. Reescreva `Temperatura` como um Java `record` (Java 16+).

---

[← Anterior: Polimorfismo](03-polimorfismo.md) | [Próximo: Abstração e Interfaces →](05-abstracao-e-interfaces.md)
