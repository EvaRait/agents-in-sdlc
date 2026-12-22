---
title: "Lição 2 - Adicionar avaliações por estrelas: uma vitória rápida"
description: "Use o Copilot CLI para alterar os cards de jogos, revisar a mudança em um navegador encaminhado e integrá-la no primeiro pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e experimentou uma conversa, é hora de fazer sua primeira alteração no projeto. Ela será pequena: os jogos já têm uma avaliação por estrelas nos dados, mas os cards da página inicial ainda não a exibem. Peça ao agente que mostre essa avaliação, revise a mudança e faça o merge no primeiro pull request.

Nesta lição, você:

- iniciará uma conversa focada em uma branch de recurso;
- solicitará ao agente uma pequena alteração;
- revisará a alteração com `/diff`;
- executará o aplicativo e verificará a mudança em um navegador encaminhado;
- abrirá e integrará seu primeiro pull request.

## Cenário

Cada jogo da Tailspin Toys pode ter uma avaliação por estrelas, já exibida na página de detalhes. Os cards da página inicial mostram apenas título, categoria, editora e descrição. Como aquecimento, solicite ao agente que exiba a avaliação existente em cada card.

## Anatomia de uma conversa

Uma **conversa** é onde você trabalha com o Copilot CLI em uma tarefa. Ao contrário do aplicativo Copilot, uma conversa normal no CLI usa o repositório e a branch atualmente ativos no terminal.

Dentro dela, você verá os prompts e respostas, a atividade do agente e as alterações que pode inspecionar com `/diff`.

## Inicie uma conversa e solicite a alteração

1. Retorne ao codespace.
2. Abra o terminal e inicie o Copilot:

   ```bash
   copilot --yolo
   ```

3. Inicie uma nova sessão com `/new` e pressione <kbd>Enter</kbd>.
4. Use este prompt:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## Revise o diff

Todas as alterações geradas por IA devem ser revisadas antes do merge.

1. Digite `/diff` e examine todos os arquivos alterados.
2. Confirme que o card mostra a nota numérica quando ela existe e `No rating yet` quando `starRating` é `null`.
3. Confirme que os testes cobrem os dois estados.
4. Revise os resultados das verificações e peça correções se houver falhas.

> [!NOTE]
> Como o Copilot é probabilístico, o código exato pode variar. Revise o comportamento, não uma implementação específica.

## Verifique as alterações

1. Peça ao Copilot que inicie o aplicativo:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Quando a porta `4321` estiver disponível no Codespaces, selecione **Open in Browser**.
3. Confirme que os cards exibem a avaliação de cinco.
4. Peça ao Copilot que interrompa o servidor:

   ```plaintext
   Stop the development server you started.
   ```

## Abra e integre o primeiro pull request

1. Peça ao agente que confirme a alteração:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Digite `/pr create`. O Copilot CLI envia o commit e mostra a URL do PR.
3. Abra o PR e revise os arquivos e verificações.
4. Selecione **Merge pull request** e confirme o merge.
5. Atualize `main`:

   ```bash
   git checkout main
   git pull
   ```

## Resumo e próximos passos

Você criou e integrou sua primeira alteração com o Copilot CLI. Continue na [Lição 3 - Modos de agente: Plan e Autopilot][next-lesson].

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
