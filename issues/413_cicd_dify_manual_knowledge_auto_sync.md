# 目的
Dev / Stg / Prod の各環境デプロイパイプライン（GitHub Actions）において、マニュアル更新時に **VPC内閉域から `dify-api`（Dataset API）を呼び出して自動でナレッジ登録する仕組み** を構築・組み込み、1月以降のCI/CD運用へ統合する。
（親issue: #400 / 関連: #211, #212, #213, #221 / 対象時期: **1月以降（マイルストーン2：Phase 4〜6）** / 前提: #403, #406, #409 / 目安工数: 1〜1.5日）

## 背景
12月末営業日までの本番稼働開始（Phase 0〜3）を最優先とするため、マニュアル（`#221`）の自動ナレッジ登録は **1月以降（マイルストーン2）** の対応とする。設計書（[05_cicd_and_testing.md](../design/system_configration/architecture_references/05_cicd_and_testing.md)）に基づき、DifyのDataset APIを外部公開せず、Dev・StgではVPC内CodeBuild（またはECS One-offタスク）、ProdではECS One-offタスク（`RunTask`）から閉域で `dify-api` へ登録する構成とする。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dev / Stg / Prod いずれの環境でも、マニュアルファイルの変更を含むデプロイ時にDifyナレッジベースへ自動同期・登録されること
- [ ] Dify Dataset API用の外部公開口を増やさず、VPC内閉域経路とSecrets Manager管理のDataset APIキーで安全に実行されること
- [ ] マニュアルに変更がないデプロイでは自動スキップでき、登録失敗時はパイプラインで検知・通知されること

# 対応内容
1. マニュアル自動ナレッジ同期スクリプト（例: `scripts/sync_dify_knowledge.py`）を作成する：
   - リポジトリ内のマニュアル（Markdown・図表参照）の変更差分を検出し、変更がない場合はスキップ
   - Secrets Managerから環境別のDify Dataset APIキーおよび対象Dataset IDを取得し、閉域の `dify-api` に対して冪等にドキュメント作成・更新・不要ファイル削除を実行
   - 登録完了・インデックス化ステータスをポーリング確認し、失敗時は非0終了コードを返却
2. 各環境の実行基盤をTerraform・CI/CDへ組み込む：
   - **Dev（`#403` `deploy-dev.yml`）**: デプロイ後にDev VPC内CodeBuild（またはECS One-offタスク）で同期ジョブを実行
   - **Stg（`#406` `deploy-stg.yml`）**: デプロイ後にStg VPC内CodeBuild（またはECS One-offタスク）で同期ジョブを実行
   - **Prod（`#409` `deploy-prod.yml`）**: Prodにはテスト用CodeBuildを置かない方針を維持し、ECS One-offタスク（`aws ecs run-task`）で閉域同期を実行
3. Dev → Stg → Prod の順でテストマニュアルの追加・更新・削除を行い、Difyナレッジベースへの反映およびAIチャットからのハイブリッド検索応答を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Dev / Stg / Prod の各自動デプロイパイプラインで、マニュアル変更時のみ閉域経由でDifyナレッジベースへ自動登録・更新されることを確認した
- [ ] マニュアル変更なしのデプロイ時は同期ステップが安全にスキップされることを確認した
- [ ] Dataset APIキーが環境別Secrets Managerで管理され、ALB経由の外部公開口を開けずに動作していることを確認した
- [ ] 登録したマニュアル内容に対して、Dify AIチャットがハイブリッド検索で回答できることを確認した
