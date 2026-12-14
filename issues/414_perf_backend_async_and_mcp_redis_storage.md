# 目的
Backend（FastAPI + FastMCP統合コンテナ）のDB/HTTP処理を全面非同期化（`async/await`・Psycopg 3非同期・`httpx.AsyncClient`）するとともに、FastMCP OAuth Proxyの `client_storage` をElastiCache（Valkey/Redis）へ移行し、Dev / Stg / ProdでBackend 2タスク以上の水平スケール稼働を実現・確認する。
（親issue: #400 / 前提: #300完了 / 目安工数: 1〜1.5日）

## 背景
今年度は12月末本番稼働を優先し、Backendを同期SQLAlchemy＋1タスク固定（インメモリOAuth Proxy状態管理）としていた。今後ユーザー数増加・長時間MCP/SSEやDifyからの重いツール呼び出しに伴うワーカー枯渇を防ぎ、Backendの複数タスク冗長化（Auto Scaling前提）を実現するため、設計書（[02_backend_and_dify_integration.md](../design/system_configration/architecture_references/02_backend_and_dify_integration.md)）の本来の非同期・状態共有構成へ移行する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 長時間のMCP/SSEや外部API待機が発生してもBackendのREST API応答がブロックされないこと
- [ ] Backendを2タスク以上へ増やしても、OAuth 2.1ハンドシェイクやPKCE状態がElastiCache経由で欠損なく継続すること
- [ ] 既存の単体テスト・CodeBuild E2E/MCP回帰テストがすべてPASSした状態でProdまで昇格適用できること

# 対応内容
1. BackendのDBアクセス層（SQLAlchemy `AsyncEngine` + `AsyncSession` + Psycopg 3非同期ドライバ）および外部HTTP呼び出し（Cognito JWKS取得・Langfuse送信等の `httpx.AsyncClient` ※BackendからDifyへの呼び出しは禁止）を全面 `async/await` のノンブロッキング実装へ移行する。
2. FastMCP OAuth Proxyの `client_storage` にElastiCache（Valkey/Redis、TLS＋AUTH対応）を指定し、インメモリ状態への依存を排除する。
3. Terraform（`modules/elasticache`, `modules/ecs_app`）を更新し、ElastiCache SGへBackend SGからの6379ポート許可とBackendタスク定義へのRedis接続設定（`REDIS_URL` / AUTHシークレット）を追加する。
4. 複数プロセス同時起動でのOAuth状態共有テストおよび高並列非同期リクエストテスト（`pytest`）を追加する。
5. Dev→Stg→Prodへ展開し、Backendを `desired_count = 2` に引き上げた状態で `idb-backend-mcp.` OAuth 2.1認証および長時間SSE＋REST同時呼び出しの動作を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Backendの主要DB操作・HTTP呼び出しが `async/await` で動作し、既存＋新規追加の `pytest` が全件PASSする
- [ ] ローカルおよびStg環境でBackend 2タスク稼働時にMCP OAuth 2.1認証フローを複数回実行し、タスク跨ぎでも認証エラーが発生しないことを確認した
- [ ] 長時間SSE接続を維持したまま別のREST APIリクエストを並列実行し、応答遅延が発生しないことを確認した
- [ ] Dev / Stg / Prod の `terraform plan` が差分ゼロであることを確認した
