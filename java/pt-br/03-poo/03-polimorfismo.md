# Aula 03 — Polimorfismo

## 🎭 O que é Polimorfismo?

**Polimorfismo** (do grego: "muitas formas") permite que objetos de diferentes classes sejam tratados como objetos de uma superclasse comum. O método correto é selecionado em tempo de execução com base no tipo real.

Dois tipos:
1. **Polimorfismo em tempo de compilação** — Sobrecarga de Método (Overloading)
2. **Polimorfismo em tempo de execução** — Sobrescrita de Método (Overriding) + Upcasting

---

## 1. Sobrecarga de Método (Polimorfismo em Compilação)

Mesmo nome de método, listas de parâmetros diferentes:

```java
public class Calculadora {
    public int somar(int a, int b) {
        return a + b;
    }

    public double somar(double a, double b) {
        return a + b;
    }

    public int somar(int a, int b, int c) {
        return a + b + c;
    }

    public String somar(String a, String b) {
        return a + b;
    }
}

Calculadora calc = new Calculadora();
System.out.println(calc.somar(2, 3));           // 5
System.out.println(calc.somar(2.5, 3.7));       // 6.2
System.out.println(calc.somar(1, 2, 3));        // 6
System.out.println(calc.somar("Olá", "!"));     // Olá!
```

---

## 2. Sobrescrita de Método (Polimorfismo em Execução)

```java
public class Animal {
    public String falar() { return "..."; }
}

public class Cachorro extends Animal {
    @Override
    public String falar() { return "Au!"; }
}

public class Gato extends Animal {
    @Override
    public String falar() { return "Miau!"; }
}

public class Pato extends Animal {
    @Override
    public String falar() { return "Quac!"; }
}

public class Main {
    public static void main(String[] args) {
        // Upcasting: referência Animal aponta para Cachorro/Gato/Pato
        Animal a1 = new Cachorro();
        Animal a2 = new Gato();
        Animal a3 = new Pato();

        // Em tempo de execução, Java chama o método da classe REAL
        System.out.println(a1.falar()); // Au!
        System.out.println(a2.falar()); // Miau!
        System.out.println(a3.falar()); // Quac!

        // Polimorfismo com array
        Animal[] animais = {new Cachorro(), new Gato(), new Pato()};
        for (Animal animal : animais) {
            System.out.println(animal.falar()); // Saída diferente em cada iteração!
        }
    }
}
```

---

## 3. Exemplo do Mundo Real — Sistema de Pagamento

```java
public abstract class Pagamento {
    protected double valor;

    public Pagamento(double valor) {
        this.valor = valor;
    }

    public abstract void processar();

    public void recibo() {
        System.out.printf("Pagamento de R$%.2f processado.%n", valor);
    }
}

public class CartaoCredito extends Pagamento {
    private String numeroCartao;

    public CartaoCredito(double valor, String numeroCartao) {
        super(valor);
        this.numeroCartao = numeroCartao;
    }

    @Override
    public void processar() {
        System.out.println("Processando cartão de crédito final: " +
            numeroCartao.substring(numeroCartao.length() - 4));
        recibo();
    }
}

public class Pix extends Pagamento {
    private String chavePix;

    public Pix(double valor, String chavePix) {
        super(valor);
        this.chavePix = chavePix;
    }

    @Override
    public void processar() {
        System.out.println("Processando PIX para chave: " + chavePix);
        recibo();
    }
}

public class Boleto extends Pagamento {
    public Boleto(double valor) {
        super(valor);
    }

    @Override
    public void processar() {
        System.out.println("Gerando boleto bancário...");
        recibo();
    }
}

// Funciona com QUALQUER tipo de pagamento!
public class Caixa {
    public static void finalizar(Pagamento pagamento) {
        pagamento.processar();
    }

    public static void main(String[] args) {
        finalizar(new CartaoCredito(199.90, "4111111111111234"));
        finalizar(new Pix(89.90, "usuario@email.com"));
        finalizar(new Boleto(350.00));
    }
}
```

---

## 4. Downcasting

Conversão de uma referência de superclasse de volta para a subclasse específica:

```java
Animal animal = new Cachorro();

// Verificar tipo antes de fazer downcast (evita ClassCastException)
if (animal instanceof Cachorro) {
    Cachorro cachorro = (Cachorro) animal;
    cachorro.latir();
}

// Java 16+ correspondência de padrão (mais limpo)
if (animal instanceof Cachorro c) {
    c.latir();
}
```

---

## ✅ Resumo

| Conceito | Quando | Resolvido |
|---------|--------|-----------|
| Sobrecarga | Mesma classe, parâmetros diferentes | Compilação |
| Sobrescrita | Subclasse redefine método do pai | Execução |
| Upcasting | Subclasse → referência Superclasse | Automático (seguro) |
| Downcasting | Ref. Superclasse → Subclasse | Manual, precisa de `instanceof` |

---

## 🏋️ Exercícios

1. Crie uma classe `Notificacao` com um método `enviar()`. Subclasse em `EmailNotificacao`, `SMSNotificacao` e `PushNotificacao`, cada uma com seu próprio comportamento. Escreva um laço para enviar todas as notificações.
2. Crie uma hierarquia de `MediaPlayer`: `Midia`, `ArquivoAudio`, `ArquivoVideo`. `Midia` tem um método `reproduzir()`. Sobrescreva-o nas subclasses.

---

[← Anterior: Herança](02-heranca.md) | [Próximo: Encapsulamento →](04-encapsulamento.md)
