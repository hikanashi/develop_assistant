# 目的
Dify 1.21.0（全7コンテナで使用するイメージ群）のGitコミット／イメージダイジェストを固定し、プライベートECRへミラーリングして `versions.json` へ記録する。
（親issue: #300 / 前提: #302 / 目安工数: 0.5〜1日 ※Amazon Inspectorによる初回脆弱性評価は1月以降 `#428`、Playwright公式イメージのミラーリングは `#404` にて実施）

## 背景
設計書（[06_multicontainer_operations.md](../design/system_configration/architecture_references/06_multicontainer_operations.md)）では、外部レジストリ障害やレート制限、サイレントなタグ差し替えを防ぐため、Difyのコンテナイメージを `@sha256` ダイジェスト固定でプライベートECRへミラーリングする方針としている。Inspectorによる脆弱性評価は1月以降の `#428` にて、既存全イメージを対象に一括実施する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dify 1.21.0 構成に必要な全コンテナイメージがプライベートECRに不変タグ＋ダイジェスト固定で格納されていること

# 対応内容
1. Dify 1.21.0 の公式 `docker-compose.yaml` および `.env.example` を確認し、全7コンテナ（`dify-web`, `dify-api`, `dify-worker`, `dify-worker-beat`, `dify-plugin-daemon`, `dify-sandbox`, `dify-ssrf-proxy`）が参照する正確な公式イメージタグと `@sha256` ダイジェスト（`linux/amd64`）を特定する。
2. Dify各コンテナのイメージを取得し、不変バージョンタグを付与してプライベートECRへミラーリングするスクリプトを作成・実行する。
3. 取得したECR側の `@sha256` ダイジェストと元タグ・コミットSHAを `versions.json` に記録する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Dify 1.21.0 に必要な全イメージがECRに格納され、`versions.json` に元タグ・GitコミットSHA・ECRの `@sha256` ダイジェストが記載されている
- [ ] ミラーリングスクリプトを再実行しても既存タグを上書きせず安全に動作することを確認した
- [ ] Dev環境からミラーリング済みDifyイメージを `@sha256` 指定でPullできることを確認した
