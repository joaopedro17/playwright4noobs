# Testes de API

O Playwright inclui um cliente HTTP integrado — `APIRequestContext` — que permite testar APIs diretamente sem abrir um navegador.

## request Fixture

A fixture `request` cria um contexto HTTP isolado:

```typescript
import { test, expect } from '@playwright/test';

test('deve criar um novo usuário via API', async ({ request }) => {
  const resposta = await request.post('https://jsonplaceholder.typicode.com/users', {
    data: {
      name: 'João Silva',
      email: 'joao@email.com',
      username: 'joaosilva',
    },
  });

  expect(resposta.status()).toBe(201);

  const corpo = await resposta.json();
  expect(corpo.name).toBe('João Silva');
  expect(corpo.id).toBeTruthy();
});
```

## Métodos HTTP

```typescript
// GET
const resp = await request.get('/api/usuarios');
const usuarios = await resp.json();

// POST com body
const resp = await request.post('/api/usuarios', {
  data: { nome: 'João', email: 'joao@email.com' },
});

// PUT
const resp = await request.put('/api/usuarios/1', {
  data: { nome: 'João Atualizado' },
});

// PATCH
const resp = await request.patch('/api/usuarios/1', {
  data: { email: 'novo@email.com' },
});

// DELETE
const resp = await request.delete('/api/usuarios/1');
```

## Configurando Headers e baseURL

```typescript
// playwright.config.ts
export default defineConfig({
  use: {
    baseURL: 'https://api.meuapp.com',
    extraHTTPHeaders: {
      'Accept': 'application/json',
      'Authorization': `Bearer ${process.env.API_TOKEN}`,
    },
  },
});

// Nos testes, use URLs relativas
const resp = await request.get('/usuarios');
```

## Combinando API e UI

Estratégia eficiente: use API para criar dados e UI para verificar comportamento:

```typescript
test('deve exibir produto recém-criado', async ({ request, page }) => {
  // Cria o produto via API (rápido)
  const resp = await request.post('/api/produtos', {
    data: {
      nome: 'Produto de Teste',
      preco: 99.90,
      descricao: 'Produto para teste E2E',
    },
  });
  const produto = await resp.json();

  // Verifica na UI (onde importa para o usuário)
  await page.goto('/produtos');
  await expect(page.getByText('Produto de Teste')).toBeVisible();
  await expect(page.getByText('R$ 99,90')).toBeVisible();

  // Limpa via API (rápido)
  await request.delete(`/api/produtos/${produto.id}`);
});
```

## Asserting na Resposta

```typescript
test('deve retornar lista de produtos', async ({ request }) => {
  const resp = await request.get('/api/produtos');

  // Status
  expect(resp.ok()).toBeTruthy();  // 2xx
  expect(resp.status()).toBe(200);

  // Headers
  expect(resp.headers()['content-type']).toContain('application/json');

  // Body
  const produtos = await resp.json();
  expect(produtos).toHaveLength(10);
  expect(produtos[0]).toMatchObject({
    id: expect.any(Number),
    nome: expect.any(String),
    preco: expect.any(Number),
  });
});
```

## APIRequestContext vs page.request

| | `request` fixture | `page.request` |
|---|---|---|
| Cookies compartilhados com browser | ❌ | ✅ |
| Usa storageState do contexto | ❌ | ✅ |
| Ideal para | Testes puros de API | Chamadas autenticadas integradas à UI |

---

> Ir para: [Testes Visuais](../5-Avancado/1-Testes-visuais.md)
