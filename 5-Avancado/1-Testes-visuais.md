# Testes Visuais

O Playwright suporta testes de regressão visual nativamente com `toHaveScreenshot()` — compara screenshots entre execuções para detectar mudanças visuais.

## Primeira Execução: Gerando Baselines

```typescript
import { test, expect } from '@playwright/test';

test('página inicial deve ter aparência correta', async ({ page }) => {
  await page.goto('/');

  // Na primeira execução, gera o arquivo de referência (baseline)
  // Nas próximas, compara com a referência
  await expect(page).toHaveScreenshot('pagina-inicial.png');
});
```

Na primeira execução, o Playwright gera os arquivos `.png` de referência em `tests/__screenshots__/`. Commite essas imagens no repositório.

## Atualizando Baselines

Quando uma mudança visual é intencional:

```bash
npx playwright test --update-snapshots
```

## Screenshot de Elemento Específico

```typescript
test('botão de CTA deve ter aparência correta', async ({ page }) => {
  await page.goto('/');

  const botao = page.getByRole('button', { name: 'Começar agora' });
  await expect(botao).toHaveScreenshot('botao-cta.png');
});
```

## Opções de Comparação

```typescript
// Tolerância de pixels diferentes
await expect(page).toHaveScreenshot('pagina.png', {
  maxDiffPixels: 100,      // máximo de pixels diferentes
  threshold: 0.2,          // 0-1: tolerância de diferença por pixel
});

// Screenshot da página inteira (incluindo conteúdo fora do viewport)
await expect(page).toHaveScreenshot('pagina-completa.png', {
  fullPage: true,
});

// Tamanho do viewport específico
await page.setViewportSize({ width: 1920, height: 1080 });
await expect(page).toHaveScreenshot('desktop.png');
```

## Mascarando Elementos Dinâmicos

Timestamps, datas e dados dinâmicos causam falsos positivos. Use `mask`:

```typescript
test('dashboard sem elementos dinâmicos', async ({ page }) => {
  await page.goto('/dashboard');

  await expect(page).toHaveScreenshot('dashboard.png', {
    // Mascara elementos que mudam a cada execução
    mask: [
      page.locator('.data-atual'),
      page.locator('.contador-acessos'),
      page.locator('[data-testid="timestamp"]'),
    ],
  });
});
```

## Animações

```typescript
// Desabilita animações CSS para screenshots mais estáveis
await page.emulateMedia({ reducedMotion: 'reduce' });
await expect(page).toHaveScreenshot('sem-animacoes.png');
```

## Screenshot Manual (sem comparação)

```typescript
// Salva um screenshot para inspeção manual
await page.screenshot({ path: 'debug/estado-atual.png', fullPage: true });

// Screenshot de um elemento
await page.locator('.card').screenshot({ path: 'debug/card.png' });
```

## Configuração Global

```typescript
// playwright.config.ts
export default defineConfig({
  expect: {
    // Tolerância global para screenshots
    toHaveScreenshot: {
      maxDiffPixels: 50,
    },
  },
});
```

## Boas Práticas

- Commite as imagens de baseline no repositório
- Use `mask` para elementos dinâmicos (datas, tokens, IDs)
- Execute `--update-snapshots` apenas quando a mudança é intencional e revisada
- Prefira screenshots de componentes específicos a screenshots de página inteira

---

> Ir para: [Testes Paralelos](2-Testes-paralelos.md)
