---
title: "演習 1 - カスタム instructions（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot Chat が従うリポジトリ固有の instructions を追加します。

## Instruction ファイル

`.github/copilot-instructions.md` または `.github/instructions/*.instructions.md` を確認します。適用範囲、優先ルール、ファイル glob を確認します。

## ブランチを作成する

```bash
git switch -c update-instructions
```

## Copilot Chat を使って instructions を更新する

チームのドキュメント、アクセシビリティ、テスト、セキュリティ基準を instruction ファイルへ追加するよう Copilot に依頼します。

## プロンプトを再実行する

instructions を追加した後で同じタスクを依頼し、Copilot の結果がリポジトリ規約に沿うか比較します。

## コミットしてプッシュする

差分をレビューし、コミットしてブランチをプッシュします。プル リクエストを作成し、レビュー後にマージします。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
