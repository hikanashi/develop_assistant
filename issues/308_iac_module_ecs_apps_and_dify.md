# 目的
Amazon ECS on Fargateクラスター（Service Connect含む）、Frontend、Backend（ポート `8080` 閉域REST/内部MCP）、およびDify 1.21.0（全7コンテナ）＋ `dify-auth-proxy`（OAuth 2.1認証プロキシ）を構築するTerraformコンピュートモジュールを作成・検証する。
（親issue: #300 / 前提: #303, #304, #306, #307 / 目安工数: 0.5〜1日）

## 背景
設計書（[02_backend_and_dify_integration.md](../design/system_configration/architecture_references/02_backend_and_dify_integration.md)・[06_multicontainer_operations.md](../design/system_configration/architecture_references/06_multicontainer_operations.md)）では、全コンテナのイメージを共有ECRの `@sha256` ダイジェスト固定でタスク定義へ注入し、Dev/Stg/Prodで1ビットも違わないコンテナが動作する構造とする。今年度のProdフォールバック方針としてECS Deployment Circuit Breaker（異常時自動ロールバック）を標準組み込みする一方、Auto Scaling/Fargate Spot（`#418`）および外部向けBackend MCP公開（ALB `idb-backend-mcp.` `/mcp` パス限定公開、`#420`）は来年度へ回し、Backendは固定1タスク＋完全閉域SG（ポート `8080` に対しFrontend SG・`dify-ssrf-proxy` SG・Dev/Stg CodeBuild SGのみ許可、Backend → Dify 禁止）で構築する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Frontend・Backend・Dify 1.21.0（全7サービス）が1つのECSクラスター＋Service Connect名前空間配下で再現性高く構築できること
- [ ] 全コンテナイメージが変数（`versions.json` または `tfvars`）から `@sha256` ダイジェスト指定で注入でき、`latest` 指定を防止できること
- [ ] Backend SGがFrontend SG・`dify-ssrf-proxy` SG（およびPhase 4 `#404` 以降で追加する任意SG変数）以外を拒否し、Deployment Circuit Breakerおよび `/docs` 無効化（`ENABLE_API_DOCS`）が設定できること

# 対応内容
1. `modules/ecs_cluster` を作成し、ECSクラスター（Container Insights有効化オプション）、Service Connect名前空間（`{env}.internal`）、キャパシティプロバイダ（`FARGATE`）、共通タスク実行ロール（共有ECR Pull・Secrets Manager・KMS・CloudWatch Logs）を実装する。
2. `modules/ecs_app` を作成し、FrontendおよびBackend（ポート `8080`：`idb-backend-api.internal`）のタスク定義・ECSサービス（固定 `desired_count`、Backendは今年度 `1` 固定）・最小権限タスクロール・SG（BackendはFrontend SG・`dify-ssrf-proxy` SG・許可時のみCodeBuild SGから `8080` 受信、ALBからの受信なし、Difyへのアウトバウンド禁止）・Frontend ALBターゲットグループ連携・Service Connect設定・Deployment Circuit Breaker（`enable = true, rollback = true`）を実装する（Backendは `ENABLE_API_DOCS` 環境変数およびOne-offマイグレーション用タスク定義出力に対応）。
3. `modules/ecs_dify` を作成し、Dify 1.21.0 全7サービス（`dify-web`, `dify-api`, `dify-worker`, `dify-worker-beat`［タスク数1固定制約］, `dify-plugin-daemon`, `dify-sandbox`, `dify-ssrf-proxy`）および `dify-auth-proxy`（ProdはMulti-AZ 2タスク以上）のタスク定義・ECSサービス・Service Connect・SG（`dify-api` SGにBackend SGを含めない）・Secrets Manager連携を実装する。
4. イメージURI入力に対して `@sha256:` を必須とするTerraform `validation` ブロックを組み込み、誤って `:latest` タグが指定された場合に `plan` 段階でエラーにする。
5. 静的検証およびサンプル `plan` を実施し、SG経路・タスク定義・Circuit Breaker設定を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `modules/ecs_cluster`, `modules/ecs_app`, `modules/ecs_dify` で `terraform fmt -check`, `terraform validate`, セキュリティ静的解析がPASSする
- [ ] イメージ変数へ `:latest` を渡すとTerraformの `validation` エラーで弾かれ、`@sha256:...` 指定時のみ `plan` が通ることを確認した
- [ ] `dify-worker-beat` および今年度Backendのタスク数が `1` 固定、Backend SGがFrontend SG・`dify-ssrf-proxy` SG（および任意許可SG変数）以外を拒否する定義になっていることを確認した
- [ ] 全ECSサービスに `deployment_circuit_breaker { enable = true, rollback = true }` が設定されていることを確認した
