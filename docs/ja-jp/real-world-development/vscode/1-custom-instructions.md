---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行したい場合や、Copilot に知っておいてほしい背景情報がある場合は、コンテキストを利用できるようにしましょう。Copilot とコンテキストを共有する方法はいくつかあります。代表的なものが[指示ファイル][instruction-files]です。コード生成の指針を伝え、必要なコードだけでなく、その方法も Copilot に理解させます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスごとの指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- *現在の* 指示を使って、絞り込み機能の最初のデータ部分 (publishers helper) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 同じプロンプトを再実行し、生成コードが新しい標準に従う様子を確認します。
- 指示の更新と絞り込みの最初の実装を `main` にコミットし、次の演習で新しい指示を使えるようにします。

> [!CAUTION]
> 生成コードが設定した標準から外れることがあります。Copilot は確率的に動作します。この演習の目的は、指示の更新前後で振る舞いがどう変わるかを確認することであり、出力を 1 文字ずつ一致させることではありません。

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

- `.github/copilot-instructions.md` は、リポジトリに対する**すべて**のリクエストで Copilot に送信される単一の指示ファイルです。ほとんどのリクエストに関係するプロジェクト全体の情報を記載します。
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

このリポジトリに含まれている指示ファイルを確認します。中核となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指示にも注目してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データレイヤー、テストなどの指示があることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象を決める glob (リポジトリのルートからの相対パス) を指定しています。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルが対象です。
5. このプロジェクトでユニットテストを作成するための指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて一番下までスクロールし、`unit-tests.instructions.md` などの指示ファイルや、プロジェクトの既存ファイルへのリンクを確認します。大きな指示セットを小さく再利用しやすいファイルに分け、Copilot が参照できる例を示せます (記載されたパスは指示ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションに、プロジェクトのコーディング標準があります。ただし、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc doc comment とファイルコメントヘッダーのルールを追加します。

## 変更用ブランチを作成する

ベストプラクティスに従い、作業用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する*前に* Copilot Chat を使う

カスタム指示の効果を確認するため、まず現在の指示でプロンプトを送信します。その後、指示を更新して同じプロンプトを再送信し、違いを確認します。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

1. 前の演習のエディター タブを閉じ、Copilot が必要なコンテキストだけを読み込むようにします。
2. `src/lib/publishers.ts` を開き、helper の配置場所を Copilot に伝えます。
3. Chat ビューのエージェント選択メニューで **Agent** を選択し、ファイルを変更できるようにします。

   ![Chat ビューのエージェント選択メニュー](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べてコードを更新します。helper とテストの両方が変更されることがあります。
6. 提案された helper が、第一引数に `db` client を受け取り、publishers の型付き配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約によるものです。
7. 提案されたコードに TSDoc doc comment とファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加する場合があります。その場合も問題ありません。指示を更新した後の動作がより一貫することが、この演習のポイントです。

## リポジトリの標準を追加する

`.github/copilot-instructions.md` にプロジェクト全体の情報を記載し、コードの提案を改善するための標準を追加します。

1. `.github/copilot-instructions.md` を再度開きます。
2. **Code formatting requirements** セクション (27 行目付近) を探します。現在はコーディング標準が記載されていますが、コード内ドキュメントのルールがありません。
3. 既存の標準の直後に、次の Markdown を追加して、ファイルコメントヘッダーと TSDoc doc comment を記述するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、指示ファイルは全体に適用する `.github/copilot-instructions.md` と、言語、ファイル種別、タスクに適用する `*.instructions.md` のどちらにも作成できます。doc comment のルールなど、プロジェクト全体の標準にはリポジトリレベルのファイルが適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻って **New Chat** を選び、コンテキストをクリアします。
2. `src/lib/publishers.ts` を選択し、Copilot が適切なファイルに注目するようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが追加されていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot を新しいプロジェクト標準に従わせ、次の演習で使う実際のコードに適用できました。

## 指示の更新をコミットしてブランチをプッシュする

指示ファイルも、ほかのファイルと同じようにソース管理で扱います。変更をコミットしてリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで `git status` を実行し、指示と helper の変更を確認します。
3. 指示の更新と helper の作成に Copilot が加えた変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の関連変更 (たとえばテスト) が表示される場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の Issue に関連付けたプルリクエストを作成します。手動で行う代わりに、Copilot に Issue を探して、PR を作成してマージするよう依頼します。

> [!NOTE]
> この演習では Copilot に GitHub 上の操作を依頼します。プロジェクト テンプレートでは GitHub のツールがあらかじめ接続されています。Copilot が初めて使うときに、VS Code でサインインを求められる場合があります。案内に従ってください。この接続が Model Context Protocol でどのように動作するかは後の演習で学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択メニューで **Agent** が選択されていることを確認します。
3. 指示ファイルを更新する Issue を探し、現在のブランチから PR を作成して、指示の更新と次の絞り込み作業に向けた publishers helper の土台の両方を説明するよう Copilot に依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成します。
5. Copilot が GitHub 操作の許可を求めたら、コマンドを確認して適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトを使ってマージし、ローカル ブランチを `main` に戻します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作やシェル コマンドの実行許可を求められたら、内容を確認して適切な場合に **Allow** を選択します。

これで GitHub Copilot の支援を受けてプルリクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを得る方法を確認し、Copilot Chat を使って次のことを行いました。

- *既存の* 指示を使ってコード生成プロンプトを送り、Copilot の提案を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再実行し、提案コードが新しい標準に従うことを確認しました。
- 指示の更新と helper の土台を `main` にコミットし、次の演習で使えるようにしました。

次は、指示を使って Copilot がコードベース全体に機能を追加する[エージェントモード][next-lesson]に進みます。

## リソース

- [GitHub Copilot のカスタマイズ用指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示をより良く書くための 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
