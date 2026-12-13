# 目的
`release` ブランチ保護およびStg環境向けの自動デプロイパイプラインを構築し、Dev検証済みイメージ（`@sha256`固定）によるStgへのTerraform適用・One-off DBマイグレーション・Difyナレッジ自動同期・失敗時自動ロールバックまでを自動化・検証する。
（親issue: #400 / 前提: #322, #403, #405 / 目安工数: 1〜1.5日）

## 背景
実行順ステップ5（Stg環境の自動デプロイ・パイプライン化）のデプロイ基盤タスクである。設計書（[05_cicd_and_testing.md](../design/system_configration/architecture_references/05_cicd_and_testing.md)）および既存メモ（`issues/212_build_deployment_pipeline_for_stage.md`）の要件を踏まえ、`release` ブランチへの直接Pushを禁止し、PR作成時に単体・軽量結合テストと結果コミット（`contents: write`・エラー時のみ画像保存）を実行した上で、PRマージをトリガーとしてStgへ自動デプロイ・閉域ナレッジ自動登録・失敗時自動ロールバックを行う。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] `release` ブランチへの直接Pushが禁止され、PRレビューとCIテスト通過なしではマージできないこと
- [ ] `release` マージ時に、Devでビルド・検証済みの `@sha256` イメージを用いてStgへ自動デプロイ・DBマイグレーションが実行されること
- [ ] デプロイ時にDifyナレッジ同期（該当更新がある場合）や異常時の自動ロールバック（ECS Circuit Breaker）が確実に機能すること

# 対応内容
1. `release` ブランチのブランチ保護ルールを設定する（直接Push禁止、PR必須、レビュー承認必須、PR時CIステータスチェック必須）。
2. `release` PR作成時ワークフロー（`.github/workflows/pr-release-test.yml` 等）を整備し、単体テスト＋モック/軽量結合テスト（Web・Dify・MCP、エラー時のみスクリーンショット保存）を実行して `contents: write` 権限でテスト結果サマリをPRブランチへ自動コミットする。
3. StgアカウントのGitHub Actions OIDCデプロイ用IAMロール（信頼ポリシーを `ref:refs/heads/release` に限定）に、Stg専用の最小権限をTerraformで設定する。
4. Stg自動デプロイワークフロー（`.github/workflows/deploy-stg.yml`）を作成する：
   - トリガー：`release` ブランチへのPush（PRマージ）
   - Step 1: 対象コミットに対応する共有ECRの `@sha256` ダイジェストを解決・検証（必ず `@sha256` 固定とする）
   - Step 2: `envs/stg` に対して `terraform plan`（差分サマリー出力）→ `terraform apply` を実行
   - Step 3: One-offタスクによるAlembic DBマイグレーション実行（所要時間・終了コード `0` を記録、失敗時中断＆通知）
   - Step 4: ECSサービスローリングアップデート（Deployment Circuit Breaker有効）安定化待機
   - Step 5: （**1月以降 `#413` で組み込み**）マニュアル更新がある場合の自動ナレッジ登録（VPC内CodeBuildまたはECS One-offタスクから閉域の `dify-api` Dataset APIを実行・外部非公開）を組み込む
   - Step 6: 検証済みイメージダイジェストのマニフェスト（`stg-verified-digests.json` 等）をGitHub Actionsアーティファクトとして保存（後続のProd昇格入力）
5. `develop` → `release` へのPR作成（テスト結果自動コミット確認）・マージでStg自動デプロイ（正常系・ナレッジ登録・Circuit Breaker自動ロールバック異常系）を検証する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `release` ブランチへの直接PushがGitHub上で拒否され、PR＋レビュー＋CI通過時のみマージできることを確認した
- [ ] `release` マージ時にOIDC（Stgロール）でStgのTerraform Apply・One-off DBマイグレーション・ECS更新が自動完了することを確認した
- [ ] 異常イメージ適用時にECS Deployment Circuit Breakerで自動ロールバックされ、ワークフローが失敗ステータスで停止することを確認した
- [ ] Stgへデプロイされた `@sha256` ダイジェスト一覧が後続のE2EテストおよびProd昇格用アーティファクトとして記録されている
