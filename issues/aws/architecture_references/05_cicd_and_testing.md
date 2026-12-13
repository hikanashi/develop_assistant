# テスト自動化・ブランチ戦略・誤適用防止パイプライン

> 上位ドキュメント: [AWS AI駆動開発システム アーキテクチャ設計書](../aws_ai_dev_architecture_design.md)

本ドキュメントは、Dev/Stg/Prod 3環境のブランチ戦略、本番誤適用を防ぐ「4重ガード」、および VPC統合 AWS CodeBuild による閉域テスト・Playwright E2E・認証認可回帰テストの設計をまとめたリファレンスです。

---

## 1. ブランチ戦略と環境昇格フロー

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

---

## 2. Dev検証中の本番誤適用を防ぐ「4重ガード」

| 防御レイヤー | 具体的な仕組み | 防げる事故 |
| :--- | :--- | :--- |
| **1. AWSアカウント・IAM・ECSクラスターの完全分離** | Dev / Stg / ProdでAWSアカウント・ECSクラスター・CI/CD用IAMロール（OIDC）を分離。 | Devパイプラインや開発者権限ではProdのECSクラスターへAPIアクセス自体ができない。Service Connectの名前空間衝突も防げる。 |
| **2. イミュータブルなイメージ固定（`latest`禁止）** | 共有ECRのタグ不変性（Immutability）を有効化し、タスク定義には必ずコミットSHAまたは `@sha256:...` ダイジェストを指定。 | Dev検証用に新イメージをプッシュしても、Prodタスクの再起動・スケール時に勝手に新イメージを拾わない。 |
| **3. IaCのステート＆適用単位の分離** | 環境別にStateファイル（S3バケット）およびスタックを分離。 | Dev向けの `apply` / `deploy` で意図せずProdリソースの差分が含まれるのを防ぐ。 |
| **4. ブランチ保護と手動承認ゲート** | `release` / `main` ブランチへの直接Push禁止、PRレビュー必須、StgでのCodeBuildテスト通過＋手動承認なしではProdへ進めない設定。 | 検証未完了のバージョンやテスト失敗コードの本番リリースを遮断。 |

---

## 3. AWS CodeBuild（VPC統合）による閉域テスト実行設計

インターネット上のCIランナーから閉域APIやIP制限付きALBへアクセスできないため、**DevおよびStgのプライベートサブネット内にAWS CodeBuildを配置**してテストを実行します（Prodアカウントにはテスト用CodeBuildを配置しない）。

### 3.1 テスト対象ごとの通信経路と許可設定

| テスト対象 | 通信経路 | 必要なアクセス許可設定 |
| :--- | :--- | :--- |
| **Backend REST API / 内部MCP**（閉域内のみ） | CodeBuild → VPC内直接（Service Connect：`backend-api.internal:8080`） | BackendのSecurity GroupでCodeBuild用Security Groupからのポート `8080` 通信を許可。 |
| **社内Web / Dify（`dify.` / `dify-api.` / `dify-mcp.`） / Backend MCP（`backend-mcp.`）** | CodeBuild → **NAT Gateway (EIP)** → 社内ALB | 社内用WAF IP SetおよびALB Prefix Listに、**Dev/StgのNAT Gateway EIP**をIaCで自動登録。 |
| **外部提供アプリ** | CodeBuild → **NAT Gateway (EIP)** → CloudFront | 外部用WAF IP Setに、**StgのNAT Gateway EIP**をIaCで自動登録。 |

### 3.2 Playwright E2Eテスト＆MCP認証認可回帰テスト（Stg環境）の検証項目

* **カスタムイメージ**: Playwright公式イメージを共有プライベートECRへミラーリングし、CodeBuildの実行環境（`BUILD_GENERAL1_MEDIUM` 以上推奨）に指定して起動時間を短縮。
* **Cognito認証の突破**: テスト専用Cognitoアカウント（社内用・外部顧客用）の認証情報をSecrets Managerから `buildspec.yml` へ安全に注入し、`globalSetup` で取得した `storageState` を各テストケースで再利用。
* **AI応答・結合検証**: ワークフロー正常完了、構造化出力のスキーマ一致、`idb_app_core`→`idb_app_search`非同期反映・Langfuse記録、外部提供アプリ→内部Dify接続（SVG/Mermaid描画・ダウンロード含む）および内部機密ワード遮断を検証。
* **Backend MCP認証・認可・REST遮断の自動回帰テスト**:
  1. トークンなしで `/mcp` へアクセスし、`401` ＋ `WWW-Authenticate`（`resource_metadata` 含む）が返ること。
  2. 署名改ざん・期限切れ・別環境（DevのUser Pool）発行JWTで `/mcp` へアクセスし、すべて `401` で拒否されること。
  3. 一般ユーザーJWTで管理者専用ツールや他グループ限定成果物を呼び出し、確実に拒否されること。
  4. `https://backend-mcp.stg.example.com/api/...`・`/docs`・`/openapi.json`・`/health` へ外部経由でアクセスし、ALB（およびFastAPI側ガード）で確実に `404` / `403` 遮断されること。
  5. Dify専用サービスキーで公開ポート `8081` 経由（`https://backend-mcp.stg.example.com/mcp`）にアクセスし、`401` で拒否されること。
* **Dify Web / Dify REST API / Dify MCP（OAuth 2.1） / Dify → Backend 連携の回帰テスト**:
  1. 未認証で `https://dify.stg.example.com/` へアクセスし、Cognitoログインへ `302` リダイレクトされること。また `https://dify-api.stg.example.com/console/api/*` がDifyの未ログイン時に `401` を返し、`dify.` 以外のOriginからのCORSリクエストが拒否されること。
  2. `https://dify-api.stg.example.com/e/*`・`/mcp/*`、および `https://dify-mcp.stg.example.com/` の `/mcp*`・OAuthパス以外へ外部経由でアクセスし、ALBで `404` 遮断されること。
  3. **Dify REST API OAuth 2.1検証**: トークンなし・不正JWT・権限外グループJWTで `https://dify-api.stg.example.com/v1/*` へアクセスし `401` / `403`（`WWW-Authenticate` 含む）で拒否され、正規Cognito JWTでは `dify-auth-proxy` 経由で正常応答が得られること（Dify生のAPIキーを直接渡しても拒否されること）。
  4. **Dify MCP OAuth 2.1検証**: トークンなし・不正JWTで `https://dify-mcp.stg.example.com/mcp/...` へアクセスし `401` ＋ `WWW-Authenticate`（`resource_metadata` 含む）が返り、正規Cognito JWTではツール一覧取得・実行ができること。
  5. Difyのテスト用ワークフローから、Backend（`backend-api.internal:8080`）のAPI（カスタムツール）・内部MCP（MCPツール）を呼び出して正常応答が得られること。
  6. Backendタスク（ECS Exec）から `dify-api` / 社内ALB経由のDifyへ接続できない（または認証で拒否される）こと。
* **レポート保存**: HTMLレポート・スクリーンショット・トレースはテスト専用S3バケットへ保存し、JUnit XMLをCodeBuildのTest Reportsへ出力。
