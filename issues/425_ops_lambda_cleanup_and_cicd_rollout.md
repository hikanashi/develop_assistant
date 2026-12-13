# 目的
適宜実行AWS Lambda（全7種）のうち運用系残り1種「⑦ 運用クリーンアップバッチLambda」の実装と、全運用Lambda（④⑥⑦）のCloudWatch Logs/アラーム監視統合・GitHub Actions CI/CD（単体テスト・パッケージング・自動デプロイ）組み込みを行い、StgおよびProd環境へのロールアウトを完了する。
（親issue: #400 / 前提: #424 / 目安工数: 1〜1.5日）

## 背景
#424 でDev環境に構築した運用Lambda（④⑥）に「⑦ 運用クリーンアップバッチLambda」（未完了アップロードや孤立一時ファイルの定期削除、将来 `#417` で処理済み `outbox_events` 削除も追加）を加え、GitHub Actionsパイプラインからの自動テスト・自動デプロイと監視アラームを整備した上で、Stg・Prodへ展開する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 成果物S3バケットの未完了アップロード・孤立一時ファイルが日次/週次バッチで自動整理され、Dry-Runで安全確認できること
- [ ] 運用Lambdaのコード変更がGitHub Actions CI（Lint・単体テスト・パッケージビルド）を経てDev→Stg→Prodへ自動デプロイされること
- [ ] 運用LambdaのエラーログがCloudWatch Logsへ集約され、エラー発生時にSNS通知が即座に届くこと

# 対応内容
1. 「⑦ 運用クリーンアップバッチLambda」を実装・Terraform `modules/ops_lambdas` へ追加する（EventBridge Scheduler日次/週次起動、保持期限超過の未完了/孤立ファイル削除、Dry-Runモード対応、最小権限IAMロール）。
2. `modules/monitoring_security` へ運用Lambda用CloudWatch Log Group（環境別保持期間）およびLambda `Errors` / `ERROR` ログアラーム（→SNS通知）を追加する。
3. GitHub Actionsワークフロー（`ci-pr.yml`, `build-and-push.yml`, `deploy-dev.yml`, `deploy-stg.yml`, `deploy-prod.yml`）へ運用LambdaのLint・`pytest` 単体テスト・デプロイパッケージビルドおよびTerraform経由自動デプロイを組み込む。
4. `develop`→`release`（Stg）→`main`（手動承認・Prod）のパイプラインで展開し、Stg・ProdでCognito同期（④）およびクリーンアップDry-Run（⑦）の動作と、Dev自動停止Lambda（⑥）がStg/Prodに存在しないことを確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] 運用クリーンアップバッチLambda（⑦）のDry-RunおよびDev実削除が正常動作し、単体テストが全件PASSする
- [ ] GitHub Actions上でLambdaのLint・単体テスト・自動デプロイが機能し、Dev/Stg/Prodへ反映されることを確認した
- [ ] Stg・Prodで④Cognito同期および⑦クリーンアップが正常稼働し、⑥Dev自動停止Lambdaが存在しないことを確認した
- [ ] 運用Lambdaのテストエラー発報時にSNSアラートが到達し、3環境の `terraform plan` が差分ゼロである
