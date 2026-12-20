---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の 2 つの演習では、Copilot cloud agent にユーザー体験の改善と機能追加を目的とした 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の[エージェント ページ][agents-page]など、さまざまなツールで管理できます。このミッション コントロールでは、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 進行中のセッションに追加の機能を依頼し、作業の方向を調整します。

## シナリオ

ハイコントラスト モードをエージェントに依頼した後、チームはライトモードも追加する良い機会だと考えました。サイトのスタイルと切り替え機能を更新する作業をすでに進めているため、ライトモードも含めるのが合理的です。エージェントに追加の指示を送り、両方のモードを実装するよう導きます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの状態を確認しましょう。

1. [Copilot エージェント ページ](https://github.com/copilot/agents)に移動します。
2. メイン領域と左側の領域にあるタスク一覧を確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲーム変更用の API を生成する。
   - Web サイトにハイコントラスト モードを追加する。
3. 実行中のタスクを 1 つ選択し、Copilot が実行した作業を確認します。たとえば、コードのチェックアウト、環境の作成、MCP サーバーのセットアップ、タスクを完了するための処理などがあります。

> [!NOTE]
> 表示される手順は、作業の状態や Copilot が選択した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) の領域も確認します。PR と変更されたファイルを監視できます。

## cloud agent に追加の指示を送る

進行中のタスクを確認できたので、ハイコントラスト モードの作業中にライトモードも追加するよう Copilot に依頼します。

1. ハイコントラスト モードの追加に関するセッションを選択します。タイトルは Copilot が付けた名前や現在の状態によって異なります。

   ![ミッション コントロールでのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![エージェント ページで、作業中の Copilot のセッションに追加の指示を送るダイアログが強調表示されている](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に含めることを確認します。

## Copilot に作業を続けてもらう

前と同じように、Copilot は更新されたタスクに取り組みます。プロンプトを送信した時点で実行していた手順が終わると、新しい依頼が作業に取り込まれます。

今回も完了まで数分かかります。その間、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

GitHub Copilot cloud agent のタスクを監視して案内する中心的な場所である、Copilot エージェント ページについて学びました。このミッション コントロールでは、進行中および完了したタスクの追跡、実行内容の確認、進行中のタスクへの指示追加ができます。

このレッスンでは、次のことを行いました。

- ミッション コントロールとエージェント ページで cloud agent のタスクを監視しました。
- 進行中のセッションに機能追加を依頼しました。

Copilot がアクセシビリティ機能を作成している間に、次は[Copilot が作成したプルリクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot エージェント ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
