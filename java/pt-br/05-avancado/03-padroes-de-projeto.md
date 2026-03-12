# Aula 03 — Padrões de Projeto

## 🏗️ O que são Padrões de Projeto?

**Padrões de projeto** são soluções reutilizáveis para problemas que ocorrem frequentemente no design de software. São modelos, não código — você os adapta à sua situação.

Categorias:
- **Criacionais** — mecanismos de criação de objetos
- **Estruturais** — composição de objetos
- **Comportamentais** — comunicação entre objetos

---

## 1. Singleton (Criacional)

**Propósito:** Garantir que uma classe tenha apenas uma instância e fornecer acesso global a ela.

```java
public class ConfiguracaoApp {
    private static ConfiguracaoApp instancia;

    private String urlBanco;
    private int maxConexoes;

    // Construtor privado impede instanciação externa
    private ConfiguracaoApp() {
        urlBanco = "jdbc:postgresql://localhost/minhadb";
        maxConexoes = 10;
    }

    // Thread-safe com verificação dupla
    public static ConfiguracaoApp getInstancia() {
        if (instancia == null) {
            synchronized (ConfiguracaoApp.class) {
                if (instancia == null) {
                    instancia = new ConfiguracaoApp();
                }
            }
        }
        return instancia;
    }

    public String getUrlBanco() { return urlBanco; }
    public int getMaxConexoes() { return maxConexoes; }
}

// Uso:
ConfiguracaoApp config = ConfiguracaoApp.getInstancia();
ConfiguracaoApp mesmoConfig = ConfiguracaoApp.getInstancia();
System.out.println(config == mesmoConfig); // true — mesmo objeto!
```

---

## 2. Factory Method (Criacional)

**Propósito:** Criar objetos sem especificar a classe exata.

```java
public abstract class Notificacao {
    public abstract void enviar(String mensagem);

    // Método Factory
    public static Notificacao criar(String tipo) {
        return switch (tipo.toLowerCase()) {
            case "email" -> new NotificacaoEmail();
            case "sms" -> new NotificacaoSMS();
            case "push" -> new NotificacaoPush();
            default -> throw new IllegalArgumentException("Tipo desconhecido: " + tipo);
        };
    }
}

public class NotificacaoEmail extends Notificacao {
    @Override
    public void enviar(String mensagem) {
        System.out.println("Email: " + mensagem);
    }
}

public class NotificacaoSMS extends Notificacao {
    @Override
    public void enviar(String mensagem) {
        System.out.println("SMS: " + mensagem);
    }
}

// Uso:
Notificacao n = Notificacao.criar("email");
n.enviar("Seu pedido está pronto!"); // Email: Seu pedido está pronto!
```

---

## 3. Builder (Criacional)

**Propósito:** Construir objetos complexos passo a passo.

```java
public class Pizza {
    private final String tamanho;
    private final String massa;
    private final String molho;
    private final boolean queijo;
    private final boolean pepperoni;
    private final boolean cogumelo;

    private Pizza(Construtor construtor) {
        this.tamanho = construtor.tamanho;
        this.massa = construtor.massa;
        this.molho = construtor.molho;
        this.queijo = construtor.queijo;
        this.pepperoni = construtor.pepperoni;
        this.cogumelo = construtor.cogumelo;
    }

    @Override
    public String toString() {
        return String.format("Pizza[%s, massa=%s, molho=%s, queijo=%b, pepperoni=%b]",
            tamanho, massa, molho, queijo, pepperoni);
    }

    public static class Construtor {
        private final String tamanho;
        private final String massa;
        private String molho = "tomate";
        private boolean queijo = true;
        private boolean pepperoni = false;
        private boolean cogumelo = false;

        public Construtor(String tamanho, String massa) {
            this.tamanho = tamanho;
            this.massa = massa;
        }

        public Construtor molho(String molho) { this.molho = molho; return this; }
        public Construtor queijo(boolean val) { this.queijo = val; return this; }
        public Construtor pepperoni() { this.pepperoni = true; return this; }
        public Construtor cogumelo() { this.cogumelo = true; return this; }

        public Pizza construir() { return new Pizza(this); }
    }
}

// Uso:
Pizza pizza = new Pizza.Construtor("Grande", "fina")
    .molho("bbq")
    .pepperoni()
    .cogumelo()
    .construir();
System.out.println(pizza);
```

---

## 4. Observer (Comportamental)

**Propósito:** Definir uma dependência um-para-muitos. Quando um muda, todos os dependentes são notificados.

```java
import java.util.*;

public interface Observador {
    void atualizar(String evento, Object dados);
}

public class BarramentoEventos {
    private Map<String, List<Observador>> ouvintes = new HashMap<>();

    public void assinar(String tipoEvento, Observador obs) {
        ouvintes.computeIfAbsent(tipoEvento, k -> new ArrayList<>()).add(obs);
    }

    public void publicar(String tipoEvento, Object dados) {
        List<Observador> lista = ouvintes.getOrDefault(tipoEvento, Collections.emptyList());
        for (Observador obs : lista) obs.atualizar(tipoEvento, dados);
    }
}

// Uso:
BarramentoEventos bus = new BarramentoEventos();
bus.assinar("usuario.cadastrado", (e, d) -> System.out.println("Email enviado para: " + d));
bus.assinar("usuario.cadastrado", (e, d) -> System.out.println("LOG: " + e + " - " + d));

bus.publicar("usuario.cadastrado", "alice@exemplo.com");
```

---

## 5. Strategy (Comportamental)

**Propósito:** Definir uma família de algoritmos, encapsular cada um e torná-los intercambiáveis.

```java
public interface EstrategiaOrdenacao {
    void ordenar(int[] array);
}

public class BubbleSort implements EstrategiaOrdenacao {
    @Override
    public void ordenar(int[] arr) {
        // implementação do bubble sort
        java.util.Arrays.sort(arr); // simplificado para demo
        System.out.println("Ordenado com BubbleSort");
    }
}

public class OrdenadorRapido implements EstrategiaOrdenacao {
    @Override
    public void ordenar(int[] arr) {
        java.util.Arrays.sort(arr);
        System.out.println("Ordenado com QuickSort");
    }
}

public class Ordenador {
    private EstrategiaOrdenacao estrategia;

    public Ordenador(EstrategiaOrdenacao estrategia) {
        this.estrategia = estrategia;
    }

    public void setEstrategia(EstrategiaOrdenacao estrategia) {
        this.estrategia = estrategia;
    }

    public void ordenar(int[] array) { estrategia.ordenar(array); }
}

// Uso:
int[] dados = {64, 25, 12, 22, 11};
Ordenador ordenador = new Ordenador(new BubbleSort());
ordenador.ordenar(dados); // Ordenado com BubbleSort

ordenador.setEstrategia(new OrdenadorRapido());
ordenador.ordenar(dados); // Ordenado com QuickSort

// Ou com lambda!
ordenador.setEstrategia(arr -> java.util.Arrays.sort(arr));
```

---

## ✅ Resumo

| Padrão | Tipo | Use Quando |
|--------|------|-----------|
| Singleton | Criacional | Precisa de exatamente uma instância |
| Factory Method | Criacional | Criar objetos sem conhecer a classe exata |
| Builder | Criacional | Objeto complexo com muitos parâmetros opcionais |
| Observer | Comportamental | Notificação de eventos um-para-muitos |
| Strategy | Comportamental | Trocar algoritmos em tempo de execução |

---

## 🏋️ Exercícios

1. Implemente um `LoggerSingleton` que suporta `log(String msg)` e armazena logs em memória.
2. Use o padrão Builder para criar uma classe `RequisicaoHttp` (url, método, cabeçalhos, corpo, timeout).
3. Implemente um sistema de eventos simples usando Observer: suporte eventos de `clique` e `hover`.
4. Implemente o padrão Strategy para compressão de texto.

---

[← Anterior: Lambda e Streams](02-lambda-e-streams.md) | [Próximo: JVM e Memória →](04-jvm-e-memoria.md)
