---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa deve ser executada de uma forma específica ou há informações de contexto que o Copilot precisa conhecer, esse contexto deve estar acessível. Os [arquivos de instruções][instruction-files] fornecem essa orientação, para que o Copilot entenda não apenas **o que** você deseja, mas também **como** deseja que seja feito.

Neste exercício, você:

- explorará como contexto específico do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções associados a caminhos;
- adicionará um novo padrão global ao arquivo `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos percursos de VS Code e CLI, você não executará um prompt de antes/depois aqui. O agente de nuvem do Copilot trabalha de forma assíncrona em issues do GitHub, portanto o impacto é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do arquivo de instruções posteriormente neste percurso ao revisar os pull requests produzidos pelo agente.

## Arquivos de instruções

### Cenário

Como uma boa empresa de desenvolvimento, a Tailspin Toys tem requisitos e diretrizes de práticas de desenvolvimento:

- A camada de dados sempre precisa de testes de unidade.
- A interface deve usar o modo escuro e uma aparência moderna.
- A documentação deve ser adicionada ao código por meio de comentários TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo explicando sua finalidade.

Ao usar arquivos de instruções, você garante que o Copilot tenha as informações necessárias para agir de acordo com essas práticas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot para que ele compreenda melhor seu estilo de código e seus requisitos. Existem dois tipos:

- `.github/copilot-instructions.md`, um único arquivo de instruções enviado ao Copilot em todas as solicitações feitas ao repositório.
- Arquivos `.github/instructions/*.instructions.md`, criados para tarefas ou tipos de arquivo específicos.

> [!NOTE]
> Ao trabalhar no IDE, os arquivos de instruções são usados na geração de código do Copilot Chat, não no preenchimento automático ou nas sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam arquivos no nível do repositório e arquivos `*.instructions.md` com frontmatter `applyTo`.

## Explore os arquivos de instruções deste projeto

1. Abra `.github/copilot-instructions.md`.
2. Revise a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra a pasta `.github/instructions` e examine os arquivos de instruções para Astro, camada de dados Drizzle, testes e outros componentes.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo`, que define quais arquivos correspondem às instruções.
5. Leia as instruções específicas para criar testes de unidade deste projeto.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Adicione um novo padrão ao repositório

1. Crie e mude para uma nova branch no terminal do codespace:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abra `.github/copilot-instructions.md`.
3. Localize a seção **Code formatting requirements** e adicione as linhas abaixo das diretrizes existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

## Confirme, envie e integre a atualização

1. Prepare e confirme:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra um pull request da branch `custom-instructions-cloud` para `main` no github.com e faça o merge. O agente de nuvem lerá essas instruções ao trabalhar nas issues atribuídas no próximo exercício.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções e adicionou um novo padrão global ao repositório. Esse padrão será aplicado nos pull requests que o agente gerar.

Continue no [Exercício 2 - agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [Awesome Copilot — coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://github.com/github/awesome-copilot
