---
title: "演習 2 - Copilot Agent Mode を使った機能追加"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot Chat の agent mode を使い、Tailspin Toys にフィルター機能を計画して実装します。

## シナリオ

ゲーム一覧にカテゴリ、発行元、テキスト検索を組み合わせたフィルターを追加します。変更はクライアント、サーバー、テストへまたがる可能性があります。

## Tailspin Toys を実行する

開発サーバーを起動し、ポート `4321` をブラウザーで開きます。変更前の動作を確認します。

## backlog を Copilot で確認する

フィルター Issue を開き、要件、受入基準、関連ファイルをエージェントへ伝えます。

## instructions を確認する

Copilot がリポジトリの instructions を読み、テストとアクセシビリティ基準を考慮していることを確認します。

## フィルター機能を実装する

agent mode で計画を作成し、承認後に変更を実装します。`/diff` または VS Code の Source Control で差分をレビューし、テストを実行します。

## まとめと次のステップ

agent mode により、関連する複数ファイルの変更を一つの会話で計画・実装できます。次は Playwright MCP を使ってブラウザー検証を行います。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
