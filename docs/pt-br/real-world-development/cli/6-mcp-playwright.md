---
title: "Lição 6 - Validar a funcionalidade com Playwright MCP"
description: "Configure ou inspeccione o Playwright MCP no Copilot CLI e use-o para explorar a filtragem em um navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O código também precisa funcionar com dados, serviços externos e interfaces. Os servidores MCP dão ao Copilot acesso a ferramentas além das disponíveis no CLI.

Nesta lição, você:

- entenderá o Model Context Protocol (MCP);
- adicionará o servidor MCP do Playwright;
- solicitará ao agente que navegue pela funcionalidade em um navegador.

## O que é MCP?

O [Model Context Protocol (MCP)][mcp-blog-post] permite que agentes de IA comuniquem-se com ferramentas externas. Cada servidor MCP fornece um conjunto de ferramentas e recursos.

Servidores populares incluem:

- **[GitHub MCP Server][github-mcp]**: issues, repositórios e pull requests;
- **[Playwright MCP Server][playwright-mcp-server]**: automação de navegador.

> [!CAUTION]
> Trate servidores MCP como dependências. Revise o código, confirme o editor e considere implicações de segurança antes de usá-los.

## Adicione o Playwright MCP

1. Digite `/mcp add`.
2. Use `playwright` como nome.
3. Selecione **STDIO**.
4. Informe este comando:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

5. Salve com <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux).
6. Saia com <kbd>Esc</kbd>.

Se o servidor já estiver configurado, pule esta etapa.

## Faça o Copilot explorar a funcionalidade

Solicite:

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

O Copilot iniciará o servidor, interagirá com o site e fornecerá um relatório sem alterações.

## Resumo e próximos passos

Você usou o Playwright MCP para validar a funcionalidade em um navegador real.

Continue em [Criar e usar um agente de QA][next-lesson].

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
