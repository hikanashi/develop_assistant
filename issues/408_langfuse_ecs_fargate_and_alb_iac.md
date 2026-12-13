# 目的
Langfuse v3（`langfuse-web`, `langfuse-worker`, `langfuse-clickhouse`）をECS on Fargate＋Service Connectで構築し、社内ALBの `langfuse.` ルーティング（社内Cognito認証ON）およびClickHouseデータTTL設定をTerraformモジュール化してDev環境で動作を確認する。
（親issue: #400 / 前提: #407 / 目安工数: 1〜1.5日）

## 背景
設計書（第2.1節・第3章・第9.1節）では、Langfuse v3を3つの独立したECSサービスに分割し、社内用ALB（開発組織IP限定＋ALBのCognito認証ON）配下の `langfuse.{env}.example.com` として公開する。またClickHouseのストレージ肥大化を防ぐため、環境別のデータ保持TTL設定を併せて組み込む。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 開発組織IPのブラウザから `https://langfuse.dev.*` へCognito認証後にアクセスし、Langfuse管理画面・プロジェクト設定を利用できること
- [ ] `langfuse-web`・`langfuse-worker`・`langfuse-clickhouse`（EFS永続化）がECS Service Connect経由で安定連携し、コンテナ再起動後もトレースデータが永続化されていること
- [ ] ClickHouseのTTL設定により古いトレースデータが自動削除され、EFS容量の無制限な増大を防げること

# 対応内容
1. Terraformモジュール `modules/ecs_langfuse` を作成する：
   - `langfuse-clickhouse` ECSサービス（共有ECR `@sha256`、Amazon EFS Access Pointマウント、初期TTL設定・ClickHouse認証、Service Connect登録、最小権限SG）
   - `langfuse-web` ECSサービス（`langfuse_core` DB［#415導入後はRDS Proxy経由］・ClickHouse・ElastiCache・Langfuse S3連携、ALBターゲットグループ接続、Service Connect登録）
   - `langfuse-worker` ECSサービス（非同期トレース集計・評価ワーカー、RDS・ClickHouse・ElastiCache・S3連携）
   - 全サービスにDeployment Circuit Breakerおよび `awslogs`（環境別保持期間）設定
2. `modules/edge_alb_waf` へ `langfuse.{env_domain}` 用ターゲットグループ・HTTPSリスナールール（社内ALB Cognito認証ON）・Route 53 Aliasレコードをオプション（`enable_langfuse = true`）で追加する。
3. `envs/dev` へ適用して `terraform apply` を実行し、Langfuse DB/ClickHouseマイグレーション完了と全3サービスのHealthy稼働を確認する。
4. Devブラウザから `https://langfuse.dev.*` へCognito認証ログイン→プロジェクト作成→テストトレース投入→`langfuse-clickhouse` タスク再起動後のデータ永続化およびTTL設定を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `langfuse-web`, `langfuse-worker`, `langfuse-clickhouse` の全3ECSサービスがDev環境でHealthy稼働していることを確認した
- [ ] 開発組織IPから `https://langfuse.dev.*` へアクセスし、社内Cognitoログイン後にLangfuse UIが表示され、非許可IPからは遮断されることを確認した
- [ ] ダミートレースを投入後に `langfuse-clickhouse` タスクを再起動しても、EFS上のトレースデータが消失せず参照できることを確認した
- [ ] ClickHouseテーブルに環境別のTTL設定が適用されていることをクエリで確認した
