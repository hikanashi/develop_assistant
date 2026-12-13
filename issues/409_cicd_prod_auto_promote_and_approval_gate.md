# 目的
`main` ブランチ保護およびGitHub Environments手動承認ゲートを設定し、StgでE2E全件PASS済みの同一 `@sha256` イメージのみを事前RDSスナップショット取得・One-off DBマイグレーション付きでProdへ自動昇格デプロイするパイプラインを構築・検証する。
（親issue: #400 / 前提: #325, #408 / 目安工数: 1〜1.5日）

## 背景
実行順ステップ6のProd自動デプロイ中核タスクである。設計書（[05_cicd_and_testing.md](../design/system_configration/architecture_references/05_cicd_and_testing.md)・[06_multicontainer_operations.md](../design/system_configration/architecture_references/06_multicontainer_operations.md)）および `issues/213_build_deployment_pipeline_for_prod.md` に従い、Prodでは新規ビルドを行わず「StgでE2E全件PASSした同一 `@sha256` ダイジェスト」をそのまま昇格適用し、DBマイグレーション直前に自動でRDS手動スナップショットを取得した上で、Terraform適用・マイグレーション・ECS One-offタスクによるマニュアル自動ナレッジ登録・失敗時自動ロールバック（Circuit Breaker）を実現する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] `main` ブランチへの直接Pushが禁止され、PRレビュー・Stg E2E PASS確認・GitHub Environmentsの手動承認なしではProdデプロイが実行されないこと
- [ ] Prodデプロイは常にStgで検証済みの同一 `@sha256` ダイジェストを使用し、再ビルドによる差異が生じないこと
- [ ] DBマイグレーション実行直前にProd RDSのスナップショットが自動取得され、切り戻し可能な状態が必ず担保されること

# 対応内容
1. `main` ブランチのブランチ保護ルール（直接Push禁止、PR必須、複数名/管理者レビュー承認必須）およびGitHub Environments `production`（Required Reviewersによる手動承認ゲート、デプロイ対象ブランチを `main` に限定）を設定する。
2. ProdアカウントのGitHub Actions OIDCデプロイ用IAMロール（信頼ポリシーを `environment:production` に限定）に、Prodデプロイ・RDSスナップショット作成・One-offタスク実行に必要な最小権限をTerraformで設定する。
3. Prod自動昇格ワークフロー（`.github/workflows/deploy-prod.yml`）を作成する：
   - トリガー：`main` ブランチへのPush（`release`→`main` PRマージ）
   - Step 1（事前ゲート検証）：対象コミットのStg E2EテストPASS記録と検証済み `@sha256` ダイジェストの存在を確認（未PASSなら即失敗）
   - Step 2（Plan＆手動承認）：`envs/prod` の `terraform plan` を実行・出力し、`production` 環境の手動承認ゲートで承認待機
   - Step 3（事前スナップショット）：Prod RDSの手動スナップショット（例: `pre-deploy-{timestamp}-{sha}`）を作成し、`available` 状態になるまで待機
   - Step 4（インフラ＆マイグレーション）：`envs/prod` へ `terraform apply`（同一 `@sha256` 注入）→ One-offタスクでAlembic DBマイグレーション実行（終了コード `0` 検証）
   - Step 5（ローリングアップデート＆ナレッジ登録＆通知）：ECSサービス安定化待機（Deployment Circuit Breakerによる失敗時自動ロールバック有効）→ （**1月以降 `#413` で組み込み**）マニュアル更新時は **ECS One-offタスク（`RunTask`）からVPC内閉域で `dify-api` Dataset APIを実行して自動ナレッジ登録** → デプロイ完了（使用ダイジェスト・スナップショットID含む）をSNS/チャットへ通知
4. `release` → `main` への軽微な本番安全変更（例: バージョンメタデータ等）を用いて、承認待機→承認実行→スナップショット取得→昇格デプロイ完了までを検証する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `main` ブランチへの直接Pushが禁止され、`production` 環境の手動承認なしではProdワークフローのApply以降へ進めないことを確認した
- [ ] Stg E2E未通過コミットまたはStgと異なるダイジェストでのProd昇格が事前チェックで拒否されることを確認した
- [ ] `deploy-prod.yml` 実行時に、マイグレーション前にProd RDS手動スナップショットが自動作成され、Stg検証済み同一 `@sha256` イメージでProd ECSが更新完了することを確認した
- [ ] Prod用OIDCロールが `production` 環境承認外のジョブからAssumeRoleできないことを確認した
