# Exercícios Intermediários

Estes exercícios reforçam Coleções, Exceções, Generics, I/O de Arquivos e Strings.

---

## Exercício 1 — Contador de Frequência de Palavras

Escreva um programa que:
1. Recebe um parágrafo de texto como entrada (ou lê de um arquivo).
2. Conta a frequência de cada palavra (sem distinção de maiúsculas, ignora pontuação).
3. Imprime as 10 palavras mais frequentes.

**Dica:** Use `HashMap<String, Integer>` e ordene por valor usando streams.

---

## Exercício 2 — Pilha Genérica Personalizada

Implemente uma classe genérica `Pilha<T>` com:
- `push(T item)` — adicionar no topo
- `pop()` — remover e retornar item do topo (lança `EmptyStackException` se vazia)
- `peek()` — ver topo sem remover
- `estaVazia()` — retorna true se vazia
- `tamanho()` — número de elementos

Teste com `Pilha<Integer>`, `Pilha<String>` e `Pilha<Double>`.

---

## Exercício 3 — Leitor de CSV

Escreva um programa que:
1. Cria um arquivo CSV com dados de estudantes: `nome,idade,nota`
2. Lê o CSV e converte em `List<Estudante>`
3. Filtra estudantes com nota > 80
4. Ordena por nota decrescente
5. Escreve a lista filtrada/ordenada em um novo arquivo CSV

---

## Exercício 4 — Hierarquia de Exceções Personalizadas

Projete uma hierarquia de exceções para um aplicativo bancário:
- `ExcecaoBancaria` (classe base)
  - `SaldoInsuficienteException` (inclui o valor do déficit)
  - `ValorInvalidoException` (ex.: valor negativo)
  - `ContaNaoEncontradaException` (inclui o ID da conta)
  - `LimiteDiarioExcedidoException` (inclui o limite diário)

Escreva uma classe `Banco` que usa todas essas exceções adequadamente.

---

## Exercício 5 — Sistema de Inventário

Crie um sistema de gerenciamento de inventário:
- `Produto`: id, nome, preco, quantidade
- Classe `Inventario` com:
  - `adicionarProduto(Produto)`
  - `removerProduto(String id)` — lança `ProdutoNaoEncontradoException`
  - `atualizarEstoque(String id, int quantidade)`
  - `getProdutosEstoqueBaixo(int limite)`
  - `getValorTotal()` — soma de (preco × quantidade) para todos os produtos
  - `buscar(String palavra)` — encontrar produtos pelo nome

---

## Exercício 6 — Analisador de Arquivo de Log

Escreva um programa que:
1. Gera um arquivo de log de amostra com 1000 linhas no formato: `[NIVEL] HH:mm:ss: Mensagem`
2. Lê o arquivo e conta entradas por nível (INFO, AVISO, ERRO)
3. Extrai todas as linhas de ERRO e as escreve em um arquivo separado
4. Encontra a hora com mais eventos de ERRO

**Linha de log de exemplo:** `[ERRO] 14:23:05: Timeout de conexão com o banco de dados`

---

## Exercício 7 — Par e Triplo Genérico

1. Crie uma classe genérica `Par<A, B>` com `getPrimeiro()`, `getSegundo()` e `inverter()`.
2. Crie uma classe genérica `Triplo<A, B, C>`.
3. Escreva um método `zipar(List<A> a, List<B> b): List<Par<A,B>>` que emparelha elementos por índice.

---

## Exercício 8 — Gerenciador de Contatos

Crie um gerenciador de contatos baseado em console:
- `Contato`: nome, telefone, email
- Contatos armazenados em memória com persistência em arquivo (salvar/carregar em `contatos.txt`)
- Operações: adicionar, buscar por nome, excluir, listar todos, salvar, carregar
- Validar formato do telefone e email

---

## Exercício 9 — Transformador de String

Escreva uma classe `TransformadorString` com estes métodos:
1. `camelParaSnake("olaMundoJava")` → `"ola_mundo_java"`
2. `snakeParaCamel("ola_mundo_java")` → `"olaMundoJava"`
3. `tituloMaiusculo("o rapido rato marrom")` → `"O Rapido Rato Marrom"`
4. `contarPalavras(String texto)` → conta palavras
5. `palavraMaisLonga(String texto)` → retorna a palavra mais longa
6. `comprimir("aaabbbccddddee")` → `"a3b3c2d4e2"` (codificação de comprimento de execução)

---

## Exercício 10 — Gerenciador de Notas de Estudantes

Crie um sistema de gerenciamento de notas:
- `Estudante`: nome, matrícula, lista de notas
- Classe `CadernoDiario` com:
  - Adicionar estudantes
  - Adicionar notas por disciplina
  - Calcular IRA por estudante
  - Imprimir ranking da turma
  - Exportar relatório para arquivo em formato de tabela

---

[← Exercícios para Iniciantes](../iniciante/README.md) | [Exercícios Avançados →](../avancado/README.md)
