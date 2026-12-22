---
title: "Exercício 1 - Instruções personalizadas"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Os arquivos de instruções permitem fornecer contexto e padrões ao Copilot. Neste exercício, você explorará as instruções do repositório Tailspin Toys e adicionará uma regra de estilo para o código gerado.

## Cenário

A Tailspin Toys usa padrões específicos para código, testes e documentação. Esses padrões incluem comentários TSDoc, cabeçalhos de arquivo e testes de unidade.

## Explore as instruções

1. Abra `.github/copilot-instructions.md`.
2. Revise as seções **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
4. Abra `.github/instructions/astro.instructions.md` e revise as regras específicas do framework.

> [!NOTE]
> Os arquivos de instruções ajudam o Copilot a compreender o projeto, mas não substituem a revisão humana das alterações.

## Adicione uma instrução

1. Crie uma nova branch:

   ```bash
   git checkout -b custom-instructions
   ```

2. Adicione ao arquivo `.github/copilot-instructions.md` uma regra equivalente a:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. Confirme e envie a alteração:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add code documentation standards"
   git push -u origin custom-instructions
   ```

4. Abra um pull request e integre-o em `main`.

## Resumo

Você configurou o contexto do projeto para que o Copilot siga padrões específicos ao gerar código.

Continue no [Exercício 2 - modo agente][next-lesson].

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
