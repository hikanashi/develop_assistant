# 目的
設計書（`design/system_configration/aws_ai_dev_architecture_design.md` および `design/system_configration/architecture_references/`）に基づき、**今年度マイルストーン1（12月末営業日までの本番稼働開始：10人日以下）** として、社内向けAI駆動開発システムを **最初からTerraform（AI生成）でDev＋Prodの2環境に構築** し、安全に本番利用を開始できる状態を実現する。

* **手動学習環境 `man`**: AWSコンソール操作・障害解析の学習用環境は、親issue **`#200`**（`#201`〜`#209`）として本issueと並行実施する（`man` はアーキテクチャ設計書に含めない）。
* **1月以降の拡張・CI/CD**: Stg環境構築（`#426`）、Dify OAuth 2.1認証プロキシ・3サブドメイン化（`#427`）、高度監視（GuardDuty/CloudTrail/SNS `#401`）、CI/CD・E2E・フォールバック・ナレッジ自動登録（`#402`〜`#413`）、性能/非同期検索・Backend MCP公開・Lambda全7種（`#414`〜`#425`）は親issue **`#400`** へ分離管理する。
* **来年度拡張**: 外部公開アプリ・Langfuse・Prod Blue/Green（`#501`〜`#513`）は親issue **`#500`** で管理する。

## 背景
12月末営業日までの本番稼働開始を **10人日以下（合計 7.0〜10.0 人日）** で確実に達成するため、セキュリティの核（開発組織IP制限・Cognito MFA認証・Backend完全閉域・Dify→Backend一方向連携）とRDS 2インスタンス分離（アプリ系・Dify系）は維持しつつ、最初からTerraform（AI生成）でDev→Prodを構築する最小スコープへ絞り込む。
（※別部署管理の共通LiteLLM接続許可・Prod用Virtual Key新規発行の待ち時間は工数に含まないため、初日に申請を開始する）

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dev / Prod の2環境がAWSアカウント・VPC・ECSクラスター単位で完全に分離され、最初からTerraformで一貫管理されていること
- [ ] 開発組織のグローバルIPからのみ `app.{env}.example.com`・`dify.{env}.example.com` へCognito MFA認証でアクセスでき、Backend（内部ポート `8080`）は完全閉域かつBackend → Dify 通信が禁止されていること
- [ ] RDS PostgreSQLが2インスタンス構成（アプリ系: `idb_app_core` / Dify系: `dify_core`, `dify_vector`）で分離され、ProdはMulti-AZ・削除保護・自動バックアップ有効で稼働していること
- [ ] 各環境から別部署管理の共通LiteLLMへ環境別Virtual Keyで接続し、12月末営業日までにProd環境で本番利用を開始できること

# 対応内容
| 優先度(実施順) | 対応内容 | 目安工数 |
| ---- | ---- | :---: |
| 1 | #301 [Phase0] AWSアカウント構成・運用者IAM・Route 53親ドメイン委譲の構築 | 0.5〜1日 |
| 2 | #302 [Phase0] 共有プライベートECR・`versions.json`管理基盤の構築 | 0.5日 |
| 3 | #303 [Phase0] Dify 1.21.0（全7コンテナ）イメージの共有ECRミラーリング | 0.5〜1日 |
| 4 | #304 [Phase1/IaC] Terraformディレクトリ構成・環境別S3 Stateバックエンド基盤の構築 | 0.5日 |
| 5 | #305 [Phase1/IaC] ネットワーク・NAT GW・必須VPCエンドポイント用Terraformモジュール作成 | 0.5日 |
| 6 | #306 [Phase1/IaC] Route 53・ACM・KMS・Cognito・WAF(IP制限)・ALB(`app.`/`dify.`)用Terraformモジュール作成 | 0.5〜1日 |
| 7 | #307 [Phase1/IaC] RDS PostgreSQL（2インスタンス）・ElastiCache・S3(2種)用Terraformモジュール作成 | 0.5日 |
| 8 | #308 [Phase1/IaC] ECS Fargate（FE・BE・Dify全7コンテナ・基本CW Logs）用Terraformモジュール作成 | 0.5〜1日 |
| 9 | #309 [Phase1/アプリ改修] Backendの権限フィルタ・本番`/docs`無効化・S3署名URL・Dify向け閉域API受信実装 | 0.5〜1日 |
| 10 | #310 [Phase1/アプリ改修] Frontend（Next.js BFF）のCognito認証連携・閉域REST呼出・S3連携実装 | 0.5日 |
| 11 | #311 [Phase2/Dev IaC] Dev環境へのTerraform適用・RDS 2台初期化・共通LiteLLM接続（既存キー） | 0.5日 |
| 12 | #312 [Phase2/Dev検証] Dev環境初期デプロイ・マイグレーション・疎通＆動作確認 | 0.5日 |
| 13 | #313 [Phase3/Prod IaC] Prod環境の高可用性Terraform適用（Multi-AZ・RDS 2台）・共通LiteLLM本番接続 | 0.5〜1日 |
| 14 | #314 [Phase3/Prod稼働] Prod環境初期デプロイ・マイグレーション・セキュリティ確認（12月末稼働開始） | 0.5日 |
| | **合計（14件）** | **7.0〜10.0 人日** |
