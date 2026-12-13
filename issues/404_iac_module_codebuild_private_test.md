# 目的
DevおよびStg環境のプライベートサブネット内に閉域自動テスト基盤（AWS CodeBuild VPC統合）を構築するTerraformモジュールを作成するとともに、E2Eテスト用Playwright公式イメージの共有ECRミラーリング（`@sha256` 固定・脆弱性確認）を実施し、Backend閉域APIおよびNAT固定EIP経由のE2Eテスト実行経路を整備・検証する。
（親issue: #400 / 前提: #302, #303, #316, #317, #319 / 目安工数: 1日）

## 背景
設計書（[05_cicd_and_testing.md](../design/system_configration/architecture_references/05_cicd_and_testing.md)）では、インターネット上のCIランナーから閉域REST APIやIP制限付きALBへ到達できない制約を解決するため、DevおよびStgのプライベートサブネット内にAWS CodeBuildを配置する（Prodアカウントにはテスト用CodeBuildを一切配置しない）。本タスクはAWS上の自動テスト（CI）専用であり12月末の本番稼働開始（Phase 1〜3）には不要のため、**Phase 4（Dev CI/CD構築フェーズ、`#405` の直前）** で実施し、Dev/Stgへ適用する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] CodeBuild E2Eテスト用のPlaywright公式イメージが共有ECRに `@sha256` ダイジェスト固定でミラーリングされ、Amazon Inspectorで脆弱性確認済みであること
- [ ] Dev/Stgのプライベートサブネット内にPlaywright実行可能なCodeBuildプロジェクトがTerraformで構築できること
- [ ] CodeBuildのSGがBackend SG（閉域RESTテスト用）への通信を許可され、外部ALBへはNAT固定EIP経由でアクセスできること
- [ ] ProdアカウントではCodeBuildモジュールが無効化（非配置）される構造になっていること

# 対応内容
1. Sharedアカウントにテスト用プライベートECRリポジトリ（`playwright-runner`、`IMMUTABLE`、Dev/StgからのPull許可）を作成し、Playwright公式イメージを `#303` のミラーリングスクリプトでミラーリング（不変タグ＋`@sha256` ダイジェスト固定）して `versions.json` へ記録するとともにAmazon Inspectorのスキャン結果を確認する。
2. `modules/codebuild_private_test` を作成する：
   - テストレポート・証跡用S3バケット（`*-{env}-test-reports`、パブリックアクセス全ブロック、SSE-KMS暗号化、TLS強制、短期保持ライフサイクル設定）
   - CodeBuildプロジェクト（VPC Private Subnet配置、`BUILD_GENERAL1_MEDIUM` 以上、上記でミラーリングした共有ECRのPlaywrightイメージ `@sha256` 指定）
   - CodeBuild専用Security Group（Backend SGの内部ポート `8080` へのインバウンド許可変数と連携、アウトバウンドはVPC内・NAT・VPCEへ許可）
   - 最小権限IAMサービスロール（共有ECR Pull、テスト用Cognitoアカウント等のSecrets Manager読み取り、上記テストレポートS3バケットへのアップロード、CloudWatch LogsおよびCodeBuild Test Reports書き込み）
   - `buildspec.yml` 実行時の環境変数（対象URL・Backend閉域URL・S3レポートバケット名・Secrets ARN）の定義
3. 簡易疎通確認用のダミー `buildspec`（Backend `/health` 閉域curl、およびNAT固定EIP経由の外部ALB疎通確認）を用意し、Dev/Stgへ適用してVPC内Backend接続およびNAT EIP経由ALB疎通を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Playwright公式イメージが共有ECRへミラーリングされ、`versions.json` に `@sha256` ダイジェスト記録およびAmazon Inspector脆弱性評価が完了している
- [ ] `modules/codebuild_private_test` で `terraform fmt -check`, `terraform validate`, セキュリティ静的解析がPASSする
- [ ] CodeBuildがPrivate Subnet配置・共有ECRのPlaywrightイメージ参照・テストレポート用S3出力権限付きで定義されていることを `plan` で確認した
- [ ] `envs/prod` では本モジュールを呼び出さない（Prodにテスト用CodeBuildを配置しない）構成になっていることを確認した
- [ ] CodeBuild IAMロールが本番データ改変や他環境アクセス権限を持たない最小権限であることを確認した
