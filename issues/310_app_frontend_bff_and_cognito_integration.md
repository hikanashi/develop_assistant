# 目的
Frontend（Next.js）をBFF（Backend for Frontend）構成へ対応させ、ALBのCognito認証ヘッダ検証、VPC内閉域Backend REST API呼び出し、およびS3署名付きURLによるファイル送受信を実装・検証する。
（親issue: #300 / 前提: #309 / 目安工数: 0.5〜1日）

## 背景
設計書（第2.2節）では、Backend REST API（`/api/*`）に外部公開口を一切持たせず、ブラウザからはFrontend（Next.js）のサーバーサイド／API Routes（BFF）のみへ通信し、BFFからVPC内プライベート通信（ECS Service Connect）でBackend REST APIを呼び出す構成としている。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] ブラウザからBackendへ直接通信せず、Next.js BFF経由で閉域のBackend REST APIを呼び出せること
- [ ] ALBが付与するCognito認証ヘッダからログインユーザーの識別子・グループ情報を安全に検証・取得し、Backendへ伝播できること
- [ ] ブラウザからS3署名付きURL/POST Policyを使って成果物ファイルを直接アップロード・ダウンロードできること

# 対応内容
1. Next.js サーバーサイド（Route Handlers / Server Components）にて、ALBのCognito認証ヘッダ（`x-amzn-oidc-data` の署名検証および `x-amzn-oidc-identity` / グループクレーム抽出）を処理する認証ヘルパーを実装する（ローカル開発時は環境変数による開発モック切替に対応）。
2. BFF層から `BACKEND_URL`（ECS Service Connectの閉域DNS、例: `http://backend.dev.internal:8080`）へ認証済みユーザーコンテキスト・リクエストIDを付与してREST APIを呼び出すクライアントを実装する。
3. 成果物ファイルのアップロード／ダウンロードUIとBFFルートを実装し、Backendから取得した短命のS3署名付きURL / POST Policyを用いてブラウザ⇔S3間で直接ファイル転送できるようにする。
4. セキュリティレスポンスヘッダ（HSTS, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, 基本CSP）およびALBヘルスチェック用エンドポイント（`/api/health` 等）を実装する。
5. 本番相当のマルチステージ `Dockerfile`（非rootユーザー実行・Next.js standalone出力）を整備し、単体テスト・ビルド・ローカルCompose結合確認を実施する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `npm run build` および `npm run lint`・単体テストがエラーなく完了し、マルチステージDockerイメージがビルド・起動できる
- [ ] ブラウザのDevToolsネットワーク確認で、Backend REST APIへの直接通信が発生せず、すべてのAPI通信がFrontend BFF経由で行われていることを確認した
- [ ] ALB Cognitoヘッダ（テスト署名付きJWT）の検証成功・改ざん拒否の単体テストがPASSする
- [ ] S3署名付きURL経由のファイルアップロード／ダウンロードおよびレスポンスのセキュリティヘッダ付与を確認した
