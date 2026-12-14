# 目的
12月末までに構築したDev環境（#300）を土台として、1月以降のマイルストーン2として **Amazon Inspector導入＆既存イメージ初回評価（`#428`）・高度監視（`#401`）・Stgアカウント発行＆構築（`#429`, `#426`）・Prodアカウント発行＆本番稼働開始（`#430`〜`#432`）・Dify 3サブドメイン＆OAuth 2.1認証プロキシ（`#427`）・GitHub Actions CI/CD＆VPC統合CodeBuild自動テスト（`#402`〜`#413`）・運用Lambda 3種・Backend外部MCP公開・パフォーマンス/非同期検索基盤（`#414`〜`#425`）** を段階的に整備し、本番稼働・継続的デリバリー・機能拡張・運用安全性を確立する。

## 背景
設計書（`design/system_configration/aws_ai_dev_architecture_design.md` および `design/system_configration/architecture_references/`）に基づき、12月末営業日までの本番稼働開始（#300：Phase 0〜3）を最優先とするため、CI/CD自動化・閉域自動テスト・Prodフォールバック訓練・マニュアル自動ナレッジ登録（`#401`〜`#413`）に加えて、パフォーマンス/負荷分離・Backend MCP公開・適宜実行AWS Lambda全7種（`#414`〜`#425`）を **1月以降（400番台）** として独立管理する。
（来年度拡張スコープの外部公開アプリ・Langfuse・ECS Blue/Green無停止切替は `#500` 配下の500番台 `#501`〜`#513` で管理する）

### 実行フェーズ一覧（1月以降・マイルストーン2）
4. **Dev IaC化＋CI/CD（`#401`〜`#405`）**: Dev環境をTerraformでクリーン再構築（スクラップ＆ビルド）して3環境のIaC構成を統一し、GitHub Actions OIDC/CI基盤・Dev自動デプロイ・VPC統合CodeBuild閉域スモークテストを整備する。
5. **Stg CI/CD＋Playwright E2E（`#406`〜`#408`）**: `release` ブランチ保護・PR時テスト＆結果自動コミット・Stg自動デプロイ・CodeBuild上のPlaywright全サービス結合E2Eテスト（エラー時のみ画像保存）および本番スナップショット復元検証を自動化する。
6. **Prod 自動昇格・フォールバック・運用整備（`#409`〜`#413`）**: `main` 保護・手動承認ゲート・同一 `@sha256` 自動昇格デプロイ・Prodフォールバック切替訓練・コンテナ安全アップグレード5ステップ手順書・Dev/Stg/Prod共通の閉域マニュアル自動ナレッジ登録を確立する。
7. **運用Lambda 3種・Backend MCP公開・パフォーマンス/非同期検索基盤（`#414`〜`#425`）**: 運用Lambda 3種（`#424`〜`#425`）→ Backend MCP公開・OAuth 2.1認証認可・回帰テスト（`#420`〜`#423`）→ Backend非同期化・RDS Proxy・Outbox/SQS/`idb_app_search`（検索同期系Lambda 4種）・Auto Scaling/Spot・任意Interface VPCE（`#414`〜`#419`）を順次導入する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dev / Stg / Prod の全環境がTerraformで一貫管理され、GitHub Actions（OIDC・長期アクセスキー不使用）から安全に自動デプロイできること
- [ ] `release` PR作成時に単体・結合テストが自動実行され、`release` マージ後にStgのVPC統合CodeBuildでPlaywright全サービス結合E2Eテストが自動実行されること
- [ ] Stg E2E全件PASS＋手動承認なしではProdへリリースできず、ProdではStg検証済みの同一 `@sha256` ダイジェストが適用されること
- [ ] Prod環境でデプロイ異常や障害が発生した際、アプリ層（Circuit Breaker＋旧 `@sha256` 即時戻し）・DB層（スナップショット復元）ともに定められた手順で確実にフォールバック切替できること
- [ ] Dev / Stg / Prod のデプロイ時に、マニュアル更新があればVPC内閉域でDifyナレッジベースへ自動登録されること
- [ ] 適宜実行AWS Lambda全7種（④Cognito同期・⑥Dev自動停止/起動・⑦クリーンアップ＋①②③⑤非同期検索系）がCI/CD・監視統合のもとで稼働していること
- [ ] Backend MCP（`idb-backend-mcp.`：ポート `8080` `/mcp` パス限定）がOAuth 2.1（Bearer JWT＋認可ミドルウェア）で安全に公開され、同一コンテナ内の `/api/*`・`/docs`・`/health` がALB＋アプリ層の多層防御で404遮断され、CodeBuild回帰テストで保証されていること
- [ ] Backendの全面非同期化・ElastiCache状態共有・RDS Proxy・Outbox＋SQS＋`idb_app_search`・ECS Auto Scaling・任意Interface VPCEにより、高負荷時でも接続枯渇や応答劣化を起こさずスケール・コスト最適化できること

# 対応内容
| 優先度(実施順) | 対応内容 |
| ---- | ---- |
| 1 | #428 [1月以降/セキュリティ] Amazon Inspector（ECR拡張スキャン）有効化と既存全ECRイメージの初回脆弱性評価・対応方針策定 |
| 2 | #401 [Phase4/監視・セキュリティ] CloudWatch Logs詳細・SNS通知・GuardDuty・CloudTrail・WAF調整のTerraformモジュール作成＆適用 |
| 3 | #429 [1月以降/Stg準備] Stg環境用AWSアカウント顧客発行依頼・運用者IAM・Route 53（`stg.`）委譲・ECR Pull許可設定 |
| 4 | #426 [1月以降/Stg構築] Stg環境のTerraform構築・RDS 2台初期化・共通LiteLLM接続・手動動作確認 |
| 5 | #430 [1月以降/Prod準備] Prod環境用AWSアカウント顧客発行依頼・運用者IAM・Route 53（`prod.`）委譲・ECR Pull許可設定 |
| 6 | #431 [1月以降/Prod構築] Prod環境の高可用性Terraform適用（Multi-AZ・RDS 2台・削除保護）・共通LiteLLM本番接続申請＆設定 |
| 7 | #432 [1月以降/Prod稼働] Prod環境初期デプロイ・マイグレーション・セキュリティ確認（Prod本番利用開始） |
| 8 | #427 [1月以降/Dify OAuth2.1] Dify 3サブドメイン（dify./dify-api./dify-mcp.）＆ dify-auth-proxy（OAuth 2.1）構築とDev/Stg/Prod展開 |
| 9 | #402 [Phase4/Dev CI/CD] GitHub Actions OIDC・CI基盤（単体テスト・@sha256共有ECR Push・脆弱性スキャン）構築 |
| 10 | #403 [Phase4/Dev CI/CD] Dev環境自動デプロイパイプライン（Terraform・ECS・マイグレーション）構築 |
| 11 | #404 [Phase4/Dev CI/CD] 閉域自動テスト用AWS CodeBuild（VPC統合）Terraformモジュール作成・Playwrightイメージ共有ECRミラーリング |
| 12 | #405 [Phase4/Dev CI/CD] Dev環境CodeBuild（VPC統合）による閉域API・Webスモークテスト自動化 |
| 13 | #406 [Phase5/Stg CI/CD] releaseブランチ保護・PR時テスト結果コミット・Stg自動デプロイ・マイグレーション・ロールバック構築 |
| 14 | #407 [Phase5/Stg CI/CD] Playwright全サービス結合E2Eテストの実装とレポート出力整備（エラー時のみ画像保存） |
| 15 | #408 [Phase5/Stg CI/CD] Stg自動デプロイへのCodeBuild E2E組み込みと本番スナップショット復元検証 |
| 16 | #409 [Phase6/Prod CI/CD] main保護・手動承認ゲート・Prod自動昇格デプロイ（同一@sha256・事前スナップショット）構築 |
| 17 | #410 [Phase6/Prod CI/CD] Prodフォールバック切替（Circuit Breaker自動ロールバック＋旧@sha256即時戻し）構築・訓練 |
| 18 | #411 [Phase6/Prod CI/CD] Prod DB障害時スナップショット切り戻し手順書作成とStg切り戻し訓練 |
| 19 | #412 [Phase6/運用整備] コンテナ安全アップグレード5ステップ手順書作成と今年度本番運用開始判定 |
| 20 | #413 [Phase4〜6/1月以降] Dev/Stg/Prod デプロイ時のDifyマニュアル自動ナレッジ登録（閉域Dataset API連携）構築 |
| 21 | #424 [1月以降/運用Lambda] ④Cognitoユーザー/グループ同期・⑥Dev自動停止/起動Lambdaとmodules/ops_lambdasのDev構築 |
| 22 | #425 [1月以降/運用Lambda] ⑦運用クリーンアップLambda実装・全運用LambdaのCI/CD/監視統合とStg/Prod展開 |
| 23 | #420 [1月以降/MCP公開] Cognito Resource Server・ALB idb-backend-mcp.ルール(Priority 10/20/25/30・/mcp公開)・Route 53のTerraform実装とDev確認 |
| 24 | #421 [1月以降/MCP公開] Backend FastMCP OAuth 2.1・CognitoAuthzMiddleware・Host経路ガード(/mcp)・MCP Tools実装とDev検証 |
| 25 | #422 [1月以降/MCP公開] FastMCP認証・認可・REST 404遮断の自動回帰テスト実装とDev/Stg CodeBuild統合 |
| 26 | #423 [1月以降/MCP公開] idb-backend-mcp.stg/idb-backend-mcp.prod展開・IDE/Dify MCP連携確認および本番MCPセキュリティ監査 |
| 27 | #414 [1月以降/性能・スケール] Backend全面非同期化（async/await）とFastMCP ElastiCache状態共有（複数タスク対応） |
| 28 | #415 [1月以降/性能・スケール] Amazon RDS Proxy導入とDBパラメータ（statement_timeout・スロークエリ）チューニング |
| 29 | #416 [1月以降/非同期検索] idb_app_search DB・Outboxパターン・SQS＋DLQ・①検索インデックス生成/②OutboxリレーLambda構築 |
| 30 | #417 [1月以降/非同期検索] ③S3アップロード後処理・⑤検索DBフルリビルド起動Lambda実装とStg/Prod展開・E2E追加 |
| 31 | #418 [1月以降/性能・スケール] ECS Auto Scaling・Stg Fargate Spot適用とStg負荷試験（RDS負荷分離基準策定） |
| 32 | #419 [1月以降/最適化] 任意Interface VPCエンドポイント（ECR/Logs/SQS/STS等）追加による閉域化とNATコスト最適化 |
