# AWS AI駆動開発システム アーキテクチャ設計書

本ドキュメントは、社内向けAI駆動開発基盤（Webアプリ・FastAPI/FastMCP統合バックエンド・Dify 1.21.0・Langfuse）、3環境共通のAIゲートウェイ（LiteLLM）、および外部顧客向けチャットアプリをAWS上に構築するための**全体アーキテクチャ設計**をまとめた上位ドキュメントです。

各テーマの詳細設計は [`architecture_references/`](./architecture_references/) 配下に分割して管理しています。

---

## 1. システム概要・基本方針

* **完全な環境分離と共有基盤の明確化**: 開発（Dev）・検証（Stg）・本番（Prod）の3環境を、AWSアカウント（AWS Organizations）、VPC、ALB、ECSクラスター、Cognito User Poolを含む全リソース単位で完全に分離し、本番同等のテストと誤適用防止を構造的に担保する。一方、コンテナ配信基盤（共有ECR）は共有アカウントに集約し、AIモデルゲートウェイは初期構成として **別部署管理の共通LiteLLM** を利用する（共通利用が許容できない場合はDev / Stg / Prodごとの個別構成へ切り替え可能な設計とする）。
* **OS脆弱性対応のAWS委任（Fargate / Lambda統一）**: 社内向け常駐基盤（Webアプリ・Backend(FastAPI+FastMCP統合)・Dify・Langfuse等）はすべて **Amazon ECS on Fargate** で統一し、イベント駆動・定期実行処理および外部提供アプリは **AWS Lambda（Lambda Web Function含む）** を採用する。ホストOSやカーネルのパッチ管理・脆弱性対応をAWSに委任し、運用負荷を最小化する。
* **サブドメイン単位の役割分離と多層防御**: Dify（`dify.` / `dify-api.` / `dify-mcp.`）およびBackend（`idb-backend-mcp.` / 内部 `idb-backend-api.internal`）にそれぞれ役割別のサブドメインを付与し、社内向けエントリーポイントは「開発組織のグローバルIPのみ許可＋社内ALB＋WAF」で保護する。DifyのREST API（`/v1/*`）およびMCP（`dify-mcp.`）とBackend MCP（`idb-backend-mcp.`）はいずれも **OAuth 2.1（Cognito）** で認証・認可する。Backend（単一ポート `8080`）のREST API（`/api/*`）およびDify向け内部MCP（`/mcp`）は **VPC閉域内のみ（`idb-backend-api.internal:8080`）** とし、外部MCPクライアント向けには社内ALB経由（`idb-backend-mcp.`）で `/mcp*`・OAuth 2.1パスのみをパス限定公開（ALBの `404` 遮断＋FastAPI側 `Host` ヘッダ経路ガードの多層防御）する。外部提供アプリは「開発組織＋指定外部顧客のグローバルIPのみ許可＋独立した外部用Cognito認証必須（内部の `dify-api` のみへ最小権限で閉域接続）」とする。
* **Dify → Backend の一方向連携**: Backendは **`dify-api` からAPI（カスタムツール / HTTPリクエストノード）およびMCP（MCPツール）で呼び出される側** とし、**BackendからDifyへのアクセス経路・資格情報は一切持たせない**（Security Group・資格情報の両面で構造的に担保）。
* **将来スケールを見据えたDB分離**: RDS for PostgreSQL内で論理データベース（DB名）を用途別に分割し、将来の負荷増大時にインスタンス分離しやすい構造とする。
* **LLMOps・監視と品質保証**: Langfuseによるトレース・コスト可視化、**Amazon CloudWatch Logs（＋SNS通知）による一元的なログ監視**、および AWS CodeBuild（VPC統合）による単体テスト・Playwright全サービス結合E2EテストをCI/CDパイプラインに組み込む。

---

## 2. 全体アクセス制御境界・サブドメイン／ポート構成

エントリーポイントを「社内（開発組織）向け」と「外部提供アプリ向け」で完全に分離します。既存の共有リソース（`litellm.example.com` 等）への影響を避けるため、本番環境も含め全環境で `{env}`（`prod` / `stg` / `dev`）を付与したサブドメイン構成とします。Dify Web・Dify API・Dify MCPサーバーはいずれも社内用ALB経由でのみ公開し、BackendのREST API（`/api/*`）およびDify向け内部MCP（`/mcp`）には外部公開口を一切持たせません。

| 対象システム | サブドメイン / ポート | 公開範囲（許可IP） | エントリーポイント | 認証方式 |
| :--- | :--- | :--- | :--- | :--- |
| **Webアプリ** | `idb-app.{env}.example.com` | 開発組織グローバルIPのみ | 社内用 Internet-facing ALB + WAF | **ALBのCognito認証**（社内用User Pool） |
| **Dify Web** (`dify-web`) | `dify.{env}.example.com` | 開発組織グローバルIPのみ | 社内用 Internet-facing ALB + WAF | **ALBのCognito認証**（社内用User Pool） |
| **Dify REST API（クライアント向け）** (`dify-api`) | `dify-api.{env}.example.com`<br>（`/v1/*`・OAuthパス） | 開発組織グローバルIPのみ | 社内用 Internet-facing ALB + WAF → **`dify-auth-proxy`** → 内部 `dify-api` | **OAuth 2.1 / Bearer JWT検証**（社内用User Pool）<br>※検証後にProxyがDify APIキーへ変換して転送（キー隠蔽） |
| **Dify Console API（Webブラウザ向け）** (`dify-api`) | `dify-api.{env}.example.com`<br>（`/console/api/*`, `/api/*`, `/files/*`） | 開発組織グローバルIPのみ | 社内用 Internet-facing ALB + WAF → `dify-api`<br>（上記以外のパスは `404`） | **IP制限＋WAF＋Dify自身のログイン認証＋CORS制限**<br>※クロスオリジンXHRのためALB Cognito認証は不可 |
| **Dify MCPサーバー** (`dify-api`) | `dify-mcp.{env}.example.com`<br>（`/mcp*`・OAuthパス） | 開発組織グローバルIPのみ | 社内用 Internet-facing ALB + WAF → **`dify-auth-proxy`** → 内部 `dify-api`（`/mcp/server/*`） | **OAuth 2.1 / Bearer JWT検証**（社内用User Pool）<br>※検証後にProxyが内部 `/mcp/server/{server_code}/mcp` へ転送（`server_code` 隠蔽） |
| **Langfuse Web** | `langfuse.{env}.example.com` | 開発組織グローバルIPのみ | 社内用 Internet-facing ALB + WAF | **ALBのCognito認証**（社内用User Pool） |
| **Backend MCP（外部向け）** | `idb-backend-mcp.{env}.example.com`<br>（ポート **`8080`**・`/mcp*` パス限定） | 開発組織グローバルIPのみ | 社内用 Internet-facing ALB + WAF<br>（`/mcp*`・OAuthパスのみ許可、他は `404`） | **OAuth 2.1 / Bearer JWT検証**（社内用User Pool）＋FastAPI側 `Host` 経路ガード |
| **Backend REST API / 内部MCP** | `idb-backend-api.internal`<br>（ポート **`8080`**） | **閉域内（VPC内）のみ**<br>（Frontend BFF・`dify-api`（`dify-ssrf-proxy` 経由）・Dev/Stg CodeBuild） | **外部公開なし**（ECS Service Connect） | VPC内通信＋サービス間認証（Frontend：ユーザーJWT転送 / Dify：Dify専用サービスキー）＋アプリ層権限検証 |
| **外部提供アプリ** | `idb-chat-ext.{env}.example.com` | 開発組織IP **＋ 指定外部顧客IP** | 外部用 CloudFront + WAF → VPC内 Lambda Web Function | **外部用Cognito認証**（外部用User Poolで完全分離） |

### 通信方向の原則（Dify・Backend間は一方向）

```mermaid
flowchart LR
    user["開発組織ユーザー / REST・MCPクライアント"] -->|"HTTPS（許可IPのみ）"| alb["社内用ALB + WAF"]
    alb -->|"dify.（Cognito認証）"| difyweb["dify-web"]
    alb -->|"dify-api. /console/api/* 等（Dify認証）"| difyapi["dify-api"]
    alb -->|"dify-api. /v1/*（OAuth 2.1）"| difyauth["dify-auth-proxy（OAuth 2.1）"]
    alb -->|"dify-mcp. /mcp*（OAuth 2.1）"| difyauth
    difyauth -->|"閉域転送（APIキー/server_code変換）"| difyapi
    alb -->|"idb-app.（Cognito認証）"| fe["Frontend（BFF）"]
    alb -->|"idb-backend-mcp. /mcp*（OAuth 2.1）"| be["Backend ポート8080（FastAPI /api/* + FastMCP /mcp）"]
    fe -->|"REST API（Service Connect）"| be
    difyapi -->|"API / MCP（dify-ssrf-proxy経由・Service Connect）"| be
    lambda["外部提供アプリ（Lambda Web Function）"] -->|"Service API /v1（閉域）"| difyapi
```

> **Backend → Dify の通信は禁止**: `dify-auth-proxy` はDify側の認証ゲートウェイとしてBackendとは完全に独立したECSサービスで運用します。BackendにはDify APIキー・接続先設定を持たせず、`dify-api` / `dify-web` のSecurity Groupの許可元にもBackend SGを含めません（詳細は [Backend・Dify連携設計](./architecture_references/02_backend_and_dify_integration.md) を参照）。

---

## 3. AWSサービス全体構成

| レイヤー | コンポーネント / 用途 | 推奨AWSサービス・構成 | 設計ポイント |
| :--- | :--- | :--- | :--- |
| **エッジ / DNS / 証明書** | DNS・TLS・WAF | Route 53 / ACM（環境別ワイルドカード証明書1枚） / AWS WAF | 環境ごとにワイルドカード証明書（無料）を発行（`*.prod.example.com`, `*.stg.example.com`, `*.dev.example.com`）。既存の共有ドメイン（`litellm.example.com` 等）と分離するため **`*.example.com` は不使用** とし、ハイフン区切りの1階層サブドメインで統一（各環境アカウントへRoute 53サブドメイン委譲）。 |
| **ルーティング / 認証** | 社内向けエントリーポイント | 社内用ALB + AWS WAF + Amazon Cognito（社内用） | 開発組織IPのみ許可。サブドメイン単位のホストベースルーティング（`idb-app.` / `dify.` / `dify-api.` / `dify-mcp.` / `langfuse.` / `idb-backend-mcp.`）で振り分け、各ホスト内は許可パスのみ転送。 |
| **コンピューティング（社内・常駐）** | Frontend / Backend (FastAPI + FastMCP統合) / Dify 1.21.0 (+ `dify-auth-proxy`) / Langfuse | Amazon ECS on Fargate（プライベートサブネット） | OS脆弱性対応をAWSへ委任。**ECSクラスターはDev / Stg / Prodで3つに完全分離**（追加コストなし）。 |
| **コンピューティング（社内・適宜実行）** | 検索インデックス生成 / Outboxリレー / Cognito同期 / S3後処理 / 運用バッチ | AWS Lambda（+ Amazon SQS / EventBridge Scheduler） | イベント駆動・定期実行タスクをサーバーレス化。 |
| **コンピューティング（社外）** | 外部顧客向けチャットアプリ | CloudFront + AWS WAF + VPC内 AWS Lambda Web Function + Cognito（外部用） | Response Streaming有効化でSSEストリーミング応答に対応。VPC内閉域で内部 `dify-api` のみへ接続。 |
| **共有AIゲートウェイ** | 共通LiteLLM（別部署管理） | 別部署管理の共通基盤を利用（内部インフラ構成・冗長化・Guardrails有無等は現時点で不明） | 環境別に発行されたキーをSecrets Managerで管理し、接続先を抽象化。共通利用が許容できない場合はDev / Stg / Prodごとの個別構成へ切替。 |
| **データベース** | 構造化データ・全文検索・ベクトル検索 | Amazon RDS for PostgreSQL（`pgvector`, `pg_bigm` 有効） + Amazon RDS Proxy | 初期は **2インスタンス・4論理DB**（①アプリ系: `idb_app_core`, `idb_app_search` / ②Dify系: `dify_core`, `dify_vector`）で構築し、負荷次第で4インスタンスへ分割可能（来年度のLangfuse導入時に `langfuse_core` を追加）。Lambda接続枯渇対策にRDS Proxyを配置。 |
| **分析DB（Langfuse用）** | トレース・メトリクス保存 | ClickHouse（ECS on Fargate + EFS/EBS または ClickHouse Cloud PrivateLink） | Langfuse v3以降のトレース基盤。TTL設定を併用。 |
| **キャッシュ / ブローカー** | Dify・Langfuse・Backend(FastMCP)のキュー／状態共有 | Amazon ElastiCache for Valkey（またはRedis OSS） | Celeryワーカー、セッション管理、およびBackend内FastMCP OAuth Proxyの複数タスク間状態共有に利用。 |
| **ストレージ** | 成果物・Dify・Langfuse・外部配布・テスト証跡 | Amazon S3 | 署名付きURL / POST Policyでクライアント直接アップロード・ダウンロード。外部配布用バケットは社内成果物用と完全分離。 |
| **AIモデル基盤** | LLM・Embedding・Rerank | 共通LiteLLM経由で利用（別部署管理） | 具体的なモデル基盤・ガードレール構成は共通LiteLLM管理部署へ要確認。将来的に環境分離する場合は各環境のAmazon Bedrock等へ切替可能。 |
| **監視・テスト・CI/CD** | ログ監視・閉域テスト・脆弱性管理 | **Amazon CloudWatch Logs + Amazon SNS** / AWS CodeBuild（VPC統合） / 共有Amazon ECR + Amazon Inspector / Secrets Manager | CloudWatch Logsへ全ログを一本化して監視・通知。Dev/StgのVPC内からPlaywright E2E・API・MCP認証テストを実行。 |

---

## 4. 詳細設計ドキュメント一覧（`architecture_references/`）

各領域の詳細な設計・ルール・設定値は、以下のテーマ別ドキュメントを参照してください。

| No. | 対象時期 | ドキュメント | 主な記載内容 |
| :---: | :---: | :--- | :--- |
| **01** | **今年度** | [アクセス制御・攻撃防御・ネットワーク設計](./architecture_references/01_security_and_network.md) | 社内システムのアクセス制御と認証使い分け、AWS WAFルール評価順序・多層防御、NAT Gateway構成、VPCエンドポイント一覧と選定理由 |
| **02** | **今年度**<br>（一部1月以降） | [Backend（FastAPI+FastMCP）・Dify（Web/API/MCP）連携設計](./architecture_references/02_backend_and_dify_integration.md) | Backend（ポート `8080`・`/mcp` マウント）のALBルール・`Host`経路ガード・2層認証認可ミドルウェア、Dify（`dify.` / `dify-api.` / `dify-mcp.`）のOAuth 2.1認証プロキシ・サブドメイン分割の懸念点・対策、Dify → Backend 一方向連携、Backend → Dify 遮断（※Backend外部MCP公開は1月以降） |
| **03** | **今年度**<br>（一部1月以降） | [データベース・非同期同期・ストレージ・Lambda設計](./architecture_references/03_data_storage_and_lambda.md) | RDS for PostgreSQL 論理DB分離（2インスタンス・4論理DB）、Outboxパターン＋SQS＋Lambdaによる非同期同期、S3バケット分離・署名付きURL、適宜実行Lambda 7種一覧（※非同期検索・Lambda全7種は1月以降） |
| **04** | **今年度** | [共通LiteLLM利用方針（別部署管理・環境分離切替）](./architecture_references/04_common_litellm_policy.md) | 別部署管理の共通LiteLLM利用方針・接続抽象化、共通利用が許容できない場合のDev / Stg / Prod環境分離への切替対策 |
| **05** | **今年度** | [テスト自動化・ブランチ戦略・誤適用防止パイプライン](./architecture_references/05_cicd_and_testing.md) | ブランチ戦略と環境昇格フロー、本番誤適用を防ぐ「4重ガード」、VPC統合 CodeBuildによる閉域テスト・Playwright E2E・MCP/Dify/一方向通信の回帰テスト項目 |
| **06** | **今年度** | [Dify・Langfuseマルチコンテナ運用・アップグレード戦略](./architecture_references/06_multicontainer_operations.md) | Dify・LangfuseのECSサービス分割、イメージダイジェスト固定・ECRミラーリング、安全なバージョンアップ5ステップ（※Langfuse分は来年度） |
| **07** | **今年度** | [ログ監視・アラート設計（CloudWatch Logs 一本化構成）](./architecture_references/07_logging_and_monitoring.md) | CloudWatch Logs一本化監視、ログ対象別の保持期間・コスト抑制方針、リアルタイム監視・アラート通知・横断調査 |
| **08** | **来年度** | [外部提供アプリ設計](./architecture_references/08_external_chat_app.md) | 外部顧客向けチャットアプリのアクセス制御・外部専用Cognito・内部Dify閉域接続、API連携によるSVG/Mermaid/SSEリッチ表示、安全なファイルダウンロード（方式A/B） |
| **09** | **来年度** | [Langfuse統合設計（LLMOps）](./architecture_references/09_langfuse_integration.md) | Dify・Backend・共通LiteLLM（要確認）のトレース連携系統、Dify → Backend間のトレース突合 |

---

## 5. 設計上の懸念点・リスクと対策まとめ

| 懸念点・リスク | 影響 | 対策 | 詳細 |
| :--- | :--- | :--- | :--- |
| **`dify-api.` サブドメインにCognitoの関門がない** | Web（`dify.`）とAPI（`dify-api.`）を別サブドメインにするとALBの認証Cookieが送られず、許可IP内からはDify自身の認証のみでAPIに到達できる。またCORS・Cookieドメイン設定が必要になる。 | IP制限＋WAF（レート制限含む）＋許可パス限定＋CORS制限＋Dify招待制ログイン。Cognito必須要件がある場合はコンソールAPIのみ `dify.` 同一ホストのパス振り分けに戻す。 | [02](./architecture_references/02_backend_and_dify_integration.md#22-サブドメイン分割に伴う懸念点と対策) |
| **Dify前段 OAuth 2.1 Auth Proxyの単一障害点・SSE遅延** | Dify自身はOAuth 2.1（Cognito JWT検証）を持たないため前段に `dify-auth-proxy` を配置する。Proxyの障害や同期実装によりREST API/MCPのストリーミングが停止・遅延する。 | Multi-AZ冗長化（Prodは2タスク以上）、全面 `async/await` ストリーミング中継、ElastiCacheによるOAuth Proxy状態共有、ALBアイドルタイムアウト300〜600秒。Dify APIキー/`server_code` はProxy内に隠蔽しクライアントへ非配布。 | [02](./architecture_references/02_backend_and_dify_integration.md#21-dify前段のoauth-21認証プロキシdify-auth-proxyとalb設計) |
| **Dify → Backend 連携の設定不備** | SSRFプロキシのACL誤設定で連携不能になる、または許可範囲が広すぎて内部の他サービスへ到達できる。 | Squid ACLは `idb-backend-api.internal:8080` のみ許可。サービスキーのallowlistで呼び出し可能なAPI/ツールを限定し、Backend → Dify方向はSGで遮断。CodeBuild回帰テストで双方向を検証。 | [02](./architecture_references/02_backend_and_dify_integration.md#3-dify--backend-一方向連携と-backend--dify-通信の禁止) |
| **Backend統合によるREST API誤露出・ワーカー競合** | ALB設定ミスで `/api/*` が外部露出したり、MCPの長時間SSEでREST APIが遅延する。 | ALB Priority 30遮断＋FastAPI側 `Host` ヘッダ経路ガード（`idb-backend-mcp.*` では `/mcp*`・OAuthパス以外を `404`、Difyサービスキー拒否）＋CodeBuild回帰テストで多層防御。全面 `async/await` 実装とし、必要時にECSサービス分離。 | [02](./architecture_references/02_backend_and_dify_integration.md#1-backendfastapi--fastmcp統合とalb認証認可ミドルウェア詳細設計) |
| **ALBのCognito認証とAPI/MCP通信の衝突** | ALB認証が `302 Redirect` を返しREST API/MCPクライアントが失敗する。 | `idb-backend-mcp.`、`dify-mcp.`、`dify-api.`（`/v1/*`）はALB認証オフとし、BackendはFastMCP 2層ミドルウェア、Difyは `dify-auth-proxy` でOAuth 2.1（Cognito Bearer JWT検証）を実施。 | [01](./architecture_references/01_security_and_network.md#1-社内開発組織向けシステムの実現方式と設定内容) |
| **別部署管理の共通LiteLLMにおける制約・負荷・変更影響** | 必要な設定（モデル・クォータ・連携等）がされない、他システム向けの設定変更影響が大きい、処理負荷が高くレスポンスが遅い等により要件を満たせない。 | 共通利用が許容できない状態になった場合、**共通LiteLLMから切り離し、Dev / Stg / Prodで環境ごとに分離した構成へ変更**する。あらかじめ接続先URL・APIキーを環境変数／Secrets Managerで抽象化し、迅速に切替可能とする。 | [04](./architecture_references/04_common_litellm_policy.md#2-共通利用が許容できない場合の対策dev--stg--prod-環境分離への切替) |
| **VPC LambdaからのRDS接続数枯渇・論理DB負荷競合** | 検索インデックス生成Lambda等の並列実行による接続上限到達、および `pgvector` / `pg_bigm` 負荷の波及。 | **Amazon RDS Proxy** 導入、Lambda同時実行数上限設定、論理DBごとのロール分離・`statement_timeout` 設定。負荷増大時にインスタンス分離。 | [03](./architecture_references/03_data_storage_and_lambda.md#1-rds-for-postgresql-インスタンス構成と論理db分離) |
| **コンテナイメージ・Lambda依存パッケージの脆弱性** | ホストOSはAWS管理だが、アプリ層・ベースイメージ内の脆弱性は利用者責任。 | 共有Amazon ECR + **Amazon Inspector** およびCIスキャンで継続検知・定期更新。 | [06](./architecture_references/06_multicontainer_operations.md#2-最新コミットイメージの固定とecrミラーリング手順) |
| **WAFマネージドルールによる開発作業の誤ブロック** | プロンプトやコード片送信時にWAFが誤検知する。 | Dev/StgでCountモード検証を行い、実害のあるサブルールのみスコープ調整。 | [01](./architecture_references/01_security_and_network.md#2-第三者からの攻撃を拒否するための多層防御設定) |
| **3環境完全分離による固定費増加** | Fargate・RDS・ElastiCache・NAT GW・VPCEが3倍近くになる。 | Dev環境は自動停止Lambdaで夜間・休日停止。Stg環境は通常時最小スペック＋ワーカー系Fargate Spot活用。 | [01](./architecture_references/01_security_and_network.md#33-vpcエンドポイントのコスト最適化とセキュリティ設計) |
