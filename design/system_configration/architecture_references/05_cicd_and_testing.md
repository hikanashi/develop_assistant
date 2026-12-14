# テスト自動化・ブランチ戦略・誤適用防止パイプライン

> 上位ドキュメント: [AWS AI駆動開発システム アーキテクチャ設計書](../aws_ai_dev_architecture_design.md)

本ドキュメントは、Dev/Stg/Prod 3環境のブランチ戦略、本番誤適用を防ぐ「4重ガード」、および VPC統合 AWS CodeBuild による閉域テスト・Playwright E2E・認証認可回帰テストの設計をまとめたリファレンスです。

---

## 1. ブランチ戦略と環境昇格フロー

Devでの検証作業が本番（Prod）へ誤適用されるリスクを排除するため、ブランチとデプロイ先環境を1対1で厳格に紐づけます。
初期フェーズ（Phase 1）でDev環境を手動構築・一通りの動作確認を行った後、CI/CD化（Phase 4以降）では全環境を **GitHub Actions ＋ Terraform** で自動デプロイ・自動ロールバックする構成とします。

```text
[機能開発 / バージョンアップ]
   │
   ▼  ① PR作成・developブランチへマージ（GitHub Actions）
[CI: Frontend/Backend 単体テスト ＋ コンテナビルド＆脆弱性スキャン]
   │  ※ビルドしたイメージは不変タグ（コミットSHA / @sha256）で共有ECRへ保存
   ▼  ② Dev環境へ自動デプロイ（GitHub Actions ＋ Terraform）
[Dev環境] ──▶ Terraform Apply ＋ One-off DBマイグレーション
   │          ──▶ マニュアル自動ナレッジ登録（VPC内CodeBuild/One-offから閉域dify-api Dataset API実行）
   │          ──▶ AWS CodeBuild (VPC統合) で API / MCP スモークテスト実行
   │          ──▶ 開発者による動作確認
   │
   ▼  ③ releaseブランチへPR作成（GitHub Actions）
[PR CI]   ──▶ 単体テスト ＋ モック/軽量結合テスト（Web・Dify・MCP）実行
   │          ──▶ contents: write 権限でテスト結果サマリをGitコミット（エラー時のみ画像保存）
   ▼  ④ releaseブランチへマージ（GitHub Actions ＋ Terraform）
[Stg環境] ──▶ Terraform Apply ＋ One-off DBマイグレーション
   │          ──▶ ECS更新（Deployment Circuit Breakerによる失敗時自動ロールバック）
   │          ──▶ マニュアル自動ナレッジ登録（VPC内CodeBuild/One-offから閉域dify-api Dataset API実行）
   │          ──▶ AWS CodeBuild (VPC統合) で Playwright 全サービス結合E2E・セキュリティ回帰テスト
   │          ──▶ 詳細レポート・エラー時のみスクリーンショットをS3へ保存
   │
   ▼  ⑤ E2Eテスト全件PASS ＋ mainブランチへマージ（＋GitHub Environments 手動承認ゲート）
[Prod環境] ──▶ 事前RDSスナップショット取得 ＋ Terraform Apply（Stg検証済みの同一@sha256）
              ──▶ One-off DBマイグレーション ＋ ECS更新（失敗時自動ロールバック / 来年度Blue/Green）
              ──▶ マニュアル自動ナレッジ登録（ECS One-offタスクから閉域dify-api Dataset API実行）
```

### 1.1 パイプライン共通の重要設計（自動ロールバック・ナレッジ自動登録・PRテスト結果）

* **デプロイ失敗時の自動ロールバック（Stg / Prod共通）**: 全ECSサービスで **ECS Deployment Circuit Breaker（`enable = true, rollback = true`）** を有効化し、ヘルスチェック失敗・異常終了時は自動的に旧タスク定義（旧 `@sha256`）へ切り戻す。Prod環境は来年度に **ECS Blue/Greenデプロイ**（ALBターゲットグループ切替による無停止即時フォールバック）へ高度化する。
* **マニュアルの自動ナレッジ登録（Dev / Stg / Prod 共通・閉域実行）**:
  * マニュアル更新を含むリリース時、Dev・Stgでは **VPC内CodeBuild（またはECS One-offタスク）**、Prodでは **ECS One-offタスク（`RunTask`）**（Prodアカウントにはテスト用CodeBuildを置かない方針を維持）から、**VPC内閉域で `dify-api` のDataset API** を呼び出して自動登録する。
  * Dataset APIキーはSecrets Managerで環境別に管理し、ALB経由の外部公開口は開けない。
* **PR時テスト結果コミットとAWS上テストの役割分担**:
  * **`release` PR作成時（GitHub Actions）**: マージ前レビュー用に単体テスト＋モック/軽量結合テストを実行し、`contents: write` 権限でテスト結果サマリをリポジトリへ自動コミットする（画像はエラー時のみ保存）。
  * **`release` マージ後（AWS CodeBuild・VPC統合）**: 実際のStg AWS環境（Cognito・ALB・WAF・閉域Backend・Dify・RDS）に対してPlaywright全サービス結合E2E・認証認可回帰テストを実行し、HTMLレポートと**エラー時のみのスクリーンショット・トレース（`only-on-failure` / `retain-on-failure`）**をS3へ保存する。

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
| **Backend REST API / 内部MCP**（閉域内のみ） | CodeBuild → VPC内直接（Service Connect：`idb-backend-api.internal:8080`） | BackendのSecurity GroupでCodeBuild用Security Groupからのポート `8080` 通信を許可。 |
| **社内Web / Dify（`dify.` / `dify-api.` / `dify-mcp.`） / Backend MCP（`idb-backend-mcp.`）** | CodeBuild → **NAT Gateway (EIP)** → 社内ALB | 社内用WAF IP SetおよびALB Prefix Listに、**Dev/StgのNAT Gateway EIP**をIaCで自動登録。 |
| **外部提供アプリ** | CodeBuild → **NAT Gateway (EIP)** → CloudFront | 外部用WAF IP Setに、**StgのNAT Gateway EIP**をIaCで自動登録。 |

### 3.2 Playwright E2Eテスト＆MCP認証認可回帰テスト（Stg環境）の検証項目

* **カスタムイメージ**: Playwright公式イメージを共有プライベートECRへミラーリングし、CodeBuildの実行環境（`BUILD_GENERAL1_MEDIUM` 以上推奨）に指定して起動時間を短縮。
* **Cognito認証の突破**: テスト専用Cognitoアカウント（社内用・外部顧客用）の認証情報をSecrets Managerから `buildspec.yml` へ安全に注入し、`globalSetup` で取得した `storageState` を各テストケースで再利用。
* **AI応答・結合検証**: ワークフロー正常完了、構造化出力のスキーマ一致、`idb_app_core`→`idb_app_search`非同期反映・Langfuse記録、外部提供アプリ→内部Dify接続（SVG/Mermaid描画・ダウンロード含む）および内部機密ワード遮断を検証。
* **Backend MCP認証・認可・REST遮断の自動回帰テスト**:
  1. トークンなしで `/mcp` へアクセスし、`401` ＋ `WWW-Authenticate`（`resource_metadata` 含む）が返ること。
  2. 署名改ざん・期限切れ・別環境（DevのUser Pool）発行JWTで `/mcp` へアクセスし、すべて `401` で拒否されること。
  3. 一般ユーザーJWTで管理者専用ツールや他グループ限定成果物を呼び出し、確実に拒否されること。
  4. `https://idb-backend-mcp.stg.example.com/api/...`・`/docs`・`/openapi.json`・`/health` へ外部経由でアクセスし、ALB（およびFastAPI側ガード）で確実に `404` / `403` 遮断されること。
  5. Dify専用サービスキーで外部ホスト経由（`https://idb-backend-mcp.stg.example.com/mcp`）にアクセスし、`401` で拒否されること。
* **Dify Web / Dify REST API / Dify MCP（OAuth 2.1） / Dify → Backend 連携の回帰テスト**:
  1. 未認証で `https://dify.stg.example.com/` へアクセスし、Cognitoログインへ `302` リダイレクトされること。また `https://dify-api.stg.example.com/console/api/*` がDifyの未ログイン時に `401` を返し、`dify.` 以外のOriginからのCORSリクエストが拒否されること。
  2. `https://dify-api.stg.example.com/e/*`・`/mcp/*`、および `https://dify-mcp.stg.example.com/` の `/mcp*`・OAuthパス以外へ外部経由でアクセスし、ALBで `404` 遮断されること。
  3. **Dify REST API OAuth 2.1検証**: トークンなし・不正JWT・権限外グループJWTで `https://dify-api.stg.example.com/v1/*` へアクセスし `401` / `403`（`WWW-Authenticate` 含む）で拒否され、正規Cognito JWTでは `dify-auth-proxy` 経由で正常応答が得られること（Dify生のAPIキーを直接渡しても拒否されること）。
  4. **Dify MCP OAuth 2.1検証**: トークンなし・不正JWTで `https://dify-mcp.stg.example.com/mcp/...` へアクセスし `401` ＋ `WWW-Authenticate`（`resource_metadata` 含む）が返り、正規Cognito JWTではツール一覧取得・実行ができること。
  5. Difyのテスト用ワークフローから、Backend（`idb-backend-api.internal:8080`）のAPI（カスタムツール）・内部MCP（MCPツール）を呼び出して正常応答が得られること。
  6. Backendタスク（ECS Exec）から `dify-api` / 社内ALB経由のDifyへ接続できない（または認証で拒否される）こと。
* **レポート保存（エラー時のみ画像保存）**: HTMLレポートはテスト専用S3バケットへ保存し、スクリーンショット・トレースは容量・コスト抑制のため **エラー時のみ保存（`screenshot: 'only-on-failure'`, `trace: 'retain-on-failure'`）** とする。JUnit XMLはCodeBuildのTest Reportsへ出力する。
