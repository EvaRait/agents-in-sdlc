---
title: "レッスン 6 - Playwright MCP を使って機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルター機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

このレッスンでは、Model Context Protocol（MCP）サーバーを使って Copilot にブラウザー操作機能を提供します。Playwright MCP を使うと、表示、操作、スクリーンショット、アクセシビリティに関する確認を Copilot の会話内で依頼できます。

## シナリオ

フィルター機能は単体テストだけでなく、実際のブラウザーで検証する必要があります。MCP サーバーを使って Copilot がアプリを開き、操作し、結果を確認できるようにします。

## Model Context Protocol（MCP）とは

MCP は、Copilot をデータソースやツールへ接続する標準です。MCP サーバーはブラウザー、データベース、API、クラウド サービスなどの機能を公開できます。

## Playwright MCP サーバーを追加する

`/mcp` または Copilot CLI の MCP 設定から Playwright サーバーを確認または追加します。サーバー名、トランスポート、必要な権限が正しいことを確認します。

## Copilot に Playwright で機能を確認させる

アプリを起動し、次のように Copilotへ依頼します。

```plaintext
Use Playwright MCP to open the app, test the filtering combinations, verify empty results, and report any visual or accessibility issues.
```

ブラウザー操作の結果を確認し、問題があれば修正を依頼します。

## まとめと次のステップ

Playwright MCP を使うと、ブラウザーでのエンドツーエンド検証をエージェントのワークフローへ組み込めます。次は、QA の観点を再利用可能なカスタム エージェントへまとめます。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
