---
title: "Exercício 4 - Monitoramento e gerenciamento de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você solicitou ao agente de nuvem do Copilot que executasse três tarefas voltadas à experiência do usuário e a funcionalidades. Embora o agente opere de forma assíncrona e autônoma, é importante monitorar o trabalho.

A [página de agentes][agents-page] no GitHub.com permite visualizar todas as tarefas de agentes com pull requests abertos e orientar uma sessão em andamento.

Neste exercício, você:

- explorará a página de agentes;
- orientará uma sessão ativa para solicitar funcionalidade adicional.

## Cenário

Depois de solicitar o modo de alto contraste, a equipe decidiu adicionar também um modo claro. Como o estilo do site já estava sendo atualizado, essa funcionalidade pode ser incluída no mesmo trabalho.

## Revise as tarefas do agente

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe as tarefas no painel principal e no painel esquerdo. Você verá tarefas como atualização de documentação, geração de APIs e criação do modo de alto contraste.
3. Selecione uma tarefa ativa e revise as operações realizadas pelo Copilot.
4. Use o painel de pull request à direita para acompanhar os arquivos alterados.

> [!NOTE]
> Os passos exatos variam conforme o estado do trabalho e a abordagem adotada pelo Copilot.

## Oriente o agente de nuvem

1. Selecione a sessão relacionada ao modo de alto contraste.

   ![Sessão de acessibilidade no controle de agentes](../../../_images/ex6-accessibility-session.png)

2. Aguarde até que o agente indique que concluiu a configuração e iniciou o trabalho.
3. Na caixa **Steer active session while Copilot is working**, envie:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Tarefa do agente com a caixa de orientação em destaque](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar.
5. Observe o Copilot reconhecer o novo requisito e incorporá-lo ao fluxo.

## Resumo e próximos passos

Você explorou a página de agentes e aprendeu a monitorar e redirecionar tarefas em andamento. Agora, revise e itere sobre os pull requests que o Copilot criou.

---

| [← Lição anterior: agentes personalizados][previous-lesson] | [Próxima lição: iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
