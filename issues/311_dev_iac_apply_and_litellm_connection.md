# 目的
Terraformモジュール（`#304`〜`#308`）を用いてDev環境を最初からIaCで構築し、RDS 2インスタンス（アプリ系 `idb_app_core`・Dify系 `dify_core`/`dify_vector`）の初期化および別部署管理の共通LiteLLM接続（発行済みDev Virtual Key）の疎通確認を完了させる。
（親issue: #300 / 前提: #301〜#308 / 目安工数: 0.5日 ※別部署調整リードタイム除く）

## 背景
12月末本番稼働を10人日以下で達成するため、Dev環境は最初からTerraform（AI生成モジュール）で一発構築する（手動学習は並行の `man` 環境 `#200` で実施）。Dev用Virtual Keyは発行済みのため、初日段階で別部署へ接続仕様・接続許可を申請し、Terraform適用後に疎通を確認する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dev環境の全インフラ（VPC・WAF/ALB[`idb-app.`/`dify.`]・Cognito・RDS 2インスタンス・ElastiCache・S3・ECS・基本CW Logs）がTerraformで一発構築されること
- [ ] RDS 2インスタンスの3論理DB（`idb_app_core`, `dify_core`, `dify_vector`）および `pgvector` が初期化されていること
- [ ] Dev Private Subnetから別部署管理の共通LiteLLMへ接続し、LLM/Embedding応答を確認できること

# 対応内容
1. `envs/dev/terraform.tfvars`（Single-AZ NAT GW、ドメイン `*.dev.example.com`、RDS 2インスタンス Single-AZ、Dify `dify.` 単一ホスト、`ENABLE_API_DOCS=true`）を作成し、`terraform apply` を実行する。
2. RDS 2インスタンスへ3論理DB・専用ロール・`pgvector` 拡張を初期化し、Secrets ManagerへDB認証情報・ElastiCache AUTH・Cognitoシークレット・発行済みDev LiteLLMキーを登録する。
3. 別部署承認済みの接続方式でDevから共通LiteLLMへの疎通確認を行う。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `envs/dev` の `terraform apply` が完了し、`terraform plan` が差分ゼロであることを確認した
- [ ] RDS 2インスタンス（3論理DB・`pgvector`）へのTLS直接接続と共通LiteLLMの200 OK応答を確認した
