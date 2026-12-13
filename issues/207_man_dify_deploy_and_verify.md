# 目的
man環境（12月末までのDev相当・手動学習用）のECS on FargateクラスターにDify 1.21.0（全7コンテナ）および OAuth 2.1認証プロキシ（`dify-auth-proxy`）を手作業でデプロイし、RDS（Dify系インスタンス `dify_core`/`dify_vector` 直接TLS接続）・ElastiCache・S3・別部署管理の共通LiteLLM・Dify → Backend（内部ポート `8080` API/内部MCP）との結合動作、および `dify-api.` / `dify-mcp.` のOAuth 2.1（Cognito）認証を確認する。
（親issue: #200 / 前提: #303, #305, #306, #307, #308, #311 / 目安工数: 1.5〜2日）

## 背景
設計書（[02_backend_and_dify_integration.md](../design/system_configration/architecture_references/02_backend_and_dify_integration.md)・[06_multicontainer_operations.md](../design/system_configration/architecture_references/06_multicontainer_operations.md)）では、Dify 1.21.0を役割ごとにECSサービス分割し、前段に `dify-auth-proxy`（REST API `/v1/*`・MCP `/mcp*` のOAuth 2.1 Cognito認証）を配置する構成としている。また、DifyとBackendは **Dify → Backend（`backend-api.internal:8080`）の一方向連携**（Backend → Dify は禁止）とする。Dev手動構築フェーズで実機検証し、Terraform化に必要な環境変数・CORS設定・リソースサイズを確定させる。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 開発組織IPのブラウザから `https://dify.dev.*` へCognito認証後にログインし、Dify管理画面・チャットフローを利用できること（`dify-api.dev.*` とのCORS/Cookie連携含む）
- [ ] REST APIクライアント（`https://dify-api.dev.*/v1/*`）およびMCPクライアント（`https://dify-mcp.dev.*/mcp*`）が `dify-auth-proxy` 経由でOAuth 2.1（Cognito）認証後にDifyを呼び出せること
- [ ] Difyから別部署管理の共通LiteLLM（man用Virtual Key）経由でLLM・Embeddingを呼び出し、かつ `dify-ssrf-proxy` 経由でBackend（`backend-api.internal:8080`）のAPI/内部MCPを呼び出せること
- [ ] Difyのナレッジベース（`dify_vector` + S3 + `dify-worker`）および `dify-sandbox` を含むワークフローが正常に動作すること

# 対応内容
1. Dify用の最小権限IAMタスクロール（Dify用S3バケット・Secrets Manager・KMSアクセス）およびSecurity Group（ALB→`dify-web`/`dify-api`/`dify-auth-proxy`、`dify-auth-proxy`→`dify-api`、Dify内部サービス間通信、Dify→RDS/ElastiCache/共通LiteLLM、`dify-ssrf-proxy`→Backend `8080`）を作成する（**`dify-api` / `dify-web` SGの許可元にBackend SGを含めない**）。
2. Dify 1.21.0 の全7コンポーネントおよび `dify-auth-proxy` について、共有ECRの `@sha256` ダイジェストを指定したタスク定義およびECSサービス（Service Connect登録）を手動構築する：
   - `dify-auth-proxy`（ALB `dify-api.dev.*` `/v1/*`・`dify-mcp.dev.*` `/mcp*` ターゲット、Cognito OAuth 2.1検証＋Dify APIキー/`server_code` 隠蔽変換）
   - `dify-web`（ALB `dify.man.*` ターゲット、`CONSOLE_WEB_URL`/`APP_WEB_URL` 設定）
   - `dify-api`（DBマイグレーション実行確認含む、`CONSOLE_API_URL`/`APP_API_URL`/`FILES_URL` を `https://dify-api.dev.*` に設定しCORSは `https://dify.dev.*` のみ許可）
   - `dify-worker`（`MODE=worker`、非同期ワークフロー・ナレッジインデックス処理）
   - `dify-worker-beat`（**タスク数 `1` 固定**、定期ジョブスケジューラ）
   - `dify-plugin-daemon`（S3またはEFS永続化設定）
   - `dify-sandbox`（コード実行サンドボックス）
   - `dify-ssrf-proxy`（SSRF防御プロキシ、Squid ACLで `backend-api.internal:8080` のみ内部宛先許可）
3. `dify-api` 起動時に `dify_core`・`dify_vector`（`pgvector`）へのDBマイグレーションが正常完了することを確認する。
4. Dify管理画面（`https://dify.dev.*`）にて、OpenAI-API互換プロバイダとして別部署管理の共通LiteLLM（管理部署指定エンドポイント＋man用Virtual Key）を設定し、チャット／ワークフロー実行を確認する。
5. Difyナレッジベースへのドキュメント登録（S3保存→`dify-worker`によるEmbedding→`dify_vector`ハイブリッド検索）、`dify-api`（`dify-ssrf-proxy` 経由）→ Backend（`backend-api.internal:8080`）のAPI/内部MCP連携、コード実行ノード（`dify-sandbox`）、および `dify-auth-proxy` 経由のREST API/MCP OAuth 2.1呼び出しを確認する。
6. 各コンテナの推奨CPU/メモリ・環境変数（CORS/Cookie含む）・依存起動順序をIaC化用パラメータとして記録する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Dify 1.21.0 の全7ECSサービスおよび `dify-auth-proxy` が安定稼働（`dify-worker-beat` はタスク数1固定）していることをコンソール/CLIで確認した
- [ ] ブラウザから `https://dify.dev.*` へCognito認証後にアクセスし、共通LiteLLM経由のLLM応答が返ることを確認した
- [ ] REST API（`dify-api.dev.*/v1/*`）およびMCP（`dify-mcp.dev.*/mcp*`）がOAuth 2.1（Cognito）で認証・実行でき、未認証時は `401`＋`WWW-Authenticate` が返ることを確認した
- [ ] Difyナレッジベースへのファイル登録・ベクトル検索、`dify-sandbox`、および Dify → Backend（`8080`）のAPI/内部MCP連携が正常完了し、Backendから `dify-api` へ接続できないことを確認した
- [ ] 全サービスのCPU/メモリ・環境変数・シークレット定義がTerraform化用に記録されている
