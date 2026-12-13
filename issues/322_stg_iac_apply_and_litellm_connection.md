# 目的
作成したTerraformモジュール群を用いて、パイプラインなしでStg環境へ手動 `terraform apply` を実行し全AWSインフラを構築した上で、RDS 2インスタンス（3論理DB）初期化および別部署管理の共通LiteLLMへのStg接続許可申請・発行済みStg Virtual Key設定と疎通確認を完了させる。
（親issue: #300 / 前提: #316, #317, #318, #319, #320, #321 / 目安工数: 1.5〜2日 ※別部署調整リードタイム除く）

## 背景
実行順ステップ2（パイプラインなしでIaCによりStg環境を構築し、手作業で動作確認する）のインフラ構築フェーズである。Dev手動構築で得た知見を反映したTerraformモジュールが、クリーンな別アカウント（Stg）で一発構築・再現できることを実機検証する。なお、**Stg用のLiteLLM Virtual Keyは発行済み**のため、別部署へはStg VPCからのPrivateLink接続許可のみを申請する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Stgアカウントの全インフラ（ネットワーク・WAF/ALB/Cognito・RDS/ElastiCache/S3・ECS・監視・CodeBuild）がTerraformによりエラーなく構築されること
- [ ] StgのRDSに3論理DB＋専用ロールおよび `pgvector` 拡張が初期化されていること
- [ ] 別部署管理の共通LiteLLM ProxyへStg環境から発行済みStg Virtual Keyで閉域接続し、LLM/Embedding応答を確認できること

# 対応内容
1. `envs/stg/terraform.tfvars` を作成する（Single-AZ NAT GW［固定EIP→WAF自動登録］、Stg用CIDR・ドメイン `*.stg.example.com`、ログ保持14〜30日、`ENABLE_API_DOCS=false`、共有ECR `@sha256` ダイジェスト指定）。
2. `envs/stg` にて `terraform init` → `terraform plan` レビュー → 手動 `terraform apply` を実行し、全リソースを構築する（初回apply時の依存順序や修正点があればモジュール側へフィードバックし、2回目の `terraform plan` が差分ゼロになることを確認する）。
3. Stg RDS（2インスタンス：アプリ系・Dify系）に対して3論理DB（`idb_app_core`, `dify_core`, `dify_vector`）・専用ロール・`pgvector`拡張を初期化し、Secrets ManagerへDB認証情報・ElastiCache AUTH・Cognitoシークレット等の実値を格納する。
4. #308 の申請手順に基づき、別部署へStg環境の接続情報を提示して接続許可のみを申請する（Virtual Keyは発行済み）。
5. 別部署承認後、提示された接続方式に従いStgのTerraform接続設定を反映して `terraform apply` し、発行済みのStg Virtual KeyをSecrets Managerへ格納してStg Private Subnet内（CodeBuildまたは一時タスク）からLLM/Embedding疎通を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `envs/stg` の `terraform apply` が正常終了し、直後の `terraform plan` で意図しない差分（No changes）がないことを確認した
- [ ] Stg RDSの3論理DB・専用ロール・`pgvector`拡張、およびTLS直接接続が正常であることを確認した
- [ ] Stg Private Subnet内から別部署管理の共通LiteLLM Proxyへ発行済みStg Virtual Keyで接続し、LLMおよびEmbedding応答が返ることを確認した
- [ ] Stg NAT Gatewayの固定EIPがStgのWAF IP SetおよびALB Prefix Listへ自動登録されていることを確認した
