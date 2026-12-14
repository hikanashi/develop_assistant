# 目的
Backend（FastAPI）に対して、Frontend BFFおよび `dify-api` から伝播される権限コンテキストに基づく `idb_app_core` 権限フィルタ、本番`/docs`無効化、S3署名付きURL/POST Policy発行、Difyからの閉域API/内部MCP呼び出し向けサービスキー認証（ポート `8080`）、および構造化JSONロギングを実装し、単体テストで動作を確認する。
（親issue: #300 / 前提: なし［ローカル開発・単体テストで独立着手可能］ / 目安工数: 0.5〜1日）

## 背景
今年度のBackendはVPC閉域100%（ポート `8080`：Frontend BFF SG・`dify-ssrf-proxy` SG・CodeBuild SGからのみ呼び出されるREST API＋Dify向け内部MCP）として構築する。**BackendからDifyへのアクセスは禁止**（Dify → Backend の一方向連携）のため、BackendにDify APIキーやDify接続クライアントは一切持たせない。なお、外部クライアント向けBackend MCP公開（ポート `8080` `/mcp`）は1月以降（`#421`）へ、DB/HTTP全面非同期化は `#414` へ、非同期検索用 `outbox_events` / `idb_app_search` は `#416` へ、Cognito同期Lambdaは `#424` へそれぞれ回す。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Frontend BFF経由で伝播された認証済み `sub` / `cognito:groups` が欠落・不正な場合にBackend REST APIが拒否（Fail-Closed）し、グループに応じた `idb_app_core` 成果物権限フィルタが機能すること
- [ ] Stg/Prod環境では環境変数により `/docs`・`/openapi.yaml`・`/openapi.json` が無効化（404）されること
- [ ] S3署名付きURL発行および `dify-api` からのDify専用サービスキー認証付きAPI/内部MCP呼び出しが安全に実行でき、構造化JSONログが出力されること
- [ ] Backendコード・設定にDify APIキーやDify向けクライアントが含まれないこと（Backend → Dify 禁止）

# 対応内容
1. Frontend BFFから伝播される認証済みユーザーコンテキスト（`sub` / `groups`、信頼境界ヘッダまたは内部署名トークン）を検証する依存性／ミドルウェアを実装し、未設定時はFail-Closedで拒否するとともに `idb_app_core` クエリへ成果物権限フィルタを適用する。
2. 環境変数（例: `ENABLE_API_DOCS=false`）によりStg/Prodで `/docs`・`/openapi.yaml`・`/openapi.json` を無効化できるようにする。
3. 成果物ファイル連携用のS3署名付きURL（ダウンロード）およびPOST Policy（アップロード：サイズ上限・Content-Type・プレフィックス制限付き）発行REST APIを実装する。
4. `dify-api`（`dify-ssrf-proxy` 経由）からポート `8080`（`idb-backend-api.internal:8080/api/...` および `/mcp`）を呼び出すためのDify専用サービスキー認証・allowlist（スコープ制限）およびエンドユーザー識別子（`sub`）引き継ぎ処理を実装する（BackendからDifyへの呼び出し機能・Dify APIキーは持たせない）。
5. 構造化JSONロガー（`INFO` 以上フィルタ対応・リクエストID / `sub` 相関）を整備し、上記すべての単体テスト（`pytest`）を作成する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] ユーザー/グループ権限コンテキスト未指定・権限外アクセスが拒否（Fail-Closed）され、`idb_app_core` フィルタが動作することをテストで確認した
- [ ] `ENABLE_API_DOCS=false` 設定時に `/docs` および `/openapi.yaml` が `404` になることをテストで確認した
- [ ] S3署名付きURL/POST Policy発行、Dify専用サービスキー認証・allowlist制御、および構造化JSONログ出力の単体テストが全件PASSする
- [ ] 既存の `pytest` テストスイートおよび `python -m app.cli build-seed --check` がすべてPASSする
