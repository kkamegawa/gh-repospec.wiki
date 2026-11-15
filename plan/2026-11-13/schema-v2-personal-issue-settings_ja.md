# スキーマ v2 と個人アカウントの Issue 設定

[English](https://github.com/kkamegawa/gh-repospec/wiki/schema-v2-personal-issue-settings)

追跡 [#57](https://github.com/kkamegawa/gh-repospec/issues/57) · [#58](https://github.com/kkamegawa/gh-repospec/issues/58) · [#59](https://github.com/kkamegawa/gh-repospec/issues/59) · [#60](https://github.com/kkamegawa/gh-repospec/issues/60)

## 背景

GitHub の個人アカウントで定義した Issue types と Issue fields は、そのアカウントの所有リポジトリで使えます。 [GitHub の変更告知](https://github.blog/changelog/2026-11-11-issue-types-and-fields-are-available-for-personal-accounts/)

## 設計

v2 では `scope: personal` と `scope: repository` を別ファイルにします。個人用は認証中のアカウントを対象とし、Issue type と Issue field の定義を持ちます。リポジトリ用は v1 の設定を引き継ぎます。リポジトリの import は既定で v1 を出力し、明示指定で v2 を選べます。既存ファイルの更新ではバージョンを維持します。

個人設定は `personal plan`、`personal apply`、`personal import` で操作します。定義は名前で照合し、省略された定義や選択肢を保持します。選択肢の更新では既存 ID を維持します。対象アカウントやフィールド型が一致しない場合や、必要な状態を読めない場合は適用を停止します。ピン留めとその表示順は GitHub の設定画面で管理します。

## 認証と権限

個人用 Issue 設定は、認証中のユーザーのアカウント API を使います。リポジトリの管理者権限だけでは、個人アカウント側の権限を付与できません。

OAuth app token または classic PAT では、`personal plan` と `personal import` に `read:user` スコープが必要です。`personal apply` には、より広い `user` スコープが必要です。GitHub CLI に保存した OAuth 認証情報は、実行するコマンドに応じて次のように更新します。

```bash
# 読み取り専用の personal plan / personal import
gh auth refresh --hostname github.com --scopes read:user

# personal apply も実行する場合
gh auth refresh --hostname github.com --scopes read:user,user
```

ブラウザーまたはデバイス認証を完了した後、付与されたスコープとログイン名を確認します。ログイン名は設定ファイルの `account` と一致する必要があります。

```bash
gh auth status -h github.com
gh api user --jq .login
```

fine-grained PAT を使う場合は、ユーザーレベルの **Issue Types** と **Issue Fields** 権限を付与します。`plan` と `import` には読み取り、`apply` には書き込みが必要です。

参考: [gh auth refresh](https://cli.github.com/manual/gh_auth_refresh)、[Issue Types API](https://docs.github.com/en/rest/users/issue-types)、[Issue Fields API](https://docs.github.com/en/rest/users/issue-fields)。

## 実装と検証

設計とスキーマを更新し、CLI のスコープ分岐を追加してから、個人アカウントの API に接続します。v1 互換性、コマンドのスコープ分離、YAML と JSON の往復、コメントを保持した更新、選択肢 ID の維持、再適用時の差分ゼロを検証します。

必要な個人アカウント権限を設定して実機検証を完了しました。import 後の plan 収束、再 apply、refresh 時の保持、リポジトリコマンドとの分離、選択肢 ID と未宣言選択肢の保持を確認しました。
