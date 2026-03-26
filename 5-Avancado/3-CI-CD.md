# CI/CD

Integrar o Playwright ao pipeline de CI/CD garante que regressões sejam detectadas antes de chegar à produção.

## GitHub Actions

```yaml
# .github/workflows/playwright.yml
name: Testes Playwright

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  testes:
    timeout-minutes: 60
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Instalar dependências
        run: npm ci

      - name: Instalar browsers do Playwright
        run: npx playwright install --with-deps

      - name: Executar testes
        run: npx playwright test
        env:
          BASE_URL: ${{ secrets.BASE_URL }}
          API_TOKEN: ${{ secrets.API_TOKEN }}

      - name: Publicar relatório HTML
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

## GitHub Actions com Sharding

```yaml
jobs:
  testes:
    timeout-minutes: 30
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        shard: [1, 2, 3, 4]

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - run: npm ci
      - run: npx playwright install --with-deps

      - name: Rodar shard ${{ matrix.shard }}/4
        run: npx playwright test --shard=${{ matrix.shard }}/4

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: blob-report-${{ matrix.shard }}
          path: blob-report/

  mesclar-relatorios:
    needs: testes
    runs-on: ubuntu-latest
    if: always()
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci

      - name: Baixar todos os blob reports
        uses: actions/download-artifact@v4
        with:
          pattern: blob-report-*
          path: all-blob-reports
          merge-multiple: true

      - name: Mesclar relatórios
        run: npx playwright merge-reports --reporter html ./all-blob-reports

      - name: Publicar relatório final
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report-final
          path: playwright-report/
```

## Configurações para CI

```typescript
// playwright.config.ts
export default defineConfig({
  // Retentativas em CI para reduzir flakiness
  retries: process.env.CI ? 2 : 0,

  // Menos workers em CI para não sobrecarregar
  workers: process.env.CI ? 1 : undefined,

  // Gravar vídeo e trace apenas em falhas
  use: {
    video: 'on-first-retry',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },

  reporter: process.env.CI
    ? [['github'], ['html']]
    : [['html', { open: 'never' }]],
});
```

## GitLab CI

```yaml
# .gitlab-ci.yml
testes-playwright:
  image: mcr.microsoft.com/playwright:v1.44.0-jammy
  stage: test
  script:
    - npm ci
    - npx playwright test
  artifacts:
    when: always
    paths:
      - playwright-report/
    expire_in: 1 week
  variables:
    BASE_URL: $BASE_URL_STAGING
```

## Docker

O Playwright oferece imagens Docker oficiais com browsers pré-instalados:

```dockerfile
FROM mcr.microsoft.com/playwright:v1.44.0-jammy

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .

CMD ["npx", "playwright", "test"]
```

---

> Ir para: [Tracing e Debug](4-Tracing-e-debug.md)
