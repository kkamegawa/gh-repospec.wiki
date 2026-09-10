# ドリフト検出、plan --ci、apply --force-secrets

[English](drift-detection)

## 概要

[Issue #12](https://github.com/kkamegawa/gh-repospec/issues/12)で、終了コードの契約、定期実行
ワークフロー向けのドリフト検査となる`plan --ci`、そしてファイル編集なしで資格情報を更新できる
`apply --force-secrets`を追加します。`docs/design.md`（`## Drift detection and CI`節と終了コードの
段落）は既に想定される挙動を正しく規定しており、本計画はその仕様と未実装の現状CLIとのギャップを
埋めるものです。

## 状況

**2026-09-10に完了。** [Issue #28](https://github.com/kkamegawa/gh-repospec/issues/28)、
[Issue #29](https://github.com/kkamegawa/gh-repospec/issues/29)、
[Issue #30](https://github.com/kkamegawa/gh-repospec/issues/30)はいずれもクローズ済みで、
以下に記載した挙動はすべて出荷済みです。以降の本文は2026-09-08時点の計画として保存します。

末尾のスコープ境界からの逸脱が1点あります。Issue #30では`docs/design.md`と
`docs/design_ja.md`も訂正しました。両者のドリフト検出の記述は`plan --ci`を「変更が発生する
場合に`2`で終了」としており、本計画が導入したsecret除外と、`planOutcome`におけるblocked優先の
挙動に矛盾していました。訂正とその理由はADRのrecord 7に記録しています。以下の終了コード表は、
規範側の記録として`design_ja.md`にも掲載しました。出荷された判定は`Plan.HasDrift()`で、
`Plan.DriftCount()`が支えます。`plan --ci`はドリフト通知の件数にこれを使います。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #12](https://github.com/kkamegawa/gh-repospec/issues/12) |
| 終了コードの契約と`plan --ci` | [Issue #28](https://github.com/kkamegawa/gh-repospec/issues/28) |
| `apply --force-secrets` | [Issue #29](https://github.com/kkamegawa/gh-repospec/issues/29) |
| ドキュメントとワークフロー例 | [Issue #30](https://github.com/kkamegawa/gh-repospec/issues/30) |

## 背景

Issue #12の受け入れ条件5項目は現時点でどれも満たされていません。`plan`に`--ci`フラグが無く、
`cmd/gh-repospec/main.go`はすべてのエラーを無条件に終了コード`1`へマッピングし、`apply`に
`--force-secrets`フラグが無く、ワークフロー例は未実装前提の挙動を説明したままで、READMEの
status注記は本作業を未実装として記載し続けています（実装済みとなった`import`も含めて）。

仕様とplannerを照らし合わせた結果、issueの文面がそのままでは考慮していない点が1つ見つかりました。
`appendSecretChange`は、宣言済みsecretのsource環境変数が設定されていれば無条件にupdateとして
報告します。GitHubがsecretの値を返さないためです。既存の`HasChanges()`判定は既にこれを含んで
います。`plan --ci`をそのまま接続すると、secretを宣言した設定は定期実行のたびにドリフトを報告し、
検査が恒常的に失敗するようになります。`docs/adr.md`のrecord 4は、まさにこの理由で「空のplan」の
定義からsecret更新を既に除外しており、本計画も同じ除外をドリフト検出に持ち込みます。

## 設計

`Change`に`Opaque bool`フィールドを追加し、`appendSecretChange`の両分岐（blockedとupdate）に
設定します。opacityはstateではなくリソースの性質だからです。`Plan.HasChanges()`は
`Plan.HasDrift()`に置き換えます。create/updateの判定は同じですが、`Opaque`が付いた項目を除外
します。`actions.secret.` / `agents.secret.`というリソース名の前方一致ではなく明示的なフィールドを
選んだのは、表示文字列の変更が終了コードを静かに壊さないようにするためです。

`cli.Run`はerrorをそのまま返す型を維持します。終了コードを直接運ぶ署名に変更すると、約15箇所の
return文すべてに終了コード`1`の雑音が入り、必要なのはそのうち1箇所だけです。代わりに
`internal/cli`に終了コード`2`を運ぶ型付きエラー`DriftError`を追加し、`cmd/gh-repospec/main.go`は
小さな`exitCode(err error, stderr io.Writer) int`関数でこれをマッピングします。`*DriftError`は
`error:`行を出さずに`2`を返します（ドリフト検出は失敗ではなく成功した検査結果だからです）。それ
以外のエラーは`error: <err>`を出力して`1`を返し、`nil`は`0`を返します。ドリフト通知自体は標準
エラーへ書くため、`--format json`の標準出力は、ワークフローがファイルへリダイレクトする場合も
含め、どの終了コードでも妥当な文書のままです。

`plan --ci`はplanがblockedのとき、ドリフトが同時にあっても失敗（終了コード`1`）します。blockedな
planは検出結果より優先される失敗だからです。`--ci`を付けない`plan`は影響を受けません。blockedを
含め、現状どおりすべてのケースで`0`のまま終了します。

`planner.Options`に`ForceSecrets bool`を追加します。`applySecrets`の`agents bool`引数は名前付き型
`secretTarget`に置き換え、2つ目のbool引数を増やす代わりに`Options`を`applyActions`・
`applyAgentVariables`経由で`applySecrets`まで渡します。`createOnly`のスキップ判定は
`!options.ForceSecrets`を条件に加えます。このフラグはsource環境変数の要件を緩めません。source
環境変数が無いsecretはplan時点で引き続きblockedとなり、applyはblockedなplanを引き続き拒否します。
`--force-secrets`は`apply`にのみ登録し、plan出力には影響しません。

## 終了コードの契約

| 状況 | `plan` | `plan --ci` |
|---|---|---|
| 変更なし | 0 | 0 |
| secret更新のみ（opaque） | 0 | 0 |
| manualエントリのみ（seed、commands、agentファイル） | 0 | 0 |
| create/updateあり | 0 | 2 |
| blockedあり | 0 | 1 |
| blockedとドリフトが同時 | 0 | 1 |

## 実装フェーズ

1. ドリフト判定、終了コードの型、`plan --ci`、`main`のマッピングを追加します
   ([Issue #28](https://github.com/kkamegawa/gh-repospec/issues/28))。
2. `apply --force-secrets`を一気通貫で追加します
   ([Issue #29](https://github.com/kkamegawa/gh-repospec/issues/29))。
3. 両方が完了した後、ワークフロー例、README、parity表を更新します
   ([Issue #30](https://github.com/kkamegawa/gh-repospec/issues/30))。

## 検証

上記の終了コード表を`cli.Run`/`planOutcome`境界でテストし、`main`が`os.Exit`へマッピングを正しく
配線していることをオフラインで到達可能なケースについてサブプロセス再実行テストで確認します。
create/updateがsecretのみのplanが`--ci`でドリフトを報告しないこと、`apply --ci`と
`plan --force-secrets`がいずれも未登録フラグとして拒否されることをテストします。
`--force-secrets`は、secretサービスインターフェースを実装する新規フェイクに対して、既存
`createOnly`スキップの基準確認、既存secretの再書き込み、agent secretの網羅、source環境変数が
無い場合に引き続きblockedとなることを確認します。実装完了時にテストスイート全体、vet、lint、
Linuxのraceビルド、`git diff --check`を実行します。

## スコープ境界

本計画は`docs/design.md`・`docs/design_ja.md`を変更しません。ドリフト検出と終了コードに関する
節は既に実装後の挙動を正しく記述しています。ドキュメントとワークフロー例の更新はIssue #30の
範囲であり、#28と#29の両方が完了した後にのみ着手します。実装前の挙動をどの文書も主張しないよう
にするためです。本ページに記録した決定はリポジトリの`docs/adr.md`・`docs/adr_ja.md`にも
record 6として記録します。
