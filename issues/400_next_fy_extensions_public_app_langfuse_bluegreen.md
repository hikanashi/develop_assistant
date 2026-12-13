# 目的
今年度構築したAWS AI駆動開発基盤（#300）を土台として、来年度拡張スコープである以下6領域（適宜実行AWS Lambda全7種含む）をDev / Stg / Prodの3環境へ段階的に導入し、外部顧客への安全なチャット提供・LLMOpsによる品質/コスト可視化・Backend MCP公開・運用自動化・高負荷対応のパフォーマンス/非同期検索基盤・本番無停止フォールバック切替を実現する。

1. **外部公開アプリ（外部顧客向けチャットアプリ）**：CloudFront＋Global WAF＋外部専用Cognito＋VPC内Lambda Web Function（API連携型・内部`dify-api`最小権限閉域接続）＋外部配布専用S3＋AI攻撃防御（後段フィルタリングLLM等、ガードレールは共通LiteLLM管理部署確認の上で必要に応じ適用）
2. **Langfuse（LLMOps基盤）**：Langfuse v3（`langfuse-web`, `langfuse-worker`, `ClickHouse`＋Amazon EFS）＋論理DB `langfuse_core` ＋ トレース連携（Dify / Backend / 共通LiteLLM※要確認）
3. **Backend MCP公開・OAuth 2.1認証認可・回帰テスト**：Cognito Resource Server＆MCPアプリクライアント、ALB `backend-mcp.` ルーティング（公開ポート `8081`・Priority 10/20/25/30による `/api/*` 404遮断）、FastMCP `AWSCognitoProvider`＋`CognitoAuthzMiddleware`＋ポート分離ガード、MCPセキュリティ回帰テスト＆IDE MCP連携（Dify→Backend内部MCPは `backend-api.internal:8080` で一方向連携）
4. **適宜実行AWS Lambda（全7種のうち運用系3種：④Cognito同期・⑥Dev自動停止/起動・⑦クリーンアップ）**：Lambda基盤・CI/CD・監視統合（残り検索同期系4種 ①②③⑤ は下段の非同期検索基盤 `#416`〜`#417` で実装）
5. **パフォーマンス・スケーラビリティ・非同期検索負荷分離基盤**：Backend全面非同期化＆ElastiCache複数タスク状態共有、Amazon RDS Proxy＋DBチューニング、Outbox＋SQS＋`idb_app_search`＋検索同期系Lambda 4種（①②③⑤）、ECS Auto Scaling/Fargate Spot＋負荷試験、任意Interface VPCEによる閉域化・NATコスト最適化
6. **Prod 無停止フォールバック切替（ECS Blue/Greenデプロイ）**：ALBターゲットグループ切替によるアプリ層の無停止即時フォールバック切替への高度化

## 背景
構成図（`issues/aws/aws_ai_dev_architecture_diagram.drawio`）の凡例で定義した来年度拡張スコープ（グレー表記の外部公開アプリおよびLangfuse）に加え、今年度は12月末本番利用開始を最優先するため、ECS Blue/Green無停止切替、パフォーマンス・負荷分離要件（`#414`〜`#419`）、来年度利用予定のBackend MCP公開要件（`#420`〜`#423`）、および適宜実行AWS Lambda全7種（`#416`〜`#417`, `#424`〜`#425`）を来年度へ分離した。
今年度（#300）でTerraform IaCおよびDev→Stg→ProdのCI/CD・CodeBuild E2Eパイプラインが確立済みのため、来年度の各機能は原則としてTerraformモジュール拡張＋Dev検証→Stg E2E→Prod昇格の標準フローで安全に展開する。

### 優先順位の決め方
1. **外部公開アプリ（#401〜#406）**：外部顧客への価値提供に直結するため最優先で構築し、社内環境との厳格な認証・ネットワーク・ストレージ分離とセキュリティ回帰テストまで完遂する。
2. **Langfuse（#407〜#410）**：社内・外部双方のLLMトレース・RAG評価・コスト可視化を確立する（共通LiteLLMからの連携は別部署への設定申請を含む）。
3. **運用Lambda 3種（#424〜#425）**：全7種の適宜実行AWS Lambdaのうち、Cognito権限自動同期・Dev夜間自動停止によるコスト削減・S3クリーンアップおよびLambda用CI/CD土台を先に整備する。
4. **Backend MCP公開（#420〜#423）**：開発者IDE/AgentおよびDifyから安全にBackend MCPを利用開始できるよう、ALB/Cognito境界設定・OAuth 2.1・認可MW・Hostガード・回帰テストを一式で導入する。
5. **パフォーマンス・非同期検索基盤＆検索同期系Lambda 4種（#414〜#419）**：外部公開・MCP利用拡大に伴う高負荷・複数タスク稼働・全文/ベクトル検索需要に備え、Backend非同期化＆ElastiCache状態共有→RDS Proxy→Outbox＋SQS＋`idb_app_search`（Lambda ①②③⑤）→Auto Scaling/Spot＋負荷試験→任意Interface VPCEの順で段階強化する。
6. **Prod ECS Blue/Green化（#411〜#413）**：外部顧客向け提供開始および複数タスク/高負荷運用に合わせた無停止リリース・即時フォールバック体制として導入する。

### 目安工数の見積方針
* 各サブissueの目安工数は **AI活用を前提としつつ、AWS設定確認・実機検証・障害訓練などAWSスキル習得に必要な時間は削減しない** 基準で算出している。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 外部顧客が指定グローバルIPから外部専用Cognito認証で安全にチャットアプリを利用でき、社内システムや内部成果物へ一切到達できないこと
- [ ] 外部公開アプリ上でSSEストリーミング・処理中ステータス・Markdown/表・Mermaid図・SVG画像・安全なファイルダウンロードがDify標準チャット同等に動作すること
- [ ] 社内Dify・Backend・共通LiteLLMの全AI実行トレースとコストがLangfuseで環境別（Dev/Stg/Prod）に可視化・分析できること
- [ ] 適宜実行AWS Lambda全7種（④Cognito同期・⑥Dev自動停止/起動・⑦クリーンアップ＋①②③⑤非同期検索系）がCI/CD・監視統合のもとで稼働していること
- [ ] Backend MCP（`backend-mcp.`）がOAuth 2.1（Bearer JWT＋認可ミドルウェア）で安全に公開され、同一コンテナ内の `/api/*`・`/docs`・`/health` がALB＋アプリ層の多層防御で404遮断され、CodeBuild回帰テストで保証されていること
- [ ] Backendの全面非同期化・ElastiCache状態共有・RDS Proxy・ECS Auto Scalingにより、高負荷時でも接続枯渇や応答劣化を起こさずスケールできること
- [ ] Outbox＋SQS＋検索同期系Lambda（①②③⑤）により、`idb_app_core`更新・S3アップロードから `idb_app_search`（ハイブリッド検索）へ非同期反映・並列フルリビルドできること
- [ ] 任意Interface VPCE（ECR/Logs/SQS/STS等）によりAWSサービス通信が閉域化され、NAT Gatewayのデータ処理コストが最適化されていること
- [ ] Prod環境でリリース直後に問題が発生した際、ECS Blue/GreenのALBターゲットグループ切替により無停止かつ即時（数秒〜数十秒）で旧環境へフォールバックできること

# 対応内容
| 優先度(実施順) | 対応内容 |
| ---- | ---- |
| 1 | #401 [来年度/外部アプリ] 外部専用Cognito・外部配布専用S3・AI攻撃防御・Dify専用キー基盤のTerraform実装とDev構築 |
| 2 | #402 [来年度/外部アプリ] VPC内Lambda Web Function（API連携チャットUI・SSE・Mermaid/SVG安全描画・外部OIDC）の実装 |
| 3 | #403 [来年度/外部アプリ] 安全なファイルダウンロード（方式A/B）および最小権限SG（dify-api＋S3 VPCE限定）の実装・Dev検証 |
| 4 | #404 [来年度/外部アプリ] 外部用CloudFront＋AWS WAF（Global / us-east-1）・X-Origin-VerifyのTerraform実装とDev検証 |
| 5 | #405 [来年度/外部アプリ] 外部公開アプリのStg/Prod展開・GitHub Actions自動デプロイ・顧客IP変更PRフロー整備 |
| 6 | #406 [来年度/外部アプリ] CodeBuild Playwright E2Eへの外部アプリ機能・セキュリティ境界・機密遮断回帰テスト追加 |
| 7 | #407 [来年度/Langfuse] Langfuse v3イメージ共有ECRミラーリングとDB(langfuse_core)・S3・EFSのTerraform実装 |
| 8 | #408 [来年度/Langfuse] Langfuse v3（web/worker/ClickHouse）のECS Fargate＋ALB(langfuse.)Terraform実装とDev動作確認 |
| 9 | #409 [来年度/Langfuse] トレース3系統閉域連携（Dify・Backend SDK・別部署管理LiteLLM環境別メタデータ）の実装・Dev確認 |
| 10 | #410 [来年度/Langfuse] LangfuseのStg/Prod展開・CI/CDマイグレーション・監視追加およびE2Eトレース自動検証 |
| 11 | #424 [来年度/運用Lambda] ④Cognitoユーザー/グループ同期・⑥Dev自動停止/起動Lambdaとmodules/ops_lambdasのDev構築 |
| 12 | #425 [来年度/運用Lambda] ⑦運用クリーンアップLambda実装・全運用LambdaのCI/CD/監視統合とStg/Prod展開 |
| 13 | #420 [来年度/MCP公開] Cognito Resource Server・ALB backend-mcp.ルール(Priority 10/20/25/30・公開ポート8081)・Route 53のTerraform実装とDev確認 |
| 14 | #421 [来年度/MCP公開] Backend FastMCP OAuth 2.1・CognitoAuthzMiddleware・ポート分離ガード(8080/8081)・MCP Tools実装とDev検証 |
| 15 | #422 [来年度/MCP公開] FastMCP認証・認可・REST 404遮断の自動回帰テスト実装とDev/Stg CodeBuild統合 |
| 16 | #423 [来年度/MCP公開] backend-mcp.stg/backend-mcp.prod展開・IDE/Dify MCP連携確認および本番MCPセキュリティ監査 |
| 17 | #414 [来年度/性能・スケール] Backend全面非同期化（async/await）とFastMCP ElastiCache状態共有（複数タスク対応） |
| 18 | #415 [来年度/性能・スケール] Amazon RDS Proxy導入とDBパラメータ（statement_timeout・スロークエリ）チューニング |
| 19 | #416 [来年度/非同期検索] idb_app_search DB・Outboxパターン・SQS＋DLQ・①検索インデックス生成/②OutboxリレーLambda構築 |
| 20 | #417 [来年度/非同期検索] ③S3アップロード後処理・⑤検索DBフルリビルド起動Lambda実装とStg/Prod展開・E2E追加 |
| 21 | #418 [来年度/性能・スケール] ECS Auto Scaling・Stg Fargate Spot適用とStg負荷試験（RDS負荷分離基準策定） |
| 22 | #419 [来年度/最適化] 任意Interface VPCエンドポイント（ECR/Logs/SQS/STS等）追加による閉域化とNATコスト最適化 |
| 23 | #411 [来年度/Prod BG] Prod/Stg向けECS Blue/Greenデプロイ基盤（ALB TG・リスナー・CodeDeploy/ECS BG）のTerraform実装 |
| 24 | #412 [来年度/Prod BG] Prod自動昇格GitHub ActionsパイプラインのBlue/Greenデプロイおよび即時切戻し対応 |
| 25 | #413 [来年度/Prod BG] StgでのBlue/Green無停止フォールバック訓練・DB後方互換ルール整備およびProd本番適用 |
