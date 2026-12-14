# 目的
Terraformで構築したDev環境に対してFrontend・Backend・Dify 1.21.0の初期デプロイおよびDBマイグレーションを実施し、認証・業務フロー・Dify→Backend連携・基本CloudWatch Logs出力の動作を確認する。
（親issue: #300 / 前提: #309, #310, #311 / 目安工数: 0.5日）

## 背景
Prod環境へ同一Terraform・同一イメージダイジェストを適用する前の最終検証ゲートである。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] `https://idb-app.dev.example.com` および `https://dify.dev.example.com` へ開発組織IPからCognito MFAログインできること
- [ ] Web→BFF→閉域Backend(`8080`)→RDS/S3、および Dify→共通LiteLLM・Dify→Backend(`8080`) が正常動作し、Backend→Difyへ到達できないこと

# 対応内容
1. ビルドしたFrontend/Backendイメージを共有ECRへPush（`@sha256` 固定）し、Dev ECSでOne-offマイグレーション実行後、全ECSサービス（FE・BE・Dify 7コンテナ）のHealthy起動を確認する。
2. ブラウザから `idb-app.dev.*` / `dify.dev.*` のCognitoログイン、成果物CRUD・S3署名URL、Difyワークフロー（共通LiteLLM・Backend内部API連携）、非許可IP遮断、CloudWatch Logs出力を確認する。
3. 発見された修正点をTerraformモジュールへフィードバックし、`terraform plan` 差分ゼロにする。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Dev環境の全ECSサービスがHealthy稼働し、主要シナリオおよび許可IP外遮断がすべて確認できている
- [ ] `envs/dev` の `terraform plan` が差分ゼロであることを確認した
