# 目的
Route 53レコード・ACMワイルドカード証明書・KMS鍵・Secrets Manager雛形・社内用Cognito（Dify REST API/MCP向けOAuth 2.1 Resource Server含む）・AWS WAF（誤検知調整含む）・社内用ALB（`app.`・`dify.`・`dify-api.`・`dify-mcp.`）を構築するTerraformエッジ＆セキュリティモジュールを作成・検証する。
（親issue: #300 / 前提: #314, #316 / 目安工数: 1〜1.5日）

## 背景
設計書（第2章）のアクセス制御・多層防御設定は人為ミスによる公開事故が最も致命的になりやすい領域である。Dev手動構築（#307・#314）で確定させたWAF誤検知オーバーライドやALBリスナールールをTerraformモジュール化することで、全環境で同一のセキュリティ水準を保証する。なお、MCP用のCognito Resource Server・アプリクライアント・ALB `backend-mcp.` ルールは来年度（`#420`）で、Cognitoユーザー同期Lambdaトリガーは来年度（`#424`）で追加する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 開発組織IP＋自環境NAT EIPのIP制限が、ALBのSG（Prefix List）とAWS WAF（IP Set）の両方へ自動反映されること
- [ ] `app.` / `dify.` へのALB Cognito認証（MFA必須）と未定義パス404遮断が全環境で確実に再現されること
- [ ] シークレットの値自体はTerraformコードやStateへ平文ハードコードせず安全に管理できること

# 対応内容
1. `modules/security_base` を作成し、環境別KMSキー（自動ローテーション・サービス別キーポリシー）およびSecrets Managerシークレット枠（値自体はコンソール/CLIまたはローテーション管理とするライフサイクル設定）を実装する。
2. `modules/cognito_internal` を作成し、社内用Cognito User Pool（MFA必須・Threat Protection・セルフサインアップ無効・グループ定義・Cognitoドメイン・ALB用アプリクライアント、およびDify REST API `/v1`・Dify MCP `/mcp` 用Resource Server＆アプリクライアント）を実装する。
3. `modules/edge_alb_waf` を作成する：
   - ACMワイルドカード証明書（`*.{env_domain}`：`*.prod.example.com` / `*.stg.example.com` / `*.dev.example.com`）＋Route 53 DNS検証レコード
   - AWS WAF（Regional Web ACL）：Priority 1（許可IP＋NAT EIP以外Block）、Priority 2（Rate-based）、Priority 3〜5（Common/KnownBadInputs/SQLiマネージドルール＋#314で確定した誤検知オーバーライド設定）＋WAFログフィルタ（`BLOCK`/`COUNT`のみCloudWatch Logs送信）
   - 社内用ALB：Prefix List限定SG、Idle Timeout（300〜600秒）、TLS 1.3/1.2以上、HTTP→HTTPSリダイレクト、ターゲットグループ（Frontend/Dify Web/Dify API/Dify Auth Proxy）、`app.`/`dify.` Cognito認証ON、`dify-api.`（`/v1/*`・OAuthパス→Dify Auth Proxy、`/console/api/*`・`/api/*`・`/files/*`→Dify API、他`404`）、`dify-mcp.`（`/mcp*`・OAuthパス→Dify Auth Proxy、他`404`）、デフォルトルール Fixed Response `404`、Route 53 Aliasレコード（`app.`, `dify.`, `dify-api.`, `dify-mcp.`）
4. 静的検証（`validate`, `tflint`, セキュリティスキャン）とサンプル `plan` を実施し、ルール優先順位と遮断条件の正確性をレビューする。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] 全モジュールで `terraform fmt -check`, `terraform validate`, セキュリティ静的解析がPASSする
- [ ] `terraform plan` 出力にて、WAF Priority 1〜5およびALB `app.`/`dify.` Cognito認証ON・Idle Timeout設定・デフォルト404遮断が設計書どおりであることを確認した
- [ ] Cognitoのセルフサインアップ無効・MFA必須になっていることを確認した
- [ ] パスワードやクライアントシークレット等の機密値が `.tf` / `.tfvars` にハードコードされていないことを確認した
