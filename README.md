# ci-workflows

個人リポジトリと管理している Org のリポジトリで共通に使う、GitHub Actions の reusable workflow 集。

## 使い方

`@v1` で参照してください。`v1` は最新の `v1.x.y` を指す移動タグで、後方互換の変更だけが入ります。
破壊的変更は `v2` として別に出します。

| ワークフロー | 内容 |
| --- | --- |
| [`test.yml`](.github/workflows/test.yml) | `mise run test` でテストを実行する |
| [`visual.yml`](.github/workflows/visual.yml) | Playwright でスクリーンショットを撮り、Argos で差分を確認する |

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
    uses: nrhrhysd616/ci-workflows/.github/workflows/test.yml@v1
    with:
      apt-packages: libvips-dev
```

| inputs | 既定値 | 説明 |
| --- | --- | --- |
| `task` | `test` | 実行する mise タスク名 |
| `apt-packages` | `""` | テスト前に apt で入れるパッケージ（空白区切り）。空なら apt を実行しない |

必要な権限: `contents: read`

### visual.yml

呼び出し側では、次の2つを用意してください。

- Node のバージョンは `mise.toml` で指定する
- `playwright.config` に `@argos-ci/playwright` の reporter を設定する

```yaml
jobs:
  visual:
    uses: nrhrhysd616/ci-workflows/.github/workflows/visual.yml@v1
    secrets:
      ARGOS_TOKEN: ${{ secrets.ARGOS_TOKEN }}
```

| inputs | 既定値 | 説明 |
| --- | --- | --- |
| `install-command` | `npm ci` | 依存パッケージを入れるコマンド |
| `playwright-install-command` | `npx playwright install --with-deps chromium` | Playwright のブラウザを入れるコマンド |
| `build-command` | `npm run build` | スクリーンショット前のビルド。空ならビルドしない |
| `test-command` | `npx playwright test --project=visual` | スクリーンショットを撮るテストコマンド |

| secrets | 必須 | 説明 |
| --- | --- | --- |
| `ARGOS_TOKEN` | いいえ | Argos のプロジェクトトークン。省略すると tokenless 認証になる |

tokenless 認証を使う手順は次のとおりです。fork からの PR でもアップロードできます。

1. Argos の GitHub App をリポジトリに入れる
2. Argos のプロジェクト設定（Authentication）で tokenless を有効にする
3. `secrets:` を省略して呼び出す

pnpm で使う例です。

```yaml
    with:
      install-command: pnpm install --frozen-lockfile
      playwright-install-command: pnpm exec playwright install --with-deps chromium
      build-command: pnpm build
      test-command: pnpm exec playwright test --project=visual
```

必要な権限: `contents: read`

## 開発

規約は [AGENTS.md](AGENTS.md) にあります。

```sh
mise install
mise run lint   # actionlint と zizmor でワークフローを検査する
```

リリースするには、main のコミットに `vX.Y.Z` タグを打って push します。
`repo-release` が GitHub Release を作り、`vX` を付け替えます。

```sh
git tag v1.0.0
git push origin v1.0.0
```

## ライセンス

[MIT](LICENSE)
