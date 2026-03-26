# Como Contribuir

Obrigado por querer contribuir com o Playwright4Noobs! Este documento explica como participar do projeto.

## Tipos de Contribuição

- Correção de erros de escrita ou código
- Melhoria em explicações existentes
- Adição de novos exemplos práticos
- Criação de novos módulos ou aulas
- Revisão de conteúdo técnico

## Fluxo de Trabalho

1. Faça um **fork** do repositório
2. Crie uma **branch** com o prefixo adequado:
   - `feat/nome-da-funcionalidade` — para novo conteúdo
   - `fix/descricao-do-erro` — para correções
   - `docs/descricao-da-melhoria` — para melhorias na documentação
   - `update/nome-do-conteudo` — para atualizações de conteúdo existente
3. Faça suas alterações
4. Crie um **commit** com mensagem descritiva (veja padrão abaixo)
5. Abra um **Pull Request** para a branch `main`

## Padrão de Commit

```
tipo: descrição curta em português

Exemplos:
feat: adiciona aula sobre testes visuais
fix: corrige exemplo de page.route()
docs: melhora explicação sobre fixtures
update: atualiza exemplos para Playwright latest
```

## Padrões de Conteúdo

- Todo conteúdo deve ser escrito em **Português (Brasil)**
- Exemplos de código devem usar **TypeScript** com Playwright (versão mais recente)
- Use o test runner nativo `@playwright/test` nos exemplos
- Mantenha a numeração sequencial dos arquivos (ex: `1-`, `2-`, `3-`)
- Cada arquivo deve ter um rodapé de navegação apontando para o próximo conteúdo
- Inclua sempre um bloco de **boas práticas** quando relevante

## Padrões de Código TypeScript

```typescript
import { test, expect } from '@playwright/test';

// Prefira locators semânticos
const botao = page.getByRole('button', { name: 'Entrar' });
const campo = page.getByLabel('E-mail');

// Use await em todas as ações
await campo.fill('usuario@exemplo.com');
await botao.click();

// Assertions com expect automático (auto-retry)
await expect(page).toHaveURL('/dashboard');
```

## Dúvidas

Abra uma [issue](../../issues) no repositório antes de começar grandes alterações para alinharmos a abordagem.
