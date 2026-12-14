# 目的
man環境にAmazon ECS on Fargateクラスター（ECS Service Connect含む）を手作業で構築し、FrontendおよびBackend（閉域REST）をデプロイして、Webログイン・閉域REST連携・S3連携・Backend完全非公開の動作を確認する。
（親issue: #200 / 前提: #302, #201, #202, #203, #204, #309, #310 / 目安工数: 1.5〜2日）

## 背景
実行順ステップ1のアプリ本体稼働確認タスクである。メンバーがAWSマネジメントコンソール上でECSクラスター・タスク定義・サービス・Service Connect・ターゲットグループヘルスチェック・CloudWatchログ調査の手順を実体験で習得することも目的とする。なお、Backend MCP公開は1月以降（`#420`〜`#421`）のため、今年度はBackendに対するALBターゲットグループやALBからのSG許可を一切設けず、完全にVPC閉域（`desiredCount = 1` 固定・RDS直接TLS接続）で稼働させる。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 開発組織IPのブラウザから `https://idb-app-man.dev.*` へアクセスし、Cognito認証後にFrontend画面からBackend（RDS `idb_app_core`）のデータを取得・更新できること
- [ ] ブラウザ⇔S3間の署名付きURLファイルアップロード・ダウンロードが動作すること
- [ ] BackendコンテナがALBターゲットグループへ一切紐づいておらず、外部からBackend REST APIへ到達できないことが実機確認できていること

# 対応内容
1. Frontend・Backendコンテナイメージをビルドし、不変タグ（GitコミットSHA等）でSharedアカウントの共有ECRへPushし、取得した `@sha256` ダイジェストを控える。
2. 同一AWSアカウント（`man-` 分離）にECSクラスター（`ai-dev-dev-cluster`）とECS Service Connect名前空間（例: `dev.internal`）を手動作成する。
3. タスク実行ロール（共有ECR Pull・Secrets Manager取得・KMS復号・CloudWatch Logs出力）およびアプリ用タスクロール（Frontend最小権限、Backend：S3成果物バケット・Secrets Manager・KMS等）を作成する。
4. Security Groupを最小権限で作成する：
   - Frontend SG: 社内ALB SGからのポート3000のみ許可
   - Backend SG: **Frontend SGからのポート8000のみ許可**（ALB SGからの受信は許可しない）。アウトバウンドはRDS（5432）・VPCE・NAT（ECR等）へ許可
5. FrontendおよびBackendのECSタスク定義（`@sha256`指定・Secrets Manager注入・`awslogs`出力）とECSサービス（Service Connect登録・FrontendのみALBターゲットグループ紐づけ・Backendは `desiredCount = 1` 固定）を手動作成する。
6. ECS One-offタスク（`RunTask`）でBackendのAlembicマイグレーション（`alembic upgrade head`）および初期シード投入（`python -m app.cli seed`）を実行し、`idb_app_core` テーブル作成を確認する。
7. 実機動作確認を実施する：
   - `https://idb-app-man.dev.*` へCognitoログイン→BFF→閉域Backend→RDSデータ表示・更新・S3ファイルアップロード/ダウンロード
   - 外部（開発組織IP含む）からBackendへの直接経路が存在しないこと（ALB経由で到達不可であること）を確認
8. ECSタスク起動失敗時の停止理由確認やCloudWatch Logs確認手順をメンバー向け解析メモに記録する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Frontend・BackendのECSサービスがHealthy状態で稼働（Backend 1タスク固定）し、Service Connect経由でFrontend→Backendの閉域REST通信が成功することを確認した
- [ ] One-offタスクによるDBマイグレーションおよびシード投入が終了コード0で完了した
- [ ] ブラウザから `https://idb-app-man.dev.*` でCognito認証後にデータ参照・更新およびS3署名付きURLファイル連携が正常に動作することを確認した
- [ ] Backend SGがFrontend SG以外のインバウンドを許可しておらず、外部ALBからBackendへ到達できないことを確認した
- [ ] タスク定義の環境変数・シークレット一覧・SGルール・障害解析メモが記録されている
