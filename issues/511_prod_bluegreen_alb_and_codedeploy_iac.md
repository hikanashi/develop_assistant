# 目的
Prod環境（および事前検証用Stg環境）の主要ECSサービス（Frontend・Backend）に対して、ALBターゲットグループ切替によるECS Blue/Greenデプロイ基盤（Blue/Greenターゲットグループ・テスト用リスナー・CodeDeployまたはECSネイティブBlue/Green・CloudWatchアラーム自動切戻し）をTerraformモジュールとして実装し、Stgで基盤動作を確認する。
（親issue: #500 / 前提: #335完了 / 目安工数: 1.5〜2日）

## 背景
今年度（#410）ではECS Deployment Circuit Breaker＋旧 `@sha256` ダイジェスト再デプロイによるロールバックを実現したが、新タスク再起動を伴うため切戻しに数分を要する。来年度は外部公開アプリ提供後の可用性要件強化に合わせ、旧環境（Blue）を温存したまま新環境（Green）をテストリスナーで検証し、問題発生時はALBターゲットグループ切替により数秒〜数十秒で無停止フォールバックできるBlue/Greenデプロイ構成へ高度化する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 本番トラフィックを流す前に、Green環境を専用テストリスナー経由で動作確認（スモーク検証）できること
- [ ] 本番トラフィックをGreenへ切り替えた後、一定時間（Bakeタイム）Blue環境を待機させ、CloudWatchアラーム発報時に自動でBlueへ即時切戻しできること
- [ ] 既存のセキュリティ制御（IP制限・WAF・`idb-backend-mcp.` Priority 10/20/25/30による `/api/*` 404遮断）がBlue/Green両環境およびテストリスナーでも一切緩まないこと

# 対応内容
1. AWS ECSネイティブBlue/GreenデプロイまたはAWS CodeDeploy（ECS Blue/Green）の採用方式を現行Terraform/AWSプロバイダ互換性・ECS Service Connect対応可否を踏まえて選定・設計する（制約事項・ADRを記録）。
2. `modules/edge_alb_waf` および `modules/ecs_app` を拡張し、`enable_blue_green = true` フラグで以下を構成できるようにする：
   - Frontend・BackendそれぞれにBlue用／Green用ターゲットグループペアを作成
   - 社内ALBにGreen検証用のテストリスナー（例: HTTPS 8443、開発組織IP＋CodeBuild SGのみ許可、本番と同一のCognito認証および `#420` 適用後は `idb-backend-mcp.` 404遮断ルールも同一適用）を追加
   - デプロイ制御リソース（CodeDeploy Application/Deployment Group または ECS Blue/Green設定）：トラフィック切替方式（AllAtOnce / Canary選択可）、Bakeタイム（旧Blueタスク保持時間、例: 30〜60分）、CloudWatchアラーム（ALB 5xx急増・Target Unhealthy・Backend ERROR急増）連動の自動ロールバック設定
   - Terraformと外部デプロイコントローラ間のタスク定義/ターゲットグループ競合を防ぐ `lifecycle { ignore_changes }` 設計
3. Stg環境へ `enable_blue_green = true` を適用して `terraform apply` を実行し、Blue/Greenリソース作成およびセキュリティ境界（テストリスナーでも非許可IP・`/api/*` が遮断されること）を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] 採用したBlue/Green方式（ECSネイティブBG または CodeDeploy）の選定理由・Service Connect整合性・Terraform State競合対策がADRとして記録されている
- [ ] Stg環境でBlue/Greenターゲットグループペア・テストリスナー・アラーム連動自動ロールバック設定がTerraformで構築でき、`terraform plan` に不要な差分が出ないことを確認した
- [ ] テストリスナーにおいても許可IP外遮断および `#420` 適用後の `idb-backend-mcp.` 経由 `/api/*` 404遮断が本番リスナーと同等に機能することを確認した
