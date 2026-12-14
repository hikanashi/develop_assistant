# 目的
Stg環境のAWS CodeBuild（VPC統合）で実行するPlaywright E2Eテストへ、外部公開アプリの機能検証およびセキュリティ境界・機密情報遮断の自動回帰テストを追加し、`release` マージごとに自動検証される体制を確立する。
（親issue: #500 / 前提: #505 / 目安工数: 1〜1.5日）

## 背景
設計書（第7.3節）では、StgのCodeBuild（NAT Gateway固定EIPを外部用WAF IP Setへ自動登録）から外部公開アプリへアクセスし、外部専用Cognito認証・SSEストリーミング・Mermaid/SVG描画・ファイルDLに加え、内部機密ワード遮断やWAFバイパス拒否・認証分離を自動回帰テストで担保する方針としている。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 外部公開アプリの主要機能（外部Cognitoログイン・SSEチャット・Mermaid/SVG描画・ファイルDL）がStgデプロイごとにPlaywrightで自動検証されること
- [ ] WAFバイパス（Function URL直接アクセス403）、社内/外部Cognitoのトークン越境拒否、他顧客ファイルDL拒否、および内部機密ワード遮断（Bedrock Guardrails）が自動回帰テストで保証されること

# 対応内容
1. StgアカウントのSecrets Managerに外部公開アプリテスト用の外部Cognitoアカウント2名分（顧客A・顧客B：履歴/ファイル分離検証用）を登録する。
2. Playwright E2Eスイート（`tests/e2e/external_app/`）に以下シナリオを追加する：
   - **機能E2E**：`https://idb-chat-ext.stg.*` へ外部Cognito（顧客A）でログイン → 質問送信＆SSEストリーミング・進捗表示確認 → Mermaid図・SVG画像が安全にDOM描画（`<script>`タグ不在）されること確認 → 生成ファイルの `/api/download/{file_id}` ダウンロード（`attachment`/`nosniff`ヘッダ確認）
   - **分離・セキュリティ回帰**：
     - 顧客Bのセッションで顧客Aの `file_id` ダウンロードを試行し403/404拒否されること
     - Lambda Function URLへ直接リクエストして403拒否されること
     - 社内用Cognitoのトークン/セッションで外部アプリへアクセスして拒否されること
     - プロンプトインジェクション／内部機密抽出プロンプトを送信し、Bedrock Guardrails＋後段フィルタにより内部機密ワードが応答へ含まれないこと
3. Stg CodeBuildの `buildspec-stg-e2e.yml` へ外部公開アプリテストを組み込み、`release` マージによる通し実行で全件PASSおよびS3レポート出力を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Stg CodeBuildから外部公開アプリのPlaywright機能E2Eおよびセキュリティ回帰テストが自動実行され、全件PASSすることを確認した
- [ ] 顧客A/B間のファイル・履歴分離、Lambda Function URL直接アクセス403、社内/外部Cognito分離、および機密ワード遮断がテスト結果で実証されている
- [ ] 失敗時にスクリーンショット・HTMLレポートがS3へ保存され、Prod昇格がブロックされることを確認した
