---
title: "レッスン 12 - GitHub Pages でサイトを公開する"
description: "GitHub Copilot app を使って Pages ワークフローを設定し、プル リクエストをレビューして、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz の公開先を用意します。Copilot はワークフローの準備と公開作業を案内できますが、変更のレビューとサイトの公開確認は担当者が行う必要があります。

このレッスンでは次のことを行います。

- GitHub Pages のデプロイを設定するよう Copilot に依頼します。
- マージ前にワークフローとプル リクエストをレビューします。
- デプロイを確認し、公開されたサイトを検証します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、利用者が簡単に試せる公開先が必要です。単一ファイルのサイトを GitHub Pages に公開すると、サーバーやランタイムを追加せずに公開 URL から利用できるようになります。

## Copilot にデプロイ準備を依頼する

> [!WARNING]
> プル リクエストを作成すると、コードがコミットおよびプッシュされる場合があります。送信前に承認設定と対象リポジトリを確認してください。**Approve all** を使用すると、個別の確認プロンプトは表示されない場合があります。

Copilot app の `space-quiz` セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプル リクエストをレビューする

1. README はリポジトリに存在しない場合だけ追加されることを確認します。
2. ビルドとデプロイの手順、トリガー、権限など、プル リクエストの変更をレビューします。
3. デフォルト ブランチからデプロイされ、未マージのプル リクエストからはデプロイされないことを確認します。
4. 必要な修正を依頼し、更新された差分をレビューします。マージを承認する前に、必須のプル リクエスト チェックがすべて通過するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みのプル リクエストをマージし、リポジトリの Pages 設定を変更し、サイトを公開することをエージェントに承認します。レビューを完了し、リポジトリとプル リクエストを確認してから送信してください。承認設定によっては追加の確認プロンプトなしで実行される場合があります。

レビューしたプル リクエスト番号を `<PR_NUMBER>` に設定し、別のプロンプトとして送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた space-quiz のプル リクエスト、Build website、Upload artifact、Deploy to Pages の各ステップを含む成功した GitHub Actions の Deploy website 実行、および yourname.github.io/space-quiz/ にある公開済み Space Quiz を示す 3 様ステップの図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages を有効化またはマージできない場合は、提示された具体的な手順に従ってください。デプロイが成功し、公開サイトが読み込まれるまでタスクは完了したものとして扱わないでください。

## まとめと次のステップ

Space Quiz をライブ サイトとして公開し、エージェントの報告だけに頼らずデプロイを確認できました。[レッスン 13: 振り返りと次のステップ][next-lesson]へ進みます。

[next-lesson]: ../13-review/
