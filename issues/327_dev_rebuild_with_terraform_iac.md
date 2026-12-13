# 目的
Phase 1で手作業構築したDev環境を、Stg/Prodと共通のTerraformモジュール（`envs/dev`）でクリーン再構築（スクラップ＆ビルド）してIaC化し、旧手動リソースを完全に整理した上でDev全サービスの動作を確認する。
（親issue: #300 / 前提: #323, #326 / 目安工数: 1.5〜2日）

## 背景
実行順ステップ4の第一段階である。Phase 1で手作業構築したDev環境はメンバーのAWSコンソール習得という役割を終えており、`terraform import` による取り込みは設定ドリフトや手戻りが発生しやすいため、Stg/Prodと同一のTerraformモジュールでDev環境をクリーンに再構築する。これによりDev / Stg / Prodの3環境が100%同一コードベースで管理される状態となる。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dev環境の全リソース（CodeBuild含む）がStg/Prodと同じTerraformモジュールで完全にコード管理されていること
- [ ] Phase 1の手動構築リソース（不要なVPC/RDS/ECS/EIP等）が残存せず、無駄な課金や設定ドリフトがないこと
- [ ] 再構築したDev環境でも共通LiteLLM接続およびWeb/Backend/Difyが正常動作すること

# 対応内容
1. `envs/dev/terraform.tfvars` を作成する（Single-AZ NAT GW［固定EIP→WAF自動登録］、Dev用CIDR・ドメイン `*.dev.example.com`、ログ保持7〜14日、CodeBuild有効、最小スペック設定）。
2. Phase 1手動Dev環境のうち移行が必要なデータ（Difyワークフロー定義DSLエクスポート、シードJSON等）をバックアップした上で、旧手動リソース（特にドメイン/Route 53・VPC・RDS・ECS・ALB等）を計画的に削除する（または新VPC並行構築→DNS切替後に旧リソースを削除）。
3. `envs/dev` で `terraform init` → `terraform plan` → `terraform apply` を実行し、全DevリソースをIaCで構築する（直後の `terraform plan` で差分ゼロを確認）。
4. Dev RDS 3論理DB初期化・Secrets Manager設定（発行済みDev Virtual Keyの再登録含む）・別部署への共通LiteLLM接続先VPC更新（新VPCになった場合のPrivateLink再紐づけ）を実施する。
5. One-offマイグレーション・シード投入・Difyワークフロー復元を行い、Web・Backend(閉域REST)・Dify・CodeBuild疎通・CloudWatch/SNS監視の動作確認を行う。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `envs/dev` の `terraform apply` が完了し、`terraform plan` が差分ゼロ（No changes）であることを確認した
- [ ] Phase 1の手動構築リソース（孤立EIP・不要RDS・不要ALB/VPC等）がすべて削除され、AWSコスト上のゴミが残っていないことを確認した
- [ ] 再構築後のDev環境でWeb/Backend(閉域REST)/Dify/共通LiteLLM/CodeBuild/監視が正常動作することを確認した
- [ ] Dev / Stg / Prodの3環境すべてが共通Terraformモジュール配下で一元管理されている状態になった
