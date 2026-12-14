# 目的
Route 53レコード・ACMワイルドカード証明書・KMS鍵・Secrets Manager雛形・社内用Cognito（Dify REST API/MCP向けOAuth 2.1 Resource Server含む）・AWS WAF（誤検知調整含む）・社内用ALB（`idb-app.`・`dify.`・`dify-api.`・`dify-mcp.`）を構築するTerraformエッジ＆セキュリティモジュールを作成・検証する。
（親issue: #300 / 前提: #304, #305 / 目安工数: 0.5〜1日）

## 背景
設計書（[01_security_and_network.md](../design/system_configration/architecture_references/01_security_and_network.md)）のアクセス制御・境界防御設定をTerraformモジュール化する。12月末稼働（10人日以下）に向け、本タスクでは開発組織IP制限（Prefix List＋WAF IP Set）と `idb-app.` / `dify.`（単一ホスト・ALB Cognito認証）を構築する。なお、WAFマネージドルール詳細調整は1月以降（`#401`）、Dify 3サブドメイン＆`dify-auth-proxy`（OAuth 2.1）は `#427`、Backend外部MCP（`idb-backend-mcp.`）は `#420`、Cognito同期Lambdaは `#424` で拡張する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 開発組織IP＋自環境NAT EIPのIP制限が、ALBのSG（Prefix List）とAWS WAF（IP Set）の両方へ自動反映されること
- [ ] `idb-app.` / `dify.` へのALB Cognito認証（MFA必須）と未定義パス404遮断が全環境で確実に再現されること
- [ ] シークレットの値自体はTerraformコードやStateへ平文ハードコードせず安全に管理できること

# 対応内容
1. `modules/security_base` を作成し、環境別KMSキー（自動ローテーション・サービス別キーポリシー）およびSecrets Managerシークレット枠（値自体はコンソール/CLIまたはローテーション管理とするライフサイクル設定）を実装する。
2. `modules/cognito_internal` を作成し、社内用Cognito User Pool（MFA必須・Threat Protection・セルフサインアップ無効・グループ定義・Cognitoドメイン・ALB用アプリクライアント、およびDify REST API `/v1`・Dify MCP `/mcp` 用Resource Server＆アプリクライアント）を実装する。
3. `modules/edge_alb_waf` を作成する：
   - ACMワイルドカード証明書（`*.{env_domain}`：`*.prod.example.com` / `*.stg.example.com` / `*.dev.example.com`）＋Route 53 DNS検証レコード
   - AWS WAF（Regional Web ACL）：Priority 1（許可IP＋NAT EIP以外Block）、Priority 2（Rate-based）を標準設定（※マネージドルール詳細チューニング・WAFログ詳細フィルタは1月以降 `#401` で追加）
   - 社内用ALB：Prefix List限定SG、Idle Timeout（300〜600秒）、TLS 1.3/1.2以上、HTTP→HTTPSリダイレクト、ターゲットグループ（Frontend / Dify Web / Dify API）、`idb-app.`/`dify.` Cognito認証ON（`dify.` はパスベースで `dify-web`・`dify-api` へ振り分け）、デフォルトルール Fixed Response `404`、Route 53 Aliasレコード（`idb-app.`, `dify.`）
4. 静的検証（`validate`, `tflint`, セキュリティスキャン）とサンプル `plan` を実施し、ルール優先順位と遮断条件の正確性をレビューする。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] 全モジュールで `terraform fmt -check`, `terraform validate`, セキュリティ静的解析がPASSする
- [ ] `terraform plan` 出力にて、WAF Priority 1〜5およびALB `idb-app.`/`dify.` Cognito認証ON・Idle Timeout設定・デフォルト404遮断が設計書どおりであることを確認した
- [ ] Cognitoのセルフサインアップ無効・MFA必須になっていることを確認した
- [ ] パスワードやクライアントシークレット等の機密値が `.tf` / `.tfvars` にハードコードされていないことを確認した
