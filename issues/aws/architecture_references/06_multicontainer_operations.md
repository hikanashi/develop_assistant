# Dify・Langfuseマルチコンテナ運用・アップグレード戦略

> 上位ドキュメント: [AWS AI駆動開発システム アーキテクチャ設計書](../aws_ai_dev_architecture_design.md)

本ドキュメントは、DifyおよびLangfuseをAmazon ECS on Fargateでセルフホストする際のマルチコンテナ分割構成、コミット／イメージダイジェスト固定、および影響を確認しながら安全にバージョンアップする手順をまとめた詳細リファレンスです。

---

## 1. マルチコンテナのECSサービス分割構成

DifyとLangfuseは複数コンテナで構成されるため、**「コミット／イメージダイジェストの完全固定」**と**「共有プライベートECR経由の配信」**を原則としてECS on Fargateでセルフホストします。1つの巨大なタスクに詰め込まず、役割ごとにECSサービスを分離し、サービス間通信は **ECS Service Connect** を利用します。

* **Dify（ECS on Fargate）**: `dify-auth-proxy`（Dify REST API / MCP向け OAuth 2.1認証プロキシ、ProdはMulti-AZ 2タスク以上）, `dify-web`, `dify-api`（公式構成のnginxは社内ALBのホスト・パスベースルーティングで代替）, `dify-worker`（`MODE=worker`）, `dify-worker-beat`（タスク数 `1` 固定）, `dify-plugin-daemon`（S3/EFS永続化）, `dify-sandbox` + `dify-ssrf-proxy`
* **Langfuse v3（ECS on Fargate）**: `langfuse-web`, `langfuse-worker`, `langfuse-clickhouse`（EFS/EBS永続化、またはClickHouse Cloud PrivateLink）

---

## 2. 最新コミット・イメージの固定とECRミラーリング手順

1. **コミット＆ダイジェスト固定**: バージョン管理ファイル（`versions.json` 等）で公式リポジトリの **GitコミットSHA・タグ・各コンテナのイメージダイジェスト（`@sha256:...`）** を明示的に固定。
2. **共有プライベートECRへのミラーリング**: CI/CDから公式イメージ（または固定コミットからのカスタムビルド）を不変タグ付きで共有ECRへプッシュし、Amazon Inspectorで脆弱性スキャンを実施。
3. **タスク定義でのダイジェスト指定**: IaCのECSタスク定義で `@sha256:...` を指定し、Dev / Stg / Prodで1ビットも違わない同一コンテナが動作することを保証。

---

## 3. 影響を確認しながら安全にバージョンアップを取り込む5ステップ

1. **差分・破壊的変更の事前調査**: 現行固定コミットとターゲットコミットの差分（`docker-compose.yaml`, `.env.example`, DBマイグレーション, プラグインAPI互換性, CORS/Cookie関連環境変数）を確認。
2. **Dev環境での先行確認（`develop`マージ）**: バージョン更新PRを作成し、ECRミラーリング・脆弱性スキャン後、Dev環境へデプロイして起動・ヘルスチェック・スモークテストを確認。
3. **Stg環境での本番同等テスト（`release`マージ）**:
   * 本番RDSスナップショットをStgへ復元（必要に応じマスキング）。
   * サービス更新前に **ECS One-offタスク（`RunTask`）** でDBマイグレーションを単発実行し、エラー有無と所要時間を確認。
   * **CodeBuild（Playwright E2E・MCP認証テスト）** でWeb・Backend(FastAPI/FastMCP)・Dify・外部提供アプリ・Langfuseの全結合回帰テストを実行（詳細は [テスト自動化・CI/CD設計](./05_cicd_and_testing.md) を参照）。
4. **Prod環境への計画適用（`main`マージ＋手動承認）**:
   * 適用直前にRDS（およびClickHouse用EFS/EBS）の手動スナップショットを取得。
   * メンテナンスウィンドウ内でOne-offマイグレーション → 全関連ECSサービスのローリングアップデート → スモークテストを実施。
5. **ロールバック計画**: アプリ層の不具合のみであればIaCを旧ダイジェストへ戻して即時再デプロイ。DBマイグレーション起因の場合は直前スナップショットから復元して旧バージョンへ切り戻す。
