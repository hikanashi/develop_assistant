# 目的
man環境（12月末までのDev相当・手動学習用）にAmazon RDS for PostgreSQL（2インスタンス構成：アプリ系1台・Dify系1台、今年度3論理DB＋ロール分離、`pgvector`有効化）およびSecrets ManagerのDB認証情報を手作業で構築し、VPC内から各論理DBへのTLS直接接続と拡張機能の動作を確認する。
（親issue: #200 / 前提: #304 / 目安工数: 1〜1.5日）

## 背景
設計書（[03_data_storage_and_lambda.md](../design/system_configration/architecture_references/03_data_storage_and_lambda.md)）に基づき、初期は **2インスタンス構成（①アプリ系インスタンス / ②Dify系インスタンス）** で論理DBを分離し、負荷増大時に最大4インスタンスへ分割できる構成を採用する。今年度は非同期検索基盤（`idb_app_search`＋`pg_bigm`）を1月以降（`#416`）へ、接続プーリング層（Amazon RDS Proxy）およびスロークエリ/`statement_timeout`詳細チューニングを1月以降（`#415`）へ回すため、今年度はアプリ系に `idb_app_core`、Dify系に `dify_core`・`dify_vector` の計3論理DBを作成し、ECSからはRDSへ直接TLS接続するシンプル構成とする。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] man環境（12月末までのDev相当・手動学習用）にRDS for PostgreSQLがプライベートサブネット内で稼働し、外部公開されていないこと
- [ ] `idb_app_core`, `dify_core`, `dify_vector` の3論理DBと用途別DBロールが分離され、最小権限でTLS接続できること
- [ ] `dify_vector` で `pgvector` 拡張が正常に動作すること（`idb_app_search` および `pg_bigm` は1月以降 `#416` で追加）
- [ ] DB認証情報がSecrets Managerで管理され、安全に取得できること

# 対応内容
1. RDS for PostgreSQL で `pgvector`（および将来 `#416` で追加予定の `pg_bigm` も見据えたバージョン互換）がサポートされる採用エンジンバージョンを確認・確定し、DBサブネットグループとパラメータグループ（TLS強制 `rds.force_ssl=1` 等）を作成する。
2. man用RDS for PostgreSQLを **2インスタンス**（①アプリ系インスタンス、②Dify系インスタンス。いずれもSingle-AZ、最小スペック、ストレージ暗号化有効、パブリックアクセス無効、PostgreSQLログのCloudWatchエクスポート有効）で手動作成する。
3. アプリ系インスタンスに `idb_app_core`、Dify系インスタンスに `dify_core`・`dify_vector` の計3論理データベースと、各DB専用の最小権限ロール（`app_core_user`, `dify_core_user`, `dify_vector_user`）を作成する。
4. `dify_vector` に `vector`（`pgvector`）拡張をインストールし、サンプルベクトル検索クエリの動作を確認する。
5. 各DBロールの接続情報をAWS Secrets Managerへ登録する。
6. RDS用SGを最小権限（後続のBackend SG・Dify SGからの5432のみ許可）で設定する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] RDSインスタンスがプライベートサブネットに配置され、パブリックアクセスが無効であることを確認した
- [ ] 採用したPostgreSQLエンジンバージョンで `dify_vector` 上の `pgvector` 拡張とテストクエリが正常終了することを確認した
- [ ] 3論理DB（`idb_app_core`, `dify_core`, `dify_vector`）それぞれに専用ロールでTLS接続でき、他DBへの参照・更新が拒否されることを確認した
- [ ] 各DBロールの認証情報がSecrets Managerに格納され、ハードコードなしで取得・接続できることを確認した
- [ ] 検証したエンジンバージョン・パラメータグループ設定値がIaC化用パラメータとして記録されている
