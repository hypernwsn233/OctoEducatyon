# Aula 05 — Boas Práticas e Código Limpo

## 🧹 Por que Código Limpo é Importante?

> "Qualquer tolo pode escrever código que um computador entenda. Bons programadores escrevem código que humanos entendam." — Martin Fowler

Código limpo é:
- **Legível** — fácil de entender à primeira vista
- **Manutenível** — fácil de mudar sem quebrar outras coisas
- **Testável** — fácil de verificar a corretude
- **Eficiente** — eficiente sem sacrificar clareza

---

## 1. Convenções de Nomenclatura

```java
// ✅ Nomes descritivos e pronunciáveis
int diasDesdeUltimoLogin;
List<Cliente> clientesAtivos;
boolean emailVerificado;

// ❌ Letras únicas, abreviações, nomes enganosos
int d;
List<Cliente> lst;
boolean flag;

// Classes: PascalCase, substantivo
class ProcessadorPedidos { }
class RepositorioUsuarios { }

// Métodos: camelCase, verbo
public void processarPagamento() { }
public boolean ehEmailValido(String email) { }

// Constantes: UPPER_SNAKE_CASE
static final int MAX_TENTATIVAS = 3;
static final String MOEDA_PADRAO = "BRL";

// Pacotes: minúsculas
package com.empresa.servicousuario;
```

---

## 2. Princípios SOLID

### S — Princípio da Responsabilidade Única
Uma classe deve ter **apenas um motivo para mudar**:

```java
// ❌ Ruim: uma classe faz tudo
public class GerenciadorUsuarios {
    public void criarUsuario(String email) { /* ... */ }
    public void enviarEmailBoasVindas(String email) { /* lógica de email? */ }
    public void salvarNoBanco(Usuario usuario) { /* lógica de BD? */ }
    public void registrarAtividade(String acao) { /* logging? */ }
}

// ✅ Bom: responsabilidades separadas
public class ServicoUsuario {
    public void criarUsuario(String email) { /* lógica de usuário */ }
}

public class ServicoEmail {
    public void enviarBoasVindas(String email) { /* lógica de email */ }
}

public class RepositorioUsuario {
    public void salvar(Usuario usuario) { /* lógica de banco */ }
}
```

### O — Princípio Aberto/Fechado
Aberto para extensão, fechado para modificação:

```java
// ✅ Novos tipos de desconto sem modificar código existente
public interface EstrategiaDesconto {
    double aplicar(double preco);
}

public class DescontoSazonal implements EstrategiaDesconto {
    @Override
    public double aplicar(double preco) { return preco * 0.9; }
}

public class DescontoFidelidade implements EstrategiaDesconto {
    @Override
    public double aplicar(double preco) { return preco * 0.85; }
}
```

### D — Princípio de Inversão de Dependência
Dependa de abstrações, não de implementações concretas:

```java
// ❌ Ruim: fortemente acoplado
public class ServicosPedidos {
    private BancoDadosMySQL bd = new BancoDadosMySQL(); // dependência codificada!
}

// ✅ Bom: depende de interface
public class ServicosPedidos {
    private final BancoDados bd;  // abstrato

    public ServicosPedidos(BancoDados bd) { // injetado de fora
        this.bd = bd;
    }
}

// Trocar bancos sem alterar ServicosPedidos!
ServicosPedidos servicoMySQL = new ServicosPedidos(new BancoDadosMySQL());
ServicosPedidos servicoMongo = new ServicosPedidos(new BancoDadosMongo());
```

---

## 3. Métodos Limpos

```java
// ✅ Métodos curtos e focados (fazem uma coisa)
public boolean ehEmailValido(String email) {
    return email != null && email.contains("@") && email.contains(".");
}

// ❌ Métodos longos fazendo muitas coisas
public void processarPedido(Pedido pedido) {
    // validar pedido
    // calcular preço
    // aplicar descontos
    // atualizar estoque
    // enviar email
    // registrar atividade
    // ... 200 linhas ...
}

// ✅ Decompor em métodos focados
public void processarPedido(Pedido pedido) {
    validarPedido(pedido);
    double precoFinal = calcularPrecoFinal(pedido);
    atualizarEstoque(pedido);
    notificarCliente(pedido, precoFinal);
    logAuditoria.registrar("Pedido processado: " + pedido.getId());
}
```

---

## 4. Evitar Números e Strings Mágicas

```java
// ❌ Números mágicos
if (idade > 18) { ... }
if (status == 2) { ... }

// ✅ Constantes nomeadas
static final int IDADE_LEGAL = 18;
static final int STATUS_APROVADO = 2;

if (idade > IDADE_LEGAL) { ... }
if (status == STATUS_APROVADO) { ... }

// ✅ Ainda melhor: use enums
public enum StatusPedido { PENDENTE, APROVADO, ENVIADO, ENTREGUE, CANCELADO }
if (pedido.getStatus() == StatusPedido.APROVADO) { ... }
```

---

## 5. Use Optional para Evitar Null

```java
import java.util.Optional;

// ❌ Retorna null — quem chama deve lembrar de verificar!
public Usuario buscarUsuario(int id) {
    return banco.get(id); // pode retornar null
}

// ✅ Retorna Optional — força o chamador a lidar com ausência
public Optional<Usuario> buscarUsuario(int id) {
    return Optional.ofNullable(banco.get(id));
}

// Uso:
Optional<Usuario> usuario = buscarUsuario(5);
usuario.ifPresent(u -> System.out.println("Encontrado: " + u.getNome()));
String nome = usuario.map(Usuario::getNome).orElse("Desconhecido");
Usuario u = usuario.orElseThrow(() -> new UsuarioNaoEncontradoException("ID: " + id));
```

---

## 6. Odores de Código a Evitar

| Odor | Descrição | Solução |
|------|-----------|---------|
| Método longo | Método > 20 linhas fazendo várias coisas | Extrair métodos |
| Classe grande | Classe com muitas responsabilidades | Dividir em classes menores |
| Código duplicado | Blocos copiados e colados | Extrair método compartilhado |
| Lista longa de parâmetros | Método com > 3-4 parâmetros | Usar objeto de parâmetro |
| Obsessão primitiva | Usar primitivos em vez de objetos | Criar objetos de valor |
| Ternário aninhado | `x ? y ? a : b : c ? d : e` | Usar if-else ou extrair método |

---

## ✅ Resumo

| Princípio | Conclusão |
|-----------|-----------|
| Bons nomes | O código lê como prosa |
| SOLID | Classes bem projetadas e manuteníveis |
| Métodos pequenos | Cada método faz uma coisa |
| Sem valores mágicos | Use constantes e enums |
| Exceções adequadas | Trate erros explicitamente |
| Optional | Evite problemas de ponteiro nulo |

---

## 🏋️ Exercícios

1. Refatore este método que viola múltiplos princípios:
   ```java
   public void fazerCoisas(int x, String s, boolean b) {
       if (x > 18 && !s.equals("admin") && b == true) {
           // 50 linhas de lógica misturada...
       }
   }
   ```
2. Aplique SOLID para projetar um sistema simples de pedidos de e-commerce.
3. Encontre 3 odores de código em código Java open-source e proponha refatorações.

---

[← Anterior: JVM e Memória](04-jvm-e-memoria.md) | [Exercícios →](../exercicios/README.md)
