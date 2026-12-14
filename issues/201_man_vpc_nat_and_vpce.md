# 目的
共有するAWSアカウント（Devと同居・`man-` プレフィックス分離）に、独立したVPC・Multi-AZサブネット・NAT Gateway（1 AZ・固定EIP）・必須VPCエンドポイント（S3 Gateway・Secrets Manager Interface）を手作業で構築し、プライベートサブネットからの閉域通信とアウトバウンド通信の疎通を確認する。
（親issue: #200 / 前提: #301 / 目安工数: 1〜1.5日）

## 背景
実行順ステップ1（手作業かつパイプラインなしでman環境を構築して動作確認）の土台となるネットワーク層を構築する。設計書（第10章）に基づき、man環境はNAT Gatewayを1 AZ構成（固定EIPをWAFへ登録）とする。なお、NATデータ処理課金や帯域最適化を目的とした任意Interface VPCエンドポイント（`ecr.api`, `ecr.dkr`, `logs`, `sqs`, `sts`, `kms`）は1月以降（`#419`）へ回し、今年度は全環境必須の **S3 Gateway VPCE** と **Secrets Manager Interface VPCE**（および `#308` で追加するLiteLLM PrivateLink）のみを構築してその他はNAT Gateway経由とする。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] man環境専用のVPCとPublic / PrivateサブネットがMulti-AZ（2 AZ以上）で構築されていること
- [ ] プライベートサブネットからS3・Secrets ManagerへVPCエンドポイント経由で閉域接続できること
- [ ] プライベートサブネットから固定Elastic IP付きのNAT Gateway経由で外部（ECR Pull、CloudWatch Logs、Cognito JWKS等）へ通信できること

# 対応内容
1. 同一AWSアカウント内に `man-vpc`（Devと非重複のCIDR 例:`10.90.0.0/16`、`Env=man` タグ付与）を作成し、DNSホスト名・DNS解決を有効化する。
2. 2 AZ以上に Public Subnet、Private Subnet（アプリ/ECS用）、Private Subnet（データ層/RDS/ElastiCache用）を作成し、Internet Gateway・ルートテーブルを設定する。
3. Public Subnet（1 AZ）に固定Elastic IPを割り当てたNAT Gatewayを作成し、Privateルートテーブルのデフォルトルートを向ける（固定EIPを控えておく）。
4. Gateway型VPCエンドポイント（`com.amazonaws.{region}.s3`）を作成し、自社アカウント／Organizations範囲に絞ったエンドポイントポリシーを設定する。
5. Interface型VPCエンドポイント（1 AZ配置・プライベートDNS有効化）として必須の `secretsmanager` を作成する（`ecr`/`logs`/`sqs`/`sts`/`kms` は1月以降 `#419` スコープのため今年度は構築せずNAT Gateway経由とする）。
6. VPCエンドポイント用Security Groupを作成し、VPC CIDR内（後続のECS/CodeBuild SG）からのHTTPS（443）のみを許可する。
7. プライベートサブネットからのプライベートDNS名前解決（`secretsmanager` がVPC内IPへ解決されること）とNAT経由外部接続の送信元EIPを確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] man VPC（`man-vpc`）・2 AZ以上のPublic/Privateサブネット・IGW・NAT GW（固定EIP付き）・ルートテーブルが構築されている
- [ ] S3 Gateway VPCEおよび `secretsmanager` Interface VPCEがAvailable状態であり、プライベートDNSが有効になっている
- [ ] Private Subnet内から `secretsmanager.{region}.amazonaws.com` の名前解決結果がVPC内のプライベートIPになることを確認した
- [ ] Private Subnet内から外部HTTPS接続した際の送信元IPがNAT Gatewayの固定EIPであることを確認した
- [ ] 設定値（VPC ID、サブネットID、NAT EIP、VPCE ID、SGルール）が今後の運用・Terraform理解に向けて記録されている
