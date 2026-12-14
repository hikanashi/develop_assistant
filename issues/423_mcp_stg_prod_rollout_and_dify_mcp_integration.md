# 目的
MCP公開設定（#420〜#422）をStgおよびProd環境へCI/CDパイプライン経由でロールアウトし、開発者IDE/AgentおよびDifyからのMCPツール連携確認と本番MCPセキュリティ監査を完了させて、Backend MCPの本番運用を開始する。
（親issue: #400 / 前提: #422 / 目安工数: 1〜1.5日）

## 背景
DevおよびStg CodeBuildでのMCP認証・認可・REST 404遮断回帰テストが整備された状態で、`release`→`main`（手動承認）の標準昇格フローによりStg・ProdへMCP公開を展開し、実際の開発者IDE（VS Code / Copilot / Claude Code等）およびDifyワークフローからの閉域MCP連携まで一気通貫で確認する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] `idb-backend-mcp.stg.*` および `idb-backend-mcp.prod.example.com` がCI/CD経由で安全にデプロイされ、Stg CodeBuild回帰テストが全件PASSしていること
- [ ] 開発者IDE/Agentから `https://idb-backend-mcp.prod.example.com/mcp` へOAuth 2.1接続し、Dify側からもVPC内閉域（Service Connect）でBackend MCPツールを呼び出せること
- [ ] 本番環境での最終MCPセキュリティ監査（非許可IP遮断・`/api/*` 404遮断・別環境JWT拒否・RBAC拒否）が全項目PASSしていること

# 対応内容
1. `envs/stg` および `envs/prod` の `terraform.tfvars` で `enable_mcp = true` を有効化し、`develop`→`release` マージによりStgへ自動デプロイ＋CodeBuild MCP回帰テスト（#422）を実行する。
2. Dify（Stg/Prod）のMCP連携設定にVPC内閉域のBackend内部MCPエンドポイント（`http://idb-backend-api.internal:8080/mcp`・Dify専用サービスキー認証）が正しく登録され、DifyワークフローからBackend MCPツールが正常実行できること（およびBackendからDifyへ接続できないこと）を確認する。
3. `release`→`main`（手動承認ゲート）によりProdへ昇格デプロイし、以下を実施する：
   - 開発者IDE/Agentから `https://idb-backend-mcp.prod.example.com/mcp`（ポート `8080` `/mcp`）へOAuth 2.1ログインし、Skills・DB・S3署名URL MCPツールの動作および監査ログ出力を確認
   - 本番MCPセキュリティ監査（外部IPからのアクセス遮断、`https://idb-backend-mcp.prod.example.com/api/*`・`/docs`・`/openapi.yaml`・`/health` の404遮断、Dev/Stg発行JWTの401拒否、一般ユーザーでの管理者ツール拒否）を実施（テストデータはクリーンアップ）
4. 開発者向けの「IDE/Agentからの社内MCP接続手順書」をリポジトリに整備する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Stg自動デプロイ＋CodeBuild MCP回帰テストが全件PASSし、同一 `@sha256` ダイジェストでProdへ昇格デプロイ完了した
- [ ] 開発者IDE/Agentから `https://idb-backend-mcp.prod.example.com/mcp` へのOAuth 2.1接続、およびDify→Backend MCP閉域連携が正常動作することを確認した
- [ ] 本番MCPセキュリティ監査の全項目がPASSし、Dev / Stg / Prodの `terraform plan` が差分ゼロであることを確認した
- [ ] 開発者向けMCP接続手順書がリポジトリに整備されている
