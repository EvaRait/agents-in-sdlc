---
slug: pt-br/real-world-development/cloud
title: "Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** permite que o GitHub Copilot trabalhe de forma assíncrona na nuvem. Você atribui trabalho no GitHub e o agente o executa em segundo plano: explora o repositório, faz alterações e abre um pull request enquanto você fica livre para outras tarefas.

Neste percurso, você adicionará instruções personalizadas que o agente seguirá, atribuirá uma issue e permitirá que ele implemente o trabalho. Depois, revisará e usará agentes personalizados para orientar sua abordagem, monitorará e direcionará sessões no painel de agentes e finalizará revisando os pull requests e iterando sobre os resultados.

## Exercícios

| Exercício | Tema | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie seu repositório e codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicione instruções que o agente seguirá |
| [2. Agente de nuvem][ex2] | Agente assíncrono | Atribua issues ao agente de nuvem |
| [3. Agentes personalizados][ex3] | Agentes especializados | Revise e use agentes personalizados |
| [4. Gerenciamento de agentes][ex4] | Monitoramento | Monitore e oriente sessões |
| [5. Iteração][ex5] | Revisão | Revise pull requests e itere sobre o trabalho |

## Pré-requisitos

Antes de participar deste workshop, confirme que você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] O agente de nuvem habilitado para sua conta ou organização

> [!TIP]
> Não tem plano pago? Estudantes verificados podem obter o GitHub Copilot gratuitamente pelo [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui os recursos usados neste workshop.

> [!NOTE]
> O agente de nuvem está disponível nos planos **Copilot Student, Pro, Pro+, Business e Enterprise**, exceto no Copilot Free. Nas contas Business ou Enterprise, um administrador precisa habilitá-lo para a organização.

> [!NOTE]
> MCP não é abordado neste percurso. Para explorar servidores MCP com o Copilot, consulte o [percurso de CLI](../cli/) ou o [percurso de VS Code](../vscode/).

## Começar

**[Comece pelo Exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
[callout-student-plan-education]: https://github.com/education/students
