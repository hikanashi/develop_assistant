# 目的
Backend MCP（`idb-backend-mcp.`）公開に向けたAWS境界インフラ（社内Cognito Resource Server・MCPアプリクライアント、ALB Backendターゲットグループ・`idb-backend-mcp.` Priority 10/20/25/30ルール、ALB SG→Backend SG許可、Route 53 `idb-backend-mcp.` Alias）をTerraformモジュールへ追加し、Dev環境で経路制御と `/api/*` 404遮断を確認する。
（親issue: #400 / 前提: #300完了 / 目安工数: 1〜1.5日）

## 背景
今年度（#300）はBackendをVPC閉域100%で稼働させたが、1月以降のMCP公開にあたり、設計書第2.2節・第6.1節のALBルーティング構成を導入する必要がある。MCPクライアントはCookieベースのALB Cognito認証（302 Redirect）を処理できないため、`idb-backend-mcp.` のみALB認証をオフにし、Priority 10（OAuth 2.1パス）・Priority 20（Bearer付き `/mcp*`）・Priority 25（Bearerなし `/mcp*`）・Priority 30（その他 `/*` をFixed Response `404`）で同一コンテナ内のREST APIをALB層で完全遮断する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] `https://idb-backend-mcp.{env}.example.com` のOAuth 2.1ハンドシェイクパスおよび `/mcp*` のみがBackend TGへ転送されること
- [ ] `https://idb-backend-mcp.{env}.example.com/api/*`・`/docs`・`/openapi.yaml`・`/openapi.json`・`/health` へ外部アクセスした際、ALBで確実に404固定レスポンス遮断されること
- [ ] Cognito Resource Server Identifierが `https://idb-backend-mcp.{env}.example.com/mcp` と完全一致し、コールバックURLが登録されていること

# 対応内容
1. Terraform `modules/cognito_internal`（#317）を拡張し、`enable_mcp = true` 時に以下を追加する：
   - Cognito Resource Server（Identifier: `https://idb-backend-mcp.{env_domain}/mcp`、必要スコープ定義）
   - MCP用アプリクライアント（許可コールバックURL: `https://idb-backend-mcp.{env_domain}/auth/callback`）＋クライアントシークレットのSecrets Manager格納
2. Terraform `modules/edge_alb_waf`（#317）および `modules/ecs_app`（#319）を拡張する：
   - Backend用ALBターゲットグループ（ポート `8080`・ヘルスチェック設定含む）および `ecs_app` Backendサービスへのターゲット登録
   - Backend SGへ社内ALB SGからのポート `8080` 受信許可を追加（`/api/*` はALB Priority 30およびFastAPI側 `Host` 経路ガードで遮断）
   - 社内ALB HTTPSリスナーへ `idb-backend-mcp.{env_domain}` ルールを追加（ALB Cognito認証OFF）：
     - Priority 10：`/.well-known/*`, `/authorize`, `/auth/callback`, `/token`, `/register`, `/consent` → Backend TG
     - Priority 20：`/mcp*` ＋ `Authorization: Bearer *` → Backend TG
     - Priority 25：`/mcp*`（Bearerなし）→ Backend TG
     - Priority 30：`/*`（その他全パス）→ Fixed Response `404`
   - Route 53へ `idb-backend-mcp.{env_domain}` Aliasレコードを追加
3. `envs/dev` へ `enable_mcp = true` を適用して `terraform apply` を実行し、`idb-backend-mcp.dev.*` 経由で `/api/health`・`/docs`・`/health` がALBで `404` 遮断されること、および既存 `idb-app.`/`dify.` に影響がないことを確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `envs/dev` の `terraform apply` が完了し、`terraform plan` が差分ゼロであることを確認した
- [ ] Cognito Resource Server Identifierが `https://idb-backend-mcp.dev.example.com/mcp`、コールバックURLが `/auth/callback` で設定されていることを確認した
- [ ] 開発組織IPから `https://idb-backend-mcp.dev.*/api/*`・`/docs`・`/openapi.yaml`・`/health` へアクセスし、ALBのFixed Response `404` が返ることを確認した
- [ ] 既存の `idb-app.dev.*` および `dify.dev.*` のCognito認証および閉域REST連携に影響がないことを確認した
