# 目的
Dev / Stg / Prod の3環境を安全に分離管理するためのTerraformプロジェクト構成、環境別リモートState（S3バックエンド＋ロック）、バージョン固定・Lint基盤を整備し、後続モジュールの開発・検証土台を確立する。
（親issue: #300 / 前提: #301, #314 / 目安工数: 0.5〜1日）

## 背景
設計書（第7.2節「4重ガード」）では、Dev向けの `terraform apply` に意図せずProdリソースの差分が含まれる事故を構造的に防ぐため、環境ごとにStateファイル（S3バケット）およびスタックを完全分離する方針としている。Phase 2のモジュール開発に着手する前に、共通規約とバックエンド基盤を確定させる。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dev / Stg / Prod でTerraformのStateバケットおよび実行ディレクトリが完全に分離され、環境取り違えを構造的に防止できること
- [ ] 複数メンバーが同時にTerraformを実行してもStateロックにより競合・破損しないこと
- [ ] Terraformのバージョン・プロバイダバージョン・フォーマット・静的チェック（`tflint`/`trivy`等）が統一されていること

# 対応内容
1. リポジトリ配下（例: `infra/terraform/`）にディレクトリ構成を作成する：
   - `modules/`（機能別共通モジュール群）
   - `envs/dev/`, `envs/stg/`, `envs/prod/`（環境別ルートモジュール、`backend.tf`, `terraform.tfvars`）
   - `bootstrap/`（各アカウントのState用S3バケット管理手順またはコード）
2. Dev / Stg / Prod 各アカウントにTerraform State専用S3バケット（バージョニング有効・SSE-KMS暗号化・パブリックアクセス全ブロック・`use_lockfile = true` によるS3ネイティブロックまたはDynamoDBロックテーブル）を構築する。
3. 各環境の `provider "aws"` に `allowed_account_ids` を明示設定し、誤ったAWS認証情報で別環境へ `apply` できないガードを組み込む。
4. Terraform/AWSプロバイダのバージョン固定（`.terraform.lock.hcl`）、共通 `default_tags`（`Project`, `Environment`, `ManagedBy=terraform`）、および `terraform fmt` / `validate` / セキュリティ静的解析（`tflint` / `checkov` または `trivy config`）のローカル実行手順を整備する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Dev / Stg / Prod 各アカウントに環境分離されたState用S3バケットが作成され、バージョニング・暗号化・パブリックアクセス遮断が有効であることを確認した
- [ ] `envs/stg` で `terraform init` および `terraform plan` が成功し、Stateロックが正常に機能することを確認した
- [ ] `allowed_account_ids` の設定により、Devの認証情報で `envs/stg` や `envs/prod` の `plan` を実行するとエラー停止することを確認した
- [ ] Terraform構成規約・実行手順・静的チェックコマンドが `infra/terraform/README.md` に文書化されている
