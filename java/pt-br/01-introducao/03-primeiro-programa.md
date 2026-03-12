# Aula 03 — Seu Primeiro Programa Java

## 🎉 Olá, Mundo!

O primeiro programa tradicional em qualquer linguagem imprime "Hello, World!" (Olá, Mundo!) na tela. Aqui está em Java:

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Olá, Mundo!");
    }
}
```

---

## 🔍 Entendendo o Código — Linha por Linha

### `public class Main`
- Todo programa Java existe dentro de uma **classe**.
- O nome da classe (`Main`) deve corresponder ao nome do arquivo (`Main.java`).
- `public` significa que essa classe é acessível de qualquer lugar.

### `public static void main(String[] args)`
- Este é o **ponto de entrada** de qualquer aplicação Java.
- A JVM procura exatamente essa assinatura de método para iniciar seu programa.
- **`public`** — acessível de qualquer lugar.
- **`static`** — pertence à classe em si, não a uma instância.
- **`void`** — este método não retorna nada.
- **`String[] args`** — aceita argumentos da linha de comando.

### `System.out.println("Olá, Mundo!");`
- `System` — uma classe Java embutida.
- `out` — o fluxo de saída padrão (seu terminal/console).
- `println` — um método que imprime texto e adiciona uma nova linha ao final.
- A string `"Olá, Mundo!"` é o que será impresso.
- O ponto e vírgula `;` encerra toda instrução em Java.

---

## 🛠️ Escrevendo, Compilando e Executando

### Método 1: Linha de Comando

**Passo 1 — Crie o arquivo:**
Crie um arquivo chamado `Main.java` com o código acima.

**Passo 2 — Compile:**
```bash
javac Main.java
```
Isso gera um arquivo chamado `Main.class` contendo bytecode.

**Passo 3 — Execute:**
```bash
java Main
```

**Saída Esperada:**
```
Olá, Mundo!
```

### Método 2: IntelliJ IDEA
1. Crie uma nova classe Java chamada `Main`.
2. Cole o código.
3. Clique no botão verde ▶️ **Run** (ou pressione `Shift+F10`).

---

## 📝 Imprimindo Texto

### `println` vs `print` vs `printf`

```java
public class ExemplosImpressao {
    public static void main(String[] args) {
        // println: imprime texto + nova linha
        System.out.println("Linha 1");
        System.out.println("Linha 2");

        // print: imprime texto SEM nova linha
        System.out.print("Mesma ");
        System.out.print("Linha");
        System.out.println(); // apenas uma nova linha

        // printf: saída formatada (como em C)
        String nome = "Alice";
        int idade = 30;
        System.out.printf("Nome: %s, Idade: %d%n", nome, idade);
    }
}
```

**Saída:**
```
Linha 1
Linha 2
Mesma Linha
Nome: Alice, Idade: 30
```

---

## 💬 Comentários

Comentários são notas no código-fonte que o compilador ignora.

```java
public class ExemploComentarios {
    public static void main(String[] args) {
        // Este é um comentário de uma linha

        /*
         * Este é um
         * comentário de múltiplas linhas
         */

        /**
         * Este é um comentário Javadoc.
         * Usado para gerar documentação da API.
         * @param args argumentos da linha de comando
         */

        System.out.println("Comentários não afetam a execução!");
    }
}
```

---

## 📦 Estrutura de um Arquivo Java

Um arquivo-fonte Java segue esta estrutura:

```java
// 1. Declaração de pacote (opcional)
package com.exemplo.meuapp;

// 2. Declarações de importação (opcional)
import java.util.Scanner;

// 3. Declaração da classe
public class MinhaClasse {

    // 4. Campos (variáveis de nível de classe)
    private String nome;

    // 5. Construtor
    public MinhaClasse(String nome) {
        this.nome = nome;
    }

    // 6. Métodos
    public void cumprimentar() {
        System.out.println("Olá, " + nome + "!");
    }

    // 7. Método main (ponto de entrada)
    public static void main(String[] args) {
        MinhaClasse obj = new MinhaClasse("Aprendiz Java");
        obj.cumprimentar();
    }
}
```

---

## 🧪 Prática: Olá Mundo Interativo

Vamos tornar o programa interativo usando a classe `Scanner` para ler a entrada do usuário:

```java
import java.util.Scanner;

public class OlaMundoInterativo {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Digite seu nome: ");
        String nome = scanner.nextLine();

        System.out.println("Olá, " + nome + "! Bem-vindo ao Java!");

        scanner.close();
    }
}
```

**Execução de Exemplo:**
```
Digite seu nome: Maria
Olá, Maria! Bem-vindo ao Java!
```

---

## 🔑 Erros Comuns para Iniciantes

| Erro | Exemplo | Correção |
|------|---------|----------|
| Faltando ponto e vírgula | `System.out.println("Oi")` | `System.out.println("Oi");` |
| Nome de classe errado | Arquivo `Ola.java`, classe `Main` | Nome da classe deve coincidir com o arquivo |
| Sensibilidade a maiúsculas | `system.out.println` | `System.out.println` |
| Faltando aspas | `System.out.println(Ola)` | `System.out.println("Ola")` |
| Assinatura `main` errada | `public void main(...)` | `public static void main(String[] args)` |

---

## ✅ Resumo

- Todo programa Java tem pelo menos uma **classe** e um **método `main`**.
- O nome do arquivo deve **coincidir com o nome da classe** (sensível a maiúsculas).
- Use `javac` para **compilar** e `java` para **executar**.
- `System.out.println()` imprime saída no console.
- Comentários usam `//` (uma linha) ou `/* */` (múltiplas linhas).

---

## 🏋️ Exercício

Escreva um programa Java que:
1. Imprima seu nome na primeira linha.
2. Imprima sua idade na segunda linha.
3. Imprima "Estou aprendendo Java!" na terceira linha.

> **Dica de solução:** Use `System.out.println()` três vezes.

---

[← Anterior: Configurando o Ambiente](02-configuracao-ambiente.md) | [Próximo Módulo: Fundamentos →](../02-fundamentos/README.md)
