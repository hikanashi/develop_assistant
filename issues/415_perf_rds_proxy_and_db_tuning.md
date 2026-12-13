# 目的
Dev / Stg / Prod環境にAmazon RDS ProxyをTerraformモジュールとして構築・適用し、ECSおよび今後増加する検索同期系LambdaからのDB接続プーリングを確立するとともに、スロークエリ設定・`statement_timeout` 等のDBパラメータチューニングおよび障害時手順書更新を行う。
（親issue: #400 / 前提: #300完了 / 目安工数: 1〜1.5日）

## 背景
今年度は利用者が限定的だったためRDSへ直接TLS接続していたが、来年度の外部公開アプリ追加・Backend並列度向上・検索同期系Lambda並列実行（`#416`〜`#417`）に伴い、RDSの最大接続数枯渇リスクが高まる。設計書（第3章・第8章）に基づきAmazon RDS Proxyを導入し、接続プーリングとスロークエリ保護を整備する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Backend・Dify・LambdaがRDS Proxy経由で安全に（TLS必須で）PostgreSQLへ接続でき、スパイク時にもDB接続数枯渇が起きないこと
- [ ] 長時間暴走クエリによるDBロックを防ぐため、`statement_timeout` およびスロークエリログ閾値が適切に設定されていること
- [ ] DBスナップショット切り戻し手順書（#411）がRDS Proxy再接続手順込みで最新化されていること

# 対応内容
1. Terraform `modules/rds`（または `modules/rds_proxy`）を拡張し、Amazon RDS Proxyリソース（TLS強制 `require_tls = true`、接続プール設定、Secrets Manager ARN一覧連携、最小権限IAMロール、RDS Proxy用SG）を追加する。
2. RDS SGの許可元をRDS Proxy SG（およびOne-offマイグレーション用ECS SG）へ整理し、RDSパラメータグループに `statement_timeout` およびスロークエリ閾値（`log_min_duration_statement`）を設定する。
3. Dev → Stg → Prod の順でRDS Proxyを構築し、ECS（Backend・Dify・Langfuse導入済みならLangfuse）および #424〜#425・#416〜#417 で導入する各Lambdaの接続先エンドポイントをRDS Proxyへ切り替える（マイグレーションOne-offタスクのみ必要に応じて直結またはProxy互換確認）。
4. Stg環境で負荷ツール／並列リクエストによる接続プール動作（RDS本体側のセッション数抑制）と `statement_timeout` 超過時のクエリ中断動作を確認する。
5. #411 で作成した「Prod DBスナップショット切り戻し手順書」に、スナップショット復元後のRDS Proxyターゲット再登録・接続確認手順を追記する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Dev / Stg / Prod すべてでRDS Proxyが稼働し、全常駐アプリ・LambdaがTLS強制でRDS Proxy経由接続していることを確認した
- [ ] Stg環境で並列リクエストを送信した際、アプリ側コネクション増加に対してRDS本体の接続数がRDS Proxyのプーリングにより抑制されることを確認した
- [ ] `statement_timeout` 超過テストクエリが強制中断され、スロークエリログがCloudWatch Logsへ出力されることを確認した
- [ ] #411 のDB切り戻し手順書がRDS Proxy対応版へ更新され、3環境の `terraform plan` が差分ゼロである
