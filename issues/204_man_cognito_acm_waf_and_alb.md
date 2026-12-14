# 目的
man環境の社内向けエントリーポイントであるAmazon Cognito（社内用・Dify REST API/MCP向けOAuth 2.1 Resource Server含む）、ACMワイルドカード証明書、Prefix List、AWS WAF、社内用ALB（`idb-app-man.dev.*`・`dify-man.dev.*`・`dify-api-man.dev.*`・`dify-mcp-man.dev.*`）を手作業で構築し、IP制限・Cognito認証の動作を確認する。
（親issue: #200 / 前提: #301, #201 / 目安工数: 1.5〜2日）

## 背景
設計書（[01_security_and_network.md](../design/system_configration/architecture_references/01_security_and_network.md)・[02_backend_and_dify_integration.md](../design/system_configration/architecture_references/02_backend_and_dify_integration.md)）の境界防御層を構築する。`idb-app.` / `dify.` はALB組み込みのCognito認証で保護し、`dify-api.`（`/v1/*`）および `dify-mcp.`（`/mcp*`）はDify前段の `dify-auth-proxy` でOAuth 2.1（Cognito）認証を行う。なお、Backendの外部MCP公開（`idb-backend-mcp.` ルーティング、`/mcp` パス限定公開、Cognito Resource Server、Priority 10/20/25/30ルール）は来年度利用予定のため1月以降（`#420`）へ回し、今年度はBackendに外部公開口を一切作らず完全閉域とする。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 開発組織のグローバルIP（＋man NAT EIP）以外からのアクセスがL4（SG）とL7（WAF）の二重防御で確実に遮断されること
- [ ] `idb-app-man.dev.*` および `dify-man.dev.*` へ未認証ブラウザでアクセスした際、社内用Cognitoログイン画面（MFA対応）へリダイレクトされること
- [ ] Backend向けの外部ALBターゲットグループやルーティングが存在せず、外部から到達できないこと

# 対応内容
1. ACMでman環境用ワイルドカード証明書（`*.dev.example.com（`idb-app-man.dev.*` / `dify-man.dev.*` でDevと衝突回避）`）をDNS検証で発行する。
2. Amazon VPC マネージドプレフィックスリストを作成し、開発組織のグローバルIP群およびman NAT Gatewayの固定EIPを登録する。
3. 社内用Amazon Cognito User Poolを作成する：
   - セルフサインアップ無効、MFA必須、Threat Protection有効化、グループ（例: `admin`, `developer`）およびテストユーザー作成
   - Cognitoドメイン設定
   - ALB用アプリクライアント（コールバック: `https://idb-app-man.dev.../oauth2/idpresponse`, `https://dify-man.dev.../oauth2/idpresponse`）を作成し、シークレットをSecrets Managerへ保存
   - Dify REST API / MCP（OAuth 2.1）用のResource Server（`https://dify-api.dev.example.com/v1`, `https://dify-mcp.dev.example.com/mcp`）およびアプリクライアント（コールバック: `/auth/callback`）を作成（※Backend MCP用Resource Serverは1月以降 `#420` で追加）
4. 社内用AWS WAF（Regional Web ACL）を作成し、設計書第2.4節のPriority 1〜5（P1: 許可IP Set以外Block、P2: Rate-based、P3: CommonRuleSet、P4: KnownBadInputsRuleSet、P5: SQLiRuleSet）を設定する（初期検証用にP3〜P5の誤検知候補ルールはCount切替できるよう構成）。
5. 社内用Internet-facing ALBを作成し、以下を設定する：
   - SGインバウンド: プレフィックスリストからのHTTPS(443)のみ許可（HTTP 80はHTTPSへリダイレクト）
   - Idle Timeout: 300〜600秒（SSE/長時間Dify待機対応）、TLS 1.3/1.2以上のセキュリティポリシー適用
   - ターゲットグループ作成（Frontend TG、Dify Web TG、Dify API TG、Dify Auth Proxy TG ※初期疎通確認準備）
   - HTTPSリスナールール設定：
     - `idb-app-man.dev.*`: ALB Cognito認証ON → Frontend TG
     - `dify-man.dev.*`: ALB Cognito認証ON → Dify Web TG
     - `dify-api-man.dev.*`: `/v1/*`・OAuthパス → Dify Auth Proxy TG（OAuth 2.1）、`/console/api/*`・`/api/*`・`/files/*` → Dify API TG（Dify認証＋CORS）、その他 `404`
     - `dify-mcp-man.dev.*`: `/mcp*`・OAuthパス → Dify Auth Proxy TG（OAuth 2.1）、その他 `404`
     - デフォルト／その他ホスト：Fixed Response `404`
   - WAF Web ACLをALBへアタッチ
6. Route 53に `idb-app-man.dev.*`, `dify-man.dev.*`, `dify-api-man.dev.*`, `dify-mcp-man.dev.*` のAliasレコードをALBへ向けて登録する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] 許可IP外の回線（例: モバイル回線等）から `https://idb-app-man.dev.*` / `https://dify-man.dev.*` へアクセスし、接続拒否／ブロックされることを確認した
- [ ] 開発組織IPから未認証ブラウザで `https://idb-app-man.dev.*` および `https://dify-man.dev.*` へアクセスし、HTTPS証明書エラーなく社内用Cognitoログイン画面（MFA対応）へリダイレクトされることを確認した
- [ ] 存在しないホストや未定義パスへのアクセスがALBのデフォルトルールで `404` 遮断されることを確認した
- [ ] Cognitoのセルフサインアップ無効およびMFA必須が有効になっていることを確認した
