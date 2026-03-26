# Comandos Básicos

## Navegação

```typescript
// Navegar para uma URL
await page.goto('https://meusite.com');
await page.goto('/login');  // relativo ao baseURL

// Navegar para frente/trás
await page.goBack();
await page.goForward();

// Recarregar
await page.reload();

// Esperar o carregamento
await page.goto('/pagina', { waitUntil: 'networkidle' });
```

## Cliques

```typescript
// Clique simples
await page.getByRole('button', { name: 'Enviar' }).click();

// Clique duplo
await page.getByText('Editar').dblclick();

// Clique com botão direito
await page.getByText('Item').click({ button: 'right' });

// Clique em coordenadas específicas do elemento
await page.getByRole('button').click({ position: { x: 10, y: 5 } });

// Clique forçado (ignora verificações de visibilidade)
await page.locator('#oculto').click({ force: true });

// Clique com modificador de teclado
await page.getByText('Link').click({ modifiers: ['Shift'] });
```

## Digitação e Formulários

```typescript
// fill — limpa e preenche (recomendado)
await page.getByLabel('Nome').fill('João Silva');

// type — digita caractere por caractere (simula digitação real)
await page.getByLabel('Nome').type('João Silva');

// clear — limpa o campo
await page.getByLabel('Pesquisa').clear();

// pressSequentially — digita com delay
await page.getByLabel('Nome').pressSequentially('João', { delay: 100 });

// press — teclas especiais
await page.getByLabel('Pesquisa').press('Enter');
await page.keyboard.press('Tab');
await page.keyboard.press('Escape');
await page.keyboard.press('Control+A');  // Ctrl+A

// Selects (dropdown)
await page.getByLabel('País').selectOption('BR');
await page.getByLabel('País').selectOption({ label: 'Brasil' });

// Checkbox e Radio
await page.getByLabel('Concordo com os termos').check();
await page.getByLabel('Não concordo').uncheck();

// Upload de arquivo
await page.getByLabel('Anexo').setInputFiles('/caminho/arquivo.pdf');
```

## Leitura de Valores

```typescript
// Texto de um elemento
const texto = await page.getByRole('heading').textContent();

// Valor de um campo input
const valor = await page.getByLabel('Nome').inputValue();

// Atributo
const href = await page.getByRole('link').getAttribute('href');

// Texto interno (sem HTML)
const conteudo = await page.locator('.card').innerText();

// HTML interno
const html = await page.locator('.conteudo').innerHTML();
```

## Rolagem

```typescript
// Rola o elemento para a viewport
await page.getByText('Rodapé').scrollIntoViewIfNeeded();

// Rola a página
await page.evaluate(() => window.scrollTo(0, document.body.scrollHeight));

// Rola dentro de um elemento
await page.locator('.lista-scroll').hover();
await page.mouse.wheel(0, 500);
```

## Hover e Arrastar

```typescript
// Hover (passar o mouse)
await page.getByText('Menu').hover();

// Arrastar e soltar
await page.getByText('Item').dragTo(page.locator('.destino'));
```

## Alertas e Diálogos

```typescript
// Aceitar um alert/confirm
page.on('dialog', dialog => dialog.accept());

// Dispensar
page.on('dialog', dialog => dialog.dismiss());

// Verificar mensagem e aceitar
page.on('dialog', async dialog => {
  console.log(dialog.message());
  await dialog.accept();
});
```

---

> Ir para: [Assertions](3-Assertions.md)
