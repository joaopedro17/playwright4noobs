# Configuração no macOS

## Instalando o Node.js

### Usando nvm (recomendado)

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.zshrc

nvm install 20
nvm use 20
```

Verifique:

```bash
node --version   # v20.x.x
npm --version    # 10.x.x
```

### Usando Homebrew

```bash
brew install node@20
```

## Criando um Projeto Playwright

```bash
npm init playwright@latest
```

O instalador vai perguntar algumas configurações:

```
✔ Do you want to use TypeScript or JavaScript? · TypeScript
✔ Where to put your end-to-end tests? · tests
✔ Add a GitHub Actions workflow? · true
✔ Install Playwright browsers? · true
```

Isso vai criar o projeto e instalar os browsers (Chromium, Firefox, WebKit).

## Executando os Testes

```bash
# Rodar todos os testes (headless)
npx playwright test

# Rodar com interface visual
npx playwright test --headed

# Rodar e abrir o relatório HTML
npx playwright test --reporter=html
npx playwright show-report
```

## Extensão do VS Code

Instale a extensão oficial **Playwright Test for VS Code** (`ms-playwright.playwright`). Com ela você pode:

- Rodar testes clicando no botão ▶ ao lado de cada `test()`
- Ver resultados em tempo real
- Gravar testes com o Codegen integrado

---

> Ir para: [Configuração no Windows](2-Ambiente-windows.md)
