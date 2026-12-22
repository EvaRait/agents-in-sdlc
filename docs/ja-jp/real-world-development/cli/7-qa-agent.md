---
title: "レッスン 7 - QA エージェントの作成と利用"
description: "Issue 要件、品質チェック skill、Playwright MCP を組み合わせた QA カスタム エージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

カスタム エージェントを使うと、特定の役割とツールを持つ再利用可能なアシスタントを定義できます。このレッスンでは、Issue 要件、品質チェック skill、Playwright MCP を組み合わせた QA エージェントを作成します。

## シナリオ

フィルター実装をレビューする際、機能要件、アクセシビリティ、ブラウザー動作を同じ観点で繰り返し確認できるQA エージェントが必要です。

## カスタム エージェントとは

カスタム エージェントは、役割、指示、利用ツールを定義したプロファイルです。テスト、レビュー、ドキュメントなどの専門作業に合わせて構成できます。

## QA プロファイルを作成する

リポジトリのカスタム エージェント設定を開き、新しい `qa-agent` プロファイルを作成します。目的、受入条件、使用するツール、結果の形式を記述します。

## プロファイルを確認する

エージェントが変更を実装せず、Issue 要件とアプリの動作を検証することを確認します。問題を検出した場合は、再現手順、対象ファイル、推奨修正を報告させます。

## Issue に対して QA を実行する

```plaintext
Act as the QA agent. Review the filtering issue and implementation, run the quality checks, use Playwright MCP to verify the browser behavior, and report each issue with evidence.
```

## まとめと次のステップ

QA エージェントを使うと、専門的なレビュー手順を繰り返し利用できます。次は、コンテキスト、モデル、セッション共有、cloud delegationを管理するスラッシュ コマンドを確認します。

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../9-cli-power-tools/
