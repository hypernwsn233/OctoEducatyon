# Exercícios Avançados

Estes exercícios desafiam seu conhecimento de concorrência, streams, padrões de projeto e design de sistemas.

---

## Exercício 1 — Processador de Arquivos Paralelo

Escreva um programa que:
1. Tem um diretório com 10+ arquivos de texto.
2. Processa todos os arquivos **em paralelo** usando `ExecutorService`.
3. Conta o total de palavras em todos os arquivos.
4. Informa qual arquivo tem mais palavras.

**Dica:** Use `Callable<Integer>` para cada tarefa de arquivo e `Future` para coletar resultados.

---

## Exercício 2 — Análise de Dados com Stream

Dada uma lista de objetos `Funcionario` (nome, departamento, salario, anos):
Use a Stream API para:
1. Encontrar salário médio por departamento.
2. Encontrar os 3 funcionários mais bem pagos.
3. Encontrar funcionários com > 5 anos que ganham abaixo da média do departamento.
4. Agrupar funcionários por departamento ordenados por salário decrescente.
5. Criar um relatório de salários usando `Collectors.joining()`.

---

## Exercício 3 — Observer: Mercado de Ações

Implemente uma simulação do mercado de ações:
- `Acao`: símbolo, preço
- `MercadoAcoes`: gerencia ações, notifica observadores sobre mudanças de preço
- Observadores: `Carteira` (acompanha ações investidas), `ServicoAlertas` (notifica se mudança > 5%), `Registrador`

A simulação deve fluctuar preços aleatoriamente a cada segundo.

---

## Exercício 4 — Builder: Construtor de Consulta SQL

Implemente um `ConstruidorConsulta` fluente para SQL:
```java
String consulta = new ConstruidorConsulta()
    .select("nome", "email", "idade")
    .from("usuarios")
    .where("idade > 18")
    .and("ativo = true")
    .orderBy("nome")
    .limit(10)
    .build();
// SELECT nome, email, idade FROM usuarios WHERE idade > 18 AND ativo = true ORDER BY nome LIMIT 10
```

---

## Exercício 5 — Cache LRU Thread-Safe

Implemente um `CacheLRU<K, V>` thread-safe:
- Capacidade máxima (definida no construtor)
- Quando cheio, despejar a entrada Menos Recentemente Usada
- Thread-safe para leituras e escritas concorrentes
- Operações: `get(K)`, `put(K, V)`, `tamanho()`, `contemChave(K)`

---

## Exercício 6 — Pipeline de Eventos Reativo

Construa um pipeline de processamento de eventos simples usando `CompletableFuture`:
1. `ProducerEventos` gera eventos assincronamente.
2. Eventos passam por um **filtro** (manter apenas tipo "COMPRA").
3. Eventos filtrados passam por um **enriquecedor** (adicionar info do usuário).
4. Eventos finais são salvos por um **consumidor** (escrever em arquivo).

---

## Exercício 7 — Padrão Command: Editor de Texto

Implemente um editor de texto simples com suporte a desfazer/refazer usando o **padrão Command**:
- Comandos: `InserirTexto`, `ExcluirTexto`, `SubstituirTexto`
- `Editor` mantém o texto e um histórico de comandos
- `desfazer()` reverte o último comando
- `refazer()` reaplica um comando desfeito

---

## Exercício 8 — Padrão Repositório Genérico

Implemente um repositório genérico em memória:
```java
public interface Repositorio<T, ID> {
    void salvar(T entidade);
    Optional<T> buscarPorId(ID id);
    List<T> buscarTodos();
    List<T> buscarPor(Predicate<T> filtro);
    void excluir(ID id);
    long contar();
}
```

Implemente `RepositorioEmMemoria<T, ID>` e use com pelo menos dois tipos de entidade diferentes.

---

## Exercício 9 — Web Scraper Multithreaded (Simulado)

Simule web scraping:
1. Uma lista de 20 URLs (use arquivos locais ou `Thread.sleep` para simular latência).
2. Baixar até 5 URLs concorrentemente.
3. Extrair o "título" de cada um (uma linha que começa com `#` no arquivo).
4. Ordenar resultados por URL.
5. Salvar em um arquivo de resumo.

---

## Exercício 10 — Motor de Regras Mini

Construa um motor de regras usando Strategy + Chain of Responsibility:
- Interface `Regra<T>`: `boolean corresponde(T entrada)`, `T aplicar(T entrada)`
- `MotorRegras<T>`: aplica uma lista de regras em ordem
- Suporte: modo `pararNaPrimeira` e modo `aplicarTodas`

Teste com regras de precificação de pedido: frete grátis acima de R$150, 10% de desconto para membros, pontos em dobro nos fins de semana, etc.

---

[← Exercícios Intermediários](../intermediario/README.md) | [Voltar ao Índice PT-BR](../../README.md)
