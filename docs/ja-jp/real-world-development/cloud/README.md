---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** は GitHub 上で非同期に作業を進めます。Issue を割り当てると、cloud agent がバックグラウンドでリポジトリを調査し、変更を行い、プル リクエストを作成します。

演習では、cloud agent が従うカスタム instructions を追加し、GitHub Issue を割り当てて実装を依頼します。custom agents を使ってアプローチを調整し、agents dashboard でセッションを監視・案内し、作成された PR をレビューして結果を反復します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成します |
| [1. カスタム instructions][ex1] | コンテキスト | cloud agent が従うカスタム instructions を追加します |
| [2. Cloud agent][ex2] | 非同期エージェント | Copilot cloud agent に Issue を割り当てます |
| [3. カスタム エージェント][ex3] | 専門エージェント | カスタム エージェントを確認して使用します |
| [4. エージェントの管理][ex4] | 監視 | エージェント セッションを監視して案内します |
| [5. 繰り返し][ex5] | レビュー | PR をレビューし、Copilot の作業を反復し、次のステップを選びます |

## 前提条件

- 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを持つ GitHub アカウント
- アカウントまたは Organization で Copilot cloud agent が有効になっていること

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。

> [!NOTE]
> MCP はこのワークショップでは扱いません。MCP サーバーを使用するには、[CLI ワークショップ](../cli/) または [VS Code ワークショップ](../vscode/) を参照してください。

**[演習 0：前提条件から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
[callout-student-plan-education]: https://github.com/education/students
