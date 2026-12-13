# データベース・非同期同期・ストレージ・Lambda設計

> 上位ドキュメント: [AWS AI駆動開発システム アーキテクチャ設計書](../aws_ai_dev_architecture_design.md)

本ドキュメントは、RDS for PostgreSQLの論理DB分離、Outboxパターンによる非同期検索インデックス同期、S3ファイル連携、およびイベント駆動・定期実行のAWS Lambda一覧をまとめた詳細リファレンスです。

---

## 1. RDS for PostgreSQL インスタンス構成と論理DB分離

初期構成は **2インスタンス・4論理DB**（アプリ系インスタンスとDify系インスタンスを分離）で構築し、将来的な負荷増大時に **最大4インスタンス（論理DBごと）へ分割** できる構造とします。論理DB名およびDBユーザー（ロール）を用途ごとに分離し、Lambda等からの接続枯渇対策として **Amazon RDS Proxy** を配置します。

* **インスタンス①（アプリ系）**:
  1. `idb_app_core`: Webアプリ本体の業務データ、成果物メタデータ、ユーザー・権限テーブル（Cognito `sub` / `group` 同期先）、`outbox_events` テーブル。
  2. `idb_app_search`: 全文検索（`pg_bigm`）およびベクトル検索（`pgvector`）専用DB（※1月以降拡張）。
* **インスタンス②（Dify系）**:
  3. `dify_core`: Dify 1.21.0のアプリケーション・ワークフロー定義用DB。
  4. `dify_vector`: Difyのナレッジベース（ハイブリッド検索）用ベクトルDB。
* **来年度追加（Langfuse用）**:
  5. `langfuse_core`: Langfuseのメタデータ・プロジェクト設定用DB（来年度のLangfuse導入時に既存インスタンスへの論理DB追加または専用インスタンスで配置）。

---

## 2. 非同期DB同期（Outboxパターン + SQS + Lambda）

* `idb_app_core` への成果物保存と同一トランザクションで `outbox_events` テーブルへ同期イベントを記録します。
* **OutboxリレーLambda** が未処理イベントをSQSへ投入し、**検索インデックス生成Lambda** がテキスト抽出・Embedding生成（共通LiteLLMまたはBedrock VPCE経由）を行い、`idb_app_search` へ冪等にUPSERTします。

---

## 3. S3ファイル連携

* 社内成果物用・Difyアップロード用・外部提供アプリ配布用・Langfuse用・テストレポート用でバケットを分離します。
* クライアントからのアップロード・ダウンロードは、Backend（FastAPI）が権限検証後に短命な**署名付きURL**または**POST Policy**（サイズ上限・Content-Type・プレフィックス制限付き）を発行して直接S3と通信させます。

---

## 4. 適宜実行するAWS Lambda一覧（イベント駆動・バッチ処理）

| Lambda関数名（役割） | トリガー | 主な処理内容 | VPC配置 | 設計上のポイント |
| :--- | :--- | :--- | :---: | :--- |
| **1. 検索インデックス生成** | Amazon SQS | `idb_app_core` 更新イベントを受け、チャンク分割・Embedding生成を行い `idb_app_search` へ冪等にUPSERT。 | 必須 | 同時実行数上限（Reserved Concurrency）設定＋RDS Proxy経由接続。 |
| **2. Outboxリレー** | EventBridge Scheduler（1分間隔等） | `outbox_events` から未送信イベントを読み取りSQSへバッチ投入。 | 必須 | 重複実行防止のため同時実行数を `1` に制限。 |
| **3. S3アップロード後処理** | S3 Event Notifications | アップロード完了時のファイル検証・メタデータ抽出・`idb_app_core` 更新・検索同期イベント発行。 | 必須 | 想定外ファイル形式やサイズ異常の検知・隔離。 |
| **4. Cognitoユーザー/グループ同期** | Cognitoトリガー（Post Confirmation / Pre Token Generation） | Cognitoの `sub` と `cognito:groups` を `idb_app_core` の権限テーブルへ自動同期。 | 必須 | ログイン遅延防止のためRDS Proxy経由で軽量UPSERT。 |
| **5. 検索DBフルリビルド起動** | 手動実行 / EventBridge | モデル変更時や障害復旧時に `idb_app_core` の対象IDをSQSへファンアウト投入し並列再構築。 | 必須 | Lambdaの15分制限を回避するためSQSへ分散投入。 |
| **6. Dev環境 自動停止/起動** | EventBridge Scheduler（夜間・休日） | Dev環境のECSタスク数を `0` に変更しRDSを自動停止（翌営業日朝に自動起動）。 | 不要 | 3環境完全分離の固定費を大幅削減。 |
| **7. 運用・クリーンアップバッチ** | EventBridge Scheduler（日次/週次） | 未完了アップロードファイルや処理済み `outbox_events` の削除、定期RAG評価ジョブ起動。 | 処理による | DB肥大化とストレージコスト増を防止。 |
