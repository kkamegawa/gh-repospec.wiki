# リポジトリの Copilot Code Review 設定

[English](https://github.com/kkamegawa/gh-repospec/wiki/copilot-code-review-settings)

## 概要

リポジトリの Copilot 設定 API を使い、レビューの深さ、リポジトリのカスタム指示と MCP の使用、コメントの重大度フィルターを `settings.copilotCodeReview` で宣言的に管理します。レビューの自動依頼、push ごとの再レビュー、ドラフト PR のレビューは、既存の `copilot_code_review` ruleset で設定します。

## 追跡

| 種別 | Issue |
|---|---|
| 機能 | [Issue #53](https://github.com/kkamegawa/gh-repospec/issues/53) |

## 背景

GitHub は Copilot code review 設定を管理する REST API と GraphQL API を追加しました。リポジトリ用 REST API では、レビューの深さ、リポジトリのカスタム指示と MCP server をレビューで使用するか、重大度フィルターを設定できます。このリポジトリ設定 API はレビューを調整するものであり、Copilot code review 自体を有効にするものではありません。レビューの自動依頼は ruleset で設定し、`copilot_code_review` ルールは `review_on_push` と `review_draft_pull_requests` を受け付けます。GitHub の告知と API リファレンスにも、利用できる設定とトークン要件が記載されています（[changelog](https://github.blog/changelog/2026-11-06-copilot-code-review-api-management-and-review-overview-updates/)、[API リファレンス](https://github.com/github/rest-api-description/blob/main/descriptions/api.github.com/api.github.com.2026-03-10.json)、[rules API リファレンス](https://docs.github.com/en/rest/repos/rules?apiVersion=2026-03-10#create-a-repository-ruleset)）。

クライアントが既に固定している REST API バージョンは `2026-03-10` です。このリポジトリでは、認証済み GitHub CLI トークンによる GET が `200` を返すことと、既存の planner が `copilot_code_review` ruleset を認識することを確認しました。実環境での PATCH と ruleset の適用は未実施です。

## 設計

```yaml
settings:
  copilotCodeReview:
    reviewEffort: balanced
    customInstructionsEnabled: true
    mcpEnabled: false
    severityFilter: low
```

1. **設定形式。** 任意の `settings.copilotCodeReview` に `reviewEffort`、`customInstructionsEnabled`、`mcpEnabled`、`severityFilter` を追加します。省略項目は管理対象外とし、boolean ポインターで明示的な `false` を保持します。`reviewEffort` は対象リポジトリの `available_review_efforts` に含まれる値、または継承を表す `inherit` を受け付けます。重大度の値は `no_filter`、`low`、`low_and_medium` です。`schemaVersion` は `1` のままです。
2. **API と収束。** `/repos/{owner}/{repo}/copilot/code-review/settings` 用の型付き GET / PATCH を追加します。`plan` は宣言項目と保存済みの設定値を比較します。取得に失敗した場合や要求したレビュー深度が利用できない場合は `blocked` にします。既存リポジトリへの `apply` は設定を再取得し、宣言済みで差分がある項目だけを一つの PATCH にまとめます。差分がなければ PATCH を送りません。新規作成では宣言された設定を作成後に適用する計画を示し、既存の repository settings ステージで適用します。GitHub は PATCH 全体を検証してから反映します。権限エラーや値の検証エラーは呼び出し元に返して表示します。
3. **レビュー深度の継承。** GET は `review_effort.configured` と `effective` を返します。`configured: null` は継承中、または保存値が現在利用できない状態を表します。`inherit` は観測可能な範囲で null と同じ状態として扱い、`effective` を固定値としてインポートしません。`import` は継承中または表現できないレビュー深度を省略し、診断を出します。`import --into` は取得した設定値が null の場合、既存の宣言を維持します。
4. **インポートエラー。** 読み取れる値を `settings.copilotCodeReview` に変換します。レート制限以外の HTTP 403 または HTTP 404 の場合、新規 `import` では該当セクションを省略して診断を出します。認証失敗、レート制限、通信エラーでは import を失敗させます。成功した GET で得られる `available_review_efforts` を使い、明示された深さを更新計画の前に検証します。重大度フィルターが各リポジトリで設定可能かどうかは、GitHub の応答を判定の基準とします。
5. **認証と README。** ローカルの `gh auth login` で使う OAuth トークンまたは classic PAT には `repo` スコープが必要で、ログインユーザーはリポジトリ管理者である必要があります。GitHub App と fine-grained PAT は GET にリポジトリの `Administration: read`、PATCH に `Administration: write` が必要です。GitHub Actions の組み込み `GITHUB_TOKEN` には workflow の `permissions` で必要な `Administration` 権限を付与できません。CI では読み取り用と適用用の権限を区別し、必要な権限を持つ GitHub App トークンまたは PAT を使います。英語版と日本語版の README にローカル CLI と CI の利用方法および権限要件を追記します。
6. **対象範囲。** リポジトリ単位のレビュー設定と、リポジトリ ruleset による自動レビュー設定を対象にします。Enterprise・組織ポリシー、課金、最大レビュー深度、承認ポリシーは今回の repository settings 実装に含めません。Copilot code review の機能自体はこの設定 API では有効化されません。

## 実装フェーズ

1. 設定型、意味検証、JSON Schema を追加し、REST のリクエスト・レスポンス型とクライアント操作を追加します。
2. repository settings ステージに plan 比較と apply を追加し、import と宣言済み項目だけを更新する YAML / JSON refresh に接続します。
3. 英語・日本語の設計書と README、関連する設定例を更新し、API クライアント、planner、importer、refresh のテストを追加します。

## 検証

自動テストでは、API のパス、メソッド、バージョンヘッダー、PATCH body、設定済みと継承状態のレビュー深度、動的な選択肢の検証、明示的な `false`、項目ごとの差分、権限とサービスのエラー、apply 後の収束、import の診断、YAML・JSON の `--into` 更新を確認します。YAML と JSON の両方で設定を検証し、README の両言語にローカル `gh` と CI のトークン要件が書かれていることも確認します。自動テスト後、テスト用リポジトリで plan、apply、再 import、再 plan を実行し、GET で値を確認したうえで、2回目の plan にドリフトがないことを確認します。確認後は元の設定値に戻します。実機の書き込み検証は未実施です。
