# 目的
Stg環境のAWS CodeBuild（VPC統合）上で実行するPlaywright全サービス結合E2Eテストスイートを実装し、Cognito認証・Web/BFF/REST・S3連携・Difyワークフロー連携の自動検証とS3レポート出力を確立する。
（親issue: #400 / 前提: #322, #406 / 目安工数: 1〜1.5日）

## 背景
設計書（第7.3節）では、本番リリース前の最終品質ゲートとして、Stg環境のプライベートサブネット内CodeBuildからPlaywrightを用いてWebアプリ・Backend・Difyの全サービス結合E2Eテストを自動実行し、HTMLレポート・スクリーンショット・トレースをS3へ、JUnit XMLをCodeBuild Test Reportsへ保存する構成としている。（非同期検索 `idb_app_search` 反映のE2E検証は1月以降 `#417` で、MCPセキュリティ回帰テストは `#422` で追加する）

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 社内用Cognito認証（テスト専用アカウント）を `globalSetup` で1度だけ突破し、`storageState` 再利用により高速かつ安定してブラウザE2Eテストを実行できること
- [ ] Web画面操作→BFF→閉域Backend→`idb_app_core`保存・S3署名付きURL連携、およびDifyワークフロー（共通LiteLLM応答・構造化出力スキーマ一致）までが一気通貫で自動検証されること
- [ ] テスト失敗時のスクリーンショット・トレースおよびHTMLレポートがS3へ保存され、失敗原因を即座に確認できること

# 対応内容
1. Playwrightテストプロジェクト（例: `tests/e2e/`）を整備し、Secrets Managerから注入するテスト専用Cognitoアカウント（管理者・一般ユーザー）でログインして `storageState` を生成する `globalSetup` を実装する（MFAテスト用TOTPシークレット対応含む）。
2. 全サービス結合E2Eテストシナリオを実装する：
   - シナリオ1（認証＆Web基本フロー）：未認証アクセス時のCognitoリダイレクト、ログイン後の画面表示、セキュリティヘッダ確認
   - シナリオ2（成果物CRUD・S3連携）：Webから成果物登録＆署名付きURLファイルアップロード→`idb_app_core`保存および再取得・ダウンロード確認
   - シナリオ3（Difyワークフロー＆AI応答検証）：Dify管理画面/API経由でテスト用ワークフローを実行し、正常完了および構造化出力（JSONスキーマ一致・必須項目存在）を検証（LLMの揺らぎを吸収する決定論的アサーション設計）
   - シナリオ4（後始末）：テストで作成した一時レコード・S3オブジェクトをクリーンアップする `teardown` 処理
3. Playwright設定（`playwright.config.ts`）にてJUnit XMLレポーター、HTMLレポーター、**エラー時のみスクリーンショット保存（`screenshot: 'only-on-failure'`）** ＆トレース（`trace: 'retain-on-failure'`）を設定する。
4. Stg CodeBuildから手動実行し、Playwright全テストのPASSおよびS3バケットへのレポート・証跡出力を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Stg CodeBuild（VPC統合・Playwright共有ECRイメージ）上で全E2Eシナリオが安定してPASSする（連続2回実行してフレークがない）ことを確認した
- [ ] `globalSetup` によるCognito認証と `storageState` 再利用が機能し、認証情報がログやレポートへ露出していないことを確認した
- [ ] HTMLレポート・失敗時スクリーンショット/トレースがStgテストレポート用S3バケットへ保存され、JUnit XMLがCodeBuild Test Reportsへ表示されることを確認した
- [ ] テスト実行後に一時テストデータが自動クリーンアップされていることを確認した
