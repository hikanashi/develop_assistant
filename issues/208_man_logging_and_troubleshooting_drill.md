# 目的
man環境にログ監視基盤（`man-` 専用CloudWatch Logsグループ・保持期間・WAFログフィルタ・メトリクスアラーム・`man-` 専用Amazon SNS通知）を手作業で構築し、実際の異常検知から通知およびCloudWatch Logs Insights横断調査までの動作を確認する。
（親issue: #200 / 前提: #202, #204, #206, #207 / 目安工数: 1〜1.5日 ※Dev同居アカウントのためGuardDuty・アカウント全体CloudTrailは新規有効化せず `#401` のTerraformへ委ねる）

## 背景
設計書（第11章）では、初期フェーズの運用シンプル化とリアルタイム監視のため、S3長期監査集約は行わずAmazon CloudWatch Logs（＋Amazon SNS通知）へ全ログを一本化する構成としている。また、AWS未経験メンバーが障害発生時にCloudWatch Logs Insights・Live Tailで原因特定できる運用感覚をman学習段階で掴むことも重要な目的である（適宜実行Lambda全7種のログ・DLQ監視は1月以降 `#416`・`#425` で追加する）。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] ECS・RDS・ALB・WAF・CloudTrailの全ログがCloudWatch Logsへ集約され、保持期間（man: 7〜14日）とコスト抑制フィルタが設定されていること
- [ ] アプリERROR・ALB 5xx・WAF BLOCK急増・GuardDuty検知・IAM/WAF変更がAmazon SNS経由でSlack/Teams/メールへ即時通知されること
- [ ] CloudWatch Logs Insightsを使ってリクエストIDやCognito `sub` で一連の処理を横断調査できること

# 対応内容
1. 各サービスのログ出力をCloudWatch Logsへ統合し、保持期間（Retention）を設定する：
   - ECS Fargate（Frontend / Backend / Dify 7種）・RDS PostgreSQL：14日
   - ALB（Vended Logs）・AWS WAF（`BLOCK` / `COUNT` のみフィルタ配信）：7日
   - CloudTrail（管理イベントをCloudWatch Logs統合、仕様上必要な最小S3バケットには短期ライフサイクル設定）：14日
2. 通知先Amazon SNSトピックを作成し、運用チャット（Slack / Teams / メール、Amazon Q Developer in chat applications等）へサブスクリプションを設定する。
3. 主要なCloudWatchメトリクスフィルター／アラームおよびEventBridgeルールを作成する：
   - Backend/Frontend/Difyの `ERROR` ログ急増
   - ALB `HTTPCode_ELB_5XX_Count` / `HTTPCode_Target_5XX_Count`
   - WAF `BlockedRequests` 急増
   - CloudTrail経由のIAM / SG / WAF / Cognito設定変更検知
4. **（Dev同居アカウントでの衝突回避）** Amazon GuardDuty（1アカウント・1リージョンに1つのみ）およびアカウント全体のCloudTrail証跡は手動で新規有効化・変更しない（1月以降 `#401` のTerraform適用時の衝突を防ぐため）。
5. テストエラー発生により `man-` 専用SNSトピックへのアラーム通知到達を確認し、CloudWatch Logs Insightsでの横断クエリ例（リクエストID・`sub` 検索）をドキュメント化する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] 全対象サービス（ECS/RDS/ALB/WAF/CloudTrail）のログがCloudWatch Logsへ出力され、すべて保持期間が設定（無期限ロググループなし）されていることを確認した
- [ ] WAFログが `BLOCK` / `COUNT` のみ取り込むフィルタ設定になっていることを確認した
- [ ] テストアラーム（アプリERROR・GuardDutyサンプルFinding）を発報させ、SNS経由で運用通知先へ即時到達することを確認した
- [ ] CloudWatch Logs InsightsでリクエストIDまたは `sub` をキーにFrontend→Backendの処理ログを横断検索できることを確認し、代表的なクエリを解析手順書へ記録した
