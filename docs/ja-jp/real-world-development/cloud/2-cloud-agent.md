---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

GitHub Issue を Copilot cloud agent に割り当て、リポジトリ外で変更を実装させます。エージェントは指定したブランチと instructions に基づいて作業し、レビュー可能なプル リクエストを作成します。

## シナリオ

Tailspin Toys のゲーム詳細ページに関連ゲーム セクションを追加する Issue を割り当てます。要件、実行環境、テスト、ドキュメントを明確にします。

## cloud agent を紹介する

Issue を開き、**Assign** または **Assign to Copilot** を使って Copilot を担当者に追加します。エージェントがセッションを開始し、リポジトリを調査して変更を実装します。

## セットアップを構成する

リポジトリの Actions 設定や `.github/workflows/copilot-setup-steps.yml` を確認します。セットアップ ステップは、依存関係の復元やテスト環境の準備に必要なコマンドを定義します。

## 作業を監視する

agents dashboard または PR を開いて進捗を確認します。エージェントの質問や失敗、生成された変更をレビューし、必要な修正を依頼します。

## まとめと次のステップ

明確な Issue とカスタム instructions を使用すると、cloud agent が独立した変更を安全に進められます。次は custom agents を使って専門的なアプローチを定義します。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
