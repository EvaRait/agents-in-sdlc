---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Eles são definidos por arquivos Markdown na pasta `.github/agents` do repositório. As equipes podem transformar conhecimento em agentes reutilizáveis, como um agente de acessibilidade, um agente de segurança ou um agente de testes.

Cada arquivo usa frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt que define o comportamento e a experiência do agente.

### Agentes personalizados comparados às skills de agente

Agentes personalizados e [skills de agente][agent-skills-concept] podem parecer semelhantes, mas têm papéis diferentes: o agente personalizado é o executor, enquanto as skills são ferramentas. Neste laboratório, o agente de acessibilidade revisa e atualiza o site. Durante esse trabalho, ele pode usar skills para executar fluxos de pull request ou gerenciar testes.

> [!NOTE]
> Não existe uma única forma correta de criar um agente personalizado. Teste e itere para descobrir o que funciona em seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

Neste exercício, você explorará:

- como agentes personalizados são definidos;
- como atribuir uma tarefa a um agente personalizado.

## Cenário

A Tailspin Toys quer tornar sua plataforma acessível a todas as pessoas. Os comentários recentes indicam dificuldade de leitura no tema escuro devido ao contraste insuficiente. A equipe de design pediu um modo de alto contraste que possa ser ativado e desativado.

## Revise o agente personalizado de acessibilidade

1. Retorne ao codespace e abra `.github/agents/accessibility.md`.
2. Observe os campos YAML `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Revise as responsabilidades principais, as melhores práticas de acessibilidade, exemplos de HTML/CSS/JavaScript e os erros comuns.

## Crie e atribua uma issue

1. Acesse seu repositório e selecione a guia **Issues**.
2. Selecione **New issue** e depois **Blank issue**.
3. Defina o título como `Add high contrast mode to website`.
4. Use esta descrição:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. Crie a issue.
6. Selecione **Assign to Copilot** e escolha **Accessibility agent**.

   ![Atribuição do agente de nuvem com o agente de acessibilidade destacado](../../../_images/ex5-select-custom-agent.png)

7. Selecione **Assign**.

## Resumo e próximos passos

Este exercício apresentou agentes personalizados no GitHub Copilot. Com eles, você pode codificar a experiência e os padrões da equipe em assistentes reutilizáveis.

A seguir, monitore e oriente a sessão do agente a partir da página de agentes.

---

| [← Lição anterior: agente de nuvem do Copilot][previous-lesson] | [Próxima lição: monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
