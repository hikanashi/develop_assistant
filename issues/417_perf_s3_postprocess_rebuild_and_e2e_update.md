# 目的
適宜実行Lambdaの残り2種「③ S3アップロード後処理Lambda」「⑤ 検索DBフルリビルド起動Lambda」の実装と「⑦ 運用クリーンアップLambdaへの処理済みOutbox削除追加」を行い、Dev検証後に非同期検索基盤一式（#416〜#417）をStg・Prodへ展開して、CodeBuild Playwright E2E（#332）へ非同期検索反映テストを組み込む。
（親issue: #400 / 前提: #416 / 目安工数: 1〜1.5日）

## 背景
#416 で構築したOutbox＋SQS＋検索インデックス生成パイプラインを完全版（適宜実行Lambda全7種揃い踏み）にし、S3直接アップロードファイルの検証・自動インデックス連携および障害時/モデル変更時の全件並列再構築を可能にした上で、Stg E2Eゲートを含めてStg・Prodへ本番展開する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 成果物用S3バケットへファイルがアップロードされると自動検証・メタ抽出が行われ、`idb_app_core` 更新と `idb_app_search` への非同期反映まで自動連携すること
- [ ] 許可外形式やサイズ超過ファイルが自動隔離され、警告ログが出力されること
- [ ] モデル変更や障害復旧時に全件検索インデックスをSQSファンアウトで並列再構築でき、処理済み `outbox_events` も定期削除されること
- [ ] Stg CodeBuildのPlaywright E2Eで `idb_app_core` → `idb_app_search` の非同期検索反映が毎回自動検証されること

# 対応内容
1. 「③ S3アップロード後処理Lambda」を実装しTerraformへ追加する（社内成果物用S3の `ObjectCreated` 通知トリガー、マジックバイト/拡張子・サイズ検証、異常ファイル隔離、正常ファイルメタデータ抽出＋RDS Proxy経由で `idb_app_core` 更新＆同一トランザクションで `outbox_events` 発行）。
2. 「⑤ 検索DBフルリビルド起動Lambda」を実装しTerraformへ追加する（手動/EventBridge起動、Dry-Run対応、RDS Proxy経由で `idb_app_core` 対象IDをページング取得しSQSへファンアウト投入して15分制限を回避）。
3. 「⑦ 運用クリーンアップバッチLambda」（#425）へ、保持期限を超えた処理済み `outbox_events` レコード削除処理を追加する。
4. Dev環境で実機検証（正常S3アップロード→検索ヒット、異常ファイル隔離、フルリビルド起動→全件再構築、Outboxクリーンアップ）を完了する。
5. CodeBuild Playwright E2Eスイート（#332）へ「成果物登録＋S3アップロード後にポーリングで `idb_app_search` 検索ヒットを確認する」テストケースを追加し、`develop`→`release`（Stg E2E全件PASS）→`main`（手動承認）でStg・Prodへ展開する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] 正常ファイルアップロードによるS3後処理→Outbox→`idb_app_search`反映、および不正ファイルの隔離動作がDev/Stgで確認できた
- [ ] 検索DBフルリビルド起動Lambdaにより、Lambda 15分制限に抵触せずSQSファンアウトで全件再構築できることを確認した
- [ ] 処理済み `outbox_events` 削除が⑦クリーンアップLambdaへ統合され、単体テスト＋Dry-Runで安全動作することを確認した
- [ ] Stg CodeBuild Playwright E2Eに非同期検索反映テストが追加され、`release`→`main` パイプラインでStg/Prod展開および `terraform plan` 差分ゼロを確認した
