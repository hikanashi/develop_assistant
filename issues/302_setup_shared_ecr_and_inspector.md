# 目的
プライベートコンテナレジストリ（Amazon ECR：不変タグ `IMMUTABLE`）および `versions.json` 管理基盤を構築し、`@sha256` ダイジェスト固定で安全にイメージ配信できる仕組みを確立する。
（親issue: #300 / 前提: #301 / 目安工数: 0.5日 ※Amazon Inspector有効化は1月以降 `#428`、Stg/ProdアカウントへのPull許可追加は `#429`・`#430`、CI/CD Push権限は `#402`、Playwright用リポジトリは `#404` で実施）

## 背景
現時点ではDev環境用AWSアカウントのみが存在するため、まずはDevアカウント内（または共有ECR用アカウント発行時はそちら）へ不変タグ設定のプライベートECRリポジトリ群を作成する。Amazon Inspectorによる脆弱性スキャンは1月以降（`#428`）に有効化し、既存全イメージの初回評価を一括実施する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 自社アプリ（Frontend/Backend）およびDify用のプライベートECRリポジトリが不変タグ（`IMMUTABLE`）で作成されていること
- [ ] `versions.json` でコミットSHA・`@sha256` ダイジェストを固定管理できる運用ルールが整っていること

# 対応内容
1. プライベートECRリポジトリを作成する（暗号化: KMSまたはAES256、タグのイミュータビリティ: `IMMUTABLE`）：
   - 自社アプリ用: `app-frontend`, `app-backend`
   - Dify用: `dify-web`, `dify-api`, `dify-plugin-daemon`, `dify-sandbox`, `dify-ssrf-proxy`（※`worker`/`worker-beat`は`dify-api`と同一イメージ。`dify-auth-proxy`は1月以降 `#427`、`playwright-runner`は `#404` で追加）
2. 古い未参照イメージの肥大化を防ぐライフサイクルポリシーを設定する。
3. リポジトリ内にコンテナバージョン固定ファイル（例: `infra/versions.json`）のフォーマットと更新ルールを作成する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] 全対象ECRリポジトリで `imageTagMutability: IMMUTABLE` が有効になっており、同一タグでの再Pushがエラーで拒否されることを確認した
- [ ] `versions.json` のスキーマ・運用ルールがリポジトリにコミットされている
