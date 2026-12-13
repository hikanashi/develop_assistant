# 目的
VPC・サブネット・NAT Gateway（1 AZ/2 AZ切替）・固定Elastic IP・Prefix List・必須VPCエンドポイント（S3 Gateway・Secrets Manager Interface）および共通LiteLLM向け接続設定（管理部署仕様に応じたPrivateLink等のオプション）を構築するTerraformネットワークモジュールを作成し、静的検証および `plan` 確認を完了する。
（親issue: #300 / 前提: #304 / 目安工数: 0.5日）

## 背景
設計書（[01_security_and_network.md](../design/system_configration/architecture_references/01_security_and_network.md)）では、Dev/Stgはコスト最適化のためNAT Gatewayを1 AZ配置（固定EIPをWAFへ自動登録）とし、Prodは高可用性のため2 AZ配置とする差分がある。なお、NATデータ処理課金最適化用の任意Interface VPCエンドポイント（`ecr.api`, `ecr.dkr`, `logs`, `sqs`, `sts`, `kms`, `bedrock-runtime`）は1月以降（`#419`）または共通LiteLLMから環境分離するタイミングで追加拡張できる設計にしておく。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 変数切替のみでDev/Stg（1 AZ）とProd（2 AZ高可用性）のネットワーク・VPCE構成を再現できること
- [ ] NAT Gatewayの固定Elastic IPが出力（output）され、後続のWAF・Prefix Listモジュールへ自動連携できること
- [ ] 別部署管理の共通LiteLLM向けPrivateLinkエンドポイント（サービス名指定で有効化切替可能）を安全に構成できること

# 対応内容
1. `modules/network` を作成し、VPC（DNS有効）・2 AZ以上のPublic/Private（App用・Data用）サブネット・IGW・ルートテーブルを実装する。
2. NAT GatewayおよびElastic IPを `nat_gateway_az_count`（Dev/Stg=`1`, Prod=`2`）変数で切り替えられるように実装し、固定EIP一覧をoutputとして公開する。
3. 開発組織グローバルIP群＋NAT固定EIPを管理するAmazon VPCマネージドプレフィックスリストを実装する。
4. VPCエンドポイントを実装する（すべてプライベートDNS有効化・最小権限SG・自社アカウント/Organizations限定エンドポイントポリシー付き）：
   - Gateway型（必須）: `s3`
   - Interface型（配置AZ数を変数化・マップ変数 `additional_interface_endpoints` で1月以降 `#419` 追加可能な構造）：今年度はデフォルトで必須 `secretsmanager` のみ有効化
   - PrivateLink（共通LiteLLM向け）: 別部署から提供されるエンドポイントサービス名（`litellm_vpc_endpoint_service_name`）が指定された場合にInterface VPCEを作成するオプション実装
5. モジュール単体テスト／サンプル `plan`（Dev/Stg相当1 AZ設定、Prod相当2 AZ設定の両方）および `tflint` / `trivy config` を実行して問題がないことを確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `modules/network` に対して `terraform fmt -check`, `terraform validate`, 静的解析がエラーなくPASSする
- [ ] `nat_gateway_az_count=1`（Dev/Stg相当）および `nat_gateway_az_count=2`（Prod相当）の両パターンで `terraform plan` が想定リソース数・ルート構成で生成されることを確認した
- [ ] デフォルトでS3 Gateway VPCEと `secretsmanager` Interface VPCEが生成され、来年度用の拡張マップ変数が備わっていることを確認した
- [ ] NAT Gatewayの固定EIP、VPC ID、サブネットID、プレフィックスリストID、VPCE SG IDがoutputとして定義されている
- [ ] S3エンドポイントポリシーに自社アカウント/Organizations制限が組み込まれていることを確認した
