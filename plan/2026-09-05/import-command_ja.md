# importコマンドと書式保持refresh

[English](import-command)

## 概要

[Issue #11](https://github.com/kkamegawa/gh-repospec/issues/11)で、読み取り専用の`import`コマンドと`--into`によるrefreshを追加します。コマンドは既存リポジトリをschemaVersion 1の設定へ取り込み、refreshはローカルの意図とソースの書式を保持しながら、設定で宣言された管理範囲だけを更新します。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #11](https://github.com/kkamegawa/gh-repospec/issues/11) |
| 状態取得と逆変換 | [Issue #18](https://github.com/kkamegawa/gh-repospec/issues/18) |
| 書式保持refresh | [Issue #19](https://github.com/kkamegawa/gh-repospec/issues/19) |
| CLIと収束 | [Issue #20](https://github.com/kkamegawa/gh-repospec/issues/20) |

## 背景

リポジトリ設定を手作業で転記すると誤りやすく、refresh時に利用者が宣言していない設定範囲まで黙って管理対象にしてはいけません。既存スキーマはrepository設定、Actions、security、label、milestone、ruleset、agent variableを表現できますが、逆変換と安全なファイル更新経路が不足しています。

## 設計

importerは小さな読み取り専用client interface、全件ページング、`config.Config`への逆変換を使用します。rulesetのサーバー生成IDとtimestampは除外し、Team・App・custom roleのbypass actorは`id:<number>`で表現します。GitHubからsecretの値と`sourceEnv`は取得できないため、secret名をYAMLコメントまたはJSON診断情報で報告します。seed source、command、agentのファイルパスはローカルの意図として保持し、推測しません。

`--into`は既に宣言されたパスとトップレベルセクションだけを更新します。宣言済みcollectionは完全な管理境界なので、項目と取り込み可能な属性を追加・更新・削除できます。残す項目の順序と付属コメントを保持し、新規項目は名前順で末尾に追加します。YAMLはノード位置とbyte範囲で編集し、変更されないコメント、キー順、字下げ、引用符、改行コードを保持します。JSONはJSONとして再整形します。変更を確認前に表示し、検証失敗、拒否、同時編集、保存失敗では元ファイルを変更しません。

## 実装フェーズ

1. importer、不足するread API、ページング、逆変換、診断、ruleset正規化を追加します（[Issue #18](https://github.com/kkamegawa/gh-repospec/issues/18)）。
2. 管理範囲の検出とローカル意図の保持を備えたYAML source-span編集およびJSON refreshエンジンを追加します（[Issue #19](https://github.com/kkamegawa/gh-repospec/issues/19)）。
3. CLIの引数解析・出力を接続し、Actions、security、environment、rulesetのplanner比較を補完します。ラウンドトリップ収束を検証します（[Issue #20](https://github.com/kkamegawa/gh-repospec/issues/20)）。

## 検証

`config.Load`を通したYAMLとJSON、対応する全セクション、ページング、milestone、bypass actor、secret診断、APIエラーをテストします。コメント、非アルファベット順のキー、改行コード、引用・複数行値、flow記法、collectionの追加・更新・削除、空collectionで`--into`をテストします。importがGitHubのwrite APIを呼ばず、結果のplanにcreate/update/blockedが残らないことを確認します。

## スコープ境界

本計画はIssue #11だけを対象とします。`plan --ci`、`apply --force-secrets`、実装コードはこの計画文書の対象外です。
