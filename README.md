# ci-workflows

個人リポジトリと管理している Org のリポジトリで共通に使う、GitHub Actions の reusable workflow 集。

## 使い方

`@v0` で参照してください。`v0` は最新の `v0.x.y` を指す移動タグです。

**現在は 0.x（開発中）です。** inputs などの破壊的変更がマイナー（`v0.X.0`）で入り、`@v0` にもそのまま届きます。
変更内容と呼び出し側の直し方は [Releases](https://github.com/nrhrhysd616/ci-workflows/releases) に書きます。
勝手に変わると困るリポジトリでは、`@v0.1.0` のようにバージョンを固定してください。
inputs が固まったら `v1.0.0` を出し、それ以降は破壊的変更を `v2` として別に出します。

| ワークフロー | 内容 |
| --- | --- |
| [`test.yml`](.github/workflows/test.yml) | `mise run test` でテストを実行する |
| [`visual.yml`](.github/workflows/visual.yml) | Playwright でスクリーンショットを撮り、Argos で差分を確認する |
| [`claude-review.yml`](.github/workflows/claude-review.yml) | Claude Code で PR をレビューし、インラインコメントを付ける |

`repo-` で始まるワークフローは、このリポジトリ自身の CI です。外部からは呼べません。

### test.yml

ランタイムやテストコマンドは、呼び出し側の `mise.toml` に定義してください。

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    uses: nrhrhysd616/ci-workflows/.github/workflows/test.yml@v0
    with:
      apt-packages: libvips-dev
```

| inputs | 既定値 | 説明 |
| --- | --- | --- |
| `task` | `test` | 実行する mise タスク名 |
| `apt-packages` | `""` | テスト前に apt で入れるパッケージ（空白区切り）。空なら apt を実行しない |

必要な権限: `contents: read`

### visual.yml

#### 呼び出し側で用意するもの

visual.yml は、呼び出し側の Playwright テストを実行するだけです。**Argos へのアップロードは、呼び出し側に入れた `@argos-ci/playwright` の reporter が行います。**
そのため、呼び出し側には次の4つが必要です。

1. Node のバージョンを `mise.toml` で指定する
2. `@playwright/test` と `@argos-ci/playwright` を devDependencies に入れる

   ```sh
   npm i -D @playwright/test @argos-ci/playwright
   ```

3. `playwright.config` で reporter を設定し、`visual` という名前の project を作る。
   既定の `test-command` が `--project=visual` で絞るためです。別の名前にするなら `test-command` を上書きしてください

   ```ts
   import { defineConfig } from "@playwright/test";
   import { createArgosReporterOptions } from "@argos-ci/playwright/reporter";

   export default defineConfig({
     reporter: [
       process.env.CI ? ["dot"] : ["list"],
       // アップロードは CI のときだけ行う。ローカルでは撮影までで止まる
       ["@argos-ci/playwright/reporter", createArgosReporterOptions({ uploadToArgos: !!process.env.CI })],
     ],
     projects: [{ name: "visual", testDir: "./tests/visual" }],
   });
   ```

4. スクリーンショットは `page.screenshot()` ではなく `argosScreenshot()` で撮る。
   フォントや画像の読み込みを待ち、キャレットやアニメーションを止めてから撮るので、変更していない箇所に差分が出にくくなります

   ```ts
   import { test } from "@playwright/test";
   import { argosScreenshot } from "@argos-ci/playwright";

   test("トップページ", async ({ page }) => {
     await page.goto("/");
     await argosScreenshot(page, "top");
   });
   ```

reporter を使うと、失敗したテストのスクリーンショットと trace も Argos に上がります。
また、失敗した回のスクリーンショットはベースラインに採用されません。
`@argos-ci/playwright` を入れずに Argos CLI でアップロードする方式には対応していません。

#### 呼び出し例

```yaml
jobs:
  visual:
    uses: nrhrhysd616/ci-workflows/.github/workflows/visual.yml@v0
    secrets:
      ARGOS_TOKEN: ${{ secrets.ARGOS_TOKEN }}
```

#### inputs と secrets

| inputs | 既定値 | 説明 |
| --- | --- | --- |
| `install-command` | `npm ci` | 依存パッケージを入れるコマンド |
| `playwright-install-command` | `npx playwright install --with-deps chromium` | Playwright のブラウザを入れるコマンド |
| `build-command` | `npm run build` | スクリーンショット前のビルド。空ならビルドしない |
| `test-command` | `npx playwright test --project=visual` | スクリーンショットを撮るテストコマンド |

| secrets | 必須 | 説明 |
| --- | --- | --- |
| `ARGOS_TOKEN` | いいえ | Argos のプロジェクトトークン。省略すると tokenless 認証になる |

#### Argos の認証

tokenless 認証を使う手順は次のとおりです。fork からの PR でもアップロードできます。

1. Argos の GitHub App をリポジトリに入れる
2. Argos のプロジェクト設定（Authentication）で tokenless を有効にする
3. `secrets:` を省略して呼び出す

#### pnpm で使う例

```yaml
    with:
      install-command: pnpm install --frozen-lockfile
      playwright-install-command: pnpm exec playwright install --with-deps chromium
      build-command: pnpm build
      test-command: pnpm exec playwright test --project=visual
```

必要な権限: `contents: read`

### claude-review.yml

Claude Code（[`anthropics/claude-code-action`](https://github.com/anthropics/claude-code-action) と code-review plugin）が PR をレビューします。
指摘は該当行へのインラインコメントとして付きます。指摘が無いときは、まとめのコメントが1件付きます。
軽微な変更と判断してレビューを省略したときも、その旨のまとめコメントが付きます。
認証には API キーではなく Claude のサブスクリプションの OAuth トークンを使うため、利用量はサブスクの枠から引かれます。

#### 呼び出し側で用意するもの

1. ローカルで `claude setup-token` を実行し、OAuth トークンを発行する
2. 呼び出し側リポジトリの Actions secrets に `CLAUDE_CODE_OAUTH_TOKEN` という名前で登録する

   ```sh
   gh secret set CLAUDE_CODE_OAUTH_TOKEN --repo <owner>/<repo>
   ```

3. [Claude GitHub App](https://github.com/apps/claude) を呼び出し側リポジトリ（または Org）にインストールする
4. 下の呼び出し例をワークフローとして追加し、**先に main へマージする**。
   ワークフローを追加・変更する PR では、Action がワークフローの検証に通らず、レビューをスキップします
   （ログに `Skipping action due to workflow validation` と出ます）。マージ後の PR から動きます

#### 呼び出し例

トリガーと `permissions` は呼び出し側に書きます。
`id-token: write` は、Action が Claude GitHub App のトークンを得るために使います。
呼ばれる側は呼び出し側の権限を増やせないため、呼び出すジョブに付けてください。

```yaml
name: claude-review
on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]

jobs:
  review:
    permissions:
      contents: read
      pull-requests: read
      issues: read
      id-token: write
    uses: nrhrhysd616/ci-workflows/.github/workflows/claude-review.yml@v0
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
```

`secrets: inherit` には対応していません。上のように名前を指定して渡してください。

#### inputs と secrets

| inputs | 既定値 | 説明 |
| --- | --- | --- |
| `language` | `japanese` | PR に投稿するコメントの言語。空にすると指定せず、plugin の既定（英語）のままになる |

code-review plugin には言語の設定が無いため、`language` は Claude Code の `language` 設定と prompt の指示の両方で Claude に伝えています。
plugin が英語で固定している「指摘なし」のまとめコメントも訳すよう指示していますが、英語のまま残ることがあります。

| secrets | 必須 | 説明 |
| --- | --- | --- |
| `CLAUDE_CODE_OAUTH_TOKEN` | はい | Claude のサブスクリプションの OAuth トークン（`claude setup-token` で発行） |

#### レビューしない PR

サブスクの枠を使わないよう、次の場合は Claude を起動せずにジョブごとスキップします。

- draft の PR（`ready_for_review` で改めて走ります）
- fork からの PR（シークレットが渡らないため）
- bot が起こした実行（Dependabot など。シークレットが渡らず、Action も既定で bot を拒否するため）

同じ PR に push が続いたときは、実行中の古いレビューをキャンセルします。上限は20分です。

code-review plugin 自体も、自動生成の PR や軽微な変更はレビューを省略します。
軽微な変更のときは、省略した旨のまとめコメントが付きます。

#### 再レビュー

code-review plugin は、Claude のコメントが既に付いている PR をレビューしない作りです。
このワークフローでは、PR のブランチへの push（`synchronize`）で起動したときだけ、この条件を無視させて再レビューします。
指摘を直して push すると、PR の差分全体がもう一度レビューされます。

- 過去の Claude の指摘と、それへの返信を読んだうえでレビューします。
  既に指摘した問題や、返信で意図を説明して見送った問題は、重ねて投稿しません
- 新しい指摘が無いときは、再レビューで新しい指摘が無かった旨のまとめコメントが付きます
- `ready_for_review` と `reopened` では再レビューしません。
  レビュー済みの PR を draft に戻して push し、draft を解除した場合は、もう一度 push すると再レビューされます
- push のたびにフルレビューが走るため、そのぶんサブスクの枠を使います

#### レビューの観点を変える

code-review plugin は、バグに加えて、呼び出し側の CLAUDE.md に書かれたルールへの違反を指摘します。
守らせたい規約があれば、呼び出し側の CLAUDE.md に書いてください（ルートと、変更したファイルがあるディレクトリのものが読まれます）。
言語の指示は CLAUDE.md ではなく `language` で渡してください。CLAUDE.md に書くと、レビューで守らせるルールとして扱われます。

#### 注意

- OAuth トークンは、`claude setup-token` を実行した人のサブスクに紐付きます。
  複数のリポジトリに同じトークンを登録すると、そのすべてがその人の利用枠を使います
- 指摘は Claude GitHub App の名前で投稿されます

必要な権限: `contents: read`、`pull-requests: read`、`issues: read`、`id-token: write`

## 開発

規約は [AGENTS.md](AGENTS.md) にあります。

```sh
mise install
mise run lint   # actionlint と zizmor でワークフローを検査する
```

リリースするには、main のコミットに `vX.Y.Z` の注釈付きタグを打って push します。
`repo-release` が GitHub Release を作り、`vX` を付け替えます。

```sh
git tag -a v0.2.0 -m "v0.2.0"
git push origin v0.2.0
```

## ライセンス

[MIT](LICENSE)
