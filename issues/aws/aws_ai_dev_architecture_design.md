# AWS AI駆動開発システム アーキテクチャ設計書

本ドキュメントは、社内向けAI駆動開発基盤（Webアプリ・FastAPI/FastMCP統合バックエンド・Dify 1.21.0・Langfuse）、3環境共通のAIゲートウェイ（LiteLLM）、および外部顧客向けチャットアプリをAWS上に構築するためのアーキテクチャ設計、アクセス制御・セキュリティ要件、テスト自動化・デプロイパイプライン、ログ監視・運用・アップグレード戦略をまとめたものです。

---

## 1. システム概要・基本方針

* **完全な環境分離と共有基盤の明確化**: 開発（Dev）・検証（Stg）・本番（Prod）の3環境を、AWSアカウント（AWS Organizations）、VPC、ALB、ECSクラスター、Cognito User Poolを含む全リソース単位で完全に分離し、本番同等のテストと誤適用防止を構造的に担保する。一方、コンテナ配信基盤（共有ECR）とAIモデルゲートウェイ（**共通LiteLLM Proxy**）は **共有AWSアカウント（Shared Account）** に集約し、AWS PrivateLink経由の一方向閉域接続と環境別ユーザー（Virtual Key）分離で安全に運用する。
* **OS脆弱性対応のAWS委任（Fargate / Lambda統一）**: 社内向け常駐基盤（Webアプリ・Backend(FastAPI+FastMCP統合)・Dify・Langfuse・共有LiteLLM等）はすべて **Amazon ECS on Fargate** で統一し、イベント駆動・定期実行処理および外部提供アプリは **AWS Lambda（Lambda Web Function含む）** を採用する。ホストOSやカーネルのパッチ管理・脆弱性対応をAWSに委任し、運用負荷を最小化する。
* **厳格なアクセス制御と多層防御**: 社内向けシステムは「開発組織のグローバルIPのみ許可＋Cognito認証必須」、BackendのREST API（`/api/*`）は「VPC閉域内のみ許可（同一コンテナ内のMCP経路のみALB経由でパス限定公開）」、外部提供アプリは「開発組織＋指定外部顧客のグローバルIPのみ許可＋独立した外部用Cognito認証必須（内部の `dify-api` のみへ最小権限で閉域接続）」とし、AWS WAF等により第三者からの攻撃を多層で遮断する。
* **将来スケールを見据えたDB分離**: RDS for PostgreSQL内で論理データベース（DB名）を用途別に分割し、将来の負荷増大時にインスタンス分離しやすい構造とする。
* **LLMOps・監視と品質保証**: Langfuseによるトレース・コスト可視化、**Amazon CloudWatch Logs（＋SNS通知）による一元的なログ監視**、および AWS CodeBuild（VPC統合）による単体テスト・Playwright全サービス結合E2EテストをCI/CDパイプラインに組み込む。

---

## 2. アクセス制御・ネットワーク境界・攻撃防御設計

各個別機能の設計前提となる、アクセス制御・認証・第三者攻撃防御の実現方式と設定内容を以下に定義します。

### 2.1 全体アクセス制御の境界設計

エントリーポイントを「社内（開発組織）向け」と「外部提供アプリ向け」で完全に分離し、BackendのREST API（`/api/*` 等）には外部公開口を一切持たせません。

| 対象システム | 公開範囲（許可IP） | エントリーポイント | 認証方式（Cognito） |
| :--- | :--- | :--- | :--- |
| **Webアプリ** (`app.`) | 開発組織グローバルIPのみ | 社内用 Internet-facing ALB + WAF | **ALBのCognito認証**（社内用User Pool） |
| **Dify Web** (`dify.`) | 開発組織グローバルIPのみ | 社内用 Internet-facing ALB + WAF | **ALBのCognito認証**（社内用User Pool） |
| **Langfuse Web** (`langfuse.`) | 開発組織グローバルIPのみ | 社内用 Internet-facing ALB + WAF | **ALBのCognito認証**（社内用User Pool） |
| **Backend MCP** (`mcp.`)<br>※FastAPI内FastMCPマウント | 開発組織グローバルIPのみ | 社内用 Internet-facing ALB + WAF<br>（`/mcp*`・OAuthパスのみ許可、他は `404` 遮断） | **OAuth 2.1 / Bearer JWT検証**（社内用User Pool） |
| **Backend REST API** (`/api/*`)<br>※FastAPI内 | **閉域内（VPC内）のみ** | **外部公開なし**（ECS Service Connect / Internal ALB） | VPC内通信＋アプリ層JWT/権限検証 |
| **外部提供アプリ** (`chat-ext.`) | 開発組織IP **＋ 指定外部顧客IP** | 外部用 CloudFront + WAF → VPC内 Lambda Web Function | **外部用Cognito認証**（外部用User Poolで完全分離） |

### 2.2 社内（開発組織）向けシステムの実現方式と設定内容

1. **IP制限の二重防御（Security Group ＋ AWS WAF）**:
   * 開発組織のグローバルIP群を **Amazon VPC マネージドプレフィックスリスト** で一元管理し、社内用ALBのSecurity Group（HTTPS:443）の送信元をこのプレフィックスリストのみに限定する（L4防御）。
   * 社内用ALBにアタッチするAWS WAF（Regional Web ACL）でも同一の許可IP Setを設定する（L7防御）。
   * ※リモートワーク等がある場合は、固定グローバルIPを持つ社内VPNやAWS Client VPN経由でアクセスする運用とセットにする。
2. **Backend（FastAPI + FastMCP統合）における「MCP公開」と「REST API完全閉域化」の両立**:
   * FastMCPはBackend（FastAPI）に統合（マウント）し、ビジネスロジックやDB層（`app_core` / `app_search`）へ直接アクセスできる構造とする。
   * **REST API（`/api/*`）の閉域化（BFF構成）**: ブラウザから直接APIを叩く構成はとらず、Webアプリ（Next.js等のサーバーサイド／API Routes）を **BFF（Backend for Frontend）** とし、VPC内プライベート通信（ECS Service Connect / Internal ALB）経由でBackend REST APIを呼び出す。
   * **Security Group制御**: BackendのSecurity Groupは、Frontend SG（REST API用）、Dev/StgのCodeBuild SG（閉域テスト用）、および社内ALB SG（MCPパス限定）からの通信のみを許可する。
   * **多層防御（ALB＋アプリ層ガード）**: 社内ALBのリスナールール（Priority 30）で `mcp.` 向けの許可パス（`/mcp*` と OAuth 2.1 パス）以外をすべて `404` 遮断した上で、FastAPI側でも `Host` ヘッダに基づくパス制限ミドルウェア（またはポート分離：REST `8000` / MCP `8001`）と本番での `/docs`・`/openapi.json` 無効化を併用する。
3. **Cognito認証の使い分け（ブラウザ vs MCP）**:
   * **Web画面（`app.`, `dify.`, `langfuse.`）**: ALBリスナールールで「Cognitoで認証」を有効化し、未認証ブラウザをCognitoログイン画面へ `302 Redirect` する。
   * **MCP（`mcp.`）**: ALBの組み込みCognito認証はCookieベースのためBearerトークンを検証できず、MCPクライアントは `302 Redirect` を処理できない。そのためALBのCognito認証は**オフ**とし、**ALBのパス・ヘッダ制御（簡易ガード）＋FastMCPの2層認証・認可ミドルウェア**でOAuth 2.1（RFC 9728）準拠のJWT検証を強制する（詳細は第6章を参照）。

### 2.3 外部提供アプリ（Lambda Web Function → 内部Dify接続）の実現方式と設定内容

1. **IP制限とWAFバイパス防止**:
   * `Route 53` → `CloudFront` (+ `AWS WAF (Global / us-east-1)`) → `Lambda Function URLs`（VPC内配置のLambda Web Function）の構成とする。
   * 外部用WAFのIP Setには「開発組織のグローバルIP」＋「指定した外部顧客のグローバルIP」のみを登録し、顧客IP変更時はIaCパラメータ（PRレビュー＋承認）で更新する。
   * Lambda Function URLへの直接アクセス（WAFバイパス）を防ぐため、CloudFrontのカスタムオリジンヘッダにSecrets Manager管理のシークレットトークン（例：`X-Origin-Verify`）を付与し、Lambda側で不一致リクエストを `403` で即時拒否する（またはCloudFront OAC＋`AWS_IAM`認証を採用）。
2. **外部提供アプリ専用のCognito認証（User Pool完全分離）**:
   * 社内用とは完全に独立した**外部提供アプリ専用のCognito User Pool**を作成する。これにより、万が一外部顧客アカウントが漏洩しても社内システム（Issuerが異なる）へのアクセスを構造的に不可能にする。
   * セルフサインアップは無効化し、管理者が作成したアカウントのみログイン可能とする。コールバックURLは外部提供アプリのドメインのみに限定し、Lambda Web Function側でOIDCログインを必須化する。
3. **内部Dify（`dify-api`）への最小権限閉域接続**:
   * Lambda Web Functionを各環境（Dev / Stg / Prod）のプライベートサブネットに配置し、**VPC内閉域通信で内部の `dify-api` へ接続**する。
   * **Security Groupの最小権限化**: Lambda Web FunctionのSGからは **`dify-api` の特定ポートのみ**（およびS3 Gateway VPCE）へアウトバウンド通信を許可し、Backend・RDS・ElastiCache・他コンテナへの到達を構造的に遮断する。
   * **専用APIキーの分離**: Lambdaへ注入するDify APIキーは「外部顧客向けチャットフロー専用アプリ」のキーのみに限定し、社内ワークフローや内部ナレッジベースへアクセスできないようにする。

### 2.4 第三者からの攻撃を拒否するための多層防御設定

#### AWS WAF ルール評価順序（社内用・外部用共通）
| Priority | ルール名 / 内容 | 条件 | アクション | 目的 |
| :---: | :--- | :--- | :---: | :--- |
| **1** | **許可IP以外の全遮断** | **NOT** (許可IP Setに一致) | **Block** | 第三者IPからのリクエストを最速・最小コストで完全拒否。 |
| **2** | **レート制限 (Rate-based)** | 同一IPからの5分間リクエスト数が閾値超過 | **Block** | 許可IP内からのブルートフォース、DoS、暴走スクリプトを遮断。 |
| **3** | **AWSマネージドルール（共通）** | `AWSManagedRulesCommonRuleSet` | **Block** | XSS、パス・トラバーサル等の一般的なWeb攻撃を遮断。 |
| **4** | **AWSマネージドルール（不正入力）** | `AWSManagedRulesKnownBadInputsRuleSet` | **Block** | Log4j等の既知の脆弱性エクスプロイトを遮断。 |
| **5** | **AWSマネージドルール（SQLi）** | `AWSManagedRulesSQLiRuleSet` | **Block** | SQLインジェクション攻撃を遮断。 |
| **Default** | デフォルトアクション | 上記すべてを通過 | **Allow** | Priority 1で非許可IPは全遮断済みのため、正規IPかつ無害な通信のみ通過。 |

> **WAF誤検知対策**: プロンプトやコード片・JSON送信時に `SizeRestrictions_BODY` 等が誤ブロックする場合があるため、Dev/Stg環境で該当サブルールをCountモードで事前検証し、必要に応じてスコープ調整を行う。

#### その他の多層防御設定
* **DDoS・通信保護**: AWS Shield Standard、TLS 1.3 / 1.2以上の強制、セキュリティヘッダ（HSTS, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, CSP）付与。
* **Cognito Threat Protection**: MFA必須化、漏洩パスワードの自動ブロック、連続ログイン失敗時のアカウントロックアウトを有効化。
* **AI攻撃防御**: 外部提供アプリが呼び出すDifyチャットフローの前後で **Amazon Bedrock Guardrails** を適用し、プロンプトインジェクションや内部機密抽出を遮断。
* **ログ監視・脅威検知**: WAFログ・ALBログ・CloudFrontログ・CloudTrail・アプリログは **Amazon CloudWatch Logs** へ集約し、メトリクスフィルター／ログアラームおよび **Amazon GuardDuty** からの検知を **Amazon SNS** 経由で即時通知する（詳細は第11章を参照）。

---

## 3. AWSサービス全体構成

| レイヤー | コンポーネント / 用途 | 推奨AWSサービス・構成 | 設計ポイント |
| :--- | :--- | :--- | :--- |
| **エッジ / DNS / 証明書** | DNS・TLS・WAF | Route 53 / ACM（環境別ワイルドカード証明書1枚） / AWS WAF | 環境ごとにワイルドカード証明書（無料）を発行（`*.example.com`, `*.stg.example.com`, `*.dev.example.com`）。 |
| **ルーティング / 認証** | 社内向けエントリーポイント | 社内用ALB + AWS WAF + Amazon Cognito（社内用） | 開発組織IPのみ許可。ホストベースルーティングで各サブドメインへ振り分け。 |
| **コンピューティング（社内・常駐）** | Frontend / Backend (FastAPI + FastMCP統合) / Dify 1.21.0 / Langfuse | Amazon ECS on Fargate（プライベートサブネット） | OS脆弱性対応をAWSへ委任。**ECSクラスターはDev / Stg / Prodで3つに完全分離**（追加コストなし）。 |
| **コンピューティング（社内・適宜実行）** | 検索インデックス生成 / Outboxリレー / Cognito同期 / S3後処理 / 運用バッチ | AWS Lambda（+ Amazon SQS / EventBridge Scheduler） | イベント駆動・定期実行タスクをサーバーレス化。 |
| **コンピューティング（社外）** | 外部顧客向けチャットアプリ | CloudFront + AWS WAF + VPC内 AWS Lambda Web Function + Cognito（外部用） | Response Streaming有効化でSSEストリーミング応答に対応。VPC内閉域で内部 `dify-api` のみへ接続。 |
| **共有AIゲートウェイ（3環境共通）** | LiteLLM Proxy（3環境共通・ユーザー分離） | **共有AWSアカウント（Shared Account）**: ECS on Fargate（Multi-AZ）+ 専用RDS PostgreSQL + NLB / **AWS PrivateLink** | 各環境からPrivateLink経由で一方向閉域接続。Team/User/Virtual Keyで環境・用途別に完全分離し、RPM/TPM・予算上限を制御。 |
| **データベース** | 構造化データ・全文検索・ベクトル検索 | Amazon RDS for PostgreSQL（`pgvector`, `pg_bigm` 有効） + Amazon RDS Proxy | 論理DBを分離配置（`app_core`, `app_search`, `dify_core`, `dify_vector`, `langfuse_core`）。Lambda接続枯渇対策にRDS Proxyを配置。 |
| **分析DB（Langfuse用）** | トレース・メトリクス保存 | ClickHouse（ECS on Fargate + EFS/EBS または ClickHouse Cloud PrivateLink） | Langfuse v3以降のトレース基盤。TTL設定を併用。 |
| **キャッシュ / ブローカー** | Dify・Langfuse・Backend(FastMCP)のキュー／状態共有 | Amazon ElastiCache for Valkey（またはRedis OSS） | Celeryワーカー、セッション管理、およびBackend内FastMCP OAuth Proxyの複数タスク間状態共有に利用。 |
| **ストレージ** | 成果物・Dify・Langfuse・外部配布・テスト証跡 | Amazon S3 | 署名付きURL / POST Policyでクライアント直接アップロード・ダウンロード。外部配布用バケットは社内成果物用と完全分離。 |
| **AIモデル基盤** | LLM・Embedding・Rerank | Amazon Bedrock（+ Bedrock Guardrails） | 共有アカウント内のVPCエンドポイント（PrivateLink）経由で共通LiteLLMから閉域接続。 |
| **監視・テスト・CI/CD** | ログ監視・閉域テスト・脆弱性管理 | **Amazon CloudWatch Logs + Amazon SNS** / AWS CodeBuild（VPC統合） / 共有Amazon ECR + Amazon Inspector / Secrets Manager | まずはCloudWatch Logsへ全ログを一本化して監視・通知。Dev/StgのVPC内からPlaywright E2E・API・MCP認証テストを実行。 |

---

## 4. データベース・非同期同期・ストレージ設計

### RDS for PostgreSQL 論理DB分離
将来的なインスタンス分離を容易にするため、論理DB名およびDBユーザー（ロール）を用途ごとに分離します。

1. `app_core`: Webアプリ本体の業務データ、成果物メタデータ、ユーザー・権限テーブル（Cognito `sub` / `group` 同期先）、`outbox_events` テーブル。
2. `app_search`: 全文検索（`pg_bigm`）およびベクトル検索（`pgvector`）専用DB。
3. `dify_core`: Dify 1.21.0のアプリケーション・ワークフロー定義用DB。
4. `dify_vector`: Difyのナレッジベース（ハイブリッド検索）用ベクトルDB。
5. `langfuse_core`: Langfuseのメタデータ・プロジェクト設定用DB。

### 非同期DB同期（Outboxパターン + SQS + Lambda）
* `app_core` への成果物保存と同一トランザクションで `outbox_events` テーブルへ同期イベントを記録します。
* **OutboxリレーLambda** が未処理イベントをSQSへ投入し、**検索インデックス生成Lambda** がテキスト抽出・Embedding生成（共通LiteLLMまたはBedrock VPCE経由）を行い、`app_search` へ冪等にUPSERTします。

### S3ファイル連携
* 社内成果物用・Difyアップロード用・外部提供アプリ配布用・Langfuse用・テストレポート用でバケットを分離します。
* クライアントからのアップロード・ダウンロードは、Backend（FastAPI）が権限検証後に短命な**署名付きURL**または**POST Policy**（サイズ上限・Content-Type・プレフィックス制限付き）を発行して直接S3と通信させます。

---

## 5. 適宜実行するAWS Lambda一覧（イベント駆動・バッチ処理）

| Lambda関数名（役割） | トリガー | 主な処理内容 | VPC配置 | 設計上のポイント |
| :--- | :--- | :--- | :---: | :--- |
| **1. 検索インデックス生成** | Amazon SQS | `app_core` 更新イベントを受け、チャンク分割・Embedding生成を行い `app_search` へ冪等にUPSERT。 | 必須 | 同時実行数上限（Reserved Concurrency）設定＋RDS Proxy経由接続。 |
| **2. Outboxリレー** | EventBridge Scheduler（1分間隔等） | `outbox_events` から未送信イベントを読み取りSQSへバッチ投入。 | 必須 | 重複実行防止のため同時実行数を `1` に制限。 |
| **3. S3アップロード後処理** | S3 Event Notifications | アップロード完了時のファイル検証・メタデータ抽出・`app_core` 更新・検索同期イベント発行。 | 必須 | 想定外ファイル形式やサイズ異常の検知・隔離。 |
| **4. Cognitoユーザー/グループ同期** | Cognitoトリガー（Post Confirmation / Pre Token Generation） | Cognitoの `sub` と `cognito:groups` を `app_core` の権限テーブルへ自動同期。 | 必須 | ログイン遅延防止のためRDS Proxy経由で軽量UPSERT。 |
| **5. 検索DBフルリビルド起動** | 手動実行 / EventBridge | モデル変更時や障害復旧時に `app_core` の対象IDをSQSへファンアウト投入し並列再構築。 | 必須 | Lambdaの15分制限を回避するためSQSへ分散投入。 |
| **6. Dev環境 自動停止/起動** | EventBridge Scheduler（夜間・休日） | Dev環境のECSタスク数を `0` に変更しRDSを自動停止（翌営業日朝に自動起動）。 | 不要 | 3環境完全分離の固定費を大幅削減。 |
| **7. 運用・クリーンアップバッチ** | EventBridge Scheduler（日次/週次） | 未完了アップロードファイルや処理済み `outbox_events` の削除、定期RAG評価ジョブ起動。 | 処理による | DB肥大化とストレージコスト増を防止。 |

---

## 6. Backend（FastAPI + FastMCP統合）・外部提供アプリ・共通LiteLLM・Langfuse設計

### 6.1 Backend（FastAPI + FastMCP統合）とALB・認証認可ミドルウェア詳細設計

FastMCPをBackend（FastAPI）に統合（マウント）し、**① 閉域REST API（`/api/*`：Frontend BFF向け）** に加えて、**② Git管理されたSkills配信（MCP Resources / Prompts）**、**③ バックエンドTools（DB/検索/S3署名URLへ直接アクセス）**、**④ Dify連携Tools（閉域Dify API呼び出しアダプター）** を単一サービスで提供します。Dify APIキーはSecrets ManagerからBackendへ注入し、クライアント側へ完全に隠蔽します。

#### ① ALBリスナールール設計（`mcp.{env}.example.com` → Backend TG）
ALBの固定レスポンス（Fixed Response）には `WWW-Authenticate` ヘッダを付与できない制約があるため、OAuth 2.1の自動ディスカバリ（RFC 9728）を妨げず、かつ同一コンテナ内の `/api/*` を外部から完全に遮断するよう以下のPriority順でルーティングします。

| Priority | 条件（Host ＋ Path ＋ Header） | アクション | 意図・役割 |
| :---: | :--- | :--- | :--- |
| **10** | Host: `mcp.{env}.example.com`<br>Path: `/.well-known/*`, `/authorize`, `/auth/callback`, `/token`, `/register`, `/consent` | **Forward** → Backend TG | OAuth 2.1のメタデータ配信とCognitoプロキシのハンドシェイク通信を許可（Bearerトークンなし）。 |
| **20** | Host: `mcp.{env}.example.com`<br>Path: `/mcp*`<br>Header: `Authorization` が `Bearer *` に一致 | **Forward** → Backend TG | 認証済みMCP通信の本線。FastMCP側でJWT署名・有効期限・スコープを厳格に検証。 |
| **25** | Host: `mcp.{env}.example.com`<br>Path: `/mcp*`（Bearerなし） | **Forward** → Backend TG<br>*(※事前ディスカバリ前提ならFixed `401`も可)* | FastMCPから `401` ＋ `WWW-Authenticate` ヘッダを返させ、クライアントのOAuth 2.1自動ログインを起動する。 |
| **30** | Host: `mcp.{env}.example.com`<br>Path: `/*`（上記以外の全パス） | **Fixed Response** `404`（または `403`） | **同一コンテナ内の `/api/*`, `/docs`, `/openapi.json`, `/health` 等への外部アクセスをALB層で完全遮断。** |

* **ALBタイムアウト設定**: Difyワークフロー呼び出しやStreamable HTTP / SSE接続の切断を防ぐため、ALBアイドルタイムアウトを **300〜600秒** に延長する。

#### ② FastAPI / FastMCP側の防御・2層認証認可・運用設計
1. **アプリ層での経路ガード（多層防御）**:
   * `Host` ヘッダが `mcp.*` の場合は許可パス（`/mcp*`・OAuthパス）以外をFastAPI側でも `404` 拒否するミドルウェアを配置（またはポート分離：REST `8000` / MCP `8001` を採用）。
   * Prod（および必要に応じてStg）環境では `docs_url=None, redoc_url=None, openapi_url=None` とし、API仕様の露出を防止。
2. **第1層：認証（`AWSCognitoProvider` / OAuth Proxy）**:
   * `/.well-known/oauth-protected-resource` の自動公開、未認証時の `401`＋`WWW-Authenticate` 返却、毎リクエストの **JWT検証**（Cognito JWKS署名、`exp`、`iss`、必須スコープ）を担当。
   * **複数Fargateタスク間の状態共有**: OAuth Proxyが保持するクライアント登録・PKCE一時状態をコンテナのインメモリに置くとタスク跨ぎで認証失敗するため、**Amazon ElastiCache（Valkey/Redis）を `client_storage` として指定**する（Backend SG → ElastiCache SG を許可）。
3. **第2層：認可・DB権限・監査（カスタムミドルウェア `CognitoAuthzMiddleware`）**:
   * **デフォルト拒否（Fail-Closed）**: `on_call_tool` / `on_list_tools` で検証済みトークン（`sub`）が取得できない場合は即座に拒否。
   * **RBAC / ABAC強制**: `cognito:groups` と `scope` に基づきツール実行可否を判定し、`sub` / `groups` をツール実行コンテキストへ注入して `app_core` / `app_search` の成果物権限フィルタ（WHERE句）を強制。
   * **監査・トレース**: ツール呼び出しごとに `sub`・`groups`・ツール名をCloudWatch LogsおよびLangfuseへ記録。
4. **非同期実装と将来のサービス分離**:
   * MCP側の長時間SSE・Dify待機がREST APIのワーカーを枯渇させないよう、DB（Psycopg 3非同期）およびHTTPクライアント（`httpx.AsyncClient`）は全面的に `async/await` でノンブロッキング実装とする。
   * 将来的にMCPとREST APIの負荷特性が大きく分かれた場合は、同一コードベース・同一ECRイメージのままECSサービスのみ `backend-api` と `backend-mcp` に分離可能な構造を維持する。

#### ③ Cognito側の必須設定（MCP連携用）
* **Resource Server登録**: Cognitoドメインにリソースサーバーを作成し、**Resource Server Identifier を `https://mcp.{env}.example.com/mcp` と完全一致**させる。
* **コールバックURL**: Cognitoアプリクライアントの許可コールバックURLに `https://mcp.{env}.example.com/auth/callback` を登録する。

### 6.2 外部顧客向けチャットアプリ設計（API連携型・内部Dify接続・安全な描画＆ダウンロード）

#### ① 採用方式：API連携型（`iframe` 非採用の理由）
社内Dify（`dify.{env}.example.com`）は開発組織IP限定＋社内Cognito認証＋`X-Frame-Options: DENY` で保護されているため、外部提供アプリへの `iframe` 埋め込みは行わず、**Lambda Web Function（軽量チャットUI＋BFF）からVPC内閉域で `dify-api`（`/v1/chat-messages`）を呼び出すAPI連携型**を採用します。
* **内部成果物隠蔽と最小権限**: Lambda Web FunctionのSGからは `dify-api` の特定ポート（およびS3 Gateway VPCE）のみ許可し、外部向けチャットフロー専用のDify APIキーのみを使用。Dify側では公開フラグによるデータ分離に加え、後段フィルタリングLLM＋**Amazon Bedrock Guardrails**で内部機密の混入を二重遮断する。
* **会話履歴の分離**: Lambda側で外部専用Cognitoの `sub` をDify APIの `user` パラメータに強制セットし、他顧客の履歴参照を防止。また、`dify-api` のエラー詳細は顧客へ直接返さず汎用メッセージへ変換する。

#### ② Dify標準チャット同等のリッチ表示（SVG / Mermaid / ストリーミング）
| 機能 | `dify-api` からの返却形式 | 外部提供アプリ側での実装・セキュリティ対策 |
| :--- | :--- | :--- |
| **ストリーミング応答** | `response_mode: "streaming"`（SSE） | Lambda Web Function の **Response Streaming** を有効化し、Difyからのチャンクをリアルタイム中継。 |
| **処理中ステータス表示** | `node_started` / `node_finished` イベント | SSEイベントを解釈し、「分析中…」「図を生成中…」等の進捗をUI表示。 |
| **Markdown / 表 / コード** | `message` イベントの `answer` | `react-markdown` + `remark-gfm` 等で描画。 |
| **Mermaid図** | ```` ```mermaid ... ``` ```` コードブロック | `mermaid.js` でSVG描画。XSS防止のため **`securityLevel: 'strict'`** を必須指定。 |
| **SVG画像** | ```` ```svg ... ``` ```` または `<svg>...</svg>` | **DOMPurify** 等で `<script>` やイベントハンドラ（`onload`等）を確実に除去して描画（または `Blob URL` 化して `<img>` 表示）。 |

#### ③ ファイルダウンロードの安全な設計（WAF整合・期限切れ防止）
Difyの応答にS3署名付きURLを直接埋め込むと、過去履歴でのURL期限切れや、S3直接アクセスによるCloudFront WAF（顧客IP制限）のバイパスが発生するため、Difyは **外部提供専用のS3バケット**（社内成果物バケットとは完全分離）へ保存し、チャット応答には **ファイルID（例：`/api/download/{file_id}`）** のみを返却します。ダウンロード時はファイルサイズに応じて以下のいずれかで返却します。

* **方式A（数MB以下のSVG / PDF / HTML / テキスト向け・推奨）**: Lambda Web Functionが外部Cognitoセッションと所有者権限を検証後、**Gateway型VPCエンドポイント経由でS3からファイルを取得**し、`Content-Disposition: attachment` および `X-Content-Type-Options: nosniff` ヘッダを付与して直接ストリーミング返却する（同一オリジン上でのスクリプト実行リスクを遮断）。
* **方式B（大容量ファイル向け）**: Lambda Web Functionが認証・認可を検証した上で、その場で短命な **CloudFront署名付きURL** をオンデマンド発行してリダイレクトする（外部用WAFのIP制限を維持しつつ何度でも再ダウンロード可能）。

### 6.3 3環境共通 LiteLLM Proxy 基盤（共有AWSアカウント・ユーザー分離）

LiteLLM Proxyは3環境（Dev / Stg / Prod）で共通利用し、**共有AWSアカウント（Shared Account）** に配置します。

| 設計項目 | 具体的な設定・構成内容 | 目的・効果 |
| :--- | :--- | :--- |
| **インフラ構成** | 共有アカウント内の **ECS on Fargate（Multi-AZ冗長化）** ＋ LiteLLM専用RDS PostgreSQL ＋ Internal NLB | 単一障害点の排除と、3環境からの独立性確保。 |
| **ネットワーク接続** | 各環境（Dev / Stg / Prod）のVPCから **AWS PrivateLink（VPCエンドポイントサービス）** 経由で一方向閉域接続 | CIDR重複を気にせず閉域接続でき、**DevからProdへの横展開（ラテラルムーブメント）を構造的に遮断**。 |
| **ユーザー・キー分離** | LiteLLMの **Team / User / Virtual Key** 機能で環境・用途別に完全分離<br>（例：`dev-dify`, `stg-dify`, `prod-dify`, `prod-indexer`） | 環境・アプリ別のトークン消費量・コストを厳密に分離管理。 |
| **クォータ・予算保護** | 環境別のVirtual Keyごとに **RPM / TPMレート制限** と **月間予算上限（Max Budget）** を設定 | Dev/Stgの負荷テストや無限ループバグが、ProdのBedrockクォータを圧迫する事故を防止。 |
| **Bedrock接続** | 共有アカウントVPC内の **Bedrock Runtime VPCエンドポイント** 経由で閉域接続 | 機密プロンプトをインターネットに出さず、NAT課金も削減。 |
| **変更・アップグレード運用** | 設定変更・バージョンアップ時は共有アカウント内に検証用ルート（またはBlue/Greenターゲット）を立て、Dev/Stgから先行確認した上で本番へ切替 | 共通基盤の変更が全環境へ一斉影響するリスクを低減。 |

### 6.4 Langfuse統合（LLMOps）
* **共通LiteLLM → Langfuse**（Virtual Keyのメタデータに `environment: dev / stg / prod` を付与して環境別に分離記録）、**Dify → Langfuse**（ワークフロー各ノード・RAGスコア）、**Backend (FastAPI/FastMCP) → Langfuse SDK**（E2Eトレース）の3系統を閉域連携します。

---

## 7. テスト自動化・ブランチ戦略・誤適用防止パイプライン

### 7.1 ブランチ戦略と環境昇格フロー

Devでの検証作業が本番（Prod）へ誤適用されるリスクを排除するため、ブランチとデプロイ先環境を1対1で厳格に紐づけます。

```text
[機能開発 / バージョンアップ]
   │
   ▼  ① PR作成・developブランチへマージ
[CI: Frontend/Backend 単体テスト ＋ コンテナビルド＆脆弱性スキャン]
   │  ※ビルドしたイメージは不変タグ（コミットSHA / @sha256）で共有ECRへ保存
   ▼  ② Dev環境へ自動デプロイ
[Dev環境] ──▶ AWS CodeBuild (VPC統合) で API / MCP スモークテスト実行
   │          ──▶ 開発者による動作確認
   │
   ▼  ③ releaseブランチへマージ
[Stg環境] ──▶ 自動デプロイ（DBマイグレーション含む）
   │          ──▶ AWS CodeBuild (VPC統合) で Playwright 全サービス結合E2Eテスト・MCP認証認可テスト実行
   │          ──▶ テストレポート・証跡をS3へ保存
   │
   ▼  ④ E2Eテスト全件PASS ＋ mainブランチへマージ（＋手動承認ゲート）
[Prod環境] ──▶ Stgで検証済みの「同一イメージダイジェスト」を本番デプロイ
```

### 7.2 Dev検証中の本番誤適用を防ぐ「4重ガード」

| 防御レイヤー | 具体的な仕組み | 防げる事故 |
| :--- | :--- | :--- |
| **1. AWSアカウント・IAM・ECSクラスターの完全分離** | Dev / Stg / ProdでAWSアカウント・ECSクラスター・CI/CD用IAMロール（OIDC）を分離。 | Devパイプラインや開発者権限ではProdのECSクラスターへAPIアクセス自体ができない。Service Connectの名前空間衝突も防げる。 |
| **2. イミュータブルなイメージ固定（`latest`禁止）** | 共有ECRのタグ不変性（Immutability）を有効化し、タスク定義には必ずコミットSHAまたは `@sha256:...` ダイジェストを指定。 | Dev検証用に新イメージをプッシュしても、Prodタスクの再起動・スケール時に勝手に新イメージを拾わない。 |
| **3. IaCのステート＆適用単位の分離** | 環境別にStateファイル（S3バケット）およびスタックを分離。 | Dev向けの `apply` / `deploy` で意図せずProdリソースの差分が含まれるのを防ぐ。 |
| **4. ブランチ保護と手動承認ゲート** | `release` / `main` ブランチへの直接Push禁止、PRレビュー必須、StgでのCodeBuildテスト通過＋手動承認なしではProdへ進めない設定。 | 検証未完了のバージョンやテスト失敗コードの本番リリースを遮断。 |

### 7.3 AWS CodeBuild（VPC統合）による閉域テスト実行設計

インターネット上のCIランナーから閉域APIやIP制限付きALBへアクセスできないため、**DevおよびStgのプライベートサブネット内にAWS CodeBuildを配置**してテストを実行します（Prodアカウントにはテスト用CodeBuildを配置しない）。

#### テスト対象ごとの通信経路と許可設定
| テスト対象 | 通信経路 | 必要なアクセス許可設定 |
| :--- | :--- | :--- |
| **Backend REST API**（閉域内のみ） | CodeBuild → VPC内直接（Internal ALB / Service Connect） | BackendのSecurity GroupでCodeBuild用Security Groupからの通信を許可。 |
| **社内Web / Dify / MCP** | CodeBuild → **NAT Gateway (EIP)** → 社内ALB | 社内用WAF IP SetおよびALB Prefix Listに、**Dev/StgのNAT Gateway EIP**をIaCで自動登録。 |
| **外部提供アプリ** | CodeBuild → **NAT Gateway (EIP)** → CloudFront | 外部用WAF IP Setに、**StgのNAT Gateway EIP**をIaCで自動登録。 |

#### Playwright E2Eテスト＆MCP認証認可回帰テスト（Stg環境）の検証項目
* **カスタムイメージ**: Playwright公式イメージを共有プライベートECRへミラーリングし、CodeBuildの実行環境（`BUILD_GENERAL1_MEDIUM` 以上推奨）に指定して起動時間を短縮。
* **Cognito認証の突破**: テスト専用Cognitoアカウント（社内用・外部顧客用）の認証情報をSecrets Managerから `buildspec.yml` へ安全に注入し、`globalSetup` で取得した `storageState` を各テストケースで再利用。
* **AI応答・結合検証**: ワークフロー正常完了、構造化出力のスキーマ一致、`app_core`→`app_search`非同期反映・Langfuse記録、外部提供アプリ→内部Dify接続（SVG/Mermaid描画・ダウンロード含む）および内部機密ワード遮断を検証。
* **MCP認証・認可・REST遮断の自動回帰テスト**:
  1. トークンなしで `/mcp` へアクセスし、`401` ＋ `WWW-Authenticate`（`resource_metadata` 含む）が返ること。
  2. 署名改ざん・期限切れ・別環境（DevのUser Pool）発行JWTで `/mcp` へアクセスし、すべて `401` で拒否されること。
  3. 一般ユーザーJWTで管理者専用ツールや他グループ限定成果物を呼び出し、確実に拒否されること。
  4. `https://mcp.stg.example.com/api/...`・`/docs`・`/openapi.json`・`/health` へ外部経由でアクセスし、ALB（およびFastAPI側ガード）で確実に `404` / `403` 遮断されること。
* **レポート保存**: HTMLレポート・スクリーンショット・トレースはテスト専用S3バケットへ保存し、JUnit XMLをCodeBuildのTest Reportsへ出力。

---

## 8. 設計上の懸念点・リスクと対策まとめ

| 懸念点・リスク | 影響 | 対策 |
| :--- | :--- | :--- |
| **共通LiteLLMの単一障害点・設定変更影響** | LiteLLMの障害や設定ミスが3環境すべてに影響し、Devの負荷がProdのBedrock枠を圧迫する。 | 共有アカウントでMulti-AZ冗長化。Virtual KeyごとのRPM/TPM・予算上限設定、およびBlue/Green（検証ルート先行確認）運用を徹底。 |
| **Backend統合によるREST API誤露出・ワーカー競合** | ALB設定ミスで `/api/*` が外部露出したり、MCPの長時間SSEでREST APIが遅延する。 | ALB Priority 30遮断＋FastAPI側Host制限＋CodeBuild回帰テストで多層防御。全面 `async/await` 実装とし、必要時にECSサービス分離。 |
| **ALBのCognito認証とMCP通信の衝突** | ALB認証が `302 Redirect` を返しMCPクライアントが失敗する。 | `mcp.` リスナールールはALB認証オフとし、ALBパス制御＋FastMCP 2層ミドルウェアでBearer JWT検証。 |
| **VPC LambdaからのRDS接続数枯渇** | 検索インデックス生成Lambda等の並列実行でRDS接続上限に達する。 | **Amazon RDS Proxy** の導入とLambdaの同時実行数上限（Reserved Concurrency）設定。 |
| **1つのRDSへの複数論理DB同居による負荷競合** | `pgvector` / `pg_bigm` の負荷がアプリ本体の応答を劣化させる。 | 論理DBごとのロール分離、RDS Proxy、`statement_timeout` 設定。負荷増大時にインスタンス分離。 |
| **コンテナイメージ・Lambda依存パッケージの脆弱性** | ホストOSはAWS管理だが、アプリ層・ベースイメージ内の脆弱性は利用者責任。 | 共有Amazon ECR + **Amazon Inspector** およびCIスキャンで継続検知・定期更新。 |
| **WAFマネージドルールによる開発作業の誤ブロック** | プロンプトやコード片送信時にWAFが誤検知する。 | Dev/StgでCountモード検証を行い、実害のあるサブルールのみスコープ調整。 |
| **3環境完全分離による固定費増加** | Fargate・RDS・ElastiCache・NAT GW・VPCEが3倍近くになる。 | Dev環境は自動停止Lambdaで夜間・休日停止。Stg環境は通常時最小スペック＋ワーカー系Fargate Spot活用。 |

---

## 9. Dify・LangfuseのマルチコンテナFargate運用とバージョン固定・アップグレード戦略

DifyとLangfuseは複数コンテナで構成されるため、**「コミット／イメージダイジェストの完全固定」**と**「共有プライベートECR経由の配信」**を原則としてECS on Fargateでセルフホストします。

### 9.1 マルチコンテナのECSサービス分割構成
1つの巨大なタスクに詰め込まず、役割ごとにECSサービスを分離し、サービス間通信は **ECS Service Connect** を利用します。

* **Dify（ECS on Fargate）**: `dify-web`, `dify-api`, `dify-worker`（`MODE=worker`）, `dify-worker-beat`（タスク数 `1` 固定）, `dify-plugin-daemon`（S3/EFS永続化）, `dify-sandbox` + `dify-ssrf-proxy`
* **Langfuse v3（ECS on Fargate）**: `langfuse-web`, `langfuse-worker`, `langfuse-clickhouse`（EFS/EBS永続化、またはClickHouse Cloud PrivateLink）

### 9.2 最新コミット・イメージの固定とECRミラーリング手順
1. **コミット＆ダイジェスト固定**: バージョン管理ファイル（`versions.json` 等）で公式リポジトリの **GitコミットSHA・タグ・各コンテナのイメージダイジェスト（`@sha256:...`）** を明示的に固定。
2. **共有プライベートECRへのミラーリング**: CI/CDから公式イメージ（または固定コミットからのカスタムビルド）を不変タグ付きで共有ECRへプッシュし、Amazon Inspectorで脆弱性スキャンを実施。
3. **タスク定義でのダイジェスト指定**: IaCのECSタスク定義で `@sha256:...` を指定し、Dev / Stg / Prodで1ビットも違わない同一コンテナが動作することを保証。

### 9.3 影響を確認しながら安全にバージョンアップを取り込む5ステップ
1. **差分・破壊的変更の事前調査**: 現行固定コミットとターゲットコミットの差分（`docker-compose.yaml`, `.env.example`, DBマイグレーション, プラグインAPI互換性）を確認。
2. **Dev環境での先行確認（`develop`マージ）**: バージョン更新PRを作成し、ECRミラーリング・脆弱性スキャン後、Dev環境へデプロイして起動・ヘルスチェック・スモークテストを確認。
3. **Stg環境での本番同等テスト（`release`マージ）**:
   * 本番RDSスナップショットをStgへ復元（必要に応じマスキング）。
   * サービス更新前に **ECS One-offタスク（`RunTask`）** でDBマイグレーションを単発実行し、エラー有無と所要時間を確認。
   * **CodeBuild（Playwright E2E・MCP認証テスト）** でWeb・Backend(FastAPI/FastMCP)・Dify・外部提供アプリ・Langfuseの全結合回帰テストを実行。
4. **Prod環境への計画適用（`main`マージ＋手動承認）**:
   * 適用直前にRDS（およびClickHouse用EFS/EBS）の手動スナップショットを取得。
   * メンテナンスウィンドウ内でOne-offマイグレーション → 全関連ECSサービスのローリングアップデート → スモークテストを実施。
5. **ロールバック計画**: アプリ層の不具合のみであればIaCを旧ダイジェストへ戻して即時再デプロイ。DBマイグレーション起因の場合は直前スナップショットから復元して旧バージョンへ切り戻す。

---

## 10. ネットワーク設計（NAT Gateway・VPCエンドポイント一覧と選定理由）

プライベートサブネットに配置されたECS Fargate・Lambda・CodeBuildから、AWSサービス・共有LiteLLM・必要最小限の外部エンドポイントへ安全かつ低コストに接続するためのネットワーク設計を以下に定義します。

### 10.1 NAT Gateway の構成と選定理由

VPCエンドポイントを活用しても、**Amazon CognitoのパブリックOIDC/JWKSエンドポイント（JWT検証用）**や、**Dev/StgのCodeBuildからInternet-facing ALB / CloudFrontへのE2Eテスト通信**、外部Webhook連携等にはアウトバウンドのインターネット経路が必要となるため、NAT Gatewayを配置します。

| 環境 | 配置構成（AZ数） | 選定理由・設計ポイント |
| :--- | :--- | :--- |
| **Prod（本番）** | **Multi-AZ（2台：各AZに1台）** | 片系AZ障害時の自動フェイルオーバー（高可用性）を確保し、AZ間データ転送料金の発生を防ぐ。 |
| **Stg（検証）** | **Single-AZ（1台）** | 固定費を半減しつつ、割り当てた固定Elastic IPをStgのWAF IP SetへIaCで自動登録し、CodeBuildからのPlaywright E2Eテスト経路として利用する。 |
| **Dev（開発）** | **Single-AZ（1台）** | コスト優先で1台構成。固定Elastic IPをDevのWAF IP SetへIaCで自動登録し、CodeBuildからのAPI/MCPスモークテスト経路として利用する。 |

### 10.2 VPCエンドポイント一覧と選定理由

AWSサービスおよび共有LiteLLMへの通信をインターネット経由にせず閉域化（PrivateLink）し、あわせてNAT Gatewayのデータ処理料金（GB課金）を削減するため、以下のVPCエンドポイントを配置します。

| 種別 | サービス名（エンドポイント） | 優先度 | 選定理由・対象トラフィック |
| :--- | :--- | :---: | :--- |
| **Gateway型（無料）** | **Amazon S3**<br>`com.amazonaws.{region}.s3` | **全環境 必須** | **無料**で利用可能。成果物ファイル・Difyアップロード・外部提供アプリ配布・Langfuse・テストレポート、さらに**ECRのイメージレイヤー取得**（実体はS3）の大量トラフィックを閉域化し、NAT Gateway課金を大幅削減。 |
| **Interface型（有料）** | **AWS PrivateLink（共通LiteLLM）**<br>共有アカウントNLBエンドポイントサービス | **全環境 必須** | Dev / Stg / Prod の各VPCから共有アカウントの共通LiteLLM Proxyへ一方向閉域接続する。CIDR重複を回避しつつ、環境間の横展開を構造的に遮断。 |
| **Interface型（有料）** | **Amazon Bedrock Runtime**<br>`com.amazonaws.{region}.bedrock-runtime` | **共有アカウント 必須**<br>（各環境は任意） | 共有アカウントの共通LiteLLMからBedrock（LLM・Embedding・Guardrails）への呼び出しを完全閉域化。各環境側で検索インデックス生成Lambdaが直接Bedrock Embeddingを呼ぶ場合は各環境にも配置（共通LiteLLM経由に統一すれば省略可）。 |
| **Interface型（有料）** | **Secrets Manager**<br>`com.amazonaws.{region}.secretsmanager` | **全環境 必須** | ECSタスク・Lambda・CodeBuildがDBパスワード、Dify/LiteLLM Virtual Key、テスト用認証情報を取得する通信を閉域化。 |
| **Interface型（有料）** | **Amazon ECR (API / DKR)**<br>`com.amazonaws.{region}.ecr.api`<br>`com.amazonaws.{region}.ecr.dkr` | **Prod 必須**<br>（Dev/Stg推奨） | FargateタスクやCodeBuildが共有プライベートECRからコンテナイメージをPullする通信を閉域化。Dify・Langfuse・Playwright等の大容量イメージ取得によるNAT課金を回避。 |
| **Interface型（有料）** | **CloudWatch Logs**<br>`com.amazonaws.{region}.logs` | **Prod 必須**<br>（Dev/Stg任意） | 全Fargateコンテナ・Lambda・CodeBuildからの大量のアプリログ送信を閉域化し、NAT Gatewayのデータ処理料金を削減。 |
| **Interface型（有料）** | **Amazon SQS**<br>`com.amazonaws.{region}.sqs` | **Prod 推奨**<br>（Dev/Stg任意） | OutboxリレーLambda・検索インデックス生成Lambda・フルリビルド処理のメッセージ送受信を閉域化。 |
| **Interface型（有料）** | **AWS STS**<br>`com.amazonaws.{region}.sts` | **Prod 推奨**<br>（Dev/Stg任意） | ECSタスクロール・Lambda実行ロールの一時認証情報取得通信を閉域化。 |
| **Interface型（有料）** | **AWS KMS**<br>`com.amazonaws.{region}.kms` | **任意**（厳格要件時） | S3やSecrets ManagerのSSE-KMS暗号化・復号呼び出しを閉域化。セキュリティポリシーで完全閉域が求められる場合に配置。 |

### 10.3 VPCエンドポイントのコスト最適化とセキュリティ設計

* **環境別の配置最適化**:
  * Interface型エンドポイントは「1エンドポイント × 1 AZあたり月額約10ドル（東京リージョン目安）」の固定費がかかるため、**Prodは2 AZ配置**で可用性を確保し、**Dev/Stgは1 AZ配置**（またはS3・PrivateLink(LiteLLM)・Secrets Managerのみエンドポイント化し、その他はNAT Gateway経由）とすることで固定費を抑える。
* **プライベートDNSの有効化**:
  * すべてのInterface型エンドポイントで「プライベートDNS名を有効化」を設定し、アプリケーション側のコードやSDKのエンドポイントURLを変更せずに透過的に閉域接続させる。
* **エンドポイントポリシーとSecurity Groupによる最小権限**:
  * Interface型エンドポイントのSecurity Groupは、VPC内のECSタスク・Lambda・CodeBuildからのHTTPS（443）通信のみを許可する。
  * S3やECRのエンドポイントポリシーで、自社AWSアカウント（またはAWS Organizations配下）のリソースへのアクセスのみを許可し、VPC内からの意図しない外部バケット・外部レジストリへのデータ持ち出しを防止する。

---

## 11. ログ監視・アラート設計（CloudWatch Logs 一本化構成）

初期フェーズではS3への監査ログ長期集約は行わず、**Amazon CloudWatch Logs（＋Amazon SNS 通知）へすべての監視ログを一本化**することで、リアルタイム監視・横断調査・運用シンプル化を両立します。

### 11.1 ログ収集と保持期間（コスト管理方針）

CloudWatch Logsの取り込み・保管コスト肥大化を防ぐため、全ロググループに環境別の保持期間（Retention）を設定し、WAFやCloudFrontではフィルタリング・フィールド選択を活用します。

| ログ対象 | 出力方式 | 推奨保持期間（目安） | コスト抑制・フィルタ方針 |
| :--- | :--- | :--- | :--- |
| **ECS on Fargate**<br>（FE / Backend(FastAPI+FastMCP) / Dify / Langfuse / 共通LiteLLM） | `awslogs` ドライバ（`logs` VPCE 経由） | Dev: 14日 / Stg: 30日 / Prod: 90日 | 構造化 JSON 形式で出力し、本番は `INFO` 以上に限定。 |
| **AWS Lambda**<br>（外部Web Function / 適宜実行7種） | 標準自動出力 | Dev: 14日 / Stg: 30日 / Prod: 90日 | 同上。 |
| **RDS PostgreSQL** | RDS ログエクスポート（`postgresql`） | Dev: 14日 / Stg: 30日 / Prod: 90日 | スロークエリ閾値を設定し、全クエリ出力は避ける。 |
| **ALB / CloudFront** | Vended Logs / 標準ログ v2（JSON） | Dev: 7日 / Stg: 14日 / Prod: 30〜90日 | CloudFront v2 は監視に必要なフィールドのみ選択配信。 |
| **AWS WAF**<br>（社内用・外部用） | CloudWatch Logs 直接配信 | Dev: 7日 / Stg: 14日 / Prod: 90日 | **`BLOCK` / `COUNT` のみ**にフィルタリングして取り込み量を削減。 |
| **CloudTrail** | CloudTrail → CloudWatch Logs 統合 | Prod: 90〜365日（監査要件に応じて調整） | IAM / SG / WAF / Cognito 変更などの管理イベントを中心に監視。 |

> **補足:** AWS CloudTrailの証跡（Trail）作成時は仕様上S3バケットの指定が必要になる場合がありますが、監視・検索の窓口はCloudWatch Logsに統一し、S3側のライフサイクルで短期削除または最小保管とすることで運用をシンプルに保ちます。

### 11.2 監視・アラート通知と障害調査

* **リアルタイム監視・通知**: CloudWatch メトリクスフィルター／ログアラーム（アプリ `ERROR`・ALB `5xx`・WAF `BLOCK` 急増・DLQ滞留・IAM/WAF設定変更など）および GuardDuty・CodeBuild の EventBridge イベントを **Amazon SNS** へ集約し、Slack / Teams / メールへ即時通知する。
* **横断調査**: **CloudWatch Logs Insights** と **Live Tail** を使い、リクエストIDやCognitoの `sub` をキーに Frontend → ALB → Backend(FastAPI/FastMCP) → Dify の一連の処理を横断検索する。
* **将来の拡張性**: 将来的に1年以上の長期監査保管が必要になった場合は、CloudWatch Logsのサブスクリプションフィルターや各サービスの配信先追加により、後からS3保管（Glacier移行含む）を容易に追加できる。