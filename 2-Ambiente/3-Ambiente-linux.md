# Configuração no Linux

## Instalando o Node.js

### Usando nvm (recomendado)

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc

nvm install 20
nvm use 20
```

Verifique:

```bash
node --version
npm --version
```

### Via apt (Ubuntu/Debian)

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

## Criando um Projeto Playwright

```bash
npm init playwright@latest
```

## Instalando Dependências do Sistema

O Playwright precisa de algumas dependências do sistema para rodar os browsers. Execute:

```bash
npx playwright install-deps
```

Isso instala automaticamente todas as bibliotecas necessárias para Chromium, Firefox e WebKit no Linux.

## Executando os Testes

```bash
# Headless (padrão no Linux sem display)
npx playwright test

# Com navegador visível (requer display)
npx playwright test --headed

# Com Xvfb para ambientes sem display (ex: servidores)
xvfb-run npx playwright test --headed
```

## Instalando os Browsers Manualmente

```bash
# Instalar todos os browsers
npx playwright install

# Instalar apenas um browser
npx playwright install chromium
npx playwright install firefox
npx playwright install webkit
```

---

> Ir para: [Estrutura do Projeto](4-Estrutura-do-projeto.md)
