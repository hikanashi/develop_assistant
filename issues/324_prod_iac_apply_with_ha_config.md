# 目的
Stg環境で検証済みのTerraformモジュールをもとに、Prod環境向けの高可用性・本番セキュリティパラメータ（ドメイン `*.prod.example.com`）を設定し、手動 `terraform apply` によりProdインフラ基盤の構築およびRDS 2インスタンス（3論理DB）初期化・自動バックアップ確認を完了させる。
（親issue: #300 / 前提: #323 / 目安工数: 1〜1.5日）

## 背景
12月末の営業日までに本番利用開始を達成するため、実行順ステップ3としてStgで検証済みのTerraformモジュールからProd環境を早期立ち上げする。設計書（第8章・第10章・第11章）に基づき、ProdではMulti-AZ NAT Gateway（2台）・Multi-AZ RDS（自動バックアップ・削除保護）・Multi-AZ ElastiCache・Multi-AZ Frontend/Dify配置・長期ログ保持（30〜90日）・CodeBuild非配置を適用する。なお、今年度はカスタムLambdaなし、Backendは1タスク固定（`#414`で複数タスク化）、Auto Scaling（`#418`）・任意Interface VPCE（`#419`）・Backend MCP公開（`#420`〜`#423`）は来年度拡張とする。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Prodアカウントに本番高可用性仕様（Multi-AZ・削除保護・長期ログ保持）で全インフラがTerraformにより構築されていること
- [ ] Prodアカウントにテスト用CodeBuild等の非本番リソースが一切配置されていないこと
- [ ] Prod RDSに3論理DB・専用ロール・`pgvector`拡張が初期化され、自動バックアップと暗号化が有効になっていること

# 対応内容
1. `envs/prod/terraform.tfvars` を作成する：
   - ネットワーク：Prod専用CIDR、ドメイン `*.prod.example.com`、NAT Gateway 2 AZ（2台）、必須VPCE（S3 Gateway＋`secretsmanager` Interface 2 AZ配置）
   - データ層：RDS 2インスタンス（アプリ系・Dify系、Multi-AZ・本番スペック・削除保護有効・自動バックアップ保持設定）、ElastiCache Multi-AZ自動フェイルオーバー有効
   - コンピュート：Frontend・Dify主要サービス（`dify-auth-proxy` 含む）のMulti-AZ配置（`dify-worker-beat` および今年度Backendは `1` 固定）、`ENABLE_API_DOCS=false`、Stg検証済みの同一 `@sha256` ダイジェスト指定
   - 監視・非本番除外：CloudWatch Logs保持期間30〜90日（CloudTrail 90〜365日）、CodeBuildモジュール非配置
2. `envs/prod` で `terraform init` → `terraform plan` のアーキテクト／PLレビュー → 手動 `terraform apply` を実行し、直後の `terraform plan` で差分ゼロを確認する。
3. Prod RDSに3論理DB（`idb_app_core`, `dify_core`, `dify_vector`）・専用ロール・`pgvector`拡張を初期化し、Secrets Managerへ本番用の強固な認証情報を登録する。
4. RDS自動バックアップおよび手動スナップショット取得テストを実施し、取得できることを確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `envs/prod` の `terraform apply` が完了し、`terraform plan` で差分ゼロ（No changes）であることを確認した
- [ ] NAT GW 2台・RDS Multi-AZ＆削除保護有効・ElastiCache Multi-AZ・Frontend/Dify Multi-AZ配置（`dify-worker-beat`とBackendは1固定）・必須VPCEが本番仕様どおりであることを確認した
- [ ] ProdアカウントにCodeBuild等の非本番リソースが存在しないことを確認した
- [ ] Prod RDSの3論理DB・ロール・`pgvector`拡張・自動バックアップ・手動スナップショット取得が正常に完了することを確認した
