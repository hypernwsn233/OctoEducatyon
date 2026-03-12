# Aula 05 — Abstração e Interfaces

## 🎨 Abstração

**Abstração** significa ocultar a complexidade da implementação e expor apenas o que é relevante. Em Java, a abstração é alcançada através de:
1. **Classes abstratas**
2. **Interfaces**

---

## 1. Classes Abstratas

Uma **classe abstrata** não pode ser instanciada diretamente. Pode conter:
- Métodos abstratos (sem corpo — subclasses DEVEM implementá-los)
- Métodos concretos (com corpo — comportamento padrão compartilhado)
- Campos e construtores

```java
public abstract class Forma {
    protected String cor;

    public Forma(String cor) {
        this.cor = cor;
    }

    // Método abstrato: sem corpo, deve ser sobrescrito
    public abstract double area();
    public abstract double perimetro();

    // Método concreto: comportamento compartilhado
    public void imprimirInfo() {
        System.out.printf("%s [cor=%s, área=%.2f, perímetro=%.2f]%n",
            getClass().getSimpleName(), cor, area(), perimetro());
    }
}

public class Circulo extends Forma {
    private double raio;

    public Circulo(double raio, String cor) {
        super(cor);
        this.raio = raio;
    }

    @Override
    public double area() { return Math.PI * raio * raio; }

    @Override
    public double perimetro() { return 2 * Math.PI * raio; }
}

public class Retangulo extends Forma {
    private double largura, altura;

    public Retangulo(double largura, double altura, String cor) {
        super(cor);
        this.largura = largura;
        this.altura = altura;
    }

    @Override
    public double area() { return largura * altura; }

    @Override
    public double perimetro() { return 2 * (largura + altura); }
}

// Uso:
Forma c = new Circulo(5.0, "vermelho");
Forma r = new Retangulo(4.0, 6.0, "azul");

c.imprimirInfo(); // Circulo [cor=vermelho, área=78.54, perímetro=31.42]
r.imprimirInfo(); // Retangulo [cor=azul, área=24.00, perímetro=20.00]
```

---

## 2. Interfaces

Uma **interface** é um contrato puro — define O QUE uma classe pode fazer, não COMO.

- Todos os métodos são implicitamente `public abstract` (a menos que sejam `default` ou `static`)
- Uma classe pode implementar **múltiplas** interfaces
- Use a palavra-chave `implements`

```java
public interface Desenhavel {
    void desenhar();
}

public interface Redimensionavel {
    void redimensionar(double fator);
}

// Implementando múltiplas interfaces
public class Quadrado implements Desenhavel, Redimensionavel {
    private double lado;

    public Quadrado(double lado) {
        this.lado = lado;
    }

    @Override
    public void desenhar() {
        System.out.println("Desenhando quadrado com lado " + lado);
    }

    @Override
    public void redimensionar(double fator) {
        this.lado *= fator;
    }
}
```

---

## 3. Interface vs Classe Abstrata

| Característica | Interface | Classe Abstrata |
|----------------|-----------|-----------------|
| Instanciação | ❌ Não | ❌ Não |
| Herança múltipla | ✅ Sim (implements vários) | ❌ Não (extends um) |
| Campos | Somente constantes | Qualquer tipo |
| Construtores | ❌ Não | ✅ Sim |
| Tipos de método | abstract, default, static | abstract, concreto |
| Use quando | Definindo um contrato/capacidade | Compartilhando implementação base |

---

## 4. Métodos Default e Static em Interfaces (Java 8+)

```java
public interface Logger {
    void log(String mensagem); // abstrato

    // Método default: fornece implementação padrão
    default void logInfo(String mensagem) {
        log("[INFO] " + mensagem);
    }

    default void logErro(String mensagem) {
        log("[ERRO] " + mensagem);
    }

    // Método static: utilitário
    static String formatarMensagem(String nivel, String msg) {
        return "[" + nivel + "] " + msg;
    }
}

public class LoggerConsole implements Logger {
    @Override
    public void log(String mensagem) {
        System.out.println(mensagem);
    }
}

Logger logger = new LoggerConsole();
logger.logInfo("Aplicativo iniciado");     // [INFO] Aplicativo iniciado
logger.logErro("Arquivo não encontrado");  // [ERRO] Arquivo não encontrado
```

---

## 5. Interfaces Funcionais (Java 8+)

Uma interface com **exatamente um método abstrato** é uma **interface funcional** e pode ser usada com lambdas:

```java
@FunctionalInterface
public interface OperacaoMatematica {
    int operar(int a, int b);
}

// Expressão lambda implementa a interface
OperacaoMatematica somar = (a, b) -> a + b;
OperacaoMatematica multiplicar = (a, b) -> a * b;

System.out.println(somar.operar(5, 3));       // 8
System.out.println(multiplicar.operar(5, 3)); // 15
```

---

## 6. Exemplo do Mundo Real — Sistema de Plugins

```java
public interface Plugin {
    String getNome();
    void inicializar();
    void executar(String entrada);
    void encerrar();
}

public class PluginCriptografia implements Plugin {
    @Override public String getNome() { return "Plugin de Criptografia"; }
    @Override public void inicializar() { System.out.println(getNome() + " inicializado."); }

    @Override
    public void executar(String entrada) {
        StringBuilder sb = new StringBuilder();
        for (char c : entrada.toCharArray()) {
            sb.append((char)(c + 3)); // Cifra de César simples
        }
        System.out.println("Criptografado: " + sb);
    }

    @Override public void encerrar() { System.out.println(getNome() + " encerrado."); }
}

// Gerenciador de Plugins
public class GerenciadorPlugins {
    private java.util.List<Plugin> plugins = new java.util.ArrayList<>();

    public void registrar(Plugin p) { plugins.add(p); p.inicializar(); }
    public void executarTodos(String entrada) { for (Plugin p : plugins) p.executar(entrada); }
    public void encerrarTodos() { for (Plugin p : plugins) p.encerrar(); }
}
```

---

## ✅ Resumo

| Conceito | Pontos Chave |
|---------|-------------|
| Classe abstrata | Não pode instanciar; mistura abstract + concreto |
| Interface | Contrato puro; múltipla implementação possível |
| Método `default` | Método de interface com corpo (Java 8+) |
| Método `static` | Método utilitário de interface (Java 8+) |
| Interface Funcional | Um método abstrato; usável com lambdas |

---

## 🏋️ Exercícios

1. Crie uma interface `Voador` com `decolagem()`, `voar()` e `pousar()`. Implemente-a em `Aviao` e `Passaro`.
2. Crie uma classe abstrata `ConexaoBancoDados` com métodos abstratos `conectar()` e `desconectar()`. Implemente `ConexaoMySQL` e `ConexaoPostgreSQL`.
3. Crie uma interface funcional `Ordenavel` com `comparar(int a, int b): int`. Use uma lambda para ordenar um array de inteiros.

---

[← Anterior: Encapsulamento](04-encapsulamento.md) | [Próximo Módulo: Intermediário →](../04-intermediario/README.md)
