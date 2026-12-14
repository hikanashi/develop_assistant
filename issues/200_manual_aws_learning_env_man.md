# 目的
AWS未経験メンバーのAWSマネジメントコンソール操作・基本構造理解・障害解析手法の実践習得を目的として、12月末時点の最小構成（Dev相当）を手作業で構築・検証する学習専用環境 **`man`** を、`#300`（TerraformによるDev構築）と並行して実施する。

> **アーキテクチャ設計上の位置づけ**: `man` 環境は学習・検証目的の一時的な手動環境であり、**アーキテクチャ設計書（`design/system_configration/`）には含めない**。本issue群にのみ「12月末までのDev相当」として記載・管理し、学習完了後は不要リソースをすべて削除する。

## 背景・Dev同一AWSアカウントでの衝突回避ルール（必須）
`man` 専用のAWSアカウント発行が難しいため、**Devと同一のAWSアカウント内** に `man` 環境を同居させて構築する。Dev（Terraform管理：`#300`）と一切衝突させないため、全サブissue（`#201`〜`#209`）で以下の6ルールを厳守する。

1. **命名・タグの完全分離**: 全リソース名（VPC・SG・ALB・TG・WAF・Cognito・RDS・ElastiCache・S3・KMS・Secrets Manager・ECSクラスター・CloudWatch Log Group・SNS等）に **`man-` プレフィックス**（S3は `*-man-*`）および **`Env=man` タグ** を付与する（Terraformの `dev-` リソースへ一切触れない）。
2. **独立VPC・非重複CIDR**: Dev用VPCのCIDRと重複しない **`man` 専用CIDR（例: `10.90.0.0/16`）** で独立VPCを作成する。
3. **DNS・ACM証明書の衝突回避**: Devと同じRoute 53ホストゾーン（`dev.example.com`）内で、ハイフン区切りの別サブドメイン **`idb-app-man.dev.example.com` / `dify-man.dev.example.com`** を使用する（Devの `idb-app.dev.*`・`dify.dev.*` と衝突せず、ACMの `*.dev.example.com` 証明書をそのまま利用可能）。
4. **アカウント単位シングルトン機能の非変更**: **Amazon GuardDuty（1アカウント1リージョン1つ）およびアカウント全体のCloudTrail証跡** は `man`（`#208`）では新規有効化・変更しない（1月以降 `#401` のTerraform適用時の `already exists` 衝突を防ぐ）。
5. **クォータ・共通LiteLLMの配慮**: 同一アカウントのVPC数（既定5）・Elastic IP数（既定5）を圧迫しないよう最小台数（NAT 1台・EIP 1個）とし、共通LiteLLMの利用は `#300`（Dev）を最優先とする。
6. **学習完了後の一括クリーンアップ**: `#209` にて `Env=man` タグ／`man-` プレフィックスの全リソースを確実に削除し、クォータと課金を解放する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dev（Terraform）と一切衝突・干渉させずに、同一AWSアカウント内で `man` 環境を手動構築・検証できること
- [ ] メンバーがAWSマネジメントコンソール上でVPC・RDS（2インスタンス）・ElastiCache・S3・Cognito・WAF/ALB・ECS Fargate（FE/BE/Dify）・CloudWatch Logsの構造と原因解析手法を習得していること
- [ ] 学習完了後、`Env=man` の全リソースを漏れなく削除してクォータと課金を解放できること

# 対応内容
| 優先度(実施順) | 対応内容 |
| ---- | ---- |
| 1 | #201 [man手動] man専用VPC（非重複CIDR）・サブネット・NAT GW・必須VPCエンドポイントの手動構築 |
| 2 | #202 [man手動] man用RDS PostgreSQL（2インスタンス・3論理DB・pgvector確認）・Secrets Managerの手動構築 |
| 3 | #203 [man手動] man用ElastiCache（Valkey/Redis）・KMS・S3バケット群（`*-man-*`）の手動構築 |
| 4 | #204 [man手動] man用Cognito・WAF・ALB（`idb-app-man.dev.*`/`dify-man.dev.*`）の手動構築と認証確認 |
| 5 | #205 [man手動] man環境からの共通LiteLLM疎通確認（Dev優先・必要時モック可） |
| 6 | #206 [man手動] man用ECS Fargateクラスター構築とFrontend/Backend手動デプロイ・動作確認 |
| 7 | #207 [man手動] man用Dify 1.21.0（全7コンテナ）手動デプロイとLiteLLM/Backend連携確認 |
| 8 | #208 [man手動] man用CloudWatch Logs監視・SNS通知・障害解析ハンズオン（GuardDuty/CloudTrail変更なし） |
| 9 | #209 [man手動] man環境総合動作確認・知見ドキュメント化と `Env=man` 全リソース削除 |
