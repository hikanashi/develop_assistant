# 目的
Langfuse v3および3系統トレース連携をStg・Prod環境へ展開し、CI/CDパイプライン・CloudWatch Logs/SNS監視・CodeBuild E2Eテストでのトレース自動検証を組み込んで、LLMOps基盤の本番運用を開始する。
（親issue: #500 / 前提: #509 / 目安工数: 1〜1.5日）

## 背景
Devで動作と負荷特性を確認したLangfuse v3をStg・Prodへ水平展開する。ProdではClickHouse用EFSの定期バックアップ・Multi-AZ冗長（`langfuse-web` / `langfuse-worker`）・長期ログ保持を適用し、StgのCodeBuild E2Eテストにも「AI実行後にLangfuseへトレースが記録されること」の自動検証を追加する（設計書第7.3節）。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] StgおよびProd環境でLangfuse v3（`langfuse.stg.*` / `langfuse.prod.example.com`）がTerraform＋CI/CDで一貫管理・稼働していること
- [ ] LangfuseサービスのエラーやEFS容量/ClickHouse異常がCloudWatch Logs＋SNSで即時通知されること
- [ ] StgのCodeBuild E2Eテストで、Dify/Backend実行後にLangfuseへトレースが正常記録されたことまで自動検証されること

# 対応内容
1. `envs/stg` および `envs/prod` に `langfuse_storage`・`ecs_langfuse`・ALB `langfuse.` ルーティングを有効化し、各環境のRDSに論理DB `langfuse_core` と専用ロールを初期化する。
2. 監視モジュール（`modules/monitoring_security`）にLangfuse関連アラーム（`langfuse-web`/`worker`/`clickhouse` のERRORログ・タスク停止・EFSバーストクレジット/ストレージ使用率アラーム）を追加する。
3. Stg・ProdそれぞれのLangfuseプロジェクトキーをSecrets Managerへ登録し、Dify・Backend・共通LiteLLM（別部署へStg/Prod用メタデータ連携依頼）のトレース連携を有効化する。
4. 既存CI/CDおよび安全アップグレード手順（`versions.json`）へLangfuse v3の3イメージを組み込み、Prod事前バックアップ手順へClickHouse用EFSバックアップ確認を追加する（設計書第9.3節）。
5. Stg CodeBuildのPlaywright E2Eテスト（#407）に、AI実行後Langfuse API経由でトレース記録を確認するアサーションを追加し、`release`→`main`（手動承認）でStg/Prod展開・検証を完了する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] StgおよびProd環境でLangfuse v3が稼働し、`https://langfuse.stg.*` / `https://langfuse.prod.example.com` へ社内Cognito認証経由でアクセスできることを確認した
- [ ] Stg CodeBuild E2EテストにLangfuseトレース記録検証が追加され、全件PASSすることを確認した
- [ ] Langfuse関連アラーム（アプリERROR・EFS監視等）がSNS通知へ連携され、Prod事前バックアップ手順にEFSスナップショット確認が追記されている
- [ ] `envs/dev`, `envs/stg`, `envs/prod` すべての `terraform plan` が差分ゼロであることを確認した
