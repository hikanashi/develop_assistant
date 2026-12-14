# 目的
Prod環境に対してDev検証済みの同一 `@sha256` イメージで初期デプロイ・DBマイグレーションを実施し、本番スモークテスト・セキュリティ確認を完了させて、Prod環境の本番利用開始を達成する。
（親issue: #400 / 前提: #431 / 目安工数: 0.5日）

## 背景
1月以降のProd本番利用開始の最終ゲートである。高度監視（GuardDuty/CloudTrail/SNS `#401`）・Stg構築（`#426`）・Dify OAuth 2.1プロキシ（`#427`）・CI/CD自動化（`#402`〜`#413`）は1月以降の `#400` で順次整備する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] `https://idb-app.prod.example.com` および `https://dify.prod.example.com` が開発組織IP限定＋Cognito MFA認証で安全に稼働していること
- [ ] Backend（ポート `8080`）が完全閉域・`/docs` 無効化されており、Dify → Backend の一方向連携（Backend → Dify 禁止）が確認できていること

# 対応内容
1. Prod ECSでOne-off DBマイグレーションを実行し、全ECSサービス（FE・BE・Dify 7コンテナ）のHealthy起動を確認する。
2. 本番スモークテスト（Web/BFF/REST/S3/Dify/共通LiteLLM）およびセキュリティ確認（非許可IP遮断・Cognito MFA・Backend外部到達不可・`/docs` 404・CloudWatch Logs出力確認）を実施し、検証用一時データをクリーンアップする。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Prod環境の全ECSサービスがHealthy稼働し、本番スモークテスト・セキュリティ確認が全件PASSした
- [ ] 検証用一時データがクリーンアップされ、本番利用開始可能な状態である
