---
title: "Lição 9 - Comandos de barra no GitHub Copilot CLI"
description: "Explore comandos de barra para gerenciar contexto, selecionar modelos, compartilhar sessões e delegar trabalho opcionalmente."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O GitHub Copilot CLI oferece comandos de barra para acessar funcionalidades avançadas e informações sobre a sessão.

Nesta lição, você:

- usará `/context` e `/compact`;
- usará `/model`;
- aprenderá a compartilhar uma sessão com `/share`;
- explorará opções para trabalho paralelo, worktrees e delegação.

## Gerencie o contexto

1. Use:

   ```plaintext
   /context
   ```

2. Observe o modelo, o uso de tokens e a divisão do contexto.
3. Compacte a conversa:

   ```plaintext
   /compact
   ```

4. Use `/context` novamente e compare.

> [!NOTE]
> O Copilot compacta automaticamente o contexto. Use `/clear` ou `/new` para começar uma nova conversa em uma tarefa não relacionada.

## Escolha o modelo

Digite `/model`, explore os modelos disponíveis e selecione o que atende à tarefa ou feche a lista com <kbd>Esc</kbd>.

## Compartilhe uma sessão

O comando `/share` pode exportar uma sessão como Markdown ou HTML, criar um link compartilhável ou publicar um gist.

1. Digite `/help` e revise as opções disponíveis.
2. Para exportar localmente, use `/share file`.
3. Revise o conteúdo antes de enviar ou publicar, pois a exportação pode conter prompts, respostas e detalhes do projeto.

## Amplie ou delegue

Os comandos opcionais incluem:

- `/fleet`, para dividir subtarefas entre subagentes;
- `/worktree`, para criar uma worktree isolada;
- `/delegate`, para enviar uma tarefa ao agente de nuvem.

Comece com uma tarefa delimitada e revise o resultado pelo fluxo normal.

## Resumo e próximos passos

Você usou comandos de barra para configurar o ambiente, compartilhar sessões e acompanhar o contexto.

Finalize o percurso em [Revisão e próximos passos][next-lesson].

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
