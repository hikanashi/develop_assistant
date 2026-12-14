# 目的
外部公開アプリのエントリーポイントであるAmazon CloudFront（`idb-chat-ext.`・Response Streaming対応・`X-Origin-Verify`付与）および外部用AWS WAF（Global / `us-east-1`、開発組織IP＋指定外部顧客IP＋Stg NAT EIP）をTerraformモジュールとして実装し、Dev環境でアクセス制御とWAFバイパス防止を確認する。
（親issue: #500 / 前提: #503 / 目安工数: 1〜1.5日）

## 背景
設計書（第2.3節・第2.4節）では、外部公開アプリは `Route 53` → `CloudFront`（＋`AWS WAF Global (us-east-1)`）→ `Lambda Function URL` の構成とし、CloudFrontのカスタムオリジンヘッダ（`X-Origin-Verify`）またはOACによりLambda Function URLへの直接アクセス（WAFバイパス）を遮断する。CloudFront用ACM証明書およびWAFは `us-east-1` リージョンでのプロビジョニングが必要となる。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 開発組織IPおよび指定外部顧客IPのみが `https://idb-chat-ext.*` へアクセスでき、その他の第三者IPはCloudFront WAFで確実にBlockされること
- [ ] Lambda Function URLへ直接アクセスしても `X-Origin-Verify` 不一致（またはOAC）により403で拒否され、WAFバイパスが不可能なこと
- [ ] CloudFront経由でもSSEストリーミング（応答の逐次表示）や方式Bの大容量署名付きURLダウンロードが正常に機能すること

# 対応内容
1. Terraformに `us-east-1` エイリアスプロバイダを追加し、モジュール `modules/ext_app_cloudfront_waf` を作成する：
   - ACM証明書（`us-east-1`、`idb-chat-ext.{env_domain}`、Route 53 DNS検証）
   - 外部用AWS WAF（`CLOUDFRONT` スコープ、`us-east-1`）：Priority 1（開発組織IP＋指定外部顧客IP［変数リスト管理］＋Dev/Stg NAT EIP 以外Block）、Priority 2（Rate-based）、Priority 3〜5（Common/KnownBadInputs/SQLiマネージドルール＋誤検知調整）＋WAFログ（`BLOCK`/`COUNT`のみCloudWatch Logs配信）
   - CloudFront Distribution：
     - オリジン1：Lambda Function URL（カスタムオリジンヘッダ `X-Origin-Verify` をSecrets Manager連携またはローテーション対応で付与、キャッシュ無効化・SSEストリーミング透過設定）
     - オリジン2（方式B利用時）：外部配布専用S3バケット（OAC＋Trusted Key Groupによる短命署名付きURL専用ビヘイビア）
     - Response Headers Policy（HSTS, `nosniff`, `DENY`, CSP）
     - CloudFront標準ログ v2（監視必要フィールド選択配信→CloudWatch Logs、環境別保持期間）
   - Route 53 Aliasレコード（`idb-chat-ext.{env_domain}` → CloudFront）
2. `envs/dev` へ適用し、Dev環境でエンドツーエンド確認を実施する：
   - 許可IPから `https://idb-chat-ext.dev.*` へアクセス→外部Cognitoログイン→チャットSSEストリーミング・Mermaid/SVG描画・ファイルDL（方式A/B）
   - 許可IP外からのアクセスがCloudFront WAFで403 Blockされること
   - Lambda Function URLへ直接アクセスして403拒否されること

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `https://idb-chat-ext.dev.*` 経由で外部専用Cognito認証・SSEストリーミングチャット・Mermaid/SVG表示・ファイルDL（方式A/B）が正常動作することを確認した
- [ ] 非許可IPからのアクセスが外部用AWS WAF（Priority 1）でBlockされ、CloudWatch LogsへBLOCKログが記録されることを確認した
- [ ] Lambda Function URLのエンドポイントへ直接HTTPSアクセスした際、403で確実に拒否される（WAFバイパス不可）ことを確認した
- [ ] 社内用Cognitoアカウントでは `https://idb-chat-ext.dev.*` へログインできないこと、および外部用アカウントでは `https://idb-app.dev.*` へログインできないことを確認した
