---
title: "レッスン 3 - エージェント モード：Plan と Autopilot"
description: "Plan でアプローチを合意し、Autopilot で Issue のフィルター機能を構築し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

このレッスンでは、Copilot CLI の会話モードを使ってフィルター機能を計画、実装、レビューします。まず Plan モードで変更方針を確認し、Autopilot モードで承認済みの計画を実装し、Interactive モードで生成結果を確認します。

## シナリオ

Tailspin Toys のゲーム一覧にはフィルターが必要です。フィルターはカテゴリ、発行元、テキスト検索を組み合わせて利用できる必要があります。

## 会話モード

- **Plan モード**では、エージェントが変更前に調査と計画を行います。
- **Autopilot モード**では、承認後にエージェントが計画を継続して実装します。
- **Interactive モード**では、各アクションの前に確認を求められます。

## Issue から開始する

Codespace のリポジトリで Copilot CLI を開き、フィルター Issue を選びます。プロンプトには Issue 番号または要件を含め、スコープを明確にします。

```plaintext
Implement the filtering issue. Start in plan mode, explain the affected files and validation plan, and wait for my approval before making changes.
```

## 計画を承認する

エージェントが提示するファイル、データフロー、テスト、受入条件をレビューします。計画が要件を満たしている場合は、次のステップまたは Autopilot モードへの切り替えを承認します。

## 実装をレビューして確認する

実装後に `/diff` を使って変更を確認します。フィルターの組み合わせ、空の結果、既存デザイン、テストを確認し、失敗したチェックを修正します。新しい機能は転送されたブラウザーで確認してください。

## まとめと次のステップ

Plan モードで実装方針を合意し、Autopilot モードで変更を作成し、Interactive モードで確認する方法を学びました。次は、リポジトリ標準を Copilot に伝えるカスタム命令を追加します。

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
