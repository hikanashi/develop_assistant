# 目的
Devで検証済みの外部公開アプリ関連Terraformモジュール（#501〜#504）をStgおよびProd環境へ展開し、既存のGitHub Actions CI/CDパイプライン（Dev→Stg→Prod昇格）への組み込みと、指定外部顧客IP変更時のPRレビュー＋承認運用フローを整備・検証する。
（親issue: #500 / 前提: #504 / 目安工数: 1〜1.5日）

## 背景
設計書（第2.3節）では、外部顧客のグローバルIP変更時は手作業でコンソール変更せず、IaCパラメータの変更PRレビュー＋承認を経て安全に反映する方針としている。また、外部公開アプリも本体アプリと同様にCIビルド・脆弱性スキャン・不変タグ（`@sha256`）によるStg検証→Prod昇格のフローへ統合する必要がある。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 外部公開アプリのコード変更および顧客IP変更が、既存の `develop`→`release`→`main`（＋手動承認）のCI/CDパイプラインで一貫してデプロイできること
- [ ] StgおよびProdのCloudFront/WAF/LambdaログがCloudWatch Logsへ統合され、異常時にSNS通知されること
- [ ] Prodの外部公開アプリにテスト用設定やDev/Stg顧客IPが混入していないこと

# 対応内容
1. `envs/stg` および `envs/prod` に外部公開アプリ関連モジュール（`ext_app_foundation`, `ext_app_lambda`, `ext_app_cloudfront_waf`）を組み込み、環境別パラメータ（顧客許可IPリスト［StgにはStg NAT EIP自動登録］、ドメイン `idb-chat-ext.stg.*` / `idb-chat-ext.prod.example.com`、ログ保持期間）を設定する。
2. 既存GitHub Actionsワークフロー（`ci-pr.yml`, `build-and-push.yml`, `deploy-dev.yml`, `deploy-stg.yml`, `deploy-prod.yml`, `rollback-prod.yml`）へ外部公開アプリ（単体テスト・コンテナ/パッケージビルド・共有ECR `@sha256` 固定・デプロイ＆ロールバック）を統合する。
3. 監視設定（`modules/monitoring_security`）に外部公開アプリ用のCloudWatchアラーム（Lambda Errors/Throttles、外部WAF BLOCK急増、CloudFront 5xx急増）を追加する。
4. 「外部顧客IP追加・変更および外部顧客Cognitoアカウント発行・失効運用手順書（PRレビュー＋承認フロー）」を作成する。
5. StgおよびProdへ展開し、各環境で外部専用Dify APIキー・Guardrails設定・動作確認・WAF/バイパス遮断確認を完了する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] StgおよびProd環境へ外部公開アプリがTerraform＋CI/CD経由で正常デプロイされ、各環境の `terraform plan` が差分ゼロであることを確認した
- [ ] 顧客許可IPのテスト変更をPRレビュー→マージでStgへ反映し、外部WAF IP Setへ自動更新されることを確認した
- [ ] 外部公開アプリのLambdaエラー・外部WAF BLOCK等のテストアラートがSNS通知先へ到達することを確認した
- [ ] 外部顧客IP変更・アカウント管理運用手順書がリポジトリに整備されている
