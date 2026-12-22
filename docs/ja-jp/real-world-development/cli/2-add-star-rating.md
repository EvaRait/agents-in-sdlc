---
title: "レッスン 2 - 星評価の追加：最初の改善"
description: "Copilot CLI を使ってゲーム カードを小さく変更し、転送されたブラウザーで確認して、最初のプル リクエストとしてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI をインストールして会話を試したので、プロジェクトへの最初の変更を行います。ゲームの星評価はデータにすでに存在し、詳細ページにも表示されていますが、ホームページのカードには表示されていません。エージェントに既存の評価をカードへ表示させ、変更を確認してマージします。

このレッスンでは次のことを行います。

- 機能ブランチで Copilot との会話を開始します。
- エージェントに小規模な変更を依頼します。
- `/diff` を使って変更をレビューします。
- 転送されたブラウザーでアプリを実行し、変更を確認します。
- 最初のプル リクエストを作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、詳細ページでは表示されています。ホームページのゲーム カードにはタイトル、カテゴリ、発行元、説明だけが表示されています。ウォームアップとして、カードごとに既存の評価を表示する小さく独立した変更を行います。

## 会話を開始して変更を依頼する

1. Codespace のターミナルを開きます。
2. ターミナルが開いていなければ、<kbd>Control</kbd>+<kbd>\`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）を押します。
3. 次のコマンドで Copilot を起動します。

   ```bash
   copilot --yolo
   ```

4. `/new` を実行し、<kbd>Enter</kbd> を押して新しいセッションを開始します。
5. 次のプロンプトで変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## 差分をレビューする

小規模な変更でも、マージ前に AI が生成したすべての変更をレビューします。

1. `/diff` を入力し、変更されたファイルを確認します。
2. 評価がある場合は数値が表示され、`starRating` が `null` の場合は `No rating yet` が表示されることを確認します。
3. 両方の状態をテストでカバーしていることを確認します。
4. チェックの結果を確認し、失敗があれば修正を依頼します。
5. レビューが完了したら、<kbd>Esc</kbd> を押して差分画面を終了します。

> [!NOTE]
> Copilot を含む生成 AI は確率的なため、生成されたコードは実装ごとに異なる場合があります。特定の実装ではなく、期待する動作をレビューしてください。

## 変更を確認する

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**Open in Browser** を選択します。
3. ゲーム カードに 5 満点の評価が表示されることを確認します。
4. Copilot にサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初のプル リクエストを作成してマージする

1. デフォルト エージェントに変更をコミットするよう依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。
3. 表示された PR URL を開き、変更ファイルとチェックをレビューします。
4. 準備ができたら **Merge pull request** を選択し、マージを確定します。
5. Codespace に戻り、`/exit` で Copilot CLI を終了します。

## まとめと次のステップ

GitHub Copilot CLI を使って最初の変更を公開できました。次はフィルター Issue を起点に、Plan モードと Autopilot モードを使ってより大きな機能を実装します。

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
