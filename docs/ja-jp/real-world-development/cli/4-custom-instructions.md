---
title: "レッスン 4 - カスタム命令で Copilot を案内する"
description: "リポジトリの instructions を確認し、ドキュメント規約を追加して、フィルター コードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot の振る舞いをリポジトリ固有の規約に合わせるには、カスタム命令を使います。このレッスンでは既存の instruction ファイルを確認し、チームのドキュメント標準を追加し、その標準をフィルター実装へ適用します。

## シナリオ

Tailspin Toys のプロジェクトには、AI が従うべき既存のガイダンスがあります。新しいドキュメント規約を追加し、Copilot がその規約を再利用できることを確認します。

## Instruction ファイル

リポジトリ内の `.github/instructions` または `AGENTS.md` などの instruction ファイルを確認します。これらのファイルは、言語、フレームワーク、テスト、ドキュメント、セキュリティに関するプロジェクトのルールを記述します。

## 指示を確認する

1. 既存の instruction ファイルを開きます。
2. 適用範囲と優先ルールを確認します。
3. ファイル名の glob に基づいて、どのガイダンスがフィルター コードとドキュメントに適用されるかを特定します。

## チームのガイダンスを更新する

ドキュメント規約を instruction ファイルへ追加します。たとえば、見出し、画像の代替テキスト、リンク、コード ブロック、アクセシビリティに関する要件を明記します。

## 更新されたガイダンスを使う

次のようなプロンプトで Copilot にフィルター機能のドキュメント更新を依頼します。

```plaintext
Update the filtering documentation to follow the repository instruction files. Explain the behavior, include examples, and use descriptive link and image text.
```

差分をレビューし、命令が内容に反映されていることと、コード変更が意図どおりであることを確認します。

## まとめと次のステップ

カスタム命令を使うと、プロジェクト固有のルールを反復的に Copilotへ伝えられます。次は、再利用可能な agent skill を作成して品質チェックを標準化します。

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
