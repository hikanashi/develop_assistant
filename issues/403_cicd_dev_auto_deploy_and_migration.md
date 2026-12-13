# 目的
`develop` ブランチへのマージをトリガーとして、Dev環境へTerraform適用・ECSタスク定義更新（`@sha256`固定）・One-offタスクによるDBマイグレーション・閉域Difyマニュアル自動ナレッジ登録までを一気通貫で行うGitHub Actionsパイプラインを構築し、動作を確認する。
（親issue: #400 / 前提: #401, #402 / 目安工数: 1〜1.5日）

## 背景
実行順ステップ4（Dev環境の自動デプロイ・パイプライン化）の中核タスクである。Devデプロイ用IAMロールはDevアカウントのみへ権限を厳格に限定し、Prod/StgアカウントへAPIアクセス自体ができない「4重ガード」をCI/CDレベルで実現する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] `develop` ブランチへマージするだけで、手作業なしにDev環境のインフラ差分適用・DBマイグレーション・FE/BE更新が完了すること
- [ ] デプロイ時のECSタスク定義にはCIでビルドされた `@sha256` ダイジェストが自動適用され、デプロイ完了（サービス安定化）まで待機・成否判定されること
- [ ] 異常なイメージをデプロイした場合にECS Deployment Circuit Breakerにより自動で直前リビジョンへ切り戻されること

# 対応内容
1. DevアカウントのGitHub Actions OIDCデプロイ用IAMロール（信頼ポリシーを `ref:refs/heads/develop` に限定）に、`envs/dev` のTerraform Apply・ECS RunTask/UpdateServiceに必要な最小権限をTerraformで設定する。
2. Dev自動デプロイワークフロー（`.github/workflows/deploy-dev.yml`）を作成する：
   - トリガー：`develop` ブランチへのPush（PRマージ）
   - Step 1: #402 のビルド＆Pushジョブを実行し、新Frontend/Backendの `@sha256` ダイジェストを取得
   - Step 2: `envs/dev` に対して `terraform plan` → `terraform apply -auto-approve`（新 `@sha256` ダイジェストを引数注入）を実行
   - Step 3: 新Backendタスク定義を用いてECS One-offタスク（`aws ecs run-task`）でAlembic DBマイグレーションを実行し、終了コード `0` を検証（失敗時はデプロイ中断・SNS通知）
   - Step 4: ECSサービス（Frontend/Backend）のローリングアップデート安定化待機（`aws ecs wait services-stable`）
   - Step 5: （**1月以降 `#413` で組み込み**）マニュアル更新がある場合の自動ナレッジ登録（VPC内CodeBuildまたはECS One-offタスクから閉域の `dify-api` Dataset APIを実行・外部非公開）
   - Step 6: デプロイ結果（使用した `@sha256` ダイジェスト含む）をGitHub Actionsサマリーおよび通知先へ出力
3. 正常デプロイ（軽微なアプリ変更＋ダミーマイグレーション）および異常デプロイ（意図的ヘルスチェック失敗）を実行し、正常反映とCircuit Breaker自動ロールバックの両方を検証する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `develop` マージをトリガーに、ビルド→共有ECR Push→Dev Terraform Apply→One-off DBマイグレーション→ECS更新→閉域マニュアル自動ナレッジ登録が全自動で完了することを確認した
- [ ] デプロイ後のDev ECSタスク定義がCIでビルドした `@sha256` ダイジェストを指していることを確認した
- [ ] 意図的に起動失敗するコンテナをDevへデプロイした際、Circuit Breakerにより旧リビジョンへ自動ロールバックされ、ワークフローが失敗ステータスで終了することを確認した
- [ ] Dev用OIDCロールが `develop` 以外のブランチからAssumeRoleできないこと、およびStg/Prodアカウントへの権限がないことを確認した
