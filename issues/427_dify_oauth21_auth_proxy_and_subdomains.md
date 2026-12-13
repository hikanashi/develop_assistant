# 目的
Difyのサブドメインを3分割（`dify.`・`dify-api.`・`dify-mcp.`）するとともに、Dify前段に **OAuth 2.1認証プロキシ（`dify-auth-proxy`：ECS on Fargate）** を構築し、クライアントからのDify REST API（`/v1/*`）およびDify MCP（`/mcp*`）アクセスをCognito OAuth 2.1で保護してDev / Stg / Prodへ展開する。
（親issue: #400 / 前提: #300完了, #426 / 目安工数: 2〜2.5日）

## 背景
12月末時点では工数を10人日以下に収めるため、Difyは単一ホスト `dify.`（ALBパス振り分け＋ALB Cognito認証）のみ公開した。1月以降にREST API・MCPクライアントからのDify利用を開始するため、設計書（[02_backend_and_dify_integration.md](../design/system_configration/architecture_references/02_backend_and_dify_integration.md)）に従い `dify-auth-proxy` と3サブドメイン構成を導入し、Dify APIキーおよび `server_code` をクライアントから完全に隠蔽する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] `dify-api.{env}.example.com`（`/v1/*`）および `dify-mcp.{env}.example.com`（`/mcp*`）が `dify-auth-proxy` 経由のOAuth 2.1（Cognito Bearer JWT）で認証・認可されること
- [ ] Dify APIキーおよび `server_code` がProxy内に隠蔽され、クライアントへ配布せずに利用できること
- [ ] `dify.` と `dify-api.`（Console API `/console/api/*` 等）のCORS・Cookie連携が正常動作すること

# 対応内容
1. `dify-auth-proxy` コンテナを実装・ビルドし、共有ECR（`dify-auth-proxy` リポジトリ・`@sha256` 固定）へ格納する（RFC 9728ディスカバリ、Cognito JWKS/JWT検証、ElastiCache状態共有、Dify APIキー/`server_code` 差し替え・`sub` 強制設定・非同期SSE中継）。
2. Terraform（`modules/cognito_internal`, `modules/edge_alb_waf`, `modules/ecs_dify`）を拡張する：
   - Cognito Resource Server（`https://dify-api.{env}.example.com/v1`, `https://dify-mcp.{env}.example.com/mcp`）およびアプリクライアント追加
   - ALBリスナールール（Priority 100〜140）および Route 53 Alias（`dify-api.`, `dify-mcp.`）追加
   - `dify-auth-proxy` ECSサービス（Prod Multi-AZ 2タスク以上）・SG（`dify-api` SG許可元に `dify-auth-proxy` 追加、Backend SGは含めない）・Dify環境変数（CORS/Cookie）設定
3. Dev → Stg → Prod の順で展開し、OAuth 2.1認証（未認証401＋`WWW-Authenticate`、不正JWT拒否、正規JWT成功）、Console API CORS制限、およびCodeBuild回帰テストへの組み込みを完了する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Dev / Stg / Prod で `dify-api.`（`/v1/*`）および `dify-mcp.`（`/mcp*`）のOAuth 2.1認証とDify APIキー/`server_code` 隠蔽が動作することを確認した
- [ ] `dify.` からのブラウザログイン・ファイル表示（`dify-api.` とのCORS連携）および許可パス以外の `404` 遮断を確認した
- [ ] Stg CodeBuildの回帰テストにDify REST API / MCP OAuth 2.1検証が組み込まれ全件PASSしている
