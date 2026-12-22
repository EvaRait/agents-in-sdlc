---
title: "実世界の開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオと Tailspin Toys の共有バックログを使い、ソフトウェア開発ライフサイクル全体で GitHub Copilot を体験します。変更の計画、コード作成、動作テスト、プル リクエストのレビュー、エージェントによる作業管理を反復的に行います。

## シナリオ

Tailspin Toys の新しい開発者になったつもりで作業します。Tailspin Toys はボードゲーム向けクラウドファンディングを提供する架空の企業です。チームのバックログは GitHub Issue として登録済みで、フィルターやページネーションなどの機能追加に加えて、アクセシビリティやコーディング規約の改善も含まれています。

## 環境を選択する

GitHub Copilot は作業環境に応じて利用できます。ワークショップで使用する環境を選択してください。各ワークショップはそれぞれ専用のセットアップから始まり、共有の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルからエージェント型アシスタントを使用します。Plan モード、Autopilot モード、instructions、skills、custom agents、Playwright MCP、Agent Merge、スラッシュ コマンドを活用します。

### [GitHub Copilot app][app]

エージェント セッションを並列実行し、セッション モードを切り替え、canvas で共同作業し、GitHub の Issue とプル リクエストをデスクトップ アプリから管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue をエージェントに非同期で割り当て、作業を案内し、進捗を監視し、作成されたプル リクエストをレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れることなく、Copilot Chat の agent mode、MCP サーバー、custom agents を利用できます。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
