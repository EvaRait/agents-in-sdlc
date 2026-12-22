---
title: "Lição 8 - Criar e integrar o pull request do recurso"
description: "Revise juntos a filtragem, as instruções, a skill, o perfil de QA e os testes; depois crie o PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as instruções, a atualização da skill, o perfil de QA e os testes estão na mesma branch. Agora você revisará tudo e abrirá um pull request. Desta vez, usará o **Agent Merge** para gerenciar o processo após a revisão.

Nesta lição, você:

- entenderá o Agent Merge e seu ciclo de integração;
- revisará o conjunto completo de alterações e as evidências;
- criará o PR da filtragem;
- habilitará o Agent Merge somente depois da revisão.

## Apresentação do Agent Merge

O **Agent Merge** automatiza o trabalho necessário para integrar um pull request: resolve verificações de CI bloqueadas, responde a comentários de revisão e faz rebase quando necessário. Depois, habilita o auto-merge, se permitido pelo repositório.

> [!IMPORTANT]
> O Agent Merge não ignora aprovações obrigatórias, proteções de branch, merge queues, configurações do repositório ou permissões ausentes.

## Use o Agent Merge

1. Retorne ao codespace.
2. Digite `/agent` e selecione **Default**.
3. Crie o PR com `/pr create`.
4. Ative o merge com `/pr agentmerge`.
5. Aguarde o resultado do Copilot e confirme que o PR foi integrado.

## Resumo e próximos passos

Você criou o PR e deixou o Agent Merge coordenar verificações e integração após sua revisão. Continue em [Comandos de barra no Copilot CLI][next-lesson].

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
