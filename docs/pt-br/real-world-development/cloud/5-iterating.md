---
title: "Exercício 5: Iteração sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciamento de agentes][previous-lesson] |
|:--|

## Revisão do trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em tarefas que melhoraram a experiência do usuário e adicionaram funcionalidades. Solicite ao Copilot que documente o código, implemente jogos relacionados e adicione recursos de acessibilidade. Agora revise as alterações e, se necessário, forneça feedback.

> [!NOTE]
> Os princípios de projeto de software e DevOps não mudam com a IA generativa. Sempre revise o código produzido e siga o processo normal de DevOps.

## Segurança do agente de nuvem

O agente de nuvem trabalha de forma assíncrona e sem supervisão direta. Por isso, existem restrições:

- O Copilot tem acesso somente leitura ao repositório e escrita apenas na branch usada para o código.
- O agente executa em GitHub Actions em um ambiente separado e temporário.
- Os fluxos do GitHub Actions exigem aprovação humana.
- [O acesso a recursos externos é limitado por padrão][agent-firewall], incluindo servidores MCP.

## Revise a documentação gerada

1. Volte ao repositório no github.com e abra **Pull Requests**.
2. Abra o pull request semelhante a **Add missing documentation**.
3. Se o indicador **[WIP]** estiver presente, aguarde o Copilot concluir o trabalho.
4. Selecione a guia **Files changed** e revise os comentários TSDoc, convenções de TypeScript e cabeçalhos.
5. Retorne à guia **Conversation** e aprove os fluxos de trabalho aguardando aprovação.

> [!NOTE]
> É comum que o firewall bloqueie recursos externos. Isso é esperado e pode ser personalizado conforme necessário.

## Solicite alterações ao Copilot

Você pode comentar o pull request ou uma linha específica do código e mencionar `@copilot`. Algumas sugestões:

- Adicione cabeçalhos breves ao início de cada arquivo.
- Adicione comentários TSDoc aos arquivos TypeScript e Astro.
- Crie um README que descreva a estrutura do aplicativo Astro.

Depois de comentar, selecione **View Session** para acompanhar o novo trabalho. O Copilot fará um novo commit, e você poderá revisar novamente em **Files changed**. Continue iterando até ficar satisfeito e faça o merge do pull request.

## Revise o recurso de jogos relacionados

1. Abra o pull request relacionado a `Show related games on the game details page`.
2. Selecione **Files changed** e revise a implementação.
3. Aprove os fluxos de trabalho necessários.
4. Opcionalmente, teste a branch no codespace:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

## Revise os recursos de acessibilidade

Revise o pull request criado pelo agente de acessibilidade. Confirme:

- os componentes de alternância;
- o uso de local storage;
- as alterações de CSS;
- os atributos de acessibilidade;
- o código JavaScript/TypeScript de troca de modo.

## Exercício opcional

Atribua novos itens do backlog ao agente de nuvem, por exemplo:

- criar um formulário de interesse de apoiador;
- implementar paginação;
- adicionar validação e tratamento de erros.

## Resumo

Neste percurso, você:

- revisou arquivos de instruções;
- atribuiu issues ao agente de nuvem;
- criou e usou um agente de acessibilidade;
- monitorou e orientou uma sessão;
- revisou e iterou sobre pull requests.

## Revisão e próximos passos

Você concluiu o percurso do agente de nuvem. Os outros percursos complementam o que você praticou:

- 🖥️ [Percurso de VS Code](../../vscode/) — use o modo agente do Copilot Chat e o MCP diretamente no IDE.
- 💻 [Percurso de CLI](../../cli/) — produza alterações revisadas no terminal.

[previous-lesson]: ../4-managing-agents/
[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
