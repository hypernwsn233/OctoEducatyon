# Aula 04 — JVM e Modelo de Memória

## 🖥️ A Java Virtual Machine (JVM)

A **JVM** é o ambiente de tempo de execução que executa o bytecode Java. Fornece:
- **Independência de plataforma** (WORA — Escreva Uma Vez, Execute em Qualquer Lugar)
- **Gerenciamento automático de memória** (coletor de lixo)
- **Compilação JIT** (Just-In-Time para desempenho)

---

## 1. Arquitetura da JVM

```
┌─────────────────────────────────────────┐
│           Carregador de Classes          │
│   (carrega .class na memória da JVM)     │
├─────────────────────────────────────────┤
│             Áreas de Dados               │
│  ┌──────────┐  ┌──────┐  ┌──────────┐  │
│  │   Heap   │  │Stack │  │ Área do  │  │
│  │ (objetos)│  │(cada │  │  Método  │  │
│  │          │  │thread│  │ (classes)│  │
│  └──────────┘  └──────┘  └──────────┘  │
├─────────────────────────────────────────┤
│           Motor de Execução             │
│  ┌──────────────┐  ┌─────────────────┐  │
│  │ Interpretador│  │ Compilador JIT  │  │
│  └──────────────┘  └─────────────────┘  │
│  ┌──────────────┐                        │
│  │  GC (Coletor │                        │
│  │   de Lixo)   │                        │
│  └──────────────┘                        │
└─────────────────────────────────────────┘
```

---

## 2. Áreas de Memória

### Heap
- Armazena **todos os objetos** e arrays
- Compartilhada entre todas as threads
- Gerenciada pelo Coletor de Lixo
- Dividida em:
  - **Young Generation** (novos objetos): Eden + espaços Survivor
  - **Old Generation** (objetos de longa duração)
  - **Metaspace** (metadados de classes — Java 8+)

### Stack (Pilha)
- Uma por thread
- Armazena **variáveis locais** e **quadros de chamada de método**
- `StackOverflowError` se crescer demais (recursão infinita)

---

## 3. Coleta de Lixo (Garbage Collection)

Java automaticamente recupera memória de objetos não mais alcançáveis.

### Processo GC (Mark and Sweep)
1. **Mark** — percorre todas as referências a partir das raízes do GC, marca objetos alcançáveis
2. **Sweep** — recupera memória de objetos não marcados
3. **Compact** — (opcional) move objetos vivos juntos

### Algoritmos de GC

| GC | Flag JVM | Melhor Para |
|----|----------|------------|
| Serial GC | `-XX:+UseSerialGC` | CPU única, apps pequenas |
| Parallel GC | `-XX:+UseParallelGC` | Focado em throughput |
| G1 GC | `-XX:+UseG1GC` | Baixa latência, heaps grandes (padrão Java 9+) |
| ZGC | `-XX:+UseZGC` | Pausas sub-milissegundo (Java 15+) |

---

## 4. Flags de Ajuste de Memória

```bash
# Definir tamanho inicial da heap
java -Xms512m MinhaApp

# Definir tamanho máximo da heap
java -Xmx2g MinhaApp

# Definir ambos igual (recomendado para produção)
java -Xms1g -Xmx1g MinhaApp

# Habilitar log do GC (Java 9+)
java -Xlog:gc*:file=gc.log MinhaApp
```

---

## 5. Vazamentos de Memória em Java

Mesmo com GC, vazamentos de memória podem ocorrer quando referências são mantidas desnecessariamente:

```java
// ❌ Vazamento: coleção estática que cresce indefinidamente
public class CacheUsuario {
    private static List<Usuario> cache = new ArrayList<>();

    public void adicionar(Usuario usuario) {
        cache.add(usuario); // nunca removido → vazamento de memória!
    }
}

// ✅ Use WeakReference
import java.lang.ref.WeakReference;

public class CacheUsuario {
    private List<WeakReference<Usuario>> cache = new ArrayList<>();

    public void adicionar(Usuario usuario) {
        cache.add(new WeakReference<>(usuario));
    }
}
```

Causas comuns de vazamentos de memória:
- Coleções estáticas que crescem sem limites
- Recursos não fechados (streams, conexões)
- Ouvintes não removidos
- Caches de longa duração com referências fortes

---

## 6. Compilação JIT

O compilador JIT converte **bytecode executado frequentemente** em **código nativo** para máximo desempenho.

```
Bytecode
    ↓ (JVM conta invocações de método)
    ↓ (método torna-se "quente" após ~10.000 chamadas)
    ↓ Compilação JIT
Código Nativo (execução rápida!)
```

---

## 7. String Pool

Strings são armazenadas em um **String Pool** especial na heap:

```java
String a = "olá";        // armazenado no pool
String b = "olá";        // reutiliza entrada do pool
String c = new String("olá"); // cria novo objeto fora do pool

System.out.println(a == b); // true  (mesmo objeto do pool)
System.out.println(a == c); // false (c está fora do pool)

// intern: adicionar ao pool
String d = c.intern();
System.out.println(a == d); // true (d aponta para o pool)
```

---

## ✅ Resumo

| Conceito | Ponto Chave |
|---------|-------------|
| Heap | Todos os objetos; gerenciada pelo GC |
| Stack | Vars locais + quadros de chamada; uma por thread |
| GC | Recuperação automática de memória |
| JIT | Código quente compilado para nativo |
| `-Xms` / `-Xmx` | Tamanho inicial/máximo da heap |
| Vazamento de memória | Referências indesejadas impedindo o GC |
| String Pool | Pool compartilhado de literais de string |

---

## 🏋️ Exercícios

1. Crie um programa que intencionalmente causa `StackOverflowError` com recursão infinita. Entenda o stack trace.
2. Crie um programa que aloca muitos objetos e usa `System.gc()` para solicitar GC. Observe com instruções de impressão.
3. Pesquise e compare `WeakReference`, `SoftReference` e `PhantomReference` em Java.

---

[← Anterior: Padrões de Projeto](03-padroes-de-projeto.md) | [Próximo: Boas Práticas →](05-boas-praticas.md)
