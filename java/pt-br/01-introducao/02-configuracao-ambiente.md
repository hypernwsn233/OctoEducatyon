# Aula 02 — Configurando o Ambiente

## 🛠️ O Que Você Precisa

Para escrever e executar programas Java, você precisa de:

1. **JDK** (Java Development Kit) — inclui o compilador e a JVM
2. **Um editor de texto ou IDE** — onde você escreve o código

---

## Passo 1: Instale o JDK

### Opção A — Download do site oficial da Oracle
1. Acesse: https://www.oracle.com/java/technologies/downloads/
2. Baixe a versão **LTS (Suporte de Longo Prazo)** (Java 21 é o LTS atual).
3. Execute o instalador e siga as instruções.

### Opção B — Instalar via Gerenciador de Pacotes

**macOS (Homebrew):**
```bash
brew install openjdk@21
```

**Ubuntu / Debian:**
```bash
sudo apt update
sudo apt install openjdk-21-jdk
```

**Windows (Chocolatey):**
```powershell
choco install openjdk21
```

### Opção C — Usar OpenJDK (alternativa gratuita e open-source)
Baixe em: https://adoptium.net/ (builds Eclipse Temurin)

---

## Passo 2: Verificar a Instalação

Abra um terminal (Prompt de Comando / PowerShell no Windows) e execute:

```bash
java -version
```

Saída esperada (versão pode variar):
```
openjdk version "21.0.2" 2024-01-16
OpenJDK Runtime Environment (build 21.0.2+13)
OpenJDK 64-Bit Server VM (build 21.0.2+13, mixed mode, sharing)
```

Também verifique o compilador:
```bash
javac -version
```

Saída esperada:
```
javac 21.0.2
```

> ⚠️ Se esses comandos falharem, talvez seja necessário adicionar Java à sua variável de ambiente PATH.

---

## Passo 3: Configurar JAVA_HOME (Opcional, mas recomendado)

**Windows:**
1. Pesquise "Variáveis de Ambiente" no menu Iniciar.
2. Em "Variáveis do Sistema", clique em **Novo**.
3. Nome da variável: `JAVA_HOME`
4. Valor: caminho para o seu JDK, ex.: `C:\Program Files\Java\jdk-21`
5. Encontre a variável `Path` → Editar → Adicionar `%JAVA_HOME%\bin`

**macOS / Linux:**
Adicione ao `~/.bashrc` ou `~/.zshrc`:
```bash
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```
Depois execute `source ~/.bashrc` (ou `~/.zshrc`).

---

## Passo 4: Escolha uma IDE

Um **Ambiente de Desenvolvimento Integrado (IDE)** facilita muito a programação com recursos como autocompletar, depuração e gerenciamento de projetos.

### 🏆 IDEs Recomendadas

| IDE | Descrição | Melhor Para |
|-----|-----------|-------------|
| **IntelliJ IDEA Community** | IDE Java mais popular, gratuita | Todos os níveis |
| **Eclipse** | Consolidada, rica em recursos, gratuita | Empresarial |
| **VS Code** | Leve, gratuito, precisa de extensões | Projetos rápidos |
| **NetBeans** | IDE Apache oficial para Java, gratuita | Iniciantes |

### Instalando IntelliJ IDEA (Recomendado)
1. Acesse: https://www.jetbrains.com/idea/download/
2. Baixe a **Community Edition** (gratuita).
3. Instale e abra.
4. Vá em **File → Project Structure → SDKs** e adicione seu JDK.

### Instalando o Extension Pack for Java no VS Code
1. Instale o VS Code: https://code.visualstudio.com/
2. Abra o VS Code.
3. Pressione `Ctrl+Shift+X` para abrir Extensões.
4. Pesquise **"Extension Pack for Java"** da Microsoft.
5. Instale.

---

## Passo 5: Crie seu Primeiro Projeto

### No IntelliJ IDEA:
1. Clique em **New Project**
2. Selecione **Java**
3. Escolha seu JDK no menu SDK
4. Clique em **Next → Finish**
5. Clique com botão direito em `src` → **New → Java Class** → nomeie como `Main`

### Pela Linha de Comando:
```bash
# Crie um diretório para seu projeto
mkdir OlaMundo
cd OlaMundo

# Crie um arquivo Java
nano Main.java   # ou use qualquer editor de texto
```

---

## ✅ Resumo

| Passo | Tarefa |
|-------|--------|
| 1 | Baixe e instale o JDK 21 |
| 2 | Verifique com `java -version` e `javac -version` |
| 3 | Configure JAVA_HOME (opcional) |
| 4 | Instale uma IDE (IntelliJ IDEA recomendado) |

---

[← Anterior: O que é Java?](01-o-que-e-java.md) | [Próximo: Seu Primeiro Programa Java →](03-primeiro-programa.md)
