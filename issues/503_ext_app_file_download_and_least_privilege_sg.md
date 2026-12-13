# 目的
外部公開アプリに安全なファイルダウンロード機能（方式A：S3 Gateway VPCE経由直接ストリーミング返却、方式B：大容量向け短命CloudFront署名付きURL）を実装し、Lambda Web FunctionのVPC配置および最小権限Security Group（内部`dify-api`特定ポート＋S3 VPCEのみ許可）をTerraform化してDev環境で動作・越境遮断を確認する。
（親issue: #500 / 前提: #501, #502 / 目安工数: 1〜1.5日）

## 背景
設計書（第2.3節・第6.2節）では、Dify応答にS3署名付きURLを直接埋め込むことによる期限切れやWAFバイパスを防ぐため、チャット応答にはファイルID（`/api/download/{file_id}`）のみを返却し、ファイルサイズに応じた方式A/Bで安全に返却する。また、Lambda Web FunctionのSGは内部 `dify-api` とS3 Gateway VPCE以外（Backend・RDS・ElastiCache等）への通信を構造的に遮断する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] チャットで生成されたSVG/PDF/HTML/テキスト等を `/api/download/{file_id}` 経由で安全に（過去履歴からも期限切れなしで）ダウンロードでき、XSS実行リスクがないこと
- [ ] 他顧客が生成したファイルIDを指定しても所有者権限チェックで確実に拒否（403/404）されること
- [ ] 外部アプリLambdaのSecurity Groupから、Backend・RDS・ElastiCache等の社内リソースへ一切通信できないことが実機で検証されていること

# 対応内容
1. 外部公開アプリへ `/api/download/{file_id}` エンドポイントを実装する：
   - 外部専用Cognitoセッションおよびファイル所有者権限（`sub` 照合）を厳格検証
   - **方式A（数MB以下・標準推奨）**：S3 Gateway VPCE経由で外部配布専用S3バケットからオブジェクトを取得し、`Content-Disposition: attachment; filename="..."` および `X-Content-Type-Options: nosniff` を付与してストリーミング返却（SVG/HTMLの同一オリジン実行を防止）
   - **方式B（大容量ファイル閾値超過時）**：所有者検証後に短命なCloudFront署名付きURL（CloudFront鍵ペア管理）をオンデマンド発行してリダイレクト
2. Terraformモジュール `modules/ext_app_lambda` を作成する：
   - Lambda Web Function（VPC Private Subnet配置、Function URL有効化＋`InvokeMode = RESPONSE_STREAM`、最小権限IAM実行ロール［外部配布専用S3バケットRead・Secrets Manager該当シークレット・KMS・CloudWatch Logsのみ］）
   - **最小権限Security Group**：アウトバウンドは内部 `dify-api` の特定ポート、S3 Gateway VPCE（プレフィックスリスト）、Secrets Manager VPCE、および外部Cognito OIDC用HTTPSのみ許可。Backend・RDS・RDS Proxy・ElastiCache・他ECSコンテナへの経路は一切許可しない
   - `dify-api` SGのインバウンドに外部アプリLambda SGからの特定ポートのみ追加許可
3. `envs/dev` へ適用し、Dev環境で以下を検証する：
   - 方式A（SVG/PDF/HTML）ダウンロード時のレスポンスヘッダ確認、および他ユーザー `file_id` 拒否確認
   - 方式B（大容量ダミーファイル）での短命CloudFront署名付きURL生成確認（CloudFront連携は #504 で最終疎通）
   - Lambdaから内部 `dify-api` への閉域接続成功と、Backend / RDS / ElastiCacheへの接続がタイムアウト（SG遮断）することの実証

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `/api/download/{file_id}` の方式Aで `Content-Disposition: attachment` および `X-Content-Type-Options: nosniff` が付与されてファイルダウンロードでき、他ユーザーの `file_id` が403/404で拒否されることを確認した
- [ ] 大容量ファイル指定時に方式B（短命署名付きURL発行ロジック）へ正しく分岐することを単体・結合テストで確認した
- [ ] Dev環境の外部アプリLambdaから内部 `dify-api` へVPC閉域接続でき、Backend・RDS・ElastiCacheへの接続試行がSGで完全に遮断されることを実証した
- [ ] Lambda実行ロールが社内成果物用S3バケットや社内シークレットへアクセスできない（AccessDenied）ことを確認した
