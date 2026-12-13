# 目的
今年度はNAT Gateway経由としていた任意Interface VPCエンドポイント（`ecr.api`, `ecr.dkr`, `logs`, `sqs`, `sts` および必要に応じ `kms`・`bedrock-runtime`）をTerraformで有効化し、コンテナイメージPull・CloudWatch Logs送信・SQS通信等を完全閉域化するとともにNAT Gatewayデータ処理コストを最適化する。
（親issue: #400 / 前提: #316完了 / 目安工数: 0.5〜1日）

## 背景
設計書（第10.2〜10.3節）では、Dify・Langfuse・Playwright等の大容量イメージ取得やECS/Lambda/CodeBuildからの大量ログ送信・SQS通信がNAT Gatewayを通過するとGB単位のデータ処理料金がかさむため、Prodでは2 AZ（Dev/Stgは1 AZまたは必要最小限）でInterface型VPCエンドポイントを追加配置する設計としている。今年度は `S3 Gateway` と `secretsmanager` のみに絞っていたため、来年度の本格運用・負荷増に合わせて本タスクで最適化する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Prod環境（および設定に応じたDev/Stg）で、ECR Pull・CloudWatch Logs送信・SQS・STS通信がすべてVPCエンドポイント経由で閉域完結すること
- [ ] プライベートDNSが有効化され、アプリケーションやタスク定義のコードを一切変更せずに透過的にVPCE経由へ切り替わること
- [ ] NAT Gatewayのデータ処理量（BytesOutToDestination等）の削減効果とVPCE固定費のバランスが確認されていること

# 対応内容
1. `modules/network`（#316で用意した `additional_interface_endpoints` マップ変数）を用いて、環境別に追加Interface VPCエンドポイントを設定する：
   - Prod（2 AZ配置）：`ecr.api`, `ecr.dkr`, `logs`, `sqs`, `sts`（およびセキュリティ要件・利用有無に応じて `kms`, `bedrock-runtime`）
   - Stg / Dev（コスト最適1 AZ配置または対象限定）：`ecr.api`, `ecr.dkr`, `logs`, `sqs` 等、NAT転送料金との比較に基づき選択設定
2. ECRエンドポイントポリシーに自社AWSアカウント／Organizations（Sharedアカウント含む）のアクセス制限を設定し、外部レジストリへの意図しない通信を防止する。
3. Dev → Stg → Prod の順で `terraform apply` を適用する。
4. VPC内のECS/CodeBuild/Lambdaから `ecr.api`・`ecr.dkr`・`logs`・`sqs`・`sts` の名前解決がVPC内のプライベートIPへ解決されること、およびFargateタスク起動（ECR Pull）・ログ出力・SQS送受信が正常に動作することを確認する。
5. 適用前後のNAT Gatewayデータ処理量メトリクスと月額固定費（1 VPCE × 1 AZあたり約10ドル目安）を比較記録する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Prod（2 AZ）および対象環境の追加Interface VPCエンドポイントがAvailable状態で構築され、プライベートDNSが有効になっている
- [ ] Private Subnet内から `api.ecr.{region}.amazonaws.com`, `logs.{region}.amazonaws.com`, `sqs.{region}.amazonaws.com` 等がVPC内プライベートIPへ名前解決されることを確認した
- [ ] 追加VPCE有効化後のECSタスク起動（共有ECR Pull）・ログ出力・SQS連携がエラーなく動作することを確認した
- [ ] ECRエンドポイントポリシーのアカウント制限およびNATコスト削減効果の比較メモが記録され、3環境の `terraform plan` が差分ゼロである
