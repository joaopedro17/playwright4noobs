# Fixtures

Fixtures são o sistema de injeção de dependências do Playwright. Permitem compartilhar configurações, objetos e estado entre testes de forma elegante.

## Fixtures Built-in

O Playwright oferece fixtures prontas:

```typescript
test('exemplo', async ({ page, browser, context, browserName }) => {
  // page    — nova página para o teste
  // browser — instância do browser
  // context — contexto do browser (cookies, storage)
  // browserName — 'chromium' | 'firefox' | 'webkit'

  console.log(`Rodando em: ${browserName}`);
  await page.goto('/');
});
```

## Criando Fixtures Customizadas

```typescript
// fixtures/index.ts
import { test as base, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { DashboardPage } from '../pages/DashboardPage';

// Define o tipo das suas fixtures
type MinhasFixtures = {
  loginPage: LoginPage;
  dashboardPage: DashboardPage;
  paginaAutenticada: DashboardPage;
};

// Cria o test com fixtures estendidas
export const test = base.extend<MinhasFixtures>({
  // Fixture simples — novo objeto por teste
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },

  dashboardPage: async ({ page }, use) => {
    await use(new DashboardPage(page));
  },

  // Fixture composta — faz login e retorna o dashboard
  paginaAutenticada: async ({ page }, use) => {
    const loginPage = new LoginPage(page);
    await loginPage.goto();
    await loginPage.login('usuario@email.com', 'Senha@123');

    const dashboard = new DashboardPage(page);
    await dashboard.esperarCarregar();
    await use(dashboard);
  },
});

export { expect };
```

## Usando Fixtures nos Testes

```typescript
// tests/dashboard.spec.ts
import { test, expect } from '../fixtures';

test('deve exibir o dashboard após login', async ({ paginaAutenticada }) => {
  await expect(paginaAutenticada.titulo).toBeVisible();
  await expect(paginaAutenticada.menu).toBeVisible();
});

test('deve exibir saudação na página de login', async ({ loginPage }) => {
  await loginPage.goto();
  await expect(loginPage.titulo).toHaveText('Bem-vindo de volta!');
});
```

## Escopo de Fixtures: test vs worker

Por padrão, fixtures são criadas por **teste** (isoladas). Você pode criar fixtures por **worker** (compartilhadas entre testes do mesmo worker):

```typescript
type WorkerFixtures = {
  dadosCompartilhados: { token: string };
};

export const test = base.extend<{}, WorkerFixtures>({
  // { scope: 'worker' } — criado uma vez por worker, compartilhado entre testes
  dadosCompartilhados: [async ({}, use) => {
    const token = await obterToken();
    await use({ token });
  }, { scope: 'worker' }],
});
```

## Reutilizando Estado de Autenticação

A abordagem mais eficiente para testes que precisam de login:

```typescript
// playwright.config.ts
export default defineConfig({
  projects: [
    // Projeto de setup que faz login e salva o estado
    {
      name: 'setup',
      testMatch: /.*\.setup\.ts/,
    },
    // Projeto principal que usa o estado salvo
    {
      name: 'testes',
      dependencies: ['setup'],
      use: {
        storageState: 'playwright/.auth/usuario.json',
      },
    },
  ],
});
```

```typescript
// tests/auth.setup.ts
import { test as setup } from '@playwright/test';

setup('autenticar', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('E-mail').fill('usuario@email.com');
  await page.getByLabel('Senha').fill('Senha@123');
  await page.getByRole('button', { name: 'Entrar' }).click();
  await page.waitForURL('/dashboard');

  // Salva cookies e localStorage
  await page.context().storageState({ path: 'playwright/.auth/usuario.json' });
});
```

---

> Ir para: [Page Object Model](2-Page-object.md)
