# 目的
外部顧客向けチャットアプリ専用の認証・ストレージ・AI攻撃防御基盤（社内と完全分離した外部専用Cognito User Pool、外部配布専用S3バケット、Dify外部チャットフロー専用APIキー、後段フィルタリングLLMおよび必要に応じたガードレール連携）をTerraformモジュールとして実装し、Dev環境で構築・検証する。
（親issue: #500 / 前提: #300完了 / 目安工数: 1〜1.5日）

## 背景
設計書（[08_external_chat_app.md](../design/system_configration/architecture_references/08_external_chat_app.md)）では、万が一外部顧客アカウントが漏洩しても社内システムへ一切アクセスできないよう、外部専用Cognito User Poolおよび外部配布専用S3バケットを社内用リソースと完全に分離する方針としている。また、内部機密の混入を防ぐためDify外部専用アプリのAPIキー分離と公開フラグ分離・後段フィルタリングLLM等を前提基盤として整備する（別部署管理の共通LiteLLM側でのBedrock Guardrails利用可否は現時点で不明のため管理部署へ確認の上、必要に応じて自環境側で追加対策を行う）。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 外部専用Cognito User Poolが社内用と完全に分離されており、セルフサインアップ無効・MFA必須で管理者作成アカウントのみログインできること
- [ ] 外部配布専用S3バケットが社内成果物バケットと完全分離され、非公開・SSE-KMS暗号化されていること
- [ ] 外部向けDifyチャットフロー専用のAPIキーとBedrock Guardrails（プロンプトインジェクション・内部機密遮断）が利用可能な状態であること

# 対応内容
1. Terraformモジュール `modules/ext_app_foundation` を作成する：
   - 外部専用Amazon Cognito User Pool（セルフサインアップ無効、MFA必須、Threat Protection有効、コールバックURLは `https://idb-chat-ext.{env_domain}/...` のみに限定、管理者用テスト顧客アカウント作成手順整備）
   - 外部配布専用Amazon S3バケット（パブリックアクセス全ブロック、SSE-KMS暗号化、TLS強制、ライフサイクルポリシー）
   - Secrets Manager枠（外部Cognitoクライアントシークレット、外部専用Dify APIキー、CloudFrontオリジン検証トークン `X-Origin-Verify`）
2. Dify（Dev）側に外部顧客チャットフロー専用アプリを作成し、公開フラグ付きデータソースのみ参照＋後段フィルタリングLLM設定を行い、発行した専用APIキーをDev Secrets Managerへ登録する。
3. AI攻撃防御（プロンプトインジェクション防御・内部機密キーワード/PII遮断）について、別部署管理の共通LiteLLM側でのガードレール利用可否を確認した上で、Dify後段フィルタリングLLMまたは利用可能なガードレールを設定し、禁止プロンプトがブロックされることを確認する。
4. `envs/dev` へモジュールを組み込んで `terraform apply` を実行し、社内用CognitoとのIssuer完全分離・S3分離・Guardrails動作を検証する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Dev環境に外部専用Cognito User Poolおよび外部配布専用S3バケットがTerraformで構築され、社内用リソースと完全に別ARN/別Issuerであることを確認した
- [ ] 外部専用Cognitoでセルフサインアップが無効、MFA必須、コールバックURLが `idb-chat-ext.dev.*` のみに限定されていることを確認した
- [ ] 外部専用Dify APIキーが社内ワークフローや非公開ナレッジベースへアクセスできないことを確認した
- [ ] Bedrock Guardrails適用状態でプロンプトインジェクション／禁止機密抽出テストを実行し、期待どおり遮断されることを確認した
