# 目的
man環境（12月末までのDev相当・手動学習用）にAmazon ElastiCache（Valkey/Redis、Dify用）、AWS KMS暗号化鍵、および社内用途別Amazon S3バケット群を手作業で構築し、閉域からの読み書きと暗号化・アクセス制御を確認する。
（親issue: #200 / 前提: #304 / 目安工数: 1〜1.5日）

## 背景
設計書（第3章・第4章）では、DifyのCeleryワーカー／キャッシュにElastiCache（Valkey/Redis）を使用し、成果物・Difyアップロード・テストレポートをそれぞれ分離したS3バケットに保管する構成としている。なお、Backend（FastMCP）の複数タスク間OAuth状態共有としてのElastiCache連携は1月以降（`#414`・`#421`）へ回し、今年度はDify専用として構築する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Difyから利用できるElastiCache（Valkey/Redis）がプライベートサブネット内で稼働していること
- [ ] 社内成果物・Difyアップロード用のS3バケットが用途別に分離され、すべて非公開かつSSE-KMS暗号化されていること（※テストレポート用バケットはPhase 4 `#404` で追加）
- [ ] VPC内からS3 Gatewayエンドポイント経由で安全にオブジェクトの読み書きができること

# 対応内容
1. man環境（12月末までのDev相当・手動学習用）用のカスタマー管理KMSキー（CMK：S3・Secrets Manager・RDS/ログ等の暗号化用）を作成し、キーポリシーおよび自動ローテーションを設定する。
2. man環境（12月末までのDev相当・手動学習用）用のAmazon ElastiCache for Valkey（またはRedis OSS、Single-Node最小構成、転送中暗号化・保管時暗号化・AUTHトークン有効）をプライベートサブネットに作成し、AUTHトークンをSecrets Managerへ格納する。
3. ElastiCache用Security Groupを作成し、後続のDify SGからの6379ポートのみ許可するよう準備する（Backend SGからの接続は1月以降 `#414`・`#421` で追加）。
4. 社内用S3バケットを用途別に分離して作成する（全バケットでパブリックアクセス全ブロック、バージョニング、SSE-KMS暗号化、TLS強制バケットポリシーを有効化）：
   - 社内成果物用バケット（`*-dev-artifacts`）：未完了マルチパート削除ライフサイクル設定、署名付きURL用CORS設定
   - Difyストレージ用バケット（`*-dev-dify`）
   - ※テストレポート・証跡用バケット（`*-dev-test-reports`）はPhase 4 `#404` で追加
5. VPC内からElastiCacheへの`PING`/キー読み書き疎通、およびS3バケットへのアップロード/ダウンロード疎通を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] ElastiCache（Valkey/Redis）がTLS＋AUTH付きでプライベートサブネット内に稼働し、VPC内からの認証付き接続・SET/GETが成功し、無認証接続が拒否されることを確認した
- [ ] 社内成果物用・Dify用の2つのS3バケットが作成され、パブリックアクセス全ブロック・SSE-KMS・HTTP（非TLS）拒否ポリシーが有効であることを確認した
- [ ] VPC内から各S3バケットへのPut/Getが正常に動作し、作成されたオブジェクトがKMSで暗号化されていることを確認した
- [ ] KMSキーARN・ElastiCacheエンドポイント・S3バケット名およびCORS設定がIaC化用パラメータとして記録されている
