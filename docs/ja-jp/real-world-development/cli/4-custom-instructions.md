---
title: "レッスン 4 - カスタム指示で Copilot を導く"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、絞り込み機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行したい場合、そのガイダンスを Copilot が利用できるようにしましょう。[指示ファイル][instruction-files]では、必要なコードだけでなく、その構成方法も指定できます。絞り込み機能を実装したので、Copilot が参照した指示を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの指示とパスごとの指示ファイルがエージェントに適用される方法を確認します。
- コーディング標準が守られるように指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

優れた開発チームである Tailspin Toys には、開発手法に関するガイドラインと要件があります。具体的には次のとおりです。

- コメントには、コードの言い換えではなく、意図や自明でない判断を記述します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値、および該当する場合は注入可能な `db` 引数を説明する TSDoc/JSDoc を記述します。
- 再利用可能な Astro コンポーネントでは `Props` の契約を文書化し、関連コードが変更されたときにコメントも更新します。
- 既存の書式設定と lint のガイダンスを維持します。

指示ファイルを使い、これらの開発手法に沿ってタスクを実行するための情報を Copilot に伝えます。

## 指示ファイル

カスタム指示を使うと、コンテキストや設定を Copilot に渡し、コーディングスタイルと要件を理解させられます。コーディング規約、ライブラリ、コメントの書き方などを指定して、より関連性の高い提案やコードスニペットを得られます。指示はリポジトリ全体にも、特定のファイル種別向けにも作成できます。

指示ファイルには 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべて**のリクエストで Copilot に送信される単一の指示ファイルです。ほとんどのリクエストに関係するプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、またはタスクに適用するガイドラインを記載します。

> [!NOTE]
> 対応する指示の形式や適用範囲は、作業環境によって異なります。特定の形式に依存する前に、[カスタム指示のサポート リファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スターター プロジェクトには、すでに指示ファイルが用意されています。変更を加える前に内容を確認し、指示の効果を把握しましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで `.github/copilot-instructions.md` を開きます（ターミナルではありません）。
3. プロジェクトの簡潔な説明と、リポジトリ内のすべての Copilot とのやり取りに適用されるガイダンスを確認します。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle データレイヤー、テストなどに関する指示を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象のファイルを指定する glob であることを確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルや既存ファイルへのリンクを確認します。大きな指示セットを小さく再利用しやすいファイルに分け、Copilot が参照できる例を示せます。

## チームのガイダンスに合わせて指示ファイルを更新する

既存の指示ファイルには基本的なガイダンスがありますが、TypeScript に新しい TSDoc コメントを追加する指示がありません。`copilot-instructions.md` を更新して、この標準を追加します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクション (35 行目付近) を探します。
2. 最後の箇条書きに、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを適用する

Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。更新した指示を適用するため、会話を終了して再開します。機能のコンテキストは維持してください。

1. 絞り込みの会話が開いている場合は `/exit` を入力して閉じます。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチでリポジトリのルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   メニューが表示された場合は絞り込みの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 次のプロンプトを送信して、更新した指示を適用します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力して変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、その内容がコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルを読み込む方法を確認し、絞り込み機能に新しい標準を適用しました。このレッスンでは、次のことを行いました。

- リポジトリの指示ファイルとパスごとの指示ファイルがエージェントに適用される方法を確認しました。
- 指示ファイルを更新して、コーディング標準を確実に守るようにしました。
- 指示ファイルがコードに与える影響を確認しました。

次は、再利用可能な `quality-checks` スキルを[カスタマイズして実行し][next-lesson]、絞り込み機能を検証します。

## リソース

- [Copilot CLI にカスタム指示を追加する][instruction-files]
- [効果的なカスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
