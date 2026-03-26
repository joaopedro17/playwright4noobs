# Page Object Model

O **Page Object Model (POM)** é um padrão de design que encapsula a lógica de interação com cada página em uma classe separada, tornando os testes mais legíveis e manuteníveis.

## Criando uma Page Object

```typescript
// pages/LoginPage.ts
import { Page, Locator, expect } from '@playwright/test';

export class LoginPage {
  readonly page: Page;

  // Locators declarados como propriedades
  readonly campoEmail: Locator;
  readonly campoSenha: Locator;
  readonly botaoEntrar: Locator;
  readonly mensagemErro: Locator;
  readonly linkEsqueceuSenha: Locator;

  constructor(page: Page) {
    this.page = page;
    this.campoEmail = page.getByLabel('E-mail');
    this.campoSenha = page.getByLabel('Senha');
    this.botaoEntrar = page.getByRole('button', { name: 'Entrar' });
    this.mensagemErro = page.getByRole('alert');
    this.linkEsqueceuSenha = page.getByRole('link', { name: 'Esqueceu a senha?' });
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, senha: string) {
    await this.campoEmail.fill(email);
    await this.campoSenha.fill(senha);
    await this.botaoEntrar.click();
  }

  async verificarMensagemErro(mensagem: string) {
    await expect(this.mensagemErro).toContainText(mensagem);
  }
}
```

## Usando nos Testes

```typescript
// tests/login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test.describe('Login', () => {
  let loginPage: LoginPage;

  test.beforeEach(async ({ page }) => {
    loginPage = new LoginPage(page);
    await loginPage.goto();
  });

  test('deve fazer login com sucesso', async ({ page }) => {
    await loginPage.login('usuario@email.com', 'Senha@123');

    await expect(page).toHaveURL('/dashboard');
  });

  test('deve exibir erro para senha inválida', async () => {
    await loginPage.login('usuario@email.com', 'senha-errada');

    await loginPage.verificarMensagemErro('E-mail ou senha inválidos');
  });
});
```

## Múltiplas Page Objects

```typescript
// pages/DashboardPage.ts
import { Page, Locator } from '@playwright/test';

export class DashboardPage {
  readonly page: Page;
  readonly titulo: Locator;
  readonly menuProdutos: Locator;
  readonly notificacoes: Locator;

  constructor(page: Page) {
    this.page = page;
    this.titulo = page.getByRole('heading', { level: 1 });
    this.menuProdutos = page.getByRole('link', { name: 'Produtos' });
    this.notificacoes = page.getByRole('button', { name: 'Notificações' });
  }

  async esperarCarregar() {
    await this.titulo.waitFor({ state: 'visible' });
  }

  async irParaProdutos() {
    await this.menuProdutos.click();
  }
}
```

## Componentes Reutilizáveis

Para elementos que aparecem em múltiplas páginas (ex: header, modal):

```typescript
// pages/components/Header.ts
import { Page, Locator } from '@playwright/test';

export class Header {
  readonly page: Page;
  readonly menuUsuario: Locator;
  readonly botaoLogout: Locator;

  constructor(page: Page) {
    this.page = page;
    this.menuUsuario = page.getByRole('button', { name: 'Minha conta' });
    this.botaoLogout = page.getByRole('menuitem', { name: 'Sair' });
  }

  async logout() {
    await this.menuUsuario.click();
    await this.botaoLogout.click();
  }
}
```

## Boas Práticas

- Declare locators no construtor para reutilização
- Métodos devem representar **ações do usuário** (`login()`, `adicionarAoCarrinho()`)
- **Não coloque assertions** nas Page Objects — deixe nos testes
- Use **return `this`** para encadeamento quando fizer sentido
- Crie componentes separados para elementos comuns (header, modal, form)

---

> Ir para: [Network](3-Network.md)
