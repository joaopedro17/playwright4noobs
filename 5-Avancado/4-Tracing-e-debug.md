# Tracing e Debug

O Playwright oferece ferramentas excepcionais para depurar testes — desde o Trace Viewer até o Inspector interativo.

## Trace Viewer

O **Trace Viewer** grava um "filme" completo do teste: cada ação, screenshot, log de rede e erro.

### Habilitando o Trace

```typescript
// playwright.config.ts
use: {
  trace: 'on-first-retry',   // grava quando o teste falha e é reexecutado
  // trace: 'retain-on-failure', // grava e mantém apenas se falhar
  // trace: 'on',              // grava sempre (mais lento)
}
```

### Abrindo o Trace

```bash
# Após uma falha
npx playwright show-trace test-results/meu-teste-failed/trace.zip
```

O Trace Viewer abre no navegador e mostra:

- **Timeline** de todas as ações
- **Screenshots** antes e depois de cada passo
- **Network** — todas as requisições feitas
- **Console** — logs do browser
- **Source** — o código que foi executado

### Gerando Trace Manualmente

```typescript
test('meu teste', async ({ page, context }) => {
  // Inicia o trace manualmente
  await context.tracing.start({ screenshots: true, snapshots: true });

  await page.goto('/');
  // ... ações do teste ...

  // Para e salva o trace
  await context.tracing.stop({ path: 'trace.zip' });
});
```

## Playwright Inspector

O Inspector é um debugger interativo que permite pausar e inspecionar testes.

### Abrindo o Inspector

```bash
# Modo debug — abre o Inspector automaticamente
npx playwright test --debug

# Ou para um teste específico
npx playwright test tests/login.spec.ts --debug
```

### Pausando no Código

```typescript
test('meu teste', async ({ page }) => {
  await page.goto('/login');

  // Pausa aqui — o Inspector abre e você pode inspecionar a página
  await page.pause();

  await page.getByLabel('E-mail').fill('usuario@email.com');
});
```

### Funcionalidades do Inspector

- **Step Over** — executa o próximo passo
- **Continue** — executa até o próximo `pause()` ou fim
- **Pick Locator** — clica em um elemento e gera o locator automaticamente
- **Explore** — inspeciona a hierarquia de elementos
- **Recorder** — grava ações como código

## Codegen: Gravando Testes

```bash
# Abre o navegador e grava suas ações como código
npx playwright codegen https://meusite.com

# Com dispositivo mobile
npx playwright codegen --device="iPhone 13" https://meusite.com

# Salvando diretamente em arquivo
npx playwright codegen --output tests/login-gravado.spec.ts https://meusite.com/login
```

## Variáveis de Debug

```bash
# Habilita o Inspector automaticamente
PWDEBUG=1 npx playwright test

# Desabilita headless para ver o browser
npx playwright test --headed

# Aumenta o timeout para debug
npx playwright test --timeout=0
```

## Vídeo e Screenshots

```typescript
// playwright.config.ts
use: {
  // Vídeo na primeira retentativa de falha
  video: 'on-first-retry',

  // Screenshot apenas em falhas
  screenshot: 'only-on-failure',
}
```

Após a execução, os arquivos ficam em `test-results/`:

```
test-results/
└── meu-teste-failed/
    ├── trace.zip       ← Trace completo
    ├── video.webm      ← Vídeo da execução
    └── screenshot.png  ← Screenshot no momento da falha
```

## console.log nos Testes

```typescript
test('debug com logs', async ({ page }) => {
  // Captura logs do browser
  page.on('console', msg => console.log(`BROWSER: ${msg.text()}`));

  // Captura erros do browser
  page.on('pageerror', err => console.error(`ERRO: ${err.message}`));

  await page.goto('/');
});
```

---

> Parabéns! Você concluiu o Playwright4Noobs! Volte ao [README](../README.md) para revisar o conteúdo ou contribua com melhorias.
