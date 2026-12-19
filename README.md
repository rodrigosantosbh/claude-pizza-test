# claude-pizza-test
Playwright project with Claude AI

Siga os passos abaixo para ter o projeto funcionando.

## Step 1: Instalar os pré-requisitos

- [Git](https://git-scm.com/downloads)
- [Node.js](https://nodejs.org/) 20 ou superior (recomendada a versão LTS)

Confira a instalação:

```bash
git --version
node --version
npm --version
```

## Step 2: Clonar o repositório

```bash
git clone https://github.com/rodrigosantosbh/claude-pizza-test.git
cd claude-pizza-test
```

## Step 3: Instalar as dependências

```bash
npm ci
```

## Step 4: Instalar os navegadores do Playwright

```bash
npx playwright install
```

No Linux, use `npx playwright install --with-deps` para instalar também as dependências do sistema.

## Step 5: Rodar os testes

```bash
npx playwright test
```

Os testes rodam em Chromium, Firefox e WebKit e acessam https://playwright.dev, portanto é preciso ter internet. O esperado é `6 passed`.

## Step 6: Ver o relatório

```bash
npx playwright show-report
```

O relatório abre no navegador. Use `Ctrl+C` no terminal para encerrar.

## Step 7 (opcional): Usar o Claude Code

Não é necessário para rodar os testes. Instale o CLI (macOS):

```bash
# Instalador nativo (recomendado)
curl -fsSL https://claude.ai/install.sh | bash

# ou via Homebrew
brew install --cask claude-code

# ou via npm (exige Node.js)
npm install -g @anthropic-ai/claude-code
```

Depois, na pasta do projeto:

```bash
claude --version
claude
```

Na primeira execução, será pedido o login.

## Histórico: como o projeto foi criado

Apenas para referência; não é preciso executar estes comandos.

### Criação do projeto

```bash
# Cria o projeto Playwright (config, teste de exemplo e workflow do GitHub Actions)
npm init playwright@latest
```

### Git

```bash
# Inicia o repositório local e cria o primeiro commit
git init
git add .
git commit -m "Add initial Playwright test project"

# Conecta ao repositório do GitHub
git remote add origin https://github.com/rodrigosantosbh/claude-pizza-test.git

# Traz o commit inicial do GitHub e reaplica o commit local por cima
git pull --rebase origin main

# Envia para o GitHub
git push -u origin main
```
