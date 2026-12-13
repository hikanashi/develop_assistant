# ログ監視・アラート設計（CloudWatch Logs 一本化構成）

> 上位ドキュメント: [AWS AI駆動開発システム アーキテクチャ設計書](../aws_ai_dev_architecture_design.md)

初期フェーズではS3への監査ログ長期集約は行わず、**Amazon CloudWatch Logs（＋Amazon SNS 通知）へすべての監視ログを一本化**することで、リアルタイム監視・横断調査・運用シンプル化を両立します。

---

## 1. ログ収集と保持期間（コスト管理方針）

CloudWatch Logsの取り込み・保管コスト肥大化を防ぐため、全ロググループに環境別の保持期間（Retention）を設定し、WAFやCloudFrontではフィルタリング・フィールド選択を活用します。

| ログ対象 | 出力方式 | 推奨保持期間（目安） | コスト抑制・フィルタ方針 |
| :--- | :--- | :--- | :--- |
| **ECS on Fargate**<br>（FE / Backend(FastAPI+FastMCP) / Dify (+ `dify-auth-proxy`) / Langfuse） | `awslogs` ドライバ（`logs` VPCE 経由） | Dev: 14日 / Stg: 30日 / Prod: 90日 | 構造化 JSON 形式で出力し、本番は `INFO` 以上に限定。 |
| **AWS Lambda**<br>（外部Web Function / 適宜実行7種） | 標準自動出力 | Dev: 14日 / Stg: 30日 / Prod: 90日 | 同上。 |
| **RDS PostgreSQL** | RDS ログエクスポート（`postgresql`） | Dev: 14日 / Stg: 30日 / Prod: 90日 | スロークエリ閾値を設定し、全クエリ出力は避ける。 |
| **ALB / CloudFront** | Vended Logs / 標準ログ v2（JSON） | Dev: 7日 / Stg: 14日 / Prod: 30〜90日 | CloudFront v2 は監視に必要なフィールドのみ選択配信。 |
| **AWS WAF**<br>（社内用・外部用） | CloudWatch Logs 直接配信 | Dev: 7日 / Stg: 14日 / Prod: 90日 | **`BLOCK` / `COUNT` のみ**にフィルタリングして取り込み量を削減。 |
| **CloudTrail** | CloudTrail → CloudWatch Logs 統合 | Prod: 90〜365日（監査要件に応じて調整） | IAM / SG / WAF / Cognito 変更などの管理イベントを中心に監視。 |

> **補足:** AWS CloudTrailの証跡（Trail）作成時は仕様上S3バケットの指定が必要になる場合がありますが、監視・検索の窓口はCloudWatch Logsに統一し、S3側のライフサイクルで短期削除または最小保管とすることで運用をシンプルに保ちます。

---

## 2. 監視・アラート通知と障害調査

* **リアルタイム監視・通知**: CloudWatch メトリクスフィルター／ログアラーム（アプリ `ERROR`・ALB `5xx`・WAF `BLOCK` 急増・DLQ滞留・IAM/WAF設定変更など）および GuardDuty・CodeBuild の EventBridge イベントを **Amazon SNS** へ集約し、Slack / Teams / メールへ即時通知する。
* **横断調査**: **CloudWatch Logs Insights** と **Live Tail** を使い、リクエストIDやCognitoの `sub` をキーに「ALB → Frontend → Backend(FastAPI/FastMCP)」および「ALB → Dify（Web / REST API / MCPサーバー）→ Backend(API / 内部MCP)」の一連の処理を横断検索する。
* **将来の拡張性**: 将来的に1年以上の長期監査保管が必要になった場合は、CloudWatch Logsのサブスクリプションフィルターや各サービスの配信先追加により、後からS3保管（Glacier移行含む）を容易に追加できる。
