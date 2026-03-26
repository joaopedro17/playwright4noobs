# Primeiro Teste

Vamos criar um teste E2E completo do zero com Playwright!

## Estrutura de um Teste

```typescript
import { test, expect } from '@playwright/test';

// describe agrupa testes relacionados
test.describe('Funcionalidade de Login', () => {

  // beforeEach roda antes de cada teste
  test.beforeEach(async ({ page }) => {
    await page.goto('/login');
  });

  // test define um caso de teste
  test('deve fazer login com credenciais válidas', async ({ page }) => {
    // Arrange - preparação
    await page.getByLabel('E-mail').fill('usuario@email.com');
    await page.getByLabel('Senha').fill('Senha@123');

    // Act - ação
    await page.getByRole('button', { name: 'Entrar' }).click();

    // Assert - verificação
    await expect(page).toHaveURL('/dashboard');
    await expect(page.getByText('Bem-vindo!')).toBeVisible();
  });

  test('deve mostrar erro com senha inválida', async ({ page }) => {
    await page.getByLabel('E-mail').fill('usuario@email.com');
    await page.getByLabel('Senha').fill('senha-errada');
    await page.getByRole('button', { name: 'Entrar' }).click();

    await expect(page.getByText('E-mail ou senha inválidos')).toBeVisible();
    await expect(page).toHaveURL('/login');
  });

  test('deve exibir erro de validação para e-mail vazio', async ({ page }) => {
    await page.getByRole('button', { name: 'Entrar' }).click();

    await expect(page.getByText('E-mail é obrigatório')).toBeVisible();
  });
});
```

## Executando os Testes

```bash
# Rodar todos os testes
npx playwright test

# Rodar arquivo específico
npx playwright test tests/login.spec.ts

# Rodar no modo headed (com navegador visível)
npx playwright test --headed

# Rodar em um browser específico
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit

# Modo debug (abre inspector)
npx playwright test --debug

# Ver o relatório HTML
npx playwright show-report
```

## Testando um Site Público

Vamos testar o site [Playwright Demo](https://demo.playwright.dev/todomvc):

```typescript
// tests/todo.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Lista de Tarefas', () => {

  test.beforeEach(async ({ page }) => {
    await page.goto('https://demo.playwright.dev/todomvc');
  });

  test('deve adicionar uma nova tarefa', async ({ page }) => {
    await page.getByPlaceholder('What needs to be done?').fill('Aprender Playwright');
    await page.keyboard.press('Enter');

    await expect(page.getByText('Aprender Playwright')).toBeVisible();
    await expect(page.locator('.todo-count')).toContainText('1');
  });

  test('deve marcar tarefa como concluída', async ({ page }) => {
    await page.getByPlaceholder('What needs to be done?').fill('Tarefa de teste');
    await page.keyboard.press('Enter');

    await page.getByRole('checkbox').check();

    await expect(page.locator('.completed')).toContainText('Tarefa de teste');
  });
});
```

## Boas Práticas

- **Um teste, uma responsabilidade**: cada `test()` verifica um comportamento
- **Nomes descritivos**: "deve fazer login" é melhor que "teste 1"
- **Use `beforeEach`** para navegação e preparação comum
- **Sem waits manuais** (`setTimeout`, `waitForTimeout`): prefira assertions do Playwright
- **Isole os testes**: um teste não deve depender do estado de outro
- **Padrão Arrange/Act/Assert**: organize o teste em 3 partes claras

---

> Ir para: [Fixtures](../4-Intermediario/1-Fixtures.md)
