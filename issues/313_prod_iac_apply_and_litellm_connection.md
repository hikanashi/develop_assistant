# 目的
Dev環境で検証済みのTerraformモジュールをProd環境へ高可用性設定（Multi-AZ・RDS 2インスタンス・削除保護・ドメイン `*.prod.example.com`）で適用し、RDS初期化および別部署管理の共通LiteLLMへのProd接続許可・本番用Virtual Key設定と疎通確認を完了させる。
（親issue: #300 / 前提: #312 / 目安工数: 0.5〜1日 ※別部署調整リードタイム除く）

## 背景
12月末営業日までの本番稼働開始に向け、Dev検証済みのTerraformコードをそのままProdアカウントへ展開する（Stg環境構築は1月以降の `#426` へ分離）。なお、Prod用Virtual Keyの新規発行・接続許可は初日段階で別部署へ申請しておく。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Prodアカウントに高可用性仕様（Multi-AZ NAT GW 2台・Multi-AZ RDS 2インスタンス＆削除保護・Multi-AZ ElastiCache・Multi-AZ FE/Dify・基本CW Logs）で全インフラが構築されること
- [ ] Prod RDS 2インスタンスに3論理DB・専用ロール・`pgvector` 拡張が初期化され、自動バックアップが有効であること
- [ ] 新規発行されたProd専用Virtual Keyで共通LiteLLMへ接続し、LLM/Embedding応答を確認できること

# 対応内容
1. `envs/prod/terraform.tfvars`（Prod CIDR、ドメイン `*.prod.example.com`、Multi-AZ、RDS 2インスタンス削除保護有効、`ENABLE_API_DOCS=false`、Dev検証済み `@sha256` ダイジェスト）を作成し、`terraform apply` を実行する。
2. Prod RDS 2インスタンスへ3論理DB（`idb_app_core`, `dify_core`, `dify_vector`）・専用ロール・`pgvector` 拡張を初期化し、自動バックアップ・手動スナップショット取得を確認する。
3. 別部署承認済みの接続方式とProd専用Virtual KeyをProd Secrets Managerへ登録し、Prod Private Subnetから共通LiteLLMの疎通確認を行う。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `envs/prod` の `terraform apply` が完了し、`terraform plan` が差分ゼロであることを確認した
- [ ] RDS 2インスタンス（Multi-AZ・削除保護・3論理DB・`pgvector`・バックアップ）および共通LiteLLMの本番疎通を確認した
