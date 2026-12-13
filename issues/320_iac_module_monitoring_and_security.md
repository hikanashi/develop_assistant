# 目的
CloudWatch Logs一本化・メトリクスアラーム・Amazon SNS通知・Amazon GuardDuty・AWS CloudTrailを構築するTerraform監視・セキュリティモジュールを作成・検証する。
（親issue: #300 / 前提: #313, #318, #319 / 目安工数: 0.5〜1日）

## 背景
Dev手動構築（#313）で検証したログ監視・脅威検知設定をTerraformモジュール化する。CloudWatch Logsの保持期間は設計書第11.1節どおり環境別（Dev: 7〜14日、Stg: 14〜30日、Prod: 30〜90日）に設定できるようにする（適宜実行Lambda全7種は来年度 `#416`〜`#417`, `#424`〜`#425` で追加するため、本モジュールは監視・セキュリティ基盤のみに専念する）。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 全ロググループの保持期間・WAFログフィルタ・アラーム・SNS通知・GuardDuty・CloudTrailが環境別パラメータで一貫構築できること
- [ ] アプリERROR・ALB 5xx・WAF BLOCK急増・GuardDuty検知・設定変更のすべてがSNSアラートへ接続されていること

# 対応内容
1. `modules/monitoring_security` を作成する：
   - 全サービス用CloudWatch Log Groupと環境別 `retention_in_days` 設定
   - SNSアラートトピック＋通知先連携（Webhook通知やAmazon Q Developer in chat applications / メールサブスクリプション設定）
   - メトリクスフィルター＆CloudWatchアラーム（アプリERROR・ALB 5xx・WAF BLOCK急増・IAM/SG/WAF/Cognito変更）
   - GuardDuty有効化＋EventBridge→SNS通知ルール、CloudTrail（CloudWatch Logs統合＋短期ライフサイクルS3）
2. 静的検証およびDev/Stg/Prodパターンの `terraform plan` を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `modules/monitoring_security` で `terraform fmt -check`, `terraform validate`, セキュリティ静的解析がPASSする
- [ ] 全ロググループに保持期間設定（無期限なし）が適用されていることを `plan` で確認した
- [ ] 主要アラーム（アプリERROR・ALB 5xx・WAF BLOCK・GuardDuty・設定変更）がすべてSNSトピックへ接続されていることを確認した
