# Interceptação de Rede

O Playwright permite interceptar, modificar e mockar requisições de rede — poderoso para testes isolados e simulação de cenários.

## page.route() — Interceptando Requisições

```typescript
// Interceptar todas as requisições para um endpoint
await page.route('**/api/usuarios', route => {
  route.fulfill({
    status: 200,
    contentType: 'application/json',
    body: JSON.stringify([
      { id: 1, nome: 'João Silva', email: 'joao@email.com' },
      { id: 2, nome: 'Maria Santos', email: 'maria@email.com' },
    ]),
  });
});

await page.goto('/usuarios');
await expect(page.getByText('João Silva')).toBeVisible();
```

## Mockando Respostas

```typescript
test('deve exibir lista de produtos mockada', async ({ page }) => {
  // Mock do endpoint de produtos
  await page.route('**/api/produtos', async route => {
    await route.fulfill({
      status: 200,
      json: [
        { id: 1, nome: 'Produto A', preco: 99.90 },
        { id: 2, nome: 'Produto B', preco: 149.90 },
      ],
    });
  });

  await page.goto('/produtos');

  await expect(page.getByText('Produto A')).toBeVisible();
  await expect(page.getByText('R$ 99,90')).toBeVisible();
});
```

## Simulando Erros

```typescript
test('deve exibir mensagem de erro quando API falhar', async ({ page }) => {
  // Simula erro 500
  await page.route('**/api/produtos', route => {
    route.fulfill({
      status: 500,
      body: 'Internal Server Error',
    });
  });

  await page.goto('/produtos');

  await expect(page.getByText('Erro ao carregar produtos')).toBeVisible();
  await expect(page.getByRole('button', { name: 'Tentar novamente' })).toBeVisible();
});

// Simula falha de rede (sem resposta)
await page.route('**/api/produtos', route => route.abort());
```

## Aguardando Requisições

```typescript
test('deve carregar dados após clicar no botão', async ({ page }) => {
  await page.goto('/relatorio');

  // Espera a requisição ser feita e captura a resposta
  const [resposta] = await Promise.all([
    page.waitForResponse('**/api/relatorio'),
    page.getByRole('button', { name: 'Gerar Relatório' }).click(),
  ]);

  expect(resposta.status()).toBe(200);
  await expect(page.getByText('Relatório gerado!')).toBeVisible();
});
```

## Modificando Requisições

```typescript
// Adiciona header em todas as requisições
await page.route('**/*', async route => {
  const request = route.request();
  await route.continue({
    headers: {
      ...request.headers(),
      'X-Test-Mode': 'true',
    },
  });
});
```

## Usando Padrões de URL

```typescript
// Glob pattern
await page.route('**/api/**', handler);

// Regex
await page.route(/\/api\/usuarios\/\d+/, handler);

// URL exata
await page.route('https://api.meuapp.com/produtos', handler);
```

## Gravando e Reproduzindo (HAR)

```typescript
// Grava requisições em arquivo HAR
await page.routeFromHAR('fixture.har', { update: true });
await page.goto('/');

// Reproduz as respostas gravadas
await page.routeFromHAR('fixture.har');
await page.goto('/');  // usa respostas do HAR
```

---

> Ir para: [Autenticação](4-Autenticacao.md)
