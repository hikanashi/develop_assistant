# 目的
12月末にDev/Prodで検証済みのTerraformモジュールを用いてStg環境（`*.stg.example.com`）を新規構築し、RDS 2インスタンス（3論理DB）・別部署管理の共通LiteLLM接続（発行済みStg Virtual Key）・初期デプロイおよび全サービス動作確認を完了させる。
（親issue: #400 / 前提: #300完了, #429 / 目安工数: 1.5〜2日 ※別部署調整リードタイム除く）

## 背景
12月末稼働を10人日以下に収めるため、12月末時点はDev＋Prodの2環境に絞り、Stg環境の構築を1月以降（`#400`）へ送った。Phase 5のStg CI/CD・Playwright E2E自動化（`#406`〜`#408`）の前段として、本issueでStg環境のインフラ基盤と疎通を確立する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Stgアカウントの全インフラ（ネットワーク・WAF/ALB/Cognito・RDS 2インスタンス・ElastiCache・S3・ECS・監視）がTerraformで構築されていること
- [ ] 発行済みStg Virtual Keyで共通LiteLLMへ接続でき、Web・Backend（`/docs` 無効化・閉域）・Difyの全サービスが一気通貫で動作すること

# 対応内容
1. `envs/stg/terraform.tfvars`（Single-AZ NAT GW、ドメイン `*.stg.example.com`、RDS 2インスタンス、`ENABLE_API_DOCS=false`、共有ECR `@sha256` 固定）を作成し、`terraform apply` を実行する。
2. Stg RDS 2インスタンスへ3論理DB（`idb_app_core`, `dify_core`, `dify_vector`）・専用ロール・`pgvector` 拡張を初期化し、Secrets Managerへ実値を登録する。
3. 別部署へStg接続許可を申請・反映し、発行済みStg Virtual Keyで共通LiteLLM疎通を確認する。
4. One-off DBマイグレーション・全ECSサービス起動・ブラウザ/API/Dify/WAF/監視の総合動作確認を実施し、`terraform plan` 差分ゼロにする。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `envs/stg` の `terraform apply` 完了後、`terraform plan` が差分ゼロであることを確認した
- [ ] StgのRDS 2インスタンス・共通LiteLLM疎通・全ECSサービス稼働・`/docs` 無効化・非許可IP遮断を確認した
