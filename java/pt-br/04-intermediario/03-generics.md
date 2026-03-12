# Aula 03 — Generics

## 🧩 O que são Generics?

**Generics** permitem escrever classes, interfaces e métodos que funcionam com **qualquer tipo**, enquanto fornecem segurança de tipo em tempo de compilação. Eles eliminam a necessidade de casting e ajudam a detectar erros de tipo em tempo de compilação.

---

## 1. Por que usar Generics?

**Sem generics (modo antigo):**
```java
ArrayList lista = new ArrayList();
lista.add("Olá");
lista.add(42);

// Precisa de cast — pode gerar ClassCastException em tempo de execução!
String s = (String) lista.get(1); // ❌ Erro em runtime
```

**Com generics:**
```java
ArrayList<String> lista = new ArrayList<>();
lista.add("Olá");
// lista.add(42);  // ❌ Erro de compilação — detectado cedo!

String s = lista.get(0); // Sem cast necessário, type-safe!
```

---

## 2. Classes Genéricas

```java
// T é um parâmetro de tipo — pode ser qualquer tipo
public class Caixa<T> {
    private T conteudo;

    public Caixa(T conteudo) {
        this.conteudo = conteudo;
    }

    public T getConteudo() { return conteudo; }

    @Override
    public String toString() {
        return "Caixa[" + conteudo + "]";
    }
}

Caixa<String> caixaString = new Caixa<>("Olá");
Caixa<Integer> caixaInt = new Caixa<>(42);

System.out.println(caixaString.getConteudo()); // Olá
System.out.println(caixaInt.getConteudo());    // 42
System.out.println(caixaInt);                  // Caixa[42]
```

---

## 3. Métodos Genéricos

```java
public class MetodosGenericos {
    public static <T> void imprimirArray(T[] array) {
        for (T elemento : array) {
            System.out.print(elemento + " ");
        }
        System.out.println();
    }

    public static <T extends Comparable<T>> T encontrarMaximo(T[] array) {
        T max = array[0];
        for (T item : array) {
            if (item.compareTo(max) > 0) {
                max = item;
            }
        }
        return max;
    }

    public static void main(String[] args) {
        Integer[] nums = {3, 1, 4, 1, 5, 9, 2, 6};
        String[] palavras = {"banana", "maçã", "cereja"};

        imprimirArray(nums);    // 3 1 4 1 5 9 2 6
        imprimirArray(palavras); // banana maçã cereja

        System.out.println(encontrarMaximo(nums));    // 9
        System.out.println(encontrarMaximo(palavras)); // maçã
    }
}
```

---

## 4. Múltiplos Parâmetros de Tipo

```java
public class Par<K, V> {
    private K chave;
    private V valor;

    public Par(K chave, V valor) {
        this.chave = chave;
        this.valor = valor;
    }

    public K getChave() { return chave; }
    public V getValor() { return valor; }

    @Override
    public String toString() { return "(" + chave + ", " + valor + ")"; }
}

Par<String, Integer> nomeIdade = new Par<>("Alice", 30);
Par<Integer, String> idNome = new Par<>(101, "Produto A");

System.out.println(nomeIdade);  // (Alice, 30)
System.out.println(idNome);     // (101, Produto A)
```

---

## 5. Parâmetros de Tipo Limitados

```java
// T deve ser Number ou subclasse de Number
public class Estatisticas<T extends Number> {
    private T[] dados;

    public Estatisticas(T[] dados) { this.dados = dados; }

    public double soma() {
        double total = 0;
        for (T item : dados) {
            total += item.doubleValue();
        }
        return total;
    }

    public double media() { return soma() / dados.length; }
}

Estatisticas<Integer> eInt = new Estatisticas<>(new Integer[]{1, 2, 3, 4, 5});
System.out.println(eInt.media()); // 3.0
```

---

## 6. Wildcards

### Wildcard Ilimitado `<?>`
```java
public static void imprimirLista(List<?> lista) {
    for (Object item : lista) System.out.print(item + " ");
    System.out.println();
}
```

### Wildcard com Limite Superior `<? extends T>` — somente leitura
```java
public static double somarLista(List<? extends Number> lista) {
    double soma = 0;
    for (Number n : lista) soma += n.doubleValue();
    return soma;
}
```

---

## ✅ Resumo

| Conceito | Sintaxe | Propósito |
|---------|---------|-----------|
| Classe genérica | `class Caixa<T>` | Classe type-safe |
| Método genérico | `<T> void metodo(T t)` | Método type-safe |
| Tipo limitado | `<T extends Number>` | Restringir tipos permitidos |
| Wildcard | `List<?>` | Tipo desconhecido |

---

## 🏋️ Exercícios

1. Crie uma classe genérica `Pilha<T>` com `push()`, `pop()`, `peek()` e `isEmpty()`.
2. Escreva um método genérico `trocar(T[] arr, int i, int j)` que troca dois elementos.
3. Crie um `Par<A, B>` genérico e um método que inverte a chave e o valor.
4. Escreva um método genérico `filtrar` que recebe uma `List<T>` e um `Predicate<T>` e retorna apenas os elementos correspondentes.

---

[← Anterior: Tratamento de Exceções](02-excecoes.md) | [Próximo: Arquivos →](04-arquivos.md)
