---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行したい場合や、Copilot に知っておいてほしい背景情報がある場合は、コンテキストを利用できるようにしましょう。[指示ファイル][instruction-files]を使うと、何を実行するかだけでなく、その方法も Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスごとの指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。

> [!NOTE]
> VS Code や CLI の環境とは異なり、この演習では指示を追加する前後に同じプロンプトを使う比較は行いません。Copilot cloud agent は GitHub Issue で非同期に動作するため、リアルタイムの比較が難しいからです。後の演習で cloud agent のプルリクエストをレビューするときに、指示ファイルが及ぼした影響を確認します。

## 指示ファイル

### シナリオ

優れた開発チームである Tailspin Toys には、開発手法に関するガイドラインと要件があります。具体的には次のとおりです。

- データレイヤーには、必ずユニットテストを用意します。
- UI はダークモードにして、モダンな見た目にします。
- コード内に TSDoc doc comment を使ってドキュメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントを記述します。

指示ファイルを使い、これらの開発手法に沿ってタスクを実行するための情報を Copilot に伝えます。

### カスタム指示

カスタム指示を使うと、コンテキストや設定を Copilot に渡し、コーディングスタイルと要件を理解させられます。コーディング規約、ライブラリ、コメントの書き方などを指定して、より関連性の高い提案やコードスニペットを得られます。リポジトリ全体にも、特定のファイル種別向けにも指示を作成できます。

指示ファイルには 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべて**のリクエストで Copilot に送信される単一の指示ファイルです。ほとんどのチャットや CLI リクエストに関係するプロジェクト全体の情報を記載します。たとえば技術スタック、作成中のものの概要、ベストプラクティス、その他の全体的なガイダンスです。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成、ユニットテストの追加などに関するガイドラインを記載できます。

> [!NOTE]
> IDE で作業する場合、指示ファイルがコード生成に使われるのは Copilot Chat の場合だけです。コード補完や次の編集候補には適用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの指示ファイルと `applyTo` frontmatter がある `*.instructions.md` ファイルの両方を使います。
>
> Copilot は、AGENTS.md や CLAUDE.md など、[ほかの標準形式の指示ファイル][custom-instructions-support]もサポートしています。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルを作成する詳しい方法は、このワークショップの範囲外です。ただし、サンプルプロジェクトに含まれるファイルは代表的な方法を示しています。基本は次のとおりです。

- `copilot-instructions.md` は、作成中のもの、プロジェクト構成、全体的なコーディング標準など、プロジェクト全体のガイダンスに集中させます。
- `*.instructions.md` は、ファイル種別 (ユニットテスト、Astro コンポーネント、データレイヤー) または特定のタスクに関する指示に使います。
- 自然言語で明確に記述します。望ましいコードと望ましくないコードの例も示します。

指示ファイルの作り方に唯一の正解はありません。AI の使い方と同様に、試行錯誤を通してプロジェクトに合う方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトで、指示ファイルを充実させることをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot に指示ファイルを生成してもらうこともできます。画面ごとに操作方法が異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。必要に応じて、その画面を扱うレッスンで説明します。
>
> テンプレートや出発点を探す場合は、指示ファイル、カスタムエージェントなどが集まった [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに用意された指示ファイルを読みます。中核となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** のガイダンスも確認してください。これらの指示は Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象を決める glob (リポジトリのルートからの相対パス) を指定しています。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルが対象です。
5. このプロジェクトでユニットテストを作成する際の指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、一番下までスクロールします。`unit-tests.instructions.md` などの指示ファイルやプロジェクト内の既存ファイルへのリンクがあります。大きな指示セットを小さく再利用しやすいファイルに分け、コード生成時に Copilot が従う例を示せます (記載されたパスはリポジトリのルートではなく、この指示ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションに、プロジェクトのコーディング標準があります。ただし、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc doc comment とファイルコメントヘッダーのルールを追加します。

## リポジトリの標準を追加する

次は、TSDoc doc comment とファイルレベルのコメントヘッダーをコード内に記述する、プロジェクト全体のルールを追加します。後の演習で cloud agent が Issue に取り組む際、この指示を参照します。

編集の前にブランチを作成します。cloud agent は Issue の対象ブランチから指示を読み込みますが、変更を整理してコミットします。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` にプロジェクト全体の情報を記載し、コードの提案を改善するための標準を追加します。

1. `.github/copilot-instructions.md` を再度開きます。
2. **Code formatting requirements** セクション (27 行目付近) を探します。現在はコーディング標準が記載されていますが、コード内ドキュメントのルールはありません。そのため、生成された helper には doc comment がありませんでした。
3. 既存の標準の直後に、次の Markdown を追加し、ファイルコメントヘッダーと TSDoc doc comment を記述するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 指示ファイルは、全体に適用する `.github/copilot-instructions.md` と、言語、ファイル種別、タスクに適用する `*.instructions.md` のどちらにも作成できます。doc comment のルールなど、プロジェクト全体の標準にはリポジトリレベルのファイルが適しています。

## 指示の更新をコミット、プッシュ、マージする

cloud agent は、Issue の対象となるブランチの指示ファイルを読み込みます。次の演習で Issue を Copilot に割り当てると、`main` を基にブランチが作成されます。そのため、cloud agent が指示を参照できるように、変更を `main` にマージする必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプルリクエストを作成してマージします。次の演習で Issue を割り当てると、cloud agent はこの指示を読み込みます。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチ作成を省略して、変更を `main` に直接コミットできます。ここでは実際のプロジェクトでの進め方に近づけるため、ブランチを使っています。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを得る方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。残りの演習で cloud agent が作成するプルリクエストをレビューするときに、この標準が反映されているか確認します。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot をカスタマイズするための指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
