# Assertions

O Playwright usa `expect()` para assertions com **auto-retry** — ele tenta novamente até o timeout ser atingido, tornando os testes menos frágeis.

## Assertions de Página

```typescript
// URL da página
await expect(page).toHaveURL('https://meusite.com/dashboard');
await expect(page).toHaveURL(/dashboard/);

// Título da página
await expect(page).toHaveTitle('Dashboard | Meu App');
await expect(page).toHaveTitle(/Dashboard/);
```

## Assertions de Elementos

### Visibilidade

```typescript
// Visível na tela
await expect(page.getByText('Bem-vindo!')).toBeVisible();

// Não visível (oculto ou não existe)
await expect(page.getByText('Erro')).toBeHidden();
await expect(page.getByText('Erro')).not.toBeVisible();
```

### Estado

```typescript
// Habilitado / Desabilitado
await expect(page.getByRole('button', { name: 'Salvar' })).toBeEnabled();
await expect(page.getByRole('button', { name: 'Salvar' })).toBeDisabled();

// Marcado (checkbox/radio)
await expect(page.getByLabel('Lembrar-me')).toBeChecked();
await expect(page.getByLabel('Lembrar-me')).not.toBeChecked();

// Focado
await expect(page.getByLabel('E-mail')).toBeFocused();

// Editável
await expect(page.getByLabel('Nome')).toBeEditable();
```

### Texto e Conteúdo

```typescript
// Texto exato
await expect(page.getByRole('heading')).toHaveText('Bem-vindo, João!');

// Contém texto (parcial)
await expect(page.getByRole('heading')).toContainText('Bem-vindo');

// Regex
await expect(page.getByRole('heading')).toHaveText(/Bem-vindo, \w+!/);
```

### Atributos e Valores

```typescript
// Valor de input
await expect(page.getByLabel('Nome')).toHaveValue('João Silva');

// Atributo
await expect(page.getByRole('img')).toHaveAttribute('alt', 'Logo');

// Classe CSS
await expect(page.locator('.card')).toHaveClass(/ativo/);

// CSS (propriedade computada)
await expect(page.locator('.alerta')).toHaveCSS('color', 'rgb(255, 0, 0)');
```

### Listas

```typescript
// Número de elementos
await expect(page.getByRole('listitem')).toHaveCount(5);
```

## Timeout Customizado

```typescript
// Espera até 10 segundos
await expect(page.getByText('Dados carregados')).toBeVisible({
  timeout: 10000,
});
```

## Soft Assertions

Soft assertions não param o teste imediatamente — coletam todas as falhas e reportam ao final:

```typescript
test('verificar página de perfil', async ({ page }) => {
  await page.goto('/perfil');

  // Nenhuma dessas falhas para o teste imediatamente
  await expect.soft(page.getByText('João Silva')).toBeVisible();
  await expect.soft(page.getByText('joao@email.com')).toBeVisible();
  await expect.soft(page.getByRole('img', { name: 'Avatar' })).toBeVisible();

  // Todas as falhas são reportadas ao final
});
```

## Referência Rápida

| Assertion | Descrição |
|-----------|-----------|
| `toBeVisible()` | Elemento visível na tela |
| `toBeHidden()` | Elemento oculto ou inexistente |
| `toBeEnabled()` | Elemento habilitado |
| `toBeDisabled()` | Elemento desabilitado |
| `toBeChecked()` | Checkbox/radio marcado |
| `toBeFocused()` | Elemento com foco |
| `toHaveText(str)` | Texto exato |
| `toContainText(str)` | Contém o texto |
| `toHaveValue(str)` | Valor do input |
| `toHaveAttribute(attr, val)` | Atributo com valor |
| `toHaveClass(regex)` | Tem a classe CSS |
| `toHaveCount(n)` | N elementos |
| `toHaveURL(url)` | URL da página |
| `toHaveTitle(str)` | Título da página |

---

> Ir para: [Primeiro Teste](4-Primeiro-teste.md)
