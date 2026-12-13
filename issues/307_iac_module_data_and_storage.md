# 目的
Amazon RDS for PostgreSQL（2インスタンス構成：アプリ系・Dify系、Single-AZ/Multi-AZ切替）・Amazon ElastiCache（Valkey/Redis、Dify・`dify-auth-proxy`用）・社内用Amazon S3バケット群を構築するTerraformデータ層モジュールを作成・検証する。
（親issue: #300 / 前提: #304, #305, #306 / 目安工数: 0.5日）

## 背景
設計書（第4章）のデータ層リソースを環境差（Dev/Stg: Single-AZ最小スペック、Prod: Multi-AZ高可用性・長期自動バックアップ・削除保護有効）を吸収しつつモジュール化する。なお、Amazon RDS Proxy・スロークエリ詳細チューニング・将来のDB負荷分離は1月以降（`#415`・`#418`）へ回すため、本モジュールではRDS直接TLS接続構成を定義する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] RDS・ElastiCache・S3バケット群がすべてプライベート配置・暗号化（KMS）・最小権限SGで一貫構築できること
- [ ] ProdではMulti-AZ・削除保護・自動バックアップ長期保持が有効になり、Stgでは本番スナップショット復元検証へ対応できること
- [ ] 社内成果物・Difyの2用途でS3バケットが分離され、ライフサイクルおよびCORS設定がコード管理されていること（※テストレポート用バケットはPhase 4 `#404` のテストモジュールで作成）

# 対応内容
1. `modules/rds` を作成する：
   - DBサブネットグループ、パラメータグループ（`pgvector` / `pg_bigm` 対応のPostgreSQLエンジンバージョンを指定、TLS強制 `rds.force_ssl=1`）
   - RDS for PostgreSQL **2インスタンス**（アプリ系インスタンス・Dify系インスタンス。`multi_az`, `instance_class`, `deletion_protection`, `backup_retention_period`, `snapshot_identifier`復元オプションをインスタンス別に変数化し、将来4インスタンスへ分割可能な構成。KMS暗号化、PostgreSQLログのCloudWatchエクスポート有効）
   - RDS用最小権限SG（アプリ系はBackend SGから、Dify系はDify SGからの5432のみ受信）
2. `modules/elasticache` を作成する：
   - サブネットグループ、パラメータグループ、ElastiCache for Valkey/Redis（Dev/Stg: 1ノード、Prod: レプリケーショングループMulti-AZフェイルオーバー有効、転送中/保管時暗号化、AUTHトークン連携、Difyおよび`dify-auth-proxy` SG限定）
3. `modules/s3_internal` を作成する：
   - 社内成果物バケット（CORS・未完了マルチパート削除ライフサイクル）、Dify用バケット（※テストレポート用バケットはPhase 4 `#404` の `modules/codebuild_private_test` 側で作成）
   - 全バケット共通：パブリックアクセス全ブロック、SSE-KMS暗号化、バージョニング、TLS強制ポリシー
4. 静的検証およびStg（Single-AZ）/ Prod（Multi-AZ＋削除保護）パターンの `terraform plan` を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `modules/rds`, `modules/elasticache`, `modules/s3_internal` で `terraform fmt -check`, `terraform validate`, セキュリティ静的解析がPASSする
- [ ] Prod相当変数で `multi_az = true`, `deletion_protection = true`, ElastiCache自動フェイルオーバー有効が生成されることを `plan` で確認した
- [ ] 全S3バケットにパブリックアクセス全ブロック・SSE-KMS・TLS強制バケットポリシーが適用されていることを確認した
- [ ] RDSおよびElastiCacheのSGが許可されたアプリSGからのポートのみ受信する構成になっていることを確認した
