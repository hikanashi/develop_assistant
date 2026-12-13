# 目的
DevおよびStg環境のプライベートサブネット内に閉域自動テスト基盤（AWS CodeBuild VPC統合）を構築するTerraformモジュールを作成し、Backend閉域APIおよびNAT固定EIP経由のE2Eテスト実行経路を整備・検証する。
（親issue: #300 / 前提: #303, #316, #317, #319 / 目安工数: 0.5〜1日）

## 背景
設計書（第7.3節）では、インターネット上のCIランナーから閉域REST APIやIP制限付きALBへ到達できない制約を解決するため、DevおよびStgのプライベートサブネット内にAWS CodeBuildを配置する（Prodアカウントにはテスト用CodeBuildを一切配置しない）。Phase 4・5で自動テストを組み込む前提として、本タスクでIaCモジュールを完成させる。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dev/Stgのプライベートサブネット内にPlaywright実行可能なCodeBuildプロジェクトがTerraformで構築できること
- [ ] CodeBuildのSGがBackend SG（閉域RESTテスト用）への通信を許可され、外部ALBへはNAT固定EIP経由でアクセスできること
- [ ] ProdアカウントではCodeBuildモジュールが無効化（非配置）される構造になっていること

# 対応内容
1. `modules/codebuild_private_test` を作成する：
   - CodeBuildプロジェクト（VPC Private Subnet配置、`BUILD_GENERAL1_MEDIUM` 以上、共有ECRのPlaywrightカスタムイメージ `@sha256` 指定）
   - CodeBuild専用Security Group（Backend SGへのインバウンド許可と連携、アウトバウンドはVPC内・NAT・VPCEへ許可）
   - 最小権限IAMサービスロール（共有ECR Pull、テスト用Cognitoアカウント等のSecrets Manager読み取り、テストレポートS3バケットへのアップロード、CloudWatch LogsおよびCodeBuild Test Reports書き込み）
   - `buildspec.yml` 実行時の環境変数（対象URL・Backend閉域URL・S3レポートバケット名・Secrets ARN）の定義
2. 簡易疎通確認用のダミー `buildspec`（Backend `/health` 閉域curl、およびNAT固定EIP確認）を用意し、`terraform validate` / `plan` を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `modules/codebuild_private_test` で `terraform fmt -check`, `terraform validate`, セキュリティ静的解析がPASSする
- [ ] CodeBuildがPrivate Subnet配置・共有ECRのPlaywrightイメージ参照・テストレポート用S3出力権限付きで定義されていることを `plan` で確認した
- [ ] `envs/prod` では本モジュールを呼び出さない（Prodにテスト用CodeBuildを配置しない）構成になっていることを確認した
- [ ] CodeBuild IAMロールが本番データ改変や他環境アクセス権限を持たない最小権限であることを確認した
