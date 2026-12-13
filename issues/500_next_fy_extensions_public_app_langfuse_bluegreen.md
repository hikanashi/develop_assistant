# 目的
今年度構築したAWS AI駆動開発基盤（#300・#400）を土台として、来年度拡張スコープである以下3領域をDev / Stg / Prodの3環境へ段階的に導入し、外部顧客への安全なチャット提供・LLMOpsによる品質/コスト可視化・本番無停止フォールバック切替を実現する。

1. **外部公開アプリ（外部顧客向けチャットアプリ：`#501`〜`#506`）**：CloudFront＋Global WAF＋外部専用Cognito＋VPC内Lambda Web Function（API連携型・内部`dify-api`最小権限閉域接続）＋外部配布専用S3＋AI攻撃防御（後段フィルタリングLLM等、ガードレールは共通LiteLLM管理部署確認の上で必要に応じ適用）
2. **Langfuse（LLMOps基盤：`#507`〜`#510`）**：Langfuse v3（`langfuse-web`, `langfuse-worker`, `ClickHouse`＋Amazon EFS）＋論理DB `langfuse_core` ＋ トレース連携（Dify / Backend / 共通LiteLLM※要確認）
3. **Prod 無停止フォールバック切替（ECS Blue/Greenデプロイ：`#511`〜`#513`）**：ALBターゲットグループ切替によるアプリ層の無停止即時フォールバック切替への高度化

## 背景
構成図（`design/system_configration/aws_ai_dev_architecture_diagram.drawio`）の凡例で定義した来年度拡張スコープ（グレー表記の外部公開アプリおよびLangfuse）に加え、ProdのECS Blue/Green無停止切替を来年度（500番台）で管理する。（なお、パフォーマンス/負荷分離・Backend MCP公開・適宜実行AWS Lambda全7種は今年度1月以降の `#400` 配下 `#414`〜`#425` で実施する）
今年度（#300・#400）でTerraform IaCおよびDev→Stg→ProdのCI/CD・CodeBuild E2Eパイプラインが確立済みのため、来年度の各機能は原則としてTerraformモジュール拡張＋Dev検証→Stg E2E→Prod昇格の標準フローで安全に展開する。

### 優先順位の決め方
1. **外部公開アプリ（#501〜#506）**：外部顧客への価値提供に直結するため最優先で構築し、社内環境との厳格な認証・ネットワーク・ストレージ分離とセキュリティ回帰テストまで完遂する。
2. **Langfuse（#507〜#510）**：社内・外部双方のLLMトレース・RAG評価・コスト可視化を確立する（共通LiteLLMからの連携は別部署への設定申請を含む）。
3. **Prod ECS Blue/Green化（#511〜#513）**：外部顧客向け提供開始および複数タスク/高負荷運用に合わせた無停止リリース・即時フォールバック体制として導入する。

### 目安工数の見積方針
* 各サブissueの目安工数は **AI活用を前提としつつ、AWS設定確認・実機検証・障害訓練などAWSスキル習得に必要な時間は削減しない** 基準で算出している。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 外部顧客が指定グローバルIPから外部専用Cognito認証で安全にチャットアプリを利用でき、社内システムや内部成果物へ一切到達できないこと
- [ ] 外部公開アプリ上でSSEストリーミング・処理中ステータス・Markdown/表・Mermaid図・SVG画像・安全なファイルダウンロードがDify標準チャット同等に動作すること
- [ ] 社内Dify・Backend・共通LiteLLMの全AI実行トレースとコストがLangfuseで環境別（Dev/Stg/Prod）に可視化・分析できること
- [ ] Prod環境でリリース直後に問題が発生した際、ECS Blue/GreenのALBターゲットグループ切替により無停止かつ即時（数秒〜数十秒）で旧環境へフォールバックできること

# 対応内容
| 優先度(実施順) | 対応内容 |
| ---- | ---- |
| 1 | #501 [来年度/外部アプリ] 外部専用Cognito・外部配布専用S3・AI攻撃防御・Dify専用キー基盤のTerraform実装とDev構築 |
| 2 | #502 [来年度/外部アプリ] VPC内Lambda Web Function（API連携チャットUI・SSE・Mermaid/SVG安全描画・外部OIDC）の実装 |
| 3 | #503 [来年度/外部アプリ] 安全なファイルダウンロード（方式A/B）および最小権限SG（dify-api＋S3 VPCE限定）の実装・Dev検証 |
| 4 | #504 [来年度/外部アプリ] 外部用CloudFront＋AWS WAF（Global / us-east-1）・X-Origin-VerifyのTerraform実装とDev検証 |
| 5 | #505 [来年度/外部アプリ] 外部公開アプリのStg/Prod展開・GitHub Actions自動デプロイ・顧客IP変更PRフロー整備 |
| 6 | #506 [来年度/外部アプリ] CodeBuild Playwright E2Eへの外部アプリ機能・セキュリティ境界・機密遮断回帰テスト追加 |
| 7 | #507 [来年度/Langfuse] Langfuse v3イメージ共有ECRミラーリングとDB(langfuse_core)・S3・EFSのTerraform実装 |
| 8 | #508 [来年度/Langfuse] Langfuse v3（web/worker/ClickHouse）のECS Fargate＋ALB(langfuse.)Terraform実装とDev動作確認 |
| 9 | #509 [来年度/Langfuse] トレース3系統閉域連携（Dify・Backend SDK・別部署管理LiteLLM環境別メタデータ）の実装・Dev確認 |
| 10 | #510 [来年度/Langfuse] LangfuseのStg/Prod展開・CI/CDマイグレーション・監視追加およびE2Eトレース自動検証 |
| 11 | #511 [来年度/Prod BG] Prod/Stg向けECS Blue/Greenデプロイ基盤（ALB TG・リスナー・CodeDeploy/ECS BG）のTerraform実装 |
| 12 | #512 [来年度/Prod BG] Prod自動昇格GitHub ActionsパイプラインのBlue/Greenデプロイおよび即時切戻し対応 |
| 13 | #513 [来年度/Prod BG] StgでのBlue/Green無停止フォールバック訓練・DB後方互換ルール整備およびProd本番適用 |
