# 目的
Backend（FastAPI + FastMCP統合コンテナ）に、ポート分離（内部ポート `8080`：REST API＋Dify向け内部MCP / 公開ポート `8081`：外部MCPクライアント向け）、第1層OAuth 2.1認証（`AWSCognitoProvider`）、第2層認可ミドルウェア（`CognitoAuthzMiddleware`）、公開ポート `8081` の経路ガード、およびSkills/DB/S3署名URL MCP Toolsを実装し、単体テストおよびDev環境での実機OAuth 2.1接続を確認する。
（親issue: #400 / 前提: #420 / 目安工数: 1〜1.5日）

## 背景
#420 のALB境界防御と組み合わせる多層防御のアプリケーション実装である。設計書（第6.1節）に従い、FastMCP側でRFC 9728準拠のOAuth 2.1ディスカバリ・JWT検証、Fail-Closed認可ミドルウェア、および万が一ALB設定ミスがあっても `Host: backend-mcp.*` からの `/api/*` 等を遮断する `Host` 経路ガードを実装する（※複数タスクでのElastiCache `client_storage` 共有は `#414` と連携）。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] IDE/Agent等のMCPクライアントが `/.well-known/oauth-protected-resource` を起点にCognito OAuth 2.1ログインし、MCPツールを実行できること
- [ ] 認証済みトークン未取得や権限外グループの場合、Fail-Closedで拒否され、構造化JSON監査ログ（`sub`/`groups`/ツール名）が出力されること
- [ ] `Host: backend-mcp.*` での `/api/*`・`/docs`・`/openapi.yaml`・`/health` リクエストがアプリ層でも確実に404遮断されること

# 対応内容
1. FastMCP第1層認証（`AWSCognitoProvider` / OAuth Proxy）を実装する：
   - `/.well-known/oauth-protected-resource` の自動公開、未認証時の `401`＋`WWW-Authenticate` 返却
   - 毎リクエストのJWT検証（Cognito JWKS署名、`exp`、`iss`、`aud`/必須スコープ）
   - `#414` 未実施の段階ではインメモリ（1タスク固定）、`#414` 実施後はElastiCache `client_storage` へ切替可能な環境変数構成
2. 第2層認可ミドルウェア `CognitoAuthzMiddleware` を実装する：
   - `on_call_tool` / `on_list_tools` でのFail-Closed拒否、RBAC/ABAC判定、`idb_app_core`（`#416`後は `idb_app_search` も）への権限フィルタ注入、構造化監査ログ出力
3. ポート分離（内部 `8080` / 公開 `8081`）およびアプリ層経路ガードミドルウェアを実装し、公開ポート `8081`（`Host: backend-mcp.*`）では許可パス（`/mcp*`・OAuth 2.1パス）以外を `404` で拒否するとともに、内部ポート `8080` 用のDify専用サービスキーを公開ポート `8081` で受け付けないようにする。
4. Git管理されたSkills配信（MCP Resources / Prompts）、`idb_app_core`/S3署名URL参照ToolsをFastMCPへ登録する（#309の共通サービス層を再利用。※**BackendからDifyへはアクセスしない**ためDify連携Toolsは実装しない）。
5. 単体テスト（JWT検証・認可境界・`Host`ガード404）を実装し、Dev環境へデプロイして実機OAuth 2.1ログインおよびMCPツール実行を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `pytest` で未認証401＋`WWW-Authenticate`、不正JWT拒否、認可境界Fail-Closed、`Host: backend-mcp.*` での `/api/*`・`/docs` 404遮断がすべてPASSする
- [ ] Dev環境の `https://backend-mcp.dev.*/mcp`（公開ポート `8081`）に対してOAuth 2.1フローでログインし、Skills/DB/S3署名URL MCPツールが実行できることを確認した
- [ ] ツール実行時に構造化監査ログ（`sub`, `groups`, `tool_name`）がCloudWatch Logsへ出力されることを確認した
