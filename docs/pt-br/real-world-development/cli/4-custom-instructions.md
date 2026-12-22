---
title: "Lição 4 - Orientar o Copilot com instruções personalizadas"
description: "Explore instruções do repositório, adicione um padrão de documentação e aplique-o ao código da filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] descrevem não apenas **o que** deve ser criado, mas também **como** o código deve ser estruturado.

Nesta lição, você:

- explorará instruções de repositório e instruções associadas a caminhos;
- atualizará o arquivo de instruções;
- observará o efeito dessas instruções no código.

## Cenário

A Tailspin Toys adota diretrizes como:

- comentários devem explicar intenção e decisões não óbvias;
- funções exportadas devem usar comentários TSDoc/JSDoc;
- componentes Astro devem documentar os contratos de `Props`;
- a orientação de formatação e lint deve ser preservada.

## Arquivos de instruções

Há dois tipos principais:

- `.github/copilot-instructions.md`: orientações globais enviadas a todas as solicitações;
- `.github/instructions/*.instructions.md`: orientações específicas por linguagem, tipo de arquivo ou tarefa.

> [!NOTE]
> Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support] para formatos disponíveis em cada ambiente.

## Explore os arquivos

1. Abra `.github/copilot-instructions.md`.
2. Revise os padrões de código aplicáveis a todas as interações.
3. Abra `.github/instructions`.
4. Examine as instruções para Astro, Drizzle, testes e outros componentes.
5. Abra `.github/instructions/unit-tests.instructions.md` e observe `applyTo`.
6. Abra `.github/instructions/drizzle.instructions.md` e veja como ele aponta para exemplos e outros arquivos.

## Atualize as instruções

Em `.github/copilot-instructions.md`, localize **Code formatting guidance** e adicione:

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

Salve o arquivo.

## Use a orientação atualizada

1. Digite `/exit` para sair da conversa, preservando o histórico.
2. Na branch `game-filters-cli`, execute:

   ```bash
   copilot --resume
   ```

3. Selecione a conversa da filtragem e confirme a branch.
4. Solicite:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

5. Digite `/diff` e revise os comentários TSDoc adicionados aos arquivos TypeScript.

## Resumo e próximos passos

Você explorou como o Copilot CLI recebe contexto dos arquivos de instruções e aplicou um novo padrão à funcionalidade.

Continue com a [skill reutilizável quality-checks][next-lesson].

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
