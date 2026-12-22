---
title: "Exercício 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Quase todas as organizações lidam com dívida técnica: problemas de segurança pendentes, código legado ou solicitações de recursos que ficaram no backlog por falta de tempo. O agente de nuvem do GitHub Copilot pode atualizar código e adicionar funcionalidades de forma autônoma. Quando conclui o trabalho, cria um pull request em rascunho para revisão humana.

Neste exercício, você explorará:

- como personalizar o ambiente de geração de código;
- como garantir operações seguras;
- a importância de issues claramente delimitadas;
- como atribuir issues ao Copilot.

## Cenários

A Tailspin Toys deseja reduzir sua dívida técnica. O aplicativo inicial foi criado sem documentação. Primeiro, a equipe quer que comentários TSDoc sejam adicionados a todas as funções exportadas.

A equipe de design também quer mostrar jogos relacionados na página de detalhes de um jogo, permitindo que as pessoas explorem outros títulos da mesma categoria. Essa implementação pode servir para testes de aceitação da experiência do usuário.

## Introdução ao agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) executa tarefas em segundo plano. Assim como um desenvolvedor, ele pode trabalhar a partir de uma [issue do GitHub atribuída ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request em rascunho, prepara o ambiente e começa a trabalhar.

## A importância de instruções bem delimitadas

Não há uma mágica que substitua o planejamento. Mesmo tarefas aparentemente simples podem ser complexas. [Delimite os trabalhos para o agente de nuvem][cloud-agent-best-practices] como faria ao orientar uma pessoa desenvolvedora: trabalhe em etapas, aprenda, experimente e ajuste o escopo.

## Instruções personalizadas neste repositório

Os exercícios anteriores apresentaram instruções personalizadas e como elas orientam o Copilot. Antes de atribuir trabalho ao agente de nuvem, revise em modo somente leitura os arquivos de instruções já incluídos no repositório:

- `.github/copilot-instructions.md` — revise a seção **Code standards**, especialmente as convenções de TypeScript e os comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que associa estas instruções aos arquivos `**/*.test.ts`.

## Configure o ambiente de desenvolvimento

O agente usa [GitHub Actions][github-actions] para criar seu ambiente de trabalho. É possível personalizar esse ambiente com o arquivo `.github/workflows/copilot-setup-steps.yml`, executado antes que o agente comece.

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

## Adicione documentação

1. Acesse seu repositório no github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue** e depois **Blank issue**.
4. Defina o título como `Code lacks documentation`.
5. Use esta descrição:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Crie a issue e selecione **Assign to Copilot**.

   ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

7. Acompanhe o pull request criado e selecione **View session** para observar o trabalho.

## Adicione uma seção de jogos relacionados

1. Crie uma nova issue com o título `Show related games on the game details page`.
2. Use esta descrição:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

3. Crie a issue e atribua-a ao Copilot.

> [!NOTE]
> O agente pode levar vários minutos para preparar o ambiente, analisar o projeto e concluir o trabalho. Use esse tempo para monitorar a sessão em vez de esperar continuamente.

## Resumo e próximos passos

Este exercício apresentou o [agente de nuvem do GitHub Copilot][copilot-agents]. Com ele, você pode atribuir issues assíncronas para resolver dívida técnica ou criar recursos.

Concentre-se agora em [criar e usar agentes personalizados][next-lesson].

| [Próxima lição: agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
