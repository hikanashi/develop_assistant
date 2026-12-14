# Backend（FastAPI+FastMCP）・Dify（Web/API/MCP）連携設計

> 上位ドキュメント: [AWS AI駆動開発システム アーキテクチャ設計書](../aws_ai_dev_architecture_design.md)

本ドキュメントは、Backend（FastAPI + FastMCP統合・単一ポート `8080` 上で `/api/*` と `/mcp` を提供）、Dify（`dify.` / `dify-api.` / `dify-mcp.` サブドメイン分割）のALB公開設計、サブドメイン分割に伴う懸念点と対策、および **Dify → Backend 一方向連携（Backend → Dify 禁止）** の詳細を定義します。

---

## 1. Backend（FastAPI + FastMCP統合）とALB・認証認可ミドルウェア詳細設計

FastMCPをBackend（FastAPI）に統合（マウント）し、**① 閉域REST API（`/api/*`：Frontend BFF・`dify-api` 向け）** に加えて、**② Git管理されたSkills配信（MCP Resources / Prompts）**、**③ バックエンドTools（DB/検索/S3署名URLへ直接アクセス）** を単一サービスで提供します。

FastMCPはBackend（FastAPI）の **単一ポート `8080`** 上の **`/mcp`** にマウントし、以下の2経路で利用します。
* **VPC閉域（ECS Service Connect：`idb-backend-api.internal:8080`）**：Frontend BFF向けREST API（`/api/*`）および `dify-api` 向けAPI/MCP（`/api/*`, `/mcp`、Dify専用サービスキー認証）
* **外部MCPクライアント向け（社内ALB経由：`idb-backend-mcp.{env}.example.com` → ポート `8080`）**：`/mcp*` およびOAuth 2.1エンドポイントのみをパス限定公開（Cognito OAuth 2.1認証）

> **BackendはDifyを呼び出さない**: Dify連携はすべて「Difyのワークフロー／エージェントが、ツールとしてBackendのAPI/MCPを呼び出す」方向で実装し、BackendにはDify APIキーやDify接続先を一切保持させません。

### 1.1 ALBリスナールール設計（`idb-backend-mcp.{env}.example.com` → Backend TG：ポート `8080`）

ALBの固定レスポンス（Fixed Response）には `WWW-Authenticate` ヘッダを付与できない制約があるため、OAuth 2.1の自動ディスカバリ（RFC 9728）を妨げず、かつ同一コンテナ内の `/api/*` を外部から完全に遮断するよう以下のPriority順でルーティングします。

| Priority | 条件（Host ＋ Path ＋ Header） | アクション | 意図・役割 |
| :---: | :--- | :--- | :--- |
| **10** | Host: `idb-backend-mcp.{env}.example.com`<br>Path: `/.well-known/*`, `/authorize`, `/auth/callback`, `/token`, `/register`, `/consent` | **Forward** → Backend TG（ポート `8080`） | OAuth 2.1のメタデータ配信とCognitoプロキシのハンドシェイク通信を許可（Bearerトークンなし）。 |
| **20** | Host: `idb-backend-mcp.{env}.example.com`<br>Path: `/mcp*`<br>Header: `Authorization` が `Bearer *` に一致 | **Forward** → Backend TG（ポート `8080`） | 認証済みMCP通信の本線。FastMCP側でJWT署名・有効期限・スコープを厳格に検証。 |
| **25** | Host: `idb-backend-mcp.{env}.example.com`<br>Path: `/mcp*`（Bearerなし） | **Forward** → Backend TG（ポート `8080`）<br>*(※事前ディスカバリ前提ならFixed `401`も可)* | FastMCPから `401` ＋ `WWW-Authenticate` ヘッダを返させ、クライアントのOAuth 2.1自動ログインを起動する。 |
| **30** | Host: `idb-backend-mcp.{env}.example.com`<br>Path: `/*`（上記以外の全パス） | **Fixed Response** `404`（または `403`） | **同一コンテナ内の `/api/*`, `/docs`, `/openapi.json`, `/health` 等への外部アクセスをALB層で完全遮断。** |

* **ALBタイムアウト設定**: Backend MCP・Dify MCPサーバーのStreamable HTTP / SSE接続や、長時間のDifyワークフロー実行の切断を防ぐため、ALBアイドルタイムアウトを **300〜600秒** に延長する。

### 1.2 FastAPI / FastMCP側の防御・2層認証認可・運用設計

1. **アプリ層での経路ガード（多層防御）**:
   * `Host` ヘッダが `idb-backend-mcp.*`（外部ALB経由）の場合は、許可パス（`/mcp*`・OAuth 2.1パス）以外をFastAPI側でも `404` 拒否する `Host` 経路ガードミドルウェアを配置する。
   * 閉域Service Connect経由（`Host: idb-backend-api.internal`）で受け付けるDify専用サービスキーは、外部ホスト（`Host: idb-backend-mcp.*`）では受け付けない（OAuth 2.1のCognito JWTのみ有効）。
   * Prod（および必要に応じてStg）環境では `docs_url=None, redoc_url=None, openapi_url=None` とし、API仕様の露出を防止。
2. **第1層：認証（`AWSCognitoProvider` / OAuth Proxy）**:
   * `/.well-known/oauth-protected-resource` の自動公開、未認証時の `401`＋`WWW-Authenticate` 返却、毎リクエストの **JWT検証**（Cognito JWKS署名、`exp`、`iss`、必須スコープ）を担当。
   * **複数Fargateタスク間の状態共有**: OAuth Proxyが保持するクライアント登録・PKCE一時状態をコンテナのインメモリに置くとタスク跨ぎで認証失敗するため、**Amazon ElastiCache（Valkey/Redis）を `client_storage` として指定**する（Backend SG → ElastiCache SG を許可）。
3. **第2層：認可・DB権限・監査（カスタムミドルウェア `CognitoAuthzMiddleware`）**:
   * **デフォルト拒否（Fail-Closed）**: `on_call_tool` / `on_list_tools` で検証済みトークン（`sub`）が取得できない場合は即座に拒否。
   * **RBAC / ABAC強制**: `cognito:groups` と `scope` に基づきツール実行可否を判定し、`sub` / `groups` をツール実行コンテキストへ注入して `idb_app_core` / `idb_app_search` の成果物権限フィルタ（WHERE句）を強制。
   * **監査・トレース**: ツール呼び出しごとに `sub`・`groups`・ツール名をCloudWatch LogsおよびLangfuseへ記録。
4. **非同期実装と将来のサービス分離**:
   * MCP側の長時間SSEやDifyからの重いツール呼び出しがREST APIのワーカーを枯渇させないよう、DB（Psycopg 3非同期）およびHTTPクライアント（`httpx.AsyncClient`）は全面的に `async/await` でノンブロッキング実装とする。
   * 将来的にMCPとREST APIの負荷特性が大きく分かれた場合は、同一コードベース・同一ECRイメージのままECSサービスのみ `backend-api` と `backend-mcp` に分離可能な構造を維持する。

### 1.3 Cognito側の必須設定（MCP連携用）

* **Resource Server登録**: Cognitoドメインにリソースサーバーを作成し、**Resource Server Identifier を `https://idb-backend-mcp.{env}.example.com/mcp` と完全一致**させる。
* **コールバックURL**: Cognitoアプリクライアントの許可コールバックURLに `https://idb-backend-mcp.{env}.example.com/auth/callback` を登録する。

---

## 2. Dify（Web / REST API / MCPサーバー）のALB公開設計と OAuth 2.1（Cognito）認証

### 2.1 Dify前段のOAuth 2.1認証プロキシ（`dify-auth-proxy`）とALB設計

Dify本体（`dify-api`）は **OAuth 2.1 Resource Server（RFC 9728 Protected Resource Metadata配信やCognito Bearer JWT検証）をネイティブには備えていません**（Service API `/v1/*` はDify固有APIキー、MCPサーバー `/mcp/server/{server_code}/mcp` はURL内 `server_code` で認証する仕様）。また、ALBの組み込みCognito認証はブラウザ向けCookie＋`302 Redirect` 方式のため、REST APIクライアントやMCPクライアントでは利用できません。

そこで、Dify本体を改造せずに（アップグレード互換性を維持したまま）REST APIおよびMCPで **OAuth 2.1（Cognito）** を実現するため、Difyコンポーネント群の前段に軽量な **OAuth 2.1 Auth Proxy（`dify-auth-proxy`：ECS on Fargate）** を配置します。

> **Backendとの完全分離**: `dify-auth-proxy` はDify側の認証ゲートウェイ専用ECSサービスであり、Backend（FastAPI+FastMCP）とは別サービス・別IAMロール・別Security Groupで運用します。これにより「BackendからDifyへはアクセスしない」原則を厳格に維持します。

#### ① サブドメインと転送先の全体整理

| サブドメイン | 対象パス | 転送先 | 用途 | 認証方式 |
| :--- | :--- | :--- | :--- | :--- |
| `dify.{env}.example.com` | `/*` | `dify-web` TG | Dify Web画面（Next.js） | **ALBのCognito認証** |
| `dify-api.{env}.example.com` | `/v1/*`、OAuthパス | **`dify-auth-proxy` TG** → 内部 `dify-api` | クライアント向け Dify REST API（Service API） | **OAuth 2.1 / Cognito Bearer JWT** |
| `dify-api.{env}.example.com` | `/console/api/*`, `/api/*`, `/files/*` | `dify-api` TG | ブラウザからのコンソールAPI・WebアプリAPI・ファイル取得 | IP制限＋WAF＋Dify認証＋CORS制限（2.2参照） |
| `dify-mcp.{env}.example.com` | `/mcp*`、OAuthパス | **`dify-auth-proxy` TG** → 内部 `dify-api` | クライアント向け Dify MCPサーバー | **OAuth 2.1 / Cognito Bearer JWT** |

#### ② ALBリスナールール設計（`dify.` / `dify-api.` / `dify-mcp.`）

Dify公式構成のnginxコンテナが担う振り分けを社内ALBで代替し、各ホストでは必要なパスのみ転送してそれ以外は `404` で遮断します。

| Priority | 条件（Host ＋ Path） | アクション | 意図・役割 |
| :---: | :--- | :--- | :--- |
| **100** | Host: `dify-mcp.{env}.example.com`<br>Path: `/.well-known/*`, `/authorize`, `/auth/callback`, `/token`, `/register`, `/consent` | **Forward** → `dify-auth-proxy` TG | Dify MCP向け OAuth 2.1 メタデータ配信（RFC 9728）とCognito OAuth Proxyのハンドシェイク。 |
| **105** | Host: `dify-mcp.{env}.example.com`<br>Path: `/mcp*` | **Forward** → `dify-auth-proxy` TG | 認証済みMCP通信の本線（未認証時はProxyが `401` ＋ `WWW-Authenticate` を返却し自動ログイン起動）。 |
| **110** | Host: `dify-mcp.{env}.example.com`<br>Path: `/*`（上記以外） | **Fixed Response** `404` | MCP用ホストからコンソールAPI・Service API等へ到達させない。 |
| **120** | Host: `dify-api.{env}.example.com`<br>Path: `/.well-known/*`, `/authorize`, `/auth/callback`, `/token`, `/register`, `/consent` | **Forward** → `dify-auth-proxy` TG | Dify REST API向け OAuth 2.1 メタデータ配信・ハンドシェイク。 |
| **125** | Host: `dify-api.{env}.example.com`<br>Path: `/v1/*` | **Forward** → `dify-auth-proxy` TG | クライアント向け Dify REST API。ProxyでCognito JWT検証・認可後、Dify APIキーへ差し替えて内部 `dify-api` へ転送。 |
| **130** | Host: `dify-api.{env}.example.com`<br>Path: `/console/api/*`, `/api/*`, `/files/*` | **Forward** → `dify-api` TG | Dify Web（ブラウザ）からのコンソールAPI・WebアプリAPI・ファイル取得。 |
| **135** | Host: `dify-api.{env}.example.com`<br>Path: `/*`（`/e/*`、`/mcp/*` 等） | **Fixed Response** `404` | プラグインエンドポイント（`/e/*`）等は既定で遮断（利用時のみ個別に許可ルールを追加）。 |
| **140** | Host: `dify.{env}.example.com`<br>Path: `/*` | **Authenticate (Cognito)** → **Forward** → `dify-web` TG | Dify Web画面（Next.js）。 |

#### ③ `dify-auth-proxy` の認証・認可・資格情報隠蔽設計

1. **OAuth 2.1（Cognito）検証とRFC 9728ディスカバリ**:
   * `/.well-known/oauth-protected-resource` を公開し、未認証（または無効トークン）リクエストには `401 Unauthorized` と `WWW-Authenticate: Bearer resource_metadata="https://{host}/.well-known/oauth-protected-resource"` を返却する。
   * 毎リクエストでCognitoのJWKS署名・`exp`・`iss`・対象リソーススコープ（`dify-api` / `dify-mcp`）を検証する（Fail-Closed）。
   * 複数タスク間のOAuth Proxy状態（クライアント登録・PKCE一時状態）は **Amazon ElastiCache（Valkey/Redis）** で共有する。
2. **Dify APIキーおよび `server_code` の完全隠蔽（クライアント非配布）**:
   * **REST API（`/v1/*`）**: クライアントは対象アプリ識別子（例：ヘッダ `X-Dify-App` またはパス `/v1/apps/{app_slug}/...`）＋ Cognito Bearer JWT を送信する。Proxyは `cognito:groups` / `scope` に基づき利用権限を検証した上で、**Secrets Manager管理の該当アプリ用Dify APIキーへ `Authorization` ヘッダを差し替えて** 内部の `dify-api`（Service Connect）へ転送する。あわせてリクエスト内の `user` パラメータにCognitoの `sub` を強制設定し、他者履歴の参照を防止する。
   * **MCPサーバー（`/mcp*`）**: クライアントは `https://dify-mcp.{env}.example.com/mcp/{app_slug}`（または `/mcp/server/{app_slug}`）へCognito Bearer JWT付きで接続する。Proxyは権限検証後、内部の `dify-api` の実URL（`/mcp/server/{server_code}/mcp`）へStreamable HTTP / SSEを非同期ストリーミング中継する。これにより **`server_code` をクライアント側へ一切露出しない**。
   * **監査・即時失効**: Cognito側でユーザー無効化・グループ剥奪を行えば、Dify APIキーや `server_code` をローテーションせずとも即座にアクセスを遮断でき、全呼び出しに `sub`・`groups`・対象アプリ名をCloudWatch Logsへ記録できる。
3. **Cognito側の必須設定（Dify REST API / MCP連携用）**:
   * **Resource Server登録**: 社内用Cognito User Poolに以下2つのリソースサーバー（および用途別スコープ）を登録する。
     * `https://dify-api.{env}.example.com/v1`（REST API用）
     * `https://dify-mcp.{env}.example.com/mcp`（MCP用）
   * **コールバックURL**: 許可コールバックURLに `https://dify-api.{env}.example.com/auth/callback` および `https://dify-mcp.{env}.example.com/auth/callback` を登録する（CLI / サービス間バッチ向けのM2M呼び出しが必要な場合は `client_credentials` グラント用の専用アプリクライアントを分離作成する）。
4. **Dify環境変数（Web / Console API向け）**:
   * `CONSOLE_WEB_URL` / `APP_WEB_URL` を `https://dify.{env}.example.com`、`CONSOLE_API_URL` / `APP_API_URL` / `FILES_URL` を `https://dify-api.{env}.example.com` とし、CORS（`CONSOLE_CORS_ALLOW_ORIGINS` / `WEB_API_CORS_ALLOW_ORIGINS`）は `https://dify.{env}.example.com` のみ許可する。コンソール認証にCookieを用いるバージョンでは、Cookieドメイン設定（`COOKIE_DOMAIN` 等）を `{env}.example.com` に合わせる（Dify 1.21.0の対応変数はDev環境で要検証）。
   * ブラウザ向けコンソールAPI（`/console/api/*` 等）はIP制限（SG＋WAF）、許可パス限定、CORS制限、Dify自身のログイン認証（招待制・可能ならSSO）、WAFレート制限で保護する。

### 2.2 サブドメイン分割に伴う懸念点と対策

| 懸念点 | 内容 | 対策 |
| :--- | :--- | :--- |
| **`dify-api.` にALBのCognito認証をかけられない** | ALBの認証セッションCookie（`AWSELBAuthSessionCookie`）はホスト単位で発行され、Cookieドメインも指定できない。`dify.` の画面から `dify-api.` へのXHRにはCookieが付かず、ALBが返す `302`（Cognitoへのリダイレクト）がCORSエラーになるため、**API側はCognitoによる関門がなくなる**。 | IP制限＋WAF＋Dify自身の認証＋CORS制限で保護する。Cognitoの関門をAPIにも必須とする場合は、**コンソールAPIだけ `dify.` と同一ホストのパス振り分け（`/console/api/*` 等）に戻す**構成を採用する。 |
| **Difyのクロスオリジン設定** | WebとAPIが別オリジンになるため、CORS・Cookieドメイン・`SameSite` 設定を誤るとログインやファイル表示が失敗する。 | 前述の環境変数をIaCで環境別に管理し、Devでログイン・ファイルアップロード／表示・公開WebアプリをPlaywrightで回帰確認する。Difyのバージョンアップ時は関連変数の変更有無を差分調査で確認する。 |
| **ワイルドカード証明書の階層** | ACMのワイルドカード証明書は1階層のみ有効（`*.prod.example.com` は `api.dify.prod.example.com` をカバーしない）。 | サブドメインは `dify-api.`・`dify-mcp.`・`idb-backend-mcp.` のように**ハイフン区切りの1階層**で命名し、環境別ワイルドカード証明書（`*.{env}.example.com`）1枚で運用する。 |
| **設定箇所の増加** | Route 53レコード、ALBルール、WAFのスコープダウン、CognitoコールバックURL（ALB認証を使うホストごとに `https://{host}/oauth2/idpresponse`）がサブドメイン数に比例して増える。 | IaCでサブドメイン一覧から一括生成し、CodeBuildの回帰テストで各ホストの許可／遮断パスを検証する。 |

---

## 3. Dify → Backend 一方向連携と Backend → Dify 通信の禁止

### 3.1 Dify → Backend 連携（API / MCP、VPC内閉域）

`dify-api`（ワークフロー実行時は `dify-worker` を含む）からBackendの**ポート `8080`** を、ECS Service Connect経由で呼び出します。

| 連携方式 | Dify側の設定 | 接続先（Service Connect） | 認証 |
| :--- | :--- | :--- | :--- |
| **API** | カスタムツール（OpenAPIスキーマ取込）／HTTPリクエストノード | `http://idb-backend-api.internal:8080/api/...` | Dify専用サービスキー（`Authorization: Bearer ...`） |
| **MCP** | MCPツール（HTTP / Streamable HTTPのMCPサーバーとして登録） | `http://idb-backend-api.internal:8080/mcp` | Dify専用サービスキー（MCPツールのカスタムヘッダ） |

* **SSRFプロキシ経由の通信**: DifyのHTTPリクエストノード・カスタムツール・MCPツールの通信は `dify-ssrf-proxy`（Squid）経由となるため、Squid ACLで **Backendの内部ドメイン（`idb-backend-api.internal`）＋ポート `8080` のみ** を内部宛先として許可し、Backend SGでは `dify-ssrf-proxy` SGからの `8080` を許可する（SSRFプロキシを経由しない構成にする場合は `dify-api` / `dify-worker` SGを許可元とする）。
* **サービス間認証と最小権限**: Dify専用サービスキーはSecrets Managerで管理・定期ローテーションし、Difyのツール認証設定へ登録する。Backendはキーを `dify-service` プリンシパルへマッピングし、呼び出し可能なAPI・MCPツールをallowlist（スコープ）で限定する。
* **エンドユーザー権限の引き継ぎ（必要時）**: ユーザー単位の成果物権限が必要な処理では、Difyワークフローからエンドユーザー識別子（Cognito `sub` 等）をヘッダで連携し、Backendはサービスキー認証済みリクエストに限りこれを参照して `idb_app_core` / `idb_app_search` の権限フィルタと監査ログへ反映する。

### 3.2 Backend → Dify 通信の禁止（一方向性の担保）

* **資格情報を持たせない**: BackendのタスクにはDify APIキー・Dify接続先URLを注入しない（Secrets Managerのリソースポリシーでも、BackendタスクロールからDify関連シークレットへのアクセスを拒否する）。
* **Security Groupによる遮断**:
  * `dify-api` / `dify-web` SGのインバウンド許可元は、社内ALB SG・`dify-auth-proxy` SG・外部提供アプリLambda SG・Dify内部コンポーネントSG・Dev/StgのCodeBuild SGのみとし、**Backend SGを含めない**。
  * Backend SGのアウトバウンドは、RDS Proxy・ElastiCache・VPCエンドポイント（S3 / Secrets Manager等）・共通LiteLLM（接続方式は管理部署仕様に準拠）・Langfuse・NAT Gateway（Cognito JWKS取得用HTTPS）に限定する。
* **NAT経由の迂回経路への対策**: Dev/StgではCodeBuildのE2Eテスト用にNAT Gateway EIPを社内ALBの許可IPへ登録しているため、Backend → NAT → 社内ALB の経路が理論上存在する。Cognito認証・Dify資格情報非保持により実害は遮断されるが、厳格化する場合はCodeBuild専用サブネット＋専用NAT Gateway（EIP）を分離し、社内ALBにはCodeBuild用EIPのみを登録する。
* **回帰テスト**: Stg環境のCodeBuildテストで、Backendタスク（ECS Exec）から `dify-api` への接続がタイムアウト／拒否されることを検証する（詳細は [テスト自動化・CI/CD設計](./05_cicd_and_testing.md) を参照）。
