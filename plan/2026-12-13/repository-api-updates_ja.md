# GitHub リポジトリ API の更新

[English](https://github.com/kkamegawa/gh-repospec/wiki/repository-api-updates)

## 概要

GitHub.com の新しいリポジトリ設定に両スキーマで対応します。

## 追跡

| 種類 | Issue |
|---|---|
| 親 | [Issue #63](https://github.com/kkamegawa/gh-repospec/issues/63) |
| リポジトリのハッシュ方式 | [Issue #64](https://github.com/kkamegawa/gh-repospec/issues/64) |
| Copilot の公開リポジトリ検索 | [Issue #65](https://github.com/kkamegawa/gh-repospec/issues/65) |
| Actions ポリシー | [Issue #66](https://github.com/kkamegawa/gh-repospec/issues/66) |
| 自動化タグ | [Issue #67](https://github.com/kkamegawa/gh-repospec/issues/67) |
| Dependabot の非同期復元 | [Issue #68](https://github.com/kkamegawa/gh-repospec/issues/68) |

## 背景

2026-11-15 以降の変更を対象に、作成後に変更できない値や非同期処理を考慮します。

## 設計

リポジトリ用スキーマの両バージョンで `repository.hashAlgorithm` に `sha1` または
`sha256` を指定できます。作成時は宣言があれば `hash_algorithm` を送信します。
作成後は変更できないため、既存リポジトリでは専用 API で値を照合し、宣言と異なる場合や
取得できない場合は書き込みをブロックします。import は取得できない値を診断付きで省略します。

`actions.policies` はリポジトリの Actions ポリシーを一意な名前で識別します。
`enforcement`（`active` または `disabled`）、任意の `workflowPath`（include と exclude の一覧）、
GitHub のリクエスト形式のルールを指定します。対象は `require_lockfile`、
`restrict_actions_actors`、`restrict_action_events` です。パスを省略すると既存の対象を維持します。
ルールを種類別に統合し、未宣言のルールを残します。継承したポリシーは対象外です。
対象が曖昧な更新や設定が失われる更新をブロックし、import で表現できないポリシーは報告します。

`agents.automationTags` はタグ名と、任意の説明、固定 ID（`id`）、既存の自動化の
`automationIds` を指定します。ID があれば ID で、なければ参照可能な一意の名前で照合します。
ID 指定がなく同名のタグがない場合は、再試行時に同じ冪等キーを使って作成します。
書き込み前に権限と機能の有効状態を確認し、更新前にタグと所属のバージョンを再取得します。
指定 ID が見つからない場合、同名候補が複数ある場合、所属が競合するか確認できない場合は
処理をブロックします。所属の解除やタグの削除は行いません。import は固定 ID を保持し、
所属情報が不完全な場合は報告します。自動化のプロンプトは出力しません。

任意の真偽値 `settings.copilotCodeReview.crossRepoContextEnabled` で公開リポジトリの
検索を制御します。応答にこの項目がない場合、宣言があれば変更をブロックし、import では
診断付きで省略します。明示した false は検索を無効にします。レビュー深度は GitHub が返す
候補を使い、`adaptive` が利用できる場合は選択できます。

Dependabot アラートの有効化で HTTP 202 が返った場合、apply はキャンセル可能な回数制限付きの
再試行で有効状態を確認してからセキュリティ更新を有効にします。確認できない場合は後続の
書き込みを見送り、既存の optional 設定に従って前提条件の未達を報告します。HTTP 204 では
待機しません。

## 実装順

1. リポジトリのハッシュ方式 (#64)
2. Copilot の公開リポジトリ検索 (#65)
3. Actions ポリシー (#66)
4. 自動化タグ (#67)
5. Dependabot の非同期復元 (#68)

## 検証

Go のテスト、静的解析、ビルドを行い、HTTP の模擬応答で再適用時の差分、権限不足、取得不能、タイムアウトを検証します。実環境での確認は別に記録します。
