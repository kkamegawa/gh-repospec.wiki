# スキーマ v2 と個人アカウントの Issue 設定

[English](https://github.com/kkamegawa/gh-repospec/wiki/schema-v2-personal-issue-settings)

追跡 [#57](https://github.com/kkamegawa/gh-repospec/issues/57) · [#58](https://github.com/kkamegawa/gh-repospec/issues/58) · [#59](https://github.com/kkamegawa/gh-repospec/issues/59) · [#60](https://github.com/kkamegawa/gh-repospec/issues/60)

## 背景

GitHub の個人アカウントで定義した Issue types と Issue fields は、そのアカウントの所有リポジトリで使えます。 [GitHub の変更告知](https://github.blog/changelog/2026-11-11-issue-types-and-fields-are-available-for-personal-accounts/)

## 設計

v2 では `scope: personal` と `scope: repository` を別ファイルにします。個人用は認証中のアカウントを対象とし、Issue type と Issue field の定義を持ちます。リポジトリ用は v1 の設定を引き継ぎます。リポジトリの import は既定で v1 を出力し、明示指定で v2 を選べます。既存ファイルの更新ではバージョンを維持します。

個人設定は `personal plan`、`personal apply`、`personal import` で操作します。定義は名前で照合し、省略された定義や選択肢を保持します。選択肢の更新では既存 ID を維持します。対象アカウントやフィールド型が一致しない場合や、必要な状態を読めない場合は適用を停止します。ピン留めとその表示順は GitHub の設定画面で管理します。

## 実装と検証

設計とスキーマを更新し、CLI のスコープ分岐を追加してから、個人アカウントの API に接続します。v1 互換性、コマンドのスコープ分離、YAML と JSON の往復、コメントを保持した更新、選択肢 ID の維持、再適用時の差分ゼロを検証します。実機検証には個人の Issue types と Issue fields の権限を持つ認証を使います。
