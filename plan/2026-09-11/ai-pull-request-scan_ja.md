# AI Scan for pull requests（`security.aiPullRequestScan`）

[English](ai-pull-request-scan)

## 概要

GitHubは2026-09-10に、AI Scan for pull requestsのREST APIをパブリックプレビューとして公開しました
（[changelog](https://github.blog/changelog/2026-09-10-ai-scan-for-pull-request-apis-in-public-preview/)）。
AI Scanは、PHP、シェル、Terraform、DockerfileなどCodeQLが対応していない言語やフレームワークを対象に、
Pull RequestをAIで検査するGitHubのセキュリティ検出です。
[Issue #35](https://github.com/kkamegawa/gh-repospec/issues/35)で`security.aiPullRequestScan`を追加し、
`plan`、`apply`、`import`、`import --into`でこの設定を扱えるようにします。

## 状況

**進行中。** 設計は合意済みで、`docs/design.md`と`docs/adr.md`の記録8に記載しています。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #35](https://github.com/kkamegawa/gh-repospec/issues/35) |

## API

これらのエンドポイントは、クライアントが既に固定しているAPIバージョン`2026-03-10`で提供されます
（[RESTリファレンス](https://docs.github.com/en/rest/code-scanning/code-scanning?apiVersion=2026-03-10)）。

| 用途 | メソッドとパス | Bodyと応答 |
|---|---|---|
| 読み取り | `GET /repos/{owner}/{repo}/code-scanning/ai-scan` | `{"pr_scan": "enabled" \| "disabled"}`。Advanced Security無効時は403、ほかに404 |
| 書き込み | `PATCH /repos/{owner}/{repo}/code-scanning/ai-scan` | Body `{"pr_scan": ...}`。アーカイブ済みまたはAdvanced Security無効時は403、ほかに422 |
| 組織（管理しない） | `GET`/`PATCH /orgs/{org}/code-scanning/ai-scan` | 組織で無効な場合、リポジトリではAI Scanを有効にできない |

AI Scanには、GitHub Advanced Security、Copilotライセンス、CodeQL default setup、Enterpriseと組織による
有効化も必要です。利用するとAI creditsを消費します。

## 設計

1. **形。** `security.aiPullRequestScan: { enabled, optional }`とし、`FeatureSetting`を再利用します。
   `schemaVersion`は`1`のままです。この変更より古いバイナリは、このキーを未知のフィールドとして拒否します。
2. **リポジトリ単位のみ。** 組織のエンドポイントは管理しません。組織ポリシーを手動作業として報告する既存方針と
   揃えるためです。組織の設定を理由にGitHubが拒否した書き込みは、他の書き込みと同様に失敗します。
3. **CodeQLへの依存。** `enabled: true`の場合だけ、実行後にCodeQL default setupが実質的に有効であることを
   要求します。宣言された`codeqlDefaultSetup`を優先し、無ければGitHub上の現在の状態を使います。依存を満たさない
   場合は`blocked`、`optional: true`なら`manual`です。評価方法は`dependabotSecurityUpdates`と
   `dependabotAlerts`の関係と同じで、apply時にも再確認します。
4. **順序。** `StageSecurity`の中で`codeqlDefaultSetup`の直後に適用します。新しいstageは作りません。
5. **読み取れない状態。** `plan`では読み取り失敗を「不明」として更新を報告します。`import`では403と404を
   診断として報告し、`enabled: false`とは書かずにキーを省略します（ADR記録1）。それ以外のエラーでは
   importを失敗させます。
6. **プレビュー。** オプトインのフラグや別のヘッダーは設けません。ドキュメントには、APIがパブリック
   プレビューであることを明記し、前提条件を書き込み前に確認できないため`optional: true`を推奨します。

## 実装

- スキーマとconfig: `schema/repospec.schema.json`、`internal/config/config.go`
- APIクライアント: `internal/githubapi`の`AIScanSetting`、`GetAIScan`、`UpdateAIScan`
- planner: `internal/planner/planner.go`の`appendSecurityChanges`、`applyRemainingSecurity`、CodeQLの
  実効状態を求めるヘルパー
- importとrefresh: `internal/importer/security.go`、`internal/refresh/plan.go`、`internal/refresh/jsonapply.go`
- ドキュメント: `docs/design.md`、`docs/adr.md`の記録8、`docs/examples/bootstrap.yaml`、`README.md`と
  それぞれの`_ja`

## 検証

単体テストでは次を確認します。
- APIクライアント: パス、メソッド、Body、APIバージョンヘッダー
- planner: noopへの収束、状態不明時の更新、依存の結果（blockedとmanual）、`enabled: false`が依存でblockされないこと、apply順（codeql → AI Scan → rulesets）
- importer: enabled、disabled、403と404の診断、その他のエラー
- refresh: YAMLとJSONの両方

`scripts/verify.sh`と`scripts/verify.ps1`で全テスト、vet、ビルドを実行します。その後テスト用リポジトリで、
`plan` → `apply`の後に`plan --ci`が`0`で終了すること、`import --into`が差分を提案しないことを確認します。

## スコープ境界

組織単位のAI Scan設定と、リポジトリのAdvanced SecurityやCopilotのライセンスの変更は対象外です。
