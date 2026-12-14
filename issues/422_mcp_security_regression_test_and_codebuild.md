# 目的
設計書第7.3節で定義された「FastMCP認証・認可・REST遮断の自動回帰テスト」を実装し、DevおよびStgのCodeBuild（VPC統合）パイプラインへ組み込んで、すべてのMCPセキュリティ境界要件がコード変更で退行しないことを自動検証できるようにする。
（親issue: #400 / 前提: #421 / 目安工数: 1〜1.5日）

## 背景
#420・#421 でBackendに公開MCPエンドポイントが追加されるため、ALBルール変更やFastAPIミドルウェア改修による「REST APIの誤露出」「未認証通過」「別環境JWTの誤受理」「権限越境」を毎回のデプロイで機械的に全件検証する回帰テストが必須となる。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] FastMCPのOAuth 2.1認証フロー・異常JWT拒否（署名改ざん・期限切れ・別環境JWT）・RBAC/ABAC権限境界が自動テストで網羅的に検証されること
- [ ] `https://idb-backend-mcp.{env}.*` 経由で `/api/*`・`/docs`・`/openapi.yaml`・`/openapi.json`・`/health` へ外部アクセスした際の404/403遮断が毎回自動検証されること
- [ ] DevスモークおよびStg E2EのCodeBuild実行で自動判定され、失敗時はデプロイ／Prod昇格がブロックされること

# 対応内容
1. MCP認証・認可・REST遮断回帰テストスイート（`tests/security_mcp/`、`pytest` + `httpx`）を実装する（設計書第7.3節の必須4項目＋閉域REST確認を網羅）：
   - **検証1（未認証ディスカバリ）**: トークンなしで `/mcp` へアクセスし、`401` ＋ `WWW-Authenticate`（`resource_metadata` 含む）が返ること、および `/.well-known/oauth-protected-resource` が正常応答すること
   - **検証2（不正JWT拒否）**: 署名改ざん・期限切れ・別環境（Dev Cognito User Pool）発行JWT・スコープ不足JWTで `/mcp` へアクセスし、すべて `401` で拒否されること
   - **検証3（認可・RBAC/ABAC境界）**: 一般ユーザーJWTで管理者専用ツールや他グループ限定成果物を呼び出し確実に拒否されること
   - **検証4（外部からのREST/管理パス遮断・サービスキー拒否）**: `https://idb-backend-mcp.{env}.*/api/...`・`/docs`・`/openapi.yaml`・`/openapi.json`・`/health` へ外部（NAT固定EIP→ALB）経由でアクセスし `404`（または `403`）で遮断されること、およびDify専用サービスキーで外部ホスト `idb-backend-mcp.*` 経由（`/mcp`）にアクセスし `401` で拒否されること
   - **検証5（閉域REST/内部MCP正常系）**: CodeBuildからVPC内閉域URL（`idb-backend-api.internal:8080`）経由でBackend REST API・内部MCPが正常応答すること
2. Dev用 `buildspec-dev-smoke.yml`（#405）およびStg用 `buildspec-stg-e2e.yml`（#408）へ本テストスイートとJUnit XML出力を組み込む。
3. Stg CodeBuildで先行実行し、全件PASSおよび意図的ルール変更時のブロック動作を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] 設計書第7.3節のMCP回帰テスト4項目および閉域REST確認のすべてが自動テストコードとして実装されている
- [ ] Dev環境のCognito User Poolで発行した実トークンがStgの `/mcp` で確実に `401` 拒否されることをテストで確認した
- [ ] `https://idb-backend-mcp.stg.*` 経由の `/api/*`, `/docs`, `/openapi.yaml`, `/openapi.json`, `/health` がすべて `404` / `403` 遮断されることをテスト結果で確認した
- [ ] Dev/Stg CodeBuildの自動実行でJUnit XMLレポートが出力され、1件でも失敗するとワークフローが失敗停止することを確認した
