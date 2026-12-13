# 目的
適宜実行AWS Lambda（全7種）のうち運用系2種「④ Cognitoユーザー/グループ同期Lambda」「⑥ Dev環境自動停止/起動Lambda」を実装し、Terraformモジュール（`modules/ops_lambdas`）およびAlembic権限テーブルとともにDev環境へ構築・動作確認する。
（親issue: #400 / 前提: #300完了 / 目安工数: 1〜1.5日）

## 背景
今年度（#300）では12月末の本番利用開始を優先してカスタムLambdaをゼロ（ECS on Fargate統一）としたため、設計書第5章の適宜実行Lambda全7種（検索同期系4種 `#416`〜`#417` ＋ 運用系3種 `#424`〜`#425`）をすべて来年度に対応することとした。本タスクではまず、CognitoユーザーのDB権限テーブル自動同期と、Dev環境固定費を大幅削減する夜間・休日自動停止/起動を実装しDev環境で実機検証する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Cognitoユーザーの作成・ログイン時に `sub` と `cognito:groups` が `idb_app_core` の権限テーブルへ自動同期されること
- [ ] Dev環境のECSサービスとRDSが夜間・休日に自動停止し、翌営業日朝に自動起動して固定費を大幅に削減できること
- [ ] Dev自動停止/起動Lambdaが環境フラグで厳格に制御され、Stg/Prodへ誤って作成されない構造になっていること

# 対応内容
1. BackendのAlembicマイグレーションに `idb_app_core` のユーザー/グループ権限テーブル（Cognito `sub` / `groups` 同期先）を追加する。
2. 「④ Cognitoユーザー/グループ同期Lambda」を実装する：
   - VPC内配置、RDS（#415導入前なら直接TLS、#415導入後ならRDS Proxy経由）で `idb_app_core` 権限テーブルへ軽量UPSERT（タイムアウト短め・ログイン遅延防止配慮）
   - `modules/cognito_internal` へオプション変数で `Post Confirmation` / `Pre Token Generation` トリガー連携を追加
3. 「⑥ Dev環境自動停止/起動Lambda」を実装する（VPC不要）：
   - EventBridge Scheduler（平日夜停止・平日朝起動のJSTスケジュール）トリガー
   - 停止時：対象ECSサービスの `desiredCount` を `0` へ変更（元タスク数をタグ/SSM Parameter Storeへ退避）し、Dev RDSを停止（`StopDBInstance`）
   - 起動時：Dev RDSを起動（`StartDBInstance`）し、起動完了後にECSサービスの `desiredCount` を復元（`dify-worker-beat` は必ず `1` 固定で復元）
4. Terraformモジュール `modules/ops_lambdas`（`enable_dev_auto_stop_start` 変数デフォルト `false`、Devのみ `true`）を作成して `envs/dev` へ適用し、実機検証（Cognitoログイン同期、自動停止→ECS=0＆RDS Stopped→自動起動→Web/Backend/Dify復帰）を完了する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Cognitoユーザーログイン時に同期Lambdaが起動し、`idb_app_core` に `sub` と `cognito:groups` が正しくUPSERTされることを確認した
- [ ] Dev自動停止/起動Lambdaを手動実行し、ECSタスク0化・RDS停止から再起動による全サービス正常復帰まで一連の動作を確認した
- [ ] `enable_dev_auto_stop_start = false` のStg/Prod `plan` でDev自動停止/起動Lambdaが生成されないことを確認した
- [ ] 両Lambdaの単体テストがPASSし、`envs/dev` の `terraform plan` が差分ゼロである
