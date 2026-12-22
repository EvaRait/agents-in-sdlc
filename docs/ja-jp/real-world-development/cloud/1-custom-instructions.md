---
title: "演習 1 - カスタム instructions（cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

cloud agent がリポジトリで作業する際に従うカスタム instructions を追加します。instructions は要件、コーディング規約、レビュー基準、禁止事項をエージェントへ伝えます。

## Instruction ファイル

リポジトリ内の `.github/copilot-instructions.md` または `.github/instructions/*.instructions.md` を確認します。適用範囲と優先ルールを確認します。

## カスタム instructions を追加する

チームが採用したいドキュメント、テスト、アクセシビリティ、セキュリティの標準を追加します。曖昧な表現ではなく、検証可能な条件を記述してください。

```plaintext
Update the repository instructions to require accessible UI, relevant tests, and a concise pull request summary.
```

変更をコミットし、プッシュし、レビューしてマージします。次に cloud agent を割り当てるとき、同じ instructions が適用されることを確認します。

## まとめと次のステップ

カスタム instructions により、cloud agent の作業をプロジェクト標準へ合わせられます。次は GitHub Issue を cloud agentへ割り当てます。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
