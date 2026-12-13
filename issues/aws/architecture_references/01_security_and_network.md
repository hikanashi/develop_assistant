# アクセス制御・攻撃防御・ネットワーク設計

> 上位ドキュメント: [AWS AI駆動開発システム アーキテクチャ設計書](../aws_ai_dev_architecture_design.md)

本ドキュメントは、社内向けシステムのアクセス制御と認証の実現方式、第三者攻撃に対する多層防御（AWS WAF等）、およびVPC内のNAT Gateway・VPCエンドポイント設計をまとめた詳細リファレンスです。外部提供アプリのアクセス制御・認証・閉域接続については [外部提供アプリ設計](./08_external_chat_app.md) を参照してください。

---

## 1. 社内（開発組織）向けシステムの実現方式と設定内容

1. **IP制限の二重防御（Security Group ＋ AWS WAF）**:
   * 開発組織のグローバルIP群を **Amazon VPC マネージドプレフィックスリスト** で一元管理し、社内用ALBのSecurity Group（HTTPS:443）の送信元をこのプレフィックスリストのみに限定する（L4防御）。
   * 社内用ALBにアタッチするAWS WAF（Regional Web ACL）でも同一の許可IP Setを設定する（L7防御）。
   * ※リモートワーク等がある場合は、固定グローバルIPを持つ社内VPNやAWS Client VPN経由でアクセスする運用とセットにする。
2. **Backend（FastAPI + FastMCP統合）における「MCP公開」と「REST API完全閉域化」の両立**:
   * FastMCPはBackend（FastAPI）に統合（マウント）し、ビジネスロジックやDB層（`idb_app_core` / `idb_app_search`）へ直接アクセスできる構造とする。
   * **REST API（`/api/*`）の閉域化（BFF構成）**: ブラウザから直接APIを叩く構成はとらず、Webアプリ（Next.js等のサーバーサイド／API Routes）を **BFF（Backend for Frontend）** とし、VPC内プライベート通信（ECS Service Connect：`backend-api.internal:8080`）経由でBackend REST APIを呼び出す。
   * **ポート分離**: Backendは **内部ポート `8080`**（REST API `/api/*` ＋ Dify向け内部MCP `/mcp`、Service Connect専用）と **公開ポート `8081`**（外部MCPクライアント向けMCP＋OAuthパス、社内ALB専用）を分離して待ち受ける。
   * **Security Group制御**: BackendのSecurity Groupは、内部ポート `8080` へは Frontend SG（REST API用）・`dify-ssrf-proxy` SG（Difyからのツール呼び出し用）・Dev/StgのCodeBuild SG（閉域テスト用）からのみ、公開ポート `8081` へは社内ALB SGからのみ通信を許可する。
   * **多層防御（ALB＋アプリ層ガード）**: 社内ALBのリスナールール（Priority 30）で `backend-mcp.` 向けの許可パス（`/mcp*` と OAuth 2.1 パス）以外をすべて `404` 遮断した上で、FastAPI側でもポート単位のパス制限ミドルウェア（`8081` では `/api/*` を提供しない）と本番での `/docs`・`/openapi.json` 無効化を併用する。
3. **Cognito認証の使い分け（ブラウザ vs API / MCP）**:
   * **Web画面（`app.`, `dify.`, `langfuse.`）**: ALBリスナールールで「Cognitoで認証」を有効化し、未認証ブラウザをCognitoログイン画面へ `302 Redirect` する。
   * **Backend MCP（`backend-mcp.`）**: ALBの組み込みCognito認証はCookieベースのためBearerトークンを検証できず、MCPクライアントは `302 Redirect` を処理できない。そのためALBのCognito認証は**オフ**とし、**ALBのパス・ヘッダ制御（簡易ガード）＋FastMCPの2層認証・認可ミドルウェア**でOAuth 2.1（RFC 9728）準拠のJWT検証を強制する（詳細は [Backend・Dify連携設計](./02_backend_and_dify_integration.md) を参照）。
   * **Dify REST API（`dify-api.` の `/v1/*`）および Dify MCPサーバー（`dify-mcp.`）**: ブラウザ以外のクライアントはALBのCookieベースCognito認証（`302 Redirect`）を処理できず、Dify本体もOAuth 2.1（Cognito JWT検証）をネイティブに持たない。そのためALBのCognito認証は**オフ**とし、Dify前段に配置した **`dify-auth-proxy`（OAuth 2.1 Auth Proxy）** でCognito Bearer JWT検証・認可を行った上で、Dify APIキーまたは内部 `/mcp/server/{server_code}/mcp` へ変換して転送する（詳細は [Backend・Dify連携設計](./02_backend_and_dify_integration.md) を参照）。
   * **Dify Console API（`dify-api.` の `/console/api/*` 等）**: Dify Web（`dify.`）からのクロスオリジンXHRとなり、ALBのCognito認証Cookie（ホスト単位で発行）が送られず `302` がCORSエラーになるため、ALBのCognito認証は**オフ**とし、**IP制限＋WAF＋Dify自身のログイン認証＋CORS制限**で保護する（詳細は [Backend・Dify連携設計](./02_backend_and_dify_integration.md) を参照）。
4. **Dify → Backend の一方向連携**:
   * `dify-api` からBackendへは、VPC内のService Connect経由で内部ポート `8080` の REST API（カスタムツール / HTTPリクエストノード）および内部MCP（MCPツール）を呼び出す。
   * BackendからDifyへの通信は行わない（Backend SGのアウトバウンド、およびDify系SGのインバウンドの両方で遮断。詳細は [Backend・Dify連携設計](./02_backend_and_dify_integration.md) を参照）。

---

## 2. 第三者からの攻撃を拒否するための多層防御設定

### AWS WAF ルール評価順序（社内用・外部用共通）

| Priority | ルール名 / 内容 | 条件 | アクション | 目的 |
| :---: | :--- | :--- | :---: | :--- |
| **1** | **許可IP以外の全遮断** | **NOT** (許可IP Setに一致) | **Block** | 第三者IPからのリクエストを最速・最小コストで完全拒否。 |
| **2** | **レート制限 (Rate-based)** | 同一IPからの5分間リクエスト数が閾値超過 | **Block** | 許可IP内からのブルートフォース、DoS、暴走スクリプトを遮断。 |
| **3** | **AWSマネージドルール（共通）** | `AWSManagedRulesCommonRuleSet` | **Block** | XSS、パス・トラバーサル等の一般的なWeb攻撃を遮断。 |
| **4** | **AWSマネージドルール（不正入力）** | `AWSManagedRulesKnownBadInputsRuleSet` | **Block** | Log4j等の既知の脆弱性エクスプロイトを遮断。 |
| **5** | **AWSマネージドルール（SQLi）** | `AWSManagedRulesSQLiRuleSet` | **Block** | SQLインジェクション攻撃を遮断。 |
| **Default** | デフォルトアクション | 上記すべてを通過 | **Allow** | Priority 1で非許可IPは全遮断済みのため、正規IPかつ無害な通信のみ通過。 |

> **WAF誤検知対策**: プロンプトやコード片・JSON送信時に `SizeRestrictions_BODY` 等が誤ブロックする場合があるため、Dev/Stg環境で該当サブルールをCountモードで事前検証し、必要に応じてスコープ調整を行う。

### その他の多層防御設定

* **DDoS・通信保護**: AWS Shield Standard、TLS 1.3 / 1.2以上の強制、セキュリティヘッダ（HSTS, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, CSP）付与。
* **Cognito Threat Protection**: MFA必須化、漏洩パスワードの自動ブロック、連続ログイン失敗時のアカウントロックアウトを有効化。
* **ログ監視・脅威検知**: WAFログ・ALBログ・CloudFrontログ・CloudTrail・アプリログは **Amazon CloudWatch Logs** へ集約し、メトリクスフィルター／ログアラームおよび **Amazon GuardDuty** からの検知を **Amazon SNS** 経由で即時通知する（詳細は [ログ監視・アラート設計](./07_logging_and_monitoring.md) を参照）。

---

## 3. ネットワーク設計（NAT Gateway・VPCエンドポイント）

プライベートサブネットに配置されたECS Fargate・Lambda・CodeBuildから、AWSサービス・別部署管理の共通LiteLLM・必要最小限の外部エンドポイントへ安全かつ低コストに接続するためのネットワーク設計を以下に定義します。

### 3.1 NAT Gateway の構成と選定理由

VPCエンドポイントを活用しても、**Amazon CognitoのパブリックOIDC/JWKSエンドポイント（JWT検証用）**や、**Dev/StgのCodeBuildからInternet-facing ALB / CloudFrontへのE2Eテスト通信**、外部Webhook連携等にはアウトバウンドのインターネット経路が必要となるため、NAT Gatewayを配置します。

| 環境 | 配置構成（AZ数） | 選定理由・設計ポイント |
| :--- | :--- | :--- |
| **Prod（本番）** | **Multi-AZ（2台：各AZに1台）** | 片系AZ障害時の自動フェイルオーバー（高可用性）を確保し、AZ間データ転送料金の発生を防ぐ。 |
| **Stg（検証）** | **Single-AZ（1台）** | 固定費を半減しつつ、割り当てた固定Elastic IPをStgのWAF IP SetへIaCで自動登録し、CodeBuildからのPlaywright E2Eテスト経路として利用する。 |
| **Dev（開発）** | **Single-AZ（1台）** | コスト優先で1台構成。固定Elastic IPをDevのWAF IP SetへIaCで自動登録し、CodeBuildからのAPI/MCPスモークテスト経路として利用する。 |

### 3.2 VPCエンドポイント一覧と選定理由

AWSサービス等への通信をインターネット経由にせず閉域化し、あわせてNAT Gatewayのデータ処理料金（GB課金）を削減するため、以下のVPCエンドポイントを配置します。

| 種別 | サービス名（エンドポイント） | 優先度 | 選定理由・対象トラフィック |
| :--- | :--- | :---: | :--- |
| **Gateway型（無料）** | **Amazon S3**<br>`com.amazonaws.{region}.s3` | **全環境 必須** | **無料**で利用可能。成果物ファイル・Difyアップロード・外部提供アプリ配布・Langfuse・テストレポート、さらに**ECRのイメージレイヤー取得**（実体はS3）の大量トラフィックを閉域化し、NAT Gateway課金を大幅削減。 |
| **Interface型（有料）** | **共通LiteLLM向け接続（要確認）** | **接続方式次第** | 別部署管理の共通LiteLLMの接続仕様（PrivateLink / VPC Peering / HTTPS経由等）は現時点で未確定のため、管理部署へ確認の上で必要に応じVPCエンドポイントまたはNAT経由経路を設定する。 |
| **Interface型（有料）** | **Amazon Bedrock Runtime**<br>`com.amazonaws.{region}.bedrock-runtime` | **任意**（環境分離時・直接利用時） | 各環境から直接Bedrock（Embedding・LLM等）を呼び出す場合、または共通LiteLLMからDev / Stg / Prodの個別構成へ切り替えた場合に配置し、推論通信を閉域化。 |
| **Interface型（有料）** | **Secrets Manager**<br>`com.amazonaws.{region}.secretsmanager` | **全環境 必須** | ECSタスク・Lambda・CodeBuildがDBパスワード、Dify/LiteLLM Virtual Key、テスト用認証情報を取得する通信を閉域化。 |
| **Interface型（有料）** | **Amazon ECR (API / DKR)**<br>`com.amazonaws.{region}.ecr.api`<br>`com.amazonaws.{region}.ecr.dkr` | **Prod 必須**<br>（Dev/Stg推奨） | FargateタスクやCodeBuildが共有プライベートECRからコンテナイメージをPullする通信を閉域化。Dify・Langfuse・Playwright等の大容量イメージ取得によるNAT課金を回避。 |
| **Interface型（有料）** | **CloudWatch Logs**<br>`com.amazonaws.{region}.logs` | **Prod 必須**<br>（Dev/Stg任意） | 全Fargateコンテナ・Lambda・CodeBuildからの大量のアプリログ送信を閉域化し、NAT Gatewayのデータ処理料金を削減。 |
| **Interface型（有料）** | **Amazon SQS**<br>`com.amazonaws.{region}.sqs` | **Prod 推奨**<br>（Dev/Stg任意） | OutboxリレーLambda・検索インデックス生成Lambda・フルリビルド処理のメッセージ送受信を閉域化。 |
| **Interface型（有料）** | **AWS STS**<br>`com.amazonaws.{region}.sts` | **Prod 推奨**<br>（Dev/Stg任意） | ECSタスクロール・Lambda実行ロールの一時認証情報取得通信を閉域化。 |
| **Interface型（有料）** | **AWS KMS**<br>`com.amazonaws.{region}.kms` | **任意**（厳格要件時） | S3やSecrets ManagerのSSE-KMS暗号化・復号呼び出しを閉域化。セキュリティポリシーで完全閉域が求められる場合に配置。 |

### 3.3 VPCエンドポイントのコスト最適化とセキュリティ設計

* **環境別の配置最適化**:
  * Interface型エンドポイントは「1エンドポイント × 1 AZあたり月額約10ドル（東京リージョン目安）」の固定費がかかるため、**Prodは2 AZ配置**で可用性を確保し、**Dev/Stgは1 AZ配置**（またはS3・Secrets Manager等のみエンドポイント化し、その他はNAT Gateway経由）とすることで固定費を抑える。
* **プライベートDNSの有効化**:
  * すべてのInterface型エンドポイントで「プライベートDNS名を有効化」を設定し、アプリケーション側のコードやSDKのエンドポイントURLを変更せずに透過的に閉域接続させる。
* **エンドポイントポリシーとSecurity Groupによる最小権限**:
  * Interface型エンドポイントのSecurity Groupは、VPC内のECSタスク・Lambda・CodeBuildからのHTTPS（443）通信のみを許可する。
  * S3やECRのエンドポイントポリシーで、自社AWSアカウント（またはAWS Organizations配下）のリソースへのアクセスのみを許可し、VPC内からの意図しない外部バケット・外部レジストリへのデータ持ち出しを防止する。
