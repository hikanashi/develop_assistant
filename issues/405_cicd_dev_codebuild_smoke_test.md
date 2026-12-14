# 目的
Dev環境のAWS CodeBuild（VPC統合）上で実行する閉域REST API・Webスモークテストを実装し、Dev自動デプロイパイプライン（#403）の後段へ組み込んでデプロイごとの自動検証を確立する。
（親issue: #400 / 前提: #404, #403 / 目安工数: 1〜1.5日）

## 背景
設計書（第7.1節・第7.3節）では、Dev環境への自動デプロイ直後にVPC内配置のAWS CodeBuildから閉域Backend REST APIおよびALB経由のWebスモークテストを実行し、基本機能の破綻を早期検知する構成としている（MCPスモークテスト項目は1月以降 `#422` で追加）。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dev自動デプロイ完了直後に、インターネット非公開のBackend REST APIおよびWeb（`idb-app.dev.*`/`dify.dev.*`）の疎通スモークテストが自動実行されること
- [ ] テスト用のCognito認証情報がSecrets Managerから安全に注入され、コードやログへ露出しないこと
- [ ] スモークテスト失敗時にGitHub Actionsが失敗判定となり、SNS/チャット通知とJUnitテストレポートで原因を追えること

# 対応内容
1. DevアカウントのSecrets Managerにスモークテスト専用Cognitoアカウント情報（社内用テストユーザー）を登録する。
2. リポジトリにDevスモークテスト用テストスイートおよび `buildspec-dev-smoke.yml` を作成する：
   - 閉域Backend REST APIスモーク（VPC内Service Connect/Internal経由での `/health`・マスタ/スキーマ取得・レコードCRUD確認）
   - `idb-app.dev.*` / `dify.dev.*`（NAT固定EIP経由）のHTTPS応答・Cognitoリダイレクト確認
   - JUnit XMLレポートをCodeBuild Test Reportsへ出力し、証跡をDevテストレポート用S3バケットへ保存
3. `.github/workflows/deploy-dev.yml` の最終ステージに、`aws codebuild start-build` によるDev CodeBuild起動・完了待機・結果取得（失敗時ワークフロー失敗＆ログURL出力）を組み込む。
4. 正常系・意図的異常系の両方でデプロイ→CodeBuild自動実行→結果通知までを通し検証する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `develop` マージによるDev自動デプロイ完了後、Dev CodeBuild（VPC統合）が自動起動し、閉域REST・Webのスモークテストが全件PASSすることを確認した
- [ ] テスト結果がCodeBuild Test Reports（JUnit XML）およびS3レポートバケットへ保存され、テスト用認証情報がログに平文出力されていないことを確認した
- [ ] 意図的にスモークテストを失敗させた際、GitHub Actionsが失敗終了し、SNS通知が発報されることを確認した
