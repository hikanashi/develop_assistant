# 目的
設計書（`design/system_configration/aws_ai_dev_architecture_design.md` および `design/system_configration/architecture_references/`）に基づき、**今年度マイルストーン1（12月末まで：10人日以下）** として、現時点で利用可能な **Dev環境用AWSアカウント** に対し、社内向けAI駆動開発システムを **最初からTerraform（AI生成）で構築・稼働** させる。

* **手動学習環境 `man`**: AWSコンソール操作・障害解析の学習用環境は、親issue **`#200`**（`#201`〜`#209`）として本issueと並行実施する（`man` はアーキテクチャ設計書に含めない）。
* **1月以降の展開・CI/CD（親issue `#400`）**: Stg/Prodアカウントの顧客発行依頼（`#429`・`#430`）、Stg構築（`#426`）、**Prod展開（`#431`・`#432`）**、**Amazon Inspector導入＆既存イメージ初回評価（`#428`）**、高度監視（`#401`）、Dify 3サブドメイン＆`dify-auth-proxy` OAuth 2.1（`#427`）、CI/CD・E2E・フォールバック・ナレッジ自動登録（`#402`〜`#413`）、性能/非同期検索・Backend MCP公開・Lambda全7種（`#414`〜`#425`）はすべて親issue **`#400`** で管理する。
* **来年度拡張（親issue `#500`）**: 外部公開アプリ・Langfuse・Prod Blue/Green（`#501`〜`#513`）。

## 背景
現時点ではDev環境用のAWSアカウントのみが発行されており、Stg/Prodアカウントはそれぞれの構築タイミングで顧客に発行してもらう運用である。12月末まではDev環境でのTerraform構築・RDS 2インスタンス分離・アプリ最小改修・動作確認に集中し、**10人日以下（合計 6.0〜8.5 人日）** で確実に立ち上げる。
（※別部署管理の共通LiteLLM接続許可の待ち時間は工数に含まないため、初日に申請を開始する）

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dev環境が最初からTerraformで一貫構築され、1月以降のStg/Prodアカウント発行時に同一モジュールでそのまま展開できること
- [ ] 開発組織のグローバルIPからのみ `idb-app.dev.example.com`・`dify.dev.example.com` へCognito MFA認証でアクセスでき、Backend（ポート `8080`）は完全閉域かつBackend → Dify 通信が禁止されていること
- [ ] RDS PostgreSQLが2インスタンス構成（アプリ系: `idb_app_core` / Dify系: `dify_core`, `dify_vector`）で分離されていること
- [ ] Dev環境から別部署管理の共通LiteLLMへ発行済みDev Virtual Keyで接続し、全主要機能が動作すること

# 対応内容
| 優先度(実施順) | 対応内容 | 目安工数 |
| ---- | ---- | :---: |
| 1 | #301 [Phase0] Dev AWSアカウント基盤・運用者IAM・Route 53（`dev.`）ドメイン委譲の構築 | 0.5〜1日 |
| 2 | #302 [Phase0] プライベートECR（不変タグ）・`versions.json`管理基盤の構築 | 0.5日 |
| 3 | #303 [Phase0] Dify 1.21.0（全7コンテナ）イメージのECRミラーリング | 0.5〜1日 |
| 4 | #304 [Phase1/IaC] Terraformディレクトリ構成・環境別S3 Stateバックエンド基盤の構築 | 0.5日 |
| 5 | #305 [Phase1/IaC] ネットワーク・NAT GW・必須VPCエンドポイント用Terraformモジュール作成 | 0.5日 |
| 6 | #306 [Phase1/IaC] Route 53・ACM・KMS・Cognito・WAF(IP制限)・ALB(`idb-app.`/`dify.`)用Terraformモジュール作成 | 0.5〜1日 |
| 7 | #307 [Phase1/IaC] RDS PostgreSQL（2インスタンス）・ElastiCache・S3(2種)用Terraformモジュール作成 | 0.5日 |
| 8 | #308 [Phase1/IaC] ECS Fargate（FE・BE・Dify全7コンテナ・基本CW Logs）用Terraformモジュール作成 | 0.5〜1日 |
| 9 | #309 [Phase1/アプリ改修] Backendの権限フィルタ・本番`/docs`無効化・S3署名URL・Dify向け閉域API受信実装 | 0.5〜1日 |
| 10 | #310 [Phase1/アプリ改修] Frontend（Next.js BFF）のCognito認証連携・閉域REST呼出・S3連携実装 | 0.5日 |
| 11 | #311 [Phase2/Dev IaC] Dev環境へのTerraform適用・RDS 2台初期化・共通LiteLLM接続（既存キー） | 0.5日 |
| 12 | #312 [Phase2/Dev稼働] Dev環境初期デプロイ・マイグレーション・疎通＆動作確認（12月末完了） | 0.5日 |
| | **合計（12件）** | **6.0〜8.5 人日** |
