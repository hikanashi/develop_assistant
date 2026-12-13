# 目的
Terraformで構築したStg環境に対して、手動でのコンテナ適用・DBマイグレーション・全サービス結合動作確認およびWAF/監視検証を実施し、Phase 3（Prod IaC構築）へそのまま展開できる品質を保証する。
（親issue: #300 / 前提: #322 / 目安工数: 1〜1.5日）

## 背景
実行順ステップ2の完了ゲートである。Terraformで構築したStg環境が、Dev手動環境と同等以上に動作し、かつStg固有のセキュリティ設定（`/docs`無効化、WAF Blockモード、Backend完全閉域、CodeBuild閉域接続）が意図どおり機能することを手作業で隅々まで確認する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Stg環境でWebアプリ・Backend(閉域REST)・Dify 1.21.0・ログ監視が一気通貫で正常動作すること
- [ ] Stg環境のBackendが外部ALBに一切接続されておらず、かつ社内VPC内でも `/docs` が無効化されていること
- [ ] CodeBuild（VPC統合）からBackend閉域RESTおよびNAT固定EIP経由のALBへ疎通できること

# 対応内容
1. Stg ECSクラスター上でOne-offタスク（`RunTask`）によりBackendのAlembicマイグレーションおよび初期シード投入を実行し、`dify-api` のDBマイグレーション完了と全ECSサービス（Frontend・Backend・Dify全7種）のHealthy起動を確認する。
2. Stg Cognito（社内用）に検証用ユーザー（管理者・一般グループ）を作成する。
3. 全サービス手動結合確認を実施する：
   - `https://app.stg.*`（Cognito MFAログイン）→BFF→閉域Backend→成果物登録＆S3署名付きURLアップロード→`idb_app_core`保存・取得
   - `https://dify.stg.*`（Cognitoログイン）→共通LiteLLM（発行済みStg Virtual Key）接続・ナレッジ検索・ワークフロー実行・Backend連携
   - `https://app.stg.*` 等への非許可IPからのアクセス遮断、Backendへの外部経路非存在・`/docs`無効化確認、WAF Blockモードでの実業務ペイロード通過確認
4. Stg CodeBuildの疎通テスト（ダミー `buildspec`）を実行し、VPC内Backend接続およびNAT EIP経由の外部ALB疎通を確認する。
5. CloudWatch Logs出力・保持期間・テストアラームのSNS通知到達を確認し、発見されたTerraform修正点をモジュールへ反映して `terraform plan` 差分ゼロにする。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Stg環境の全ECSサービス（Frontend・Backend・Dify 7種）がHealthy稼働していることを確認した
- [ ] Web→BFF→REST→S3連携、Dify→共通LiteLLMの一連の業務シナリオがStgで全件PASSした
- [ ] 許可IP外遮断、Backend外部到達不可、`/docs`無効化、WAF Block動作、およびSNSアラート通知を確認した
- [ ] Stg CodeBuildからBackend閉域エンドポイントおよびNAT EIP経由ALBへ疎通できることを確認した
- [ ] Stg検証で見つかった修正がTerraformモジュールへ反映され、`envs/stg` の `terraform plan` が差分ゼロである
