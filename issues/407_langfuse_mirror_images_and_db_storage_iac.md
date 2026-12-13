# 目的
Langfuse v3（`langfuse-web`, `langfuse-worker`, `ClickHouse`）のコンテナイメージを `@sha256` ダイジェスト固定でSharedアカウントの共有ECRへミラーリング・脆弱性スキャンし、Langfuse用の論理DB（`langfuse_core`）・専用S3バケット・ClickHouse永続化用Amazon EFSをTerraformモジュールとして実装・Dev構築する。
（親issue: #400 / 前提: #300完了 / 目安工数: 1〜1.5日）

## 背景
設計書（第3章・第4章・第9.1〜9.2節）および構成図の来年度拡張スコープに基づき、LLMOps基盤としてLangfuse v3をECS on Fargateでセルフホストする。今年度3論理DB（`idb_app_core`, `dify_core`, `dify_vector`）だったRDS PostgreSQLへ論理DB `langfuse_core` を追加し、ClickHouse分析DBの永続化ストレージとしてAmazon EFS（暗号化・バックアップ有効）およびLangfuse専用S3バケットを整備する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Langfuse v3構成に必要な3コンテナのイメージが `@sha256` 固定で共有ECRに格納され、Inspector脆弱性スキャンが完了していること
- [ ] RDS上に専用ロール分離された `langfuse_core` 論理DBが作成され、Langfuse専用S3バケットおよびClickHouse用Amazon EFSがTerraformで構築されていること
- [ ] EFSおよびS3がKMS暗号化・非公開・バックアップ/ライフサイクル設定付きで運用できること

# 対応内容
1. Sharedアカウントの共有ECRに `langfuse-web`, `langfuse-worker`, `clickhouse` 用プライベートリポジトリを追加（`IMMUTABLE`・クロスアカウントPullポリシー・Inspectorスキャン）し、固定バージョンの公式イメージをミラーリングして `versions.json` に `@sha256` ダイジェストを記録する。
2. Terraformモジュール `modules/langfuse_storage` を作成する：
   - Langfuse専用S3バケット（イベント/メディア/バッチエクスポート用、パブリックアクセス全ブロック、SSE-KMS、ライフサイクル設定）
   - Amazon EFS（ClickHouseデータ永続化用、Private Subnet各AZへMount Target配置、保管時KMS暗号化・転送中TLS暗号化、Access Point設定、AWS Backupによる定期バックアップ設定、最小権限NFS SG）
   - Secrets Manager枠（`langfuse_core` DB認証情報、ClickHouseパスワード、`NEXTAUTH_SECRET`, `SALT`, `ENCRYPTION_KEY`, APIキー等）
3. `envs/dev` へモジュールを適用し、Dev RDSに論理DB `langfuse_core` および専用最小権限ロール（`langfuse_core_user`）を作成し、接続を確認する（#415のRDS Proxy導入後はProxy経由へ統合）。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Langfuse v3用3イメージが共有ECRへ `@sha256` 固定でミラーリングされ、`versions.json` 更新およびInspectorスキャン結果の確認が完了している
- [ ] Dev環境にLangfuse専用S3バケットおよびAmazon EFS（暗号化・Mount Target・バックアップ有効）がTerraformで構築され、`terraform plan` 差分ゼロであることを確認した
- [ ] Dev RDSに `langfuse_core` 論理DBおよび専用ロールが作成され、他論理DBへアクセスできない最小権限であることを確認した
