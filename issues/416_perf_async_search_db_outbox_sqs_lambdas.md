# 目的
検索専用論理DB `idb_app_search`（`pgvector`・`pg_bigm`）、`outbox_events` によるトランザクション連携、Amazon SQS（＋DLQ・監視アラーム）、EventBridge Scheduler、および適宜実行Lambdaのうち「① 検索インデックス生成Lambda」「② OutboxリレーLambda」を実装・Terraform化して、非同期ハイブリッド検索基盤を構築する。
（親issue: #400 / 前提: #415 / 目安工数: 1.5〜2日）

## 背景
今年度は `idb_app_core` のみで稼働させていたが、成果物の増加に伴い登録処理とEmbedding生成・検索更新を疎結合化し、全文検索（`pg_bigm`）＋ベクトル検索（`pgvector`）のハイブリッド検索を提供するため、設計書（第4章・第5章）の本番アーキテクチャであるOutboxパターン＋SQS＋Lambda構成を導入する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 成果物を `idb_app_core` に登録・更新すると、同一トランザクションで `outbox_events` が記録され、数分以内に自動的にEmbedding生成・全文検索インデックス化が行われて `idb_app_search` から検索できること
- [ ] Outboxリレーの重複実行（同時実行数 `1`）や検索インデックス生成の同時実行暴走（Reserved Concurrency上限）によるDB負荷障害が発生しないこと
- [ ] 処理失敗メッセージがリトライ上限後にDLQへ退避され、CloudWatchアラーム→SNSで即座に検知できること

# 対応内容
1. Dev / Stg / ProdのRDSへ論理DB `idb_app_search` および専用最小権限ロール（`app_search_user`）を追加し、`vector`（`pgvector`）と `pg_bigm` 拡張をインストールしてRDS ProxyおよびSecrets Managerへ登録する。
2. 別部署管理の共通LiteLLM Proxyへ、各環境の検索インデックス生成用Virtual Key（Dev/Stgは既存発行済みVirtual Key流用可否の確認または `dev-indexer`/`stg-indexer` 追加申請、Prodは `prod-indexer` 申請：RPM/TPM・予算上限設定）を実施しSecrets Managerへ格納する。
3. BackendにAlembicマイグレーションで `outbox_events` テーブルを追加し、成果物作成/更新と同一トランザクションで `outbox_events` へ書き込む処理、および `idb_app_search` を用いたハイブリッド検索API/ツール（#309 REST権限フィルタおよび #421 `CognitoAuthzMiddleware` 含む）を実装する。
4. Terraformモジュール `modules/async_search`（SQSキュー＋DLQ、DLQ滞留アラーム→SNS、EventBridge Scheduler、`① 検索インデックス生成Lambda`［Reserved Concurrency上限＋Partial Batch Response＋RDS Proxy］、`② OutboxリレーLambda`［Reserved Concurrency = `1`＋RDS Proxy］）を作成する。
5. Dev環境で実装・適用し、正常系（成果物登録→Outbox→SQS→`idb_app_search`ハイブリッド検索ヒット）、冪等性（重複なし）、異常系（DLQ退避＋SNSアラーム発報）を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `idb_app_core` へ成果物を登録・更新すると、OutboxリレーLambda→SQS→検索インデックス生成Lambdaが自動動作し、`idb_app_search` に `pg_bigm` および `pgvector` レコードが作成されて権限フィルタ付きで検索できることを確認した
- [ ] 同一イベントを再送しても `idb_app_search` に重複データが発生しない（冪等性）ことを確認した
- [ ] OutboxリレーLambdaのReserved Concurrencyが `1`、検索インデックス生成Lambdaに上限設定があり、両者ともRDS Proxy経由接続であることを確認した
- [ ] 失敗メッセージがDLQへ移動し、CloudWatchアラームからSNS通知が発報されることを確認した
