# Aula 01 — O que é Java?

## 🌐 Visão Geral

Java é uma **linguagem de programação orientada a objetos, baseada em classes e de alto nível**, projetada para ter o mínimo de dependências de implementação possível. Foi criada por **James Gosling** na Sun Microsystems e lançada oficialmente em **1995**.

Java segue o princípio do **"Escreva Uma Vez, Execute em Qualquer Lugar" (WORA — Write Once, Run Anywhere)** — o código compilado Java (bytecode) pode ser executado em qualquer dispositivo que possua uma Java Virtual Machine (JVM) instalada, independentemente do sistema operacional.

---

## 📜 Breve Histórico

| Ano | Evento |
|-----|--------|
| 1991 | Projeto "Oak" iniciado na Sun Microsystems |
| 1995 | Java 1.0 lançado oficialmente |
| 2006 | Java torna-se open-source sob a GPL |
| 2010 | Oracle adquire a Sun Microsystems |
| 2014 | Java 8 lançado (grande atualização: Lambda, Streams) |
| 2018+ | Java adota ciclo de lançamento semestral |
| 2021 | Java 17 (Suporte de Longo Prazo - LTS) |
| 2023 | Java 21 (Suporte de Longo Prazo - LTS) |

---

## ✨ Características Principais do Java

### 1. Independência de Plataforma
O código Java é compilado em **bytecode** que roda na JVM. A JVM está disponível para Windows, macOS, Linux e muito mais.

```
Código-Fonte (.java)
        ↓  javac (compilador)
   Bytecode (.class)
        ↓  JVM
   Executa em Qualquer Lugar!
```

### 2. Orientado a Objetos
Tudo em Java gira em torno de **objetos** e **classes**. Os quatro pilares da POO são suportados:
- Encapsulamento
- Herança
- Polimorfismo
- Abstração

### 3. Fortemente Tipado
Java impõe verificação rigorosa de tipos em tempo de compilação, o que ajuda a detectar erros cedo.

```java
int idade = 25;         // correto
int idade = "olá";      // erro de compilação!
```

### 4. Gerenciamento Automático de Memória
Java usa um **Coletor de Lixo (Garbage Collector - GC)** que automaticamente recupera memória que não está mais em uso, prevenindo vazamentos de memória.

### 5. Multithreading
Java tem suporte nativo para executar múltiplas threads simultaneamente, possibilitando programas concorrentes.

### 6. Seguro
Java possui um robusto modelo de segurança incluindo verificador de bytecode, gerenciador de segurança e execução isolada.

### 7. Biblioteca Padrão Rica
Java vem com uma enorme biblioteca padrão (Java API) cobrindo:
- Estruturas de dados (List, Map, Set, …)
- Rede
- Entrada/Saída de arquivos
- Criptografia
- Frameworks GUI
- …e muito mais

---

## 🏢 Onde Java é Utilizado?

Java é uma das linguagens mais populares do mundo. É usada em:

| Domínio | Exemplos |
|---------|---------|
| **Aplicações Empresariais** | Sistemas bancários, ERP, CRM |
| **Desenvolvimento Android** | Apps Android (historicamente linguagem principal) |
| **Back-End Web** | Spring Boot, Jakarta EE |
| **Big Data** | Apache Hadoop, Apache Spark |
| **Computação Científica** | Ferramentas de pesquisa |
| **Sistemas Embarcados** | Cartões inteligentes, set-top boxes |

---

## ☕ Java vs Outras Linguagens

| Característica | Java | Python | C++ |
|----------------|------|--------|-----|
| Sistema de Tipos | Estático | Dinâmico | Estático |
| Gerenciamento de Memória | Automático (GC) | Automático (GC) | Manual |
| Plataforma | JVM | Interpretador | Nativo |
| Desempenho | Alto | Moderado | Muito Alto |
| Curva de Aprendizado | Moderada | Fácil | Difícil |
| Caso de Uso | Empresarial, Android | Ciência de Dados, Scripts | Sistemas, Jogos |

---

## 🔑 Termos Chave

| Termo | Significado |
|-------|-------------|
| **JDK** | Java Development Kit — ferramentas para escrever e compilar Java |
| **JRE** | Java Runtime Environment — ferramentas para executar programas Java |
| **JVM** | Java Virtual Machine — o motor que executa o bytecode |
| **Bytecode** | Forma compilada intermediária do código Java |
| **Classpath** | Local onde Java procura os arquivos de classe |

---

## ✅ Resumo

- Java foi criado em 1995 e é mantido pela Oracle.
- É **independente de plataforma** via JVM.
- É **orientado a objetos**, **fortemente tipado** e possui **coletor de lixo**.
- Java é amplamente usado em empresas, mobile (Android) e desenvolvimento web.

---

[← Visão Geral do Módulo](README.md) | [Próximo: Configurando o Ambiente →](02-configuracao-ambiente.md)
