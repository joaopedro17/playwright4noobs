# Configuração no Windows

## Instalando o Node.js

1. Acesse [nodejs.org](https://nodejs.org/) e baixe o instalador LTS (versão 20+)
2. Execute o instalador e siga os passos (marque a opção de adicionar ao PATH)
3. Reinicie o terminal após a instalação

Verifique no PowerShell:

```powershell
node --version
npm --version
```

## Criando um Projeto Playwright

Abra o **PowerShell** ou **Command Prompt** na pasta desejada:

```powershell
npm init playwright@latest
```

Responda as perguntas do instalador conforme sua preferência. O Playwright vai baixar os browsers automaticamente.

## Executando os Testes

```powershell
# Rodar em modo headless
npx playwright test

# Rodar com navegador visível
npx playwright test --headed

# Rodar um arquivo específico
npx playwright test tests/login.spec.ts
```

## VS Code (Recomendado)

1. Instale o [VS Code](https://code.visualstudio.com/)
2. Instale a extensão **Playwright Test for VS Code** (`ms-playwright.playwright`)
3. Abra a pasta do projeto no VS Code
4. O painel de testes aparecerá na barra lateral

## Possíveis Problemas no Windows

### Erro com browsers

Se os browsers não forem instalados automaticamente:

```powershell
npx playwright install
```

### Antivírus bloqueando

Alguns antivírus podem bloquear o Playwright. Adicione a pasta do projeto e `%USERPROFILE%\AppData\Local\ms-playwright` às exceções.

---

> Ir para: [Configuração no Linux](3-Ambiente-linux.md)
