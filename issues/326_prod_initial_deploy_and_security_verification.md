# 目的
Prod環境に対してStg検証済みの同一 `@sha256` イメージで初期デプロイ・DBマイグレーションを実施し、スモークテスト・セキュリティ監査・監視アラート確認を完了させて、12月末営業日までの本番利用開始（マイルストーン1）を達成する。
（親issue: #300 / 前提: #324, #325 / 目安工数: 1.5〜2日）

## 背景
12月末の営業日までに本番利用を開始するための最終確認ゲートである。Phase 4〜6のCI/CD自動化に進む前に、本番環境がセキュリティ要件（IP制限・WAF Block・Cognito MFA・REST API完全閉域［ALB公開口なし］・`/docs`無効化）と可観測性（CloudWatch Logs＋SNS通知・GuardDuty・CloudTrail）を完全に満たした状態で稼働していることを監査・確認する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Stgで検証済みの同一 `@sha256` イメージがProd環境で安定稼働し、開発組織メンバーが本番システムを利用開始できること
- [ ] 第三者IPからのアクセスが遮断され、Backend REST APIへ外部から一切到達できないことが本番環境で監査確認されていること
- [ ] 障害・攻撃・設定変更を検知した際に本番用SNS通知先へアラートが届き、運用手順に沿って一次対応できること

# 対応内容
1. Prod RDSの初期スナップショットを取得した上で、Prod ECSのOne-offタスク（`RunTask`）によりAlembicマイグレーションおよび本番初期マスタ投入を実行し、`dify-api` のマイグレーション完了と全ECSサービスのHealthy起動を確認する。
2. Prod社内用Cognito User Poolに本番利用ユーザー・グループを作成し、MFA登録とログイン動作を確認する。
3. 本番スモークテストを実施する（確認用テストデータは検証後にクリーンアップ）：
   - `https://app.prod.example.com`（Cognito MFAログイン）→BFF→閉域REST→S3連携
   - `https://dify.prod.example.com`（Cognitoログイン）→共通LiteLLM（`prod-dify` Virtual Key）連携・ナレッジ検索
4. 本番セキュリティ監査チェックを実施する：
   - 開発組織IP外（外部回線）から `app.` / `dify.` へアクセスし完全遮断されること
   - BackendがALBのどのターゲットグループにも登録されておらず、Backend SGがFrontend SGのみ許可（外部経路ゼロ）であること、かつ `ENABLE_API_DOCS=false` であることをAWSコンソール/CLIで監査
   - AWS WAFがBlockモードで有効、全S3バケットがパブリック遮断＆SSE-KMS、全RDS/ElastiCacheが非公開であることを監査
5. 本番用CloudWatch Logs出力・保持期間（30〜90日）・SNSアラート発報（テストアラーム＋GuardDutyサンプル）・CloudTrail記録を確認し、本番利用開始（マイルストーン1）を承認・周知する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Prodの全ECSサービス・RDS・ElastiCacheがStg検証済み同一`@sha256`イメージでHealthy稼働していることを確認した
- [ ] 本番スモークテスト（Web/BFF/REST/S3/Dify/共通LiteLLM）が全件PASSし、テスト用一時データがクリーンアップされている
- [ ] セキュリティ監査（非許可IP遮断、Backend完全閉域・外部ALB経路ゼロ、Cognito MFA必須、WAF Block、S3/RDS非公開）が全項目PASSした
- [ ] 本番SNS通知先へテストアラートが到達し、本番利用開始（12月末マイルストーン1）の判定記録が残っている
