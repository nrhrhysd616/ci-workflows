# AGENTS.md

## リポジトリ概要

個人アカウント（nrhrhysd616）と管理している Org のリポジトリから共通で呼び出す、GitHub Actions の reusable workflow を置くリポジトリ。
呼び出し側は `uses: nrhrhysd616/ci-workflows/.github/workflows/<file>@v0` で参照する。

- **public にしている。** 個人アカウントの private リポジトリにある reusable workflow は、同じユーザーの private リポジトリからしか呼べない。Org のリポジトリから呼ぶには public にする必要がある
- シークレットは呼び出し側から `secrets:` で渡す。このリポジトリに値を置くことはない

## 構成

reusable workflow は `.github/workflows/` の直下にしか置けない（サブディレクトリ不可）。
そのため、呼び出し側に公開するものと、このリポジトリ自身の CI が同じディレクトリに並ぶ。
**このリポジトリ用 CI には `repo-` プレフィックスを付け、プレフィックスの無いファイルを公開 API として扱う。**

| パス | 種別 | 役割 |
| --- | --- | --- |
| `.github/workflows/test.yml` | 共通ワークフロー | 呼び出し側の `mise run <task>` でテストを実行する |
| `.github/workflows/visual.yml` | 共通ワークフロー | Playwright でスクリーンショットを撮り、Argos へアップロードする |
| `.github/workflows/claude-review.yml` | 共通ワークフロー | Claude Code で PR をレビューし、インラインコメントを付ける |
| `.github/workflows/repo-lint.yml` | このリポジトリ用 CI | PR ごとに `mise run lint`（actionlint・zizmor）を走らせる |
| `.github/workflows/repo-gitleaks.yml` | このリポジトリ用 CI | PR ごとにシークレットの混入を検査する |
| `.github/workflows/repo-release.yml` | このリポジトリ用 CI | `vX.Y.Z` タグの push で Release を作り、`vX` を付け替える |
| `.github/dependabot.yml` | 設定 | Action の SHA ピンを週次で更新する |
| `mise.toml` | 設定 | actionlint・zizmor のバージョンと `lint` タスク |
| `README.md` | 文書 | 利用者向け。各共通ワークフローの inputs・secrets と呼び出し例 |

## 共通ワークフローを変更するときの規約

### 互換性

現在は **v0（0.x）で運用している**。呼び出し側は移動タグ `@v0` で参照する。

- 呼び出し側は `@v0` で追従しているため、**main へのマージは全リポジトリへの配布と同じ**だと考える
- 次の変更は破壊的変更として扱う
  - inputs・secrets の削除や改名
  - 既定値の変更
  - `required: false` から `true` への変更
  - 必要な `permissions` を増やすこと（呼ばれる側は呼び出し側の権限を増やせないため、呼び出し側の修正が要る）
- バージョンの上げ方は semver の 0.x の慣習に従う
  - 破壊的変更はマイナーを上げる（`v0.X.0`）。`v0` も付け替わり、`@v0` の呼び出し側にそのまま届く。
    そのため、呼び出し側の直し方を PR の説明に書いておき、リリース後に自動生成されたリリースノートへ追記する
  - 後方互換の変更（既定値つきの inputs や任意の secrets の追加、修正）はパッチを上げる（`v0.x.Y`）
- inputs が固まったら `v1.0.0` を出す。以降は破壊的変更でメジャーを上げ（`v2.0.0`）、後方互換の変更でマイナーを上げる。
  `@v1` の呼び出し側には破壊的変更が届かなくなる
- inputs・secrets を変えたら README の表と呼び出し例も更新する

### セキュリティ

- 外部 Action は**フル SHA + `# vX.Y.Z` コメント**で固定する。タグやブランチで参照しない。
  SHA は `gh api repos/<owner>/<repo>/commits/<tag> --jq .sha` で引く
- `permissions:` はワークフローの先頭で最小にする（基本は `contents: read`）
- `${{ inputs.* }}` や `${{ github.event.* }}` を `run:` へ直接埋め込まない。`env:` で渡してシェル変数として参照する
- `actions/checkout` には `persist-credentials: false` を付ける（後続のステップや artifact へトークンを残さない）
- `secrets: inherit` を前提にしない。必要なシークレットは `on.workflow_call.secrets` に宣言する

### 書き方

- 各ワークフローの先頭コメントに、目的・呼び出し側の前提・使い方の例を書く
- 設定の意図（なぜその値か）はその行の近くにコメントで残す

## 検証

- 変更後は `mise run lint` を通す。actionlint は構文と式の型、zizmor はセキュリティを検査する
- ローカルで mise が tool を入れられない場合は、PR 上の `repo-lint` の結果で確認する
- 共通ワークフローの挙動は、実際に使うリポジトリから `@<ブランチ名>` で呼んで確かめる。マージしてリリースする前に行う

## Git とリリース

- コミットは Conventional Commits（`feat` / `fix` / `docs` / `ci` / `chore` など）で書く。本文は日本語で書く
- ブランチ名は `YYYYMMDD/<slug>`。main へは PR 経由でマージする
- リリースは main のコミットに `vX.Y.Z` タグを打って push するだけで行う。移動タグ `vX` は `repo-release` が付け替えるので、手で動かさない

  ```sh
  git switch main && git pull
  git tag -a v0.2.0 -m "v0.2.0"
  git push origin v0.2.0
  ```

- タグは `-a -m` 付きの注釈付きタグで打つ。git の `tag.gpgsign = true` の環境では、メッセージ無しの `git tag v0.2.0` が `fatal: no tag message?` で失敗する
- `repo-release` は、main に含まれないコミットのタグと semver 以外のタグを拒否する
