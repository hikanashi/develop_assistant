# 目的
Dify 1.21.0（全7コンテナで使用するイメージ群）のGitコミット／イメージダイジェストを固定し、共有プライベートECRへミラーリングして脆弱性確認まで完了させる。
（親issue: #300 / 前提: #302 / 目安工数: 0.5〜1日 ※Playwright公式イメージのミラーリングはテスト環境構築 `#404` にて実施）

## 背景
設計書（[06_multicontainer_operations.md](../design/system_configration/architecture_references/06_multicontainer_operations.md)）では、Docker Hub等の外部レジストリ障害やレート制限、サイレントなタグ差し替えによる環境間差異を防ぐため、Difyのコンテナイメージを `@sha256` ダイジェスト固定で共有プライベートECRへミラーリングする方針としている。12月末までの初期稼働（Phase 1〜3）で必須となるDify 1.21.0イメージ群を先行整備し、テスト用Playwrightイメージのミラーリングは閉域テスト環境構築（`#404`）の作業に含める。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Dify 1.21.0 構成に必要な全コンテナイメージが共有ECRに不変タグ＋ダイジェスト固定で格納されていること
- [ ] ミラーリングしたイメージの重大な脆弱性有無がAmazon Inspectorで確認されていること

# 対応内容
1. Dify 1.21.0 の公式 `docker-compose.yaml` および `.env.example` を確認し、全7コンテナ（`dify-web`, `dify-api`, `dify-worker`, `dify-worker-beat`, `dify-plugin-daemon`, `dify-sandbox`, `dify-ssrf-proxy`）が参照する正確な公式イメージタグと `@sha256` ダイジェスト（`linux/amd64` または統一アーキテクチャ）を特定する。
2. Dify各コンテナのイメージを公式レジストリから取得し、不変バージョンタグを付与してSharedアカウントの共有ECRへミラーリングするスクリプト（手動実行・将来のCI実行・`#404` のPlaywrightミラーリング流用にも対応）を作成・実行する。
3. 取得した共有ECR側の `@sha256` ダイジェストと元タグ・コミットSHAを `versions.json` に記録する。
4. Amazon Inspector のスキャン結果を確認し、Critical / High 脆弱性の有無と対応方針（許容理由・アップデート要否）を記録する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Dify 1.21.0 に必要な全イメージが共有ECRに格納され、`versions.json` に元タグ・GitコミットSHA・共有ECRの `@sha256` ダイジェストが記載されている
- [ ] ミラーリングスクリプトを再実行しても既存タグを上書きせず安全に動作する（新規バージョン指定時のみPushされる）ことを確認した
- [ ] 全ミラーリングイメージについて Amazon Inspector のスキャンが完了し、Critical脆弱性に対する評価結果が記録されている
- [ ] Devアカウントからミラーリング済みDifyイメージを `@sha256` 指定でPullできることを確認した
