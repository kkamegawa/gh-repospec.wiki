# 宣言型GitHubリポジトリ初期設定

[English](gh-repobootstrapper-v1)

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #1](https://github.com/kkamegawa/gh-repobootstrapper/issues/1) |
| 基盤 | [Issue #2](https://github.com/kkamegawa/gh-repobootstrapper/issues/2) |
| CLIとAPI | [Issue #3](https://github.com/kkamegawa/gh-repobootstrapper/issues/3) |
| Seedとコマンド | [Issue #4](https://github.com/kkamegawa/gh-repobootstrapper/issues/4) |
| Repository・Actions・Security・Agent | [Issue #5](https://github.com/kkamegawa/gh-repobootstrapper/issues/5) |
| Rulesetと検証 | [Issue #6](https://github.com/kkamegawa/gh-repobootstrapper/issues/6) |
| テスト・リリース・文書 | [Issue #7](https://github.com/kkamegawa/gh-repobootstrapper/issues/7) |

## 背景

AI支援開発用のリポジトリ初期化では、ボイラープレート、リポジトリメタデータ、Actions設定、ruleset、Security機能、Agent設定を連携して設定する必要があります。この拡張機能は、バージョン管理可能なYAML/JSON宣言に処理を集約し、適用前の確認と再適用時の安全な収束を提供します。

## 設計

実装は`gh-repobootstrapper`というGo製プリコンパイルGitHub CLI拡張で、`gh repobootstrapper`として実行します。`go-gh`で認証済みGitHub CLIの状態を再利用し、GitHub.comの個人リポジトリとFree/Pro/Team組織を対象とします。GitHub Enterprise Serverのhostは拒否し、Enterprise Cloudの動作は保証しません。

公開コマンドは`validate`、読み取り専用の`plan`、確認付きの`apply`です。スキーマは`schemaVersion: 1`を持ち、Repositoryメタデータ、template/directory/ZIP seed、Actions、ruleset、Security、Agent設定、明示承認されたargv形式のローカルコマンドを扱います。宣言した資産だけを収束させ、宣言外のファイル・rulesetは削除しません。Secret値は宣言ファイルへ保存せず、環境変数またはプロンプトから取得します。

Seedは一時workspaceで準備します。ZIPのパス走査、symlink、`.git`、危険な展開は拒否します。既存ファイルの内容が異なる場合は、パス単位で上書きを明示しない限り停止します。`apm init -y`などの承認済みコマンドはshellを介さず、workspace内の作業ディレクトリ、制限環境、timeout、出力上限、redactionを適用して実行します。

GitHub操作は、repository作成・visibility、初期コンテンツ投入前のsecret protection、ファイルcommit、default branch、Repository/Actions設定、variables/environments/secrets、残りのSecurity、repository rulesetの順に実行します。処理はトランザクションではありませんが、各操作後にGET検証を行い、途中失敗後の再適用で収束できるようにします。

Copilot cloud agent共通のRepository MCP設定は公開REST endpointが確認できないため、要求時は手動作業として報告します。ファイル形式のinstructions、custom agents、skills、`.github/mcp.json`、setup workflow、Agents secrets/variablesは自動化対象です。

## 実装フェーズ

1. MIT/SECURITY基盤、日英設計文書、型付き設定モデル、strict loader、JSON Schema。（[Issue #2](https://github.com/kkamegawa/gh-repobootstrapper/issues/2)）
2. CLI計画、GitHub CLI認証再利用、REST API client、capability preflight、型付きエラー、report。（[Issue #3](https://github.com/kkamegawa/gh-repobootstrapper/issues/3)）
3. Seed staging、安全なZIP展開、衝突処理、承認済み外部コマンド実行。（[Issue #4](https://github.com/kkamegawa/gh-repobootstrapper/issues/4)）
4. Repository、Actions、Security、Agent、variables、environments、secrets操作。（[Issue #5](https://github.com/kkamegawa/gh-repobootstrapper/issues/5)）
5. Ruleset収束と適用後検証。（[Issue #6](https://github.com/kkamegawa/gh-repobootstrapper/issues/6)）
6. テスト、クロスプラットフォームrelease workflow、利用文書、最終task記録。（[Issue #7](https://github.com/kkamegawa/gh-repobootstrapper/issues/7)）

## 検証

YAML/JSON同値性、validation、権限、APIエラー、ZIP安全性、command承認、secret redaction、衝突、ruleset、冪等性をunit/fixture testで検証します。personal/organization、public/privateの機能差はintegration testで検証します。全seed種別から新規repositoryを初期化でき、既存repositoryを宣言外資産を削除せず収束でき、非対応・手動作業がtext/JSONで報告されることを受入条件とします。
