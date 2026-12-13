# 目的
GitHub Actions上に共通CI基盤を構築し、PRおよび `develop` マージ時にFrontend/Backendの単体テスト・Lint・コンテナビルド・脆弱性スキャン・不変タグ（`@sha256`）での共有ECR Pushを自動実行できるようにする。
（親issue: #400 / 前提: #301, #302, #401 / 目安工数: 1〜1.5日）

## 背景
設計書（第7.1〜7.2節）の誤適用防止「4重ガード」に基づき、GitHub ActionsからOIDC経由で最小権限IAMロールを引き受け、単体テスト・脆弱性スキャンを通過したコンテナイメージのみを不変タグ（コミットSHA）で共有ECRへプッシュし、出力される `@sha256` ダイジェストを後続のDev→Stg→Prod昇格パイプラインで一貫使用する。（Lambdaのビルド・テストは1月以降 `#425` でCIへ統合する）

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] PR作成・更新時にFrontend/BackendのLint・単体テスト・Terraform静的チェックが自動実行され、失敗したコードはマージできないこと
- [ ] `develop` マージ時にFrontend/Backendコンテナが自動ビルドされ、脆弱性スキャン通過後に不変タグで共有ECRへPushされること
- [ ] ビルド結果の正確な `@sha256` ダイジェストがジョブ出力（アーティファクト/メタデータ）として後続デプロイジョブへ安全に引き渡されること

# 対応内容
1. 各アカウント（Shared / Dev / Stg / Prod）に **GitHub Actions 用 OIDC IdP（`token.actions.githubusercontent.com`）** およびリポジトリ・ブランチ条件（`develop`→Dev、`release`→Stg、`main`→Prod、Shared→Push専用）で制限した最小権限のCI/CD用IAMロールを作成し、Sharedアカウントの共有ECRリポジトリポリシーへCI/CDロールからのPush権限を追加する（長期アクセスキー不使用）。
2. PR検証用GitHub Actionsワークフロー（`.github/workflows/ci-pr.yml`）を作成する：
   - Backend：`ruff` Lint、`pytest` 単体テスト、`python -m app.cli build-seed --check`
   - Frontend：`npm run lint`、TypeScript型チェック、単体テスト、`npm run build`
   - Terraform：`terraform fmt -check`, `terraform validate`, セキュリティ静的解析（`tflint`/`trivy config`）
3. コンテナビルド＆共有ECR Push用再利用ワークフロー（`.github/workflows/build-and-push.yml`）を作成する：
   - GitHub OIDCでSharedアカウントのPush専用最小権限IAMロールをAssumeRole（長期アクセスキー不使用）
   - Frontend/BackendのDockerイメージをビルドし、CI内で `trivy image` による脆弱性スキャン（Critical検知時ブロックまたはポリシー判定）を実施
   - コミットSHAの不変タグで共有ECRへPushし、取得した `@sha256:...` ダイジェストをOutputs/Artifactとして出力
4. `develop` ブランチのブランチ保護ルール（PR必須・CIステータスチェック必須）を設定する。
5. テストPRおよび `develop` マージでCI全工程の動作（成功ケース・意図的テスト失敗時のブロック・別ブランチからのAssumeRole拒否）を検証する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] PR上でFE/BE単体テスト・Terraform検証が自動実行され、テスト失敗時はステータスチェックNGでマージがブロックされることを確認した
- [ ] `develop` マージ時にOIDC認証でSharedアカウントの共有ECRへコミットSHAタグ付きイメージがPushされ、`@sha256` ダイジェストが出力されることを確認した
- [ ] `trivy` 脆弱性スキャンがCI内で実行され、結果がGitHub Actionsログ／サマリーで確認できることを確認した
- [ ] リポジトリのSecretsにAWSの長期アクセスキー（`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`）が一切登録されていないことを確認した
