# 目的
設計書（`issues/aws/aws_ai_dev_architecture_design.md` および `issues/aws/architecture_references/`）および構成図（`issues/aws/aws_ai_dev_architecture_diagram.drawio`）に基づき、今年度スコープである社内向けAI駆動開発システム（Dev / Stg / Prod 3環境完全分離基盤・AWS連携アプリ改修・Terraform IaC・GitHub Actions CI/CD・監視・Prodフォールバック）を段階的に構築し、安全かつ継続的に開発・運用できる状態を実現する。

## 背景
AI駆動開発システムを実運用へ移行するにあたり、開発（Dev）・検証（Stg）・本番（Prod）をAWSアカウントおよびVPC・ECSクラスター単位で完全に分離し、厳格なアクセス制御（開発組織IP限定＋Cognito認証＋Backend REST APIの完全閉域化）と誤適用防止の4重ガードを備えた基盤が必要となっている。
共通LiteLLMは別部署管理の既存基盤を利用する前提とし（内部構成・冗長化・Guardrails有無等は現時点で不明）、**DevおよびStgのVirtual Keyは発行済み**のため、Dev・Stgでは接続仕様確認・接続許可申請のみを行い、Prodでは接続許可と本番用Virtual Key発行の両方を申請する流れで進める（なお、共通利用が許容できない場合はDev / Stg / Prod個別分離構成へ切替可能な設計とする）。
また、手戻りを抑えつつ段階的に検証できるよう、以下の実行順で進める（来年度拡張スコープの外部公開アプリ・Langfuse・ECS Blue/Green無停止切替・パフォーマンス/非同期検索基盤 `#414〜#419`・Backend MCP公開 `#420〜#423`・適宜実行AWS Lambda全7種 `#416〜#417, #424〜#425` は400番台で管理する）。

### 優先順位の決め方（実行順の方針・意図）
1. **12月末の営業日までの本番利用開始を最優先とした早期立ち上げ順**
   - 本番環境の自動デプロイ・CI/CD化を待つと稼働開始が遅れるため、まずは **Phase 0（共通基盤）→ Phase 1（Dev手動）→ Phase 2（Stg IaC）→ Phase 3（Prod IaC）** を最優先で完遂し、12月末営業日までに本番環境を利用開始できる状態（マイルストーン1）に到達させる。
   - 本番稼働後に **Phase 4（Dev IaC化＋CI/CD）→ Phase 5（Stg CI/CD＋E2E）→ Phase 6（Prod自動デプロイ＋フォールバック切替）** を順次整備し、継続的デリバリーと運用安全性を引き上げる（マイルストーン2）。
2. **パフォーマンス・負荷分離・Backend MCP公開および適宜実行AWS Lambda全7種の来年度送り（#414〜#425）**
   - 12月末の期限内にセキュリティと中核機能（Webアプリ＋Backend閉域REST＋Dify）を確実に立ち上げるため、パフォーマンス・負荷分離要件（Backend全面非同期化＆ElastiCache複数タスク状態共有、Amazon RDS Proxy・DB詳細チューニング、Outbox＋SQS＋`idb_app_search`＋検索同期系Lambda 4種、ECS Auto Scaling/Fargate Spot、任意Interface VPCE）は来年度（`#414`〜`#419`）へ回す。
   - **Backendの外部MCP公開（FastMCP OAuth 2.1・公開ポート `8081`・認可MW・ALB `backend-mcp.` ルーティング・Cognito Resource Server・MCP回帰テスト）**は来年度利用予定のため来年度（`#420`〜`#423`）へ回す。これにより今年度のBackendは **VPC閉域100%（内部ポート `8080`：Frontend BFF SG・`dify-ssrf-proxy` SG・Dev/Stg CodeBuild SGからのみ到達可能、外部公開口ゼロ、かつBackendからDifyへの通信は禁止）** のシンプルかつ堅牢な構成とする。
   - **適宜実行AWS Lambda全7種**（検索同期系4種 `#416`〜`#417` に加え、運用Lambda 3種［Cognitoユーザー/グループ同期・Dev自動停止/起動・運用クリーンアップ］ `#424`〜`#425`）もすべて来年度対応とする。今年度はカスタムLambdaなし（ECS on Fargateのみ）で構成を単純化し、必要時のDev停止/起動は手動/CLI運用、S3未完了マルチパート削除はS3ライフサイクルルールで代替する。
   - 今年度は「RDS 2インスタンス構成（①アプリ系: `idb_app_core` / ②Dify系: `dify_core`, `dify_vector`）」「カスタムLambdaゼロ」「固定タスク数（Backend 1タスク固定）」「RDS直接TLS接続」「必須VPCE（S3 Gateway・Secrets Manager・共通LiteLLM接続［管理部署仕様準拠］）」で安全に初期稼働させる。
3. **AWS未経験メンバーの実践習得を兼ねた「Dev手作業構築 → IaC化」ステップ**
   - 開発メンバーにAWS利用経験およびマネジメントコンソール操作経験がないため、最初からIaCだけで構築すると、障害発生時にコンソール上で原因解析（CloudWatch Logs、SG/VPC疎通、ECSタスク停止理由、IAM権限エラー等）ができなくなるリスクがある。
   - そのため **Phase 1は意図的に手作業でDev環境を構築** し、メンバー全員がAWSサービスの基本構造・コンソール操作・問題発生時の解析手法を実体験で習得することを必須ステップとする。
   - その知見をもとにPhase 2（Stg）でTerraformモジュールを整備し、Phase 3（Prod）へ適用した後、Phase 4でDev環境をTerraformによりクリーン再構築（スクラップ＆ビルド）して3環境のIaC構成を統一する。
4. **目安工数の見積方針（AI活用前提＋AWSスキル学習分は削減しない）**
   - 各サブissueの目安工数は **AIによるコード/Terraform/テスト生成やエラー解説の活用を前提** として算出している。
   - ただし、AWSマネジメントコンソール操作・実機検証・障害解析訓練など **AWSスキル習得に必要なハンズオン時間は削減しない** 方針としている。

### 実行フェーズ一覧
0. 共通前提基盤（AWSアカウント/IAM/DNS・共有ECR・イメージミラーリング）の先行構築
1. 手作業かつパイプラインなしでDev環境を構築し、AWSマネジメントコンソール操作・障害解析手法を習得しつつ、AWS連携アプリ・Dify・監視の動作を確認する
2. パイプラインなしでTerraform（IaC）によりStg環境を構築し、手作業で動作を確認する
3. Stg環境のIaCをもとに高可用性構成（Multi-AZ）でProd環境を構築し、12月末営業日までに本番利用を開始する
4. Dev環境をTerraformで再構築（IaC化）し、自動デプロイ・パイプライン化および閉域スモークテストを整備する
5. Stg環境を自動デプロイ・パイプライン化し、CodeBuild上のPlaywright全サービス結合E2Eテストを自動化する
6. Prod環境を自動昇格デプロイ化し、問題発生時のフォールバック切替（ECS Deployment Circuit Breaker＋旧`@sha256`ダイジェスト即時ロールバック＋DBスナップショット復元手順）を確立する

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dev / Stg / Prod の3環境がAWSアカウント・VPC・ECSクラスター単位で完全に分離され、開発作業が本番へ誤適用されない構成になっていること
- [ ] 開発組織のグローバルIPからのみ社内向けシステム（Webアプリ `app.`・Dify `dify.`/`dify-api.`/`dify-mcp.`）へアクセスでき、DifyのREST API（`/v1/*`）およびMCP（`/mcp*`）が `dify-auth-proxy` 経由のOAuth 2.1（Cognito）で保護されていること
- [ ] Backend（内部ポート `8080`）は外部公開口を持たずVPC閉域内からのみ利用でき、Dify → Backend の一方向連携（Backend → Dify は禁止）が構造的に担保されていること
- [ ] 社内Web・Dify WebがALBのCognito認証（MFA必須）で安全に保護され、本番を含む全環境で `*.{env}.example.com`（`prod`/`stg`/`dev`）構成となっていること
- [ ] 各環境から別部署管理の共通LiteLLMへ環境別Virtual Key（Dev/Stgは既存発行済み、Prodは新規発行）で接続し、共通利用が許容できない場合はDev / Stg / Prod個別構成へ切替可能な設計になっていること
- [ ] Dev手動検証→Stg/Prod IaC構築→Dev/Stg/Prod CI/CD化と段階的に構築でき、全環境がTerraformで一貫管理されていること
- [ ] Stg環境でPlaywright全サービス結合E2Eテストが自動実行され、全件PASS＋手動承認なしではProdへリリースできないこと
- [ ] Prod環境でデプロイ異常や障害が発生した際、アプリ層・DB層ともに定められた手順で確実にフォールバック切替できること
- [ ] CloudWatch Logsへのログ一本化とSNSアラート通知により、エラーやセキュリティ事象を即時検知できること

# 対応内容
| 優先度(実施順) | 対応内容 |
| ---- | ---- |
| 1 | #301 [Phase0] AWSアカウント構成・IAM/OIDC・Route 53親ドメイン委譲の構築 |
| 2 | #302 [Phase0] 共有プライベートECR・Amazon Inspector・versions.json管理基盤の構築 |
| 3 | #303 [Phase0] Dify 1.21.0（全7コンテナ）およびPlaywrightイメージの共有ECRミラーリング |
| 4 | #304 [Phase1/Dev手動] VPC・サブネット・NAT GW・必須VPCエンドポイントの構築 |
| 5 | #305 [Phase1/Dev手動] RDS PostgreSQL（2インスタンス・3論理DB・pgvector確認）・Secrets Managerの構築 |
| 6 | #306 [Phase1/Dev手動] ElastiCache（Valkey/Redis）・KMS・社内用S3バケット群の構築 |
| 7 | #307 [Phase1/Dev手動] 社内Cognito・ACM・AWS WAF・社内用ALB（app./dify./dify-api./dify-mcp.）の構築と認証確認 |
| 8 | #308 [Phase1/Dev手動] 共通LiteLLM（別部署管理）へのDev接続確認・既存Virtual Key設定と疎通確認 |
| 9 | #309 [Phase1/アプリ改修] Backendの権限フィルタ・本番/docs無効化・S3署名URL・Dify向け閉域API/内部MCP受信実装 |
| 10 | #310 [Phase1/アプリ改修] Frontend（Next.js BFF）のCognito認証連携・閉域REST呼出・S3連携実装 |
| 11 | #311 [Phase1/Dev手動] ECS Fargateクラスター構築とFrontend/Backend手動デプロイ・動作確認 |
| 12 | #312 [Phase1/Dev手動] Dify 1.21.0（全7コンテナ＋dify-auth-proxy）手動デプロイとOAuth 2.1・LiteLLM・Backend連携確認 |
| 13 | #313 [Phase1/Dev手動] CloudWatch Logs一本化・SNS通知・GuardDuty・CloudTrailの設定と発報確認 |
| 14 | #314 [Phase1/Dev手動] Dev環境手動総合動作確認・WAF誤検知チューニング・IaCパラメータ確定 |
| 15 | #315 [Phase2/IaC基盤] Terraformディレクトリ構成・環境別S3 Stateバックエンド基盤の構築 |
| 16 | #316 [Phase2/IaCモジュール] ネットワーク・NAT GW・必須VPCエンドポイント用Terraformモジュール作成 |
| 17 | #317 [Phase2/IaCモジュール] Route 53・ACM・KMS・Cognito・WAF・ALB用Terraformモジュール作成 |
| 18 | #318 [Phase2/IaCモジュール] RDS PostgreSQL・ElastiCache・S3用Terraformモジュール作成 |
| 19 | #319 [Phase2/IaCモジュール] ECS Fargate（Frontend・Backend・Dify全7コンテナ＋dify-auth-proxy）用Terraformモジュール作成 |
| 20 | #320 [Phase2/IaCモジュール] CloudWatch Logs・SNS通知・GuardDuty・CloudTrail用Terraformモジュール作成 |
| 21 | #321 [Phase2/IaCモジュール] 閉域自動テスト用AWS CodeBuild（VPC統合）Terraformモジュール作成 |
| 22 | #322 [Phase2/Stg IaC] Stg環境のTerraform適用・DB初期化と共通LiteLLM（別部署）接続・疎通確認 |
| 23 | #323 [Phase2/Stg IaC] Stg環境の手動デプロイ・マイグレーション・全サービス動作確認とWAF調整 |
| 24 | #324 [Phase3/Prod IaC] Prod環境の高可用性Terraform適用・DB初期化とバックアップ設定確認 |
| 25 | #325 [Phase3/Prod IaC] Prod環境の共通LiteLLM（別部署）接続申請・本番Virtual Key設定と疎通確認 |
| 26 | #326 [Phase3/Prod IaC] Prod環境初期デプロイ・マイグレーション・セキュリティ監査および監視発報確認 |
| 27 | #327 [Phase4/Dev CI/CD] Dev環境のTerraform再構築によるIaC化と手動リソース整理 |
| 28 | #328 [Phase4/Dev CI/CD] GitHub Actions CI基盤（単体テスト・@sha256共有ECR Push・脆弱性スキャン）構築 |
| 29 | #329 [Phase4/Dev CI/CD] Dev環境自動デプロイパイプライン（Terraform・ECS・マイグレーション）構築 |
| 30 | #330 [Phase4/Dev CI/CD] Dev環境CodeBuild（VPC統合）による閉域API・Webスモークテスト自動化 |
| 31 | #331 [Phase5/Stg CI/CD] releaseブランチ保護とStg自動デプロイ・マイグレーション・ロールバック構築 |
| 32 | #332 [Phase5/Stg CI/CD] Playwright全サービス結合E2Eテストの実装とレポート出力整備 |
| 33 | #333 [Phase5/Stg CI/CD] Stg自動デプロイへのCodeBuild E2E組み込みと本番スナップショット復元検証 |
| 34 | #334 [Phase6/Prod CI/CD] main保護・手動承認ゲート・Prod自動昇格デプロイ（同一@sha256・事前スナップショット）構築 |
| 35 | #335 [Phase6/Prod CI/CD] Prodフォールバック切替（Circuit Breaker自動ロールバック＋旧@sha256即時戻し）構築・訓練 |
| 36 | #336 [Phase6/Prod CI/CD] Prod DB障害時スナップショット切り戻し手順書作成とStg切り戻し訓練 |
| 37 | #337 [Phase6/運用整備] コンテナ安全アップグレード5ステップ手順書作成と今年度本番運用開始判定 |
| 38 | #338 [Phase4〜6/1月以降] Dev/Stg/Prod デプロイ時のDifyマニュアル自動ナレッジ登録（閉域Dataset API連携）構築 |
