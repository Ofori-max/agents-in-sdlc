---
title: "レッスン 5 - quality-checks スキルのカスタマイズと使用"
description: "既存の quality-checks スキルを確認し、報告形式をカスタマイズして、フィルター機能の検証に使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書く作業には、単にコードを書く以上のことが含まれます。コードが動作することは手動で検証し、指示ファイルを使用して標準に従っていることも確認しました。しかし、テストや lint、継続的インテグレーション (CI) のその他の作業はどうでしょうか。

このようなタスクには、**エージェントスキル**が適しています。スキルを使うと、こうした処理を適切に実行する方法を Copilot に伝えられます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` スキルを確認する。
- 結果の報告形式をカスタマイズする。
- スキルを実行し、出力をレビューする。

## シナリオ

Tailspin Toys では、単体テスト、lint、型チェックに `quality-checks` スキルを使用しています。チームは、結果を読みやすくするためにレポートを改善したいと考えています。

## 指示、スクリプト、リソース

エージェントスキルは、エージェントが必要に応じて読み込む、再利用可能なタスクの指示、実行可能なスクリプト、補助リソースをまとめたものです。基本的には、スキル名のフォルダーと、その中の `SKILL.md` という Markdown ファイルで構成されます。Markdown には、スキルの名前と説明を定義する frontmatter、スキルの概要、呼び出すタイミングのガイダンスが含まれます。フォルダーには、スキルから使用するスクリプトやその他のリソースを含むサブフォルダーを追加できます。

> [!NOTE]
> スキルに追加のフォルダーやファイルは必須ではありません。この例では、テストと lint に `npm` コマンドを使うため、補助ファイルは必要ありません。

スキルは、チームで共有および再利用できるようプロジェクトの `.github/skills` フォルダーに配置するか、通常は `~/.copilot/skills` にある Copilot のルートフォルダーに配置できます。

## スキルを確認する

Tailspin Toys チームが単体テスト、lint、型チェックの実行用に作成した `quality-checks` スキルを確認しましょう。

1. **Files** キャンバスがまだ開いていない場合は、レビューパネルで **+** を選択し、**File** を選択します。
2. `.github/skills/quality-checks/SKILL.md` を検索します。
3. 先頭にある `name` と `description` を読みます。説明によって、Copilot がスキルを呼び出すタイミングを判断しやすくなります。
4. 指示を読み、テストと lint の手順をどのように案内しているか確認します。

## 変更前にスキルを実行する

スキルは slash (`/`) コマンドで直接呼び出すことも、自然な言葉で呼び出すこともできます。3 種類のチェックを実行するよう Copilot に依頼しましょう。

1. モードのドロップダウンから **Interactive** を選択し、Copilot が **Interactive** モードであることを確認します。
2. 次のプロンプトを使ってスキルを呼び出します。

    ```plaintext
    Run the quality-checks skill for unit tests, lint, and type checks.
    ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

何を実行したか、成功したか、ツールが実際に何を報告したかがわかる、よりよいレポートを作成するようスキルを更新しましょう。

1. **Files** キャンバスに戻ります。
2. `.github/skills/quality-checks/SKILL.md` を開きます。
3. ファイルの末尾に次のセクションを追加します。

    ```markdown
    ## Results output formatting

    Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
    ```

ファイルは自動的に保存されます。

## 更新したスキルを実行する

更新したスキルを試してみましょう。Copilot CLI では、会話を再起動せずに編集したスキルを再読み込みできます。

1. 次のコマンドを入力します。

    ```plaintext
    /skills reload
    ```

2. 前とまったく同じプロンプトを使います。

    ```plaintext
    Run the quality-checks skill for unit tests, lint, and type checks.
    ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存のエージェントスキルをカスタマイズして使用しました。このレッスンでは、次のことを行いました。

- 単体テスト、lint、型チェックを実行する `quality-checks` スキルを確認した。
- 結果の報告形式をカスタマイズした。
- スキルを再読み込みして実行した。

この変更は、フィルター機能と一緒に機能 PR に含めます。次は、[Playwright MCP サーバーを通じて][next-lesson] Copilot がサイトを直接操作できるようにします。

## ほかのスキルの例

これらのコミュニティの例は参考資料であり、追加のタスクではありません。採用する前に、前提条件と動作を確認してください。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件文書: `prd`][prd-example]
- [図と同梱のエクスポートスクリプト: `drawio`][drawio-example]
- [ブラウザーテスト: `webapp-testing`][browser-example]

上流のコントリビューション例の名前は `make-repo-contribution` です。古い Tailspin テンプレートでは、異なる名前の `make-contribution` を使用していました。このワークショップは、どちらのコントリビューション用スキルにも依存しません。

[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
