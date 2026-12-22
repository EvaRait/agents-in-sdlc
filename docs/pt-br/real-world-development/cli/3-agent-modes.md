---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Use o modo Plan para concordar com uma abordagem, o Autopilot para implementar a filtragem a partir de uma issue e o modo Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Adições maiores exigem um processo consistente. O Copilot CLI permite seguir o fluxo de desenvolvimento da equipe: partir de uma issue, planejar, implementar, revisar, testar e integrar.

Nesta lição, você:

- iniciará uma conversa a partir de uma issue;
- definirá os requisitos no modo Plan;
- implementará o recurso no modo Autopilot;
- revisará o código;
- validará manualmente o recurso no navegador encaminhado.

> [!NOTE]
> Você continuará na mesma conversa e branch durante todo o fluxo do recurso.

## Cenário

O catálogo da Tailspin Toys está crescendo, e visitantes precisam filtrar jogos por categoria e editora. A issue descreve o recurso, mas detalhes como combinações de filtros precisam ser definidos antes da implementação.

## Modos de conversa

O modo controla o grau de autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar:

- **Interactive**: o agente sugere alterações e aguarda sua decisão.
- **Plan**: o agente cria um plano sem editar arquivos.
- **Autopilot**: o agente escreve código, executa testes e continua até concluir a tarefa.

## Comece pela issue

1. Retorne ao codespace e confirme que o PR de avaliações por estrelas foi integrado.
2. Atualize `main` e crie uma branch:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

3. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

4. Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**.
5. Pressione <kbd>A</kbd>, selecione a issue **Allow users to filter games by category and publisher** e pressione <kbd>C</kbd>.

## Planeje o recurso

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> até o modo **Plan**.
2. Solicite:

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. Responda às perguntas do agente sobre filtros e critérios.
4. Expanda o plano com <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux).
5. Revise e peça revisões antes da aprovação.

## Aprove o Autopilot

Após revisar o plano, selecione **Accept plan and build on autopilot (recommended)**.

O agente implementará o plano, executará testes e iterará até concluir. Se houver dependências ausentes ou conflito de portas, resolva o ambiente antes de considerar as verificações concluídas.

## Revise e verifique

1. Volte ao modo Interactive.
2. Digite `/diff` e revise a implementação e os testes.
3. Compare o resultado com a issue e as decisões do planejamento.
4. Saia da visualização com <kbd>Esc</kbd>.
5. Revise as verificações e peça correções para qualquer falha.

## Explore o recurso

Solicite ao Copilot que inicie o aplicativo:

```plaintext
Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
```

Abra a porta `4321`, teste filtros por categoria e editora, combinações e estados vazios. Depois peça ao agente que interrompa o servidor.

## Resumo e próximos passos

Você usou os modos de conversa para planejar, implementar e revisar um recurso. Continue em [Orientar o Copilot com instruções personalizadas][next-lesson].

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
