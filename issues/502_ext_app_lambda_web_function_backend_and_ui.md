# 目的
外部顧客向けチャットアプリ本体をVPC内配置のAWS Lambda Web Function（軽量チャットUI＋BFF、`iframe`非採用・API連携型）として実装し、外部OIDC認証、`X-Origin-Verify`検証、Response StreamingによるSSE中継、およびMermaid/SVG安全描画の動作を確認する。
（親issue: #500 / 前提: #501 / 目安工数: 1〜1.5日）

## 背景
設計書（第6.2節）では、社内Difyが開発組織IP限定＋社内Cognito＋`X-Frame-Options: DENY`で保護されているため `iframe` 埋め込みを採用せず、VPC内Lambda Web Functionから内部 `dify-api`（`/v1/chat-messages`）へ閉域接続するAPI連携型を採用する。Dify標準チャット同等のリッチ表示（ストリーミング・進捗・Markdown・Mermaid・SVG）をXSS等の脆弱性なく安全に描画する必要がある。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 外部専用CognitoによるOIDCログインが必須であり、未検証のオリジンヘッダ（WAFバイパス）リクエストは即座に403拒否されること
- [ ] `dify-api` の `response_mode: "streaming"` をLambda Response Streamingでリアルタイム中継し、処理中ステータス・Markdown/表・コード・Mermaid図・SVG画像を安全に描画できること
- [ ] 外部専用Cognitoの `sub` が `dify-api` の `user` パラメータへ強制セットされ、他顧客の会話履歴を参照できず、エラー詳細も顧客へ露出しないこと

# 対応内容
1. 外部提供アプリ（Lambda Web Adapter等を用いたNode.js/Next.jsまたは軽量Webフレームワーク＋Response Streaming有効化）の実装プロジェクトを作成する：
   - **オリジン検証ミドルウェア**：Secrets Managerから取得したシークレットとリクエストヘッダ `X-Origin-Verify` を定数時間比較し、不一致は即座に `403` を返却
   - **外部専用OIDC認証**：外部専用Cognito User PoolによるOIDCログイン・セッションCookie（`HttpOnly`, `Secure`, `SameSite=Lax`）検証・ログアウト実装
   - **Dify API連携BFF**：`dify-api`（VPC内閉域URL）へ外部専用Dify APIキーで接続し、認証済み外部ユーザーの `sub` を `user` パラメータへ強制注入。`dify-api` エラー詳細はログのみに記録し、顧客へは汎用エラーメッセージを返却
   - **SSEストリーミング＆進捗表示**：Lambda Response Streamingでチャンク中継し、`node_started`/`node_finished` イベントから「分析中…」「図を生成中…」等のステータスをUI表示
   - **安全なリッチ描画**：`react-markdown`＋`remark-gfm`、Mermaid図（`mermaid.js` で **`securityLevel: 'strict'`** 必須指定）、SVG画像（**DOMPurify** で `<script>` や `onload` 等のイベントハンドラを完全除去または `Blob URL` 経由 `<img>` 表示）
   - セキュリティヘッダ（HSTS, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, 厳格CSP）付与
2. コンテナ/ZIPビルド設定と単体テスト（`X-Origin-Verify`不一致403、外部OIDC検証、`sub`強制注入、DOMPurifyによる悪意あるSVG `<script>`/`onload` 除去、エラー汎用化）を実装し、ローカル＋Devモック環境で動作を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] `X-Origin-Verify` ヘッダなし／不一致リクエストが `403` で即時拒否されることを自動テストで確認した
- [ ] 外部専用Cognitoのログイン後に `dify-api` からのSSEストリーミングおよび `node_started`/`node_finished` 進捗表示がリアルタイム描画されることを確認した
- [ ] Mermaid図が `securityLevel: 'strict'` で描画され、`<script>` や `onload` を含む悪意あるSVG文字列がDOMPurifyで無害化されることを単体テストで確認した
- [ ] 顧客リクエスト側で別ユーザーの `user` パラメータを偽装送信しても、BFFが外部Cognitoの `sub` で強制上書きすることをテストで確認した
- [ ] `dify-api` 障害時に内部URL・スタックトレース・APIキーがレスポンスへ一切露出せず汎用メッセージが返ることを確認した
