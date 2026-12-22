---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Playwright MCP サーバーを使い、Copilot Chat にブラウザー操作と検証を依頼します。

## Model Context Protocol（MCP）とは

MCP は Copilot をブラウザー、データベース、APIなどの外部ツールへ接続します。

## MCP 設定を確認する

リポジトリまたはワークスペースの MCP 設定を開き、Playwright サーバーが構成されていることを確認します。

## Playwright MCP サーバーを追加する

サーバー名、実行コマンド、必要な権限を確認します。サーバーを起動し、Copilot Chat で利用可能になったことを確認します。

## サーバーを起動して信頼する

必要な場合は、ワークスペースまたはサーバーを信頼します。ブラウザーをローカルで操作できるか確認します。

## フィルター機能をテストする

次のように Copilotへ依頼します。

```plaintext
Use Playwright MCP to open the app, test filtering combinations and empty results, and report any visual or accessibility issues.
```

## ブランチを公開して PR を作成する

検証に成功したら、ブランチを公開し、変更ファイルとテストを確認して PR を作成します。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
