---
title: "Lição 10 - Encerramento e próximos passos"
description: "Reúna o fluxo do Copilot CLI, os dois pull requests, as personalizações reutilizáveis e os próximos recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Você usou o GitHub Copilot CLI em um fluxo contínuo na Tailspin Toys:

- preparou o Codespace, instalou o Copilot CLI e encontrou a issue de filtragem;
- adicionou avaliações por estrelas e integrou o primeiro pull request;
- iniciou pela issue de filtragem e usou os modos Plan, Autopilot e Interactive;
- aplicou instruções personalizadas e customizou a skill `quality-checks`;
- configurou o Playwright MCP e criou um agente de QA;
- revisou a filtragem e usou o Agent Merge;
- explorou comandos de barra e delegação opcional.

## O que você entregou

O workshop tem dois marcos de PR:

1. **Avaliações por estrelas:** exibe `starRating` e um estado explícito de ausência de avaliação.
2. **Filtragem e qualidade:** implementa filtros, aplica instruções e testes, customiza o relatório de qualidade e cria o perfil de QA.

## Diferentes formas de verificação

Você verificou o código por testes automatizados, inspeção no navegador e uso do Playwright por MCP. A skill `quality-checks` executou testes de unidade, lint e verificação de tipos. O QA reuniu esses resultados com os requisitos e a cobertura antes do PR.

Revise o código e as evidências antes de autorizar o merge. Atualize as evidências afetadas após novas alterações.

## Melhores práticas

As instruções, skills, agentes e servidores MCP têm funções diferentes:

- instruções definem padrões;
- skills descrevem tarefas repetíveis;
- agentes personalizados representam especialistas;
- servidores MCP conectam ferramentas externas.

Escolha o modo e o modelo adequados. Use **Plan** para pensar na abordagem, **Interactive** para manter controle sobre alterações específicas e **Autopilot** para tarefas bem delimitadas.

## Mais para explorar

- `/review` para solicitar uma revisão de código;
- `/rubber-duck` para conversar sobre um problema;
- `/fleet` para executar subtarefas em paralelo;
- `/worktree` para isolar uma tarefa;
- `/delegate` para enviar trabalho ao agente de nuvem.

## Próximos passos

Continue usando o Copilot em código de produção, projetos pessoais e novas ideias. Se quiser expandir a Tailspin Toys pelo terminal, continue com a série opcional [Foundry Backer Concierge][foundry]. Também pode comparar o [workshop de VS Code][vscode], o [workshop do aplicativo GitHub Copilot][app] ou o [workshop do agente de nuvem][cloud].

## Recursos

- [Sobre o GitHub Copilot CLI][about-cli]
- [Referência de comandos do Copilot CLI][cli-reference]
- [Personalizar o Copilot CLI][customize-cli]
- [Gerenciar pull requests com o Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
