# Langfuse統合設計（LLMOps）

> 上位ドキュメント: [AWS AI駆動開発システム アーキテクチャ設計書](../aws_ai_dev_architecture_design.md)

本ドキュメントは、各環境（Dev / Stg / Prod）における Langfuse v3 を用いたLLMOps（トレース・コスト可視化・プロンプト評価）の連携設計をまとめた詳細リファレンスです。

---

## 1. トレース連携系統

* **Dify → Langfuse**: ワークフロー各ノードの実行トレース・RAGスコア・レイテンシを環境内で閉域連携する。
* **Backend (FastAPI / FastMCP) → Langfuse SDK**: API・MCPツール呼び出し単位のE2Eトレースおよびユーザー識別情報（Cognito `sub` / `groups`）を記録する。
* **Dify → Backend 間のトレース突合**: DifyからBackend（API / 内部MCP）を呼び出す際は、Difyのトレース情報（ワークフロー実行ID等）をヘッダで連携し、Backend側のトレースと突合できるようにする。
* **共通LiteLLM → Langfuse（要確認）**: 別部署管理の共通LiteLLM側でのLangfuse連携可否および環境別メタデータ分離については、管理部署と確認の上で適用する（詳細は [共通LiteLLM利用方針](./04_common_litellm_policy.md) を参照）。

---

## 2. 構成・運用に関する参照先

* **インフラ・ECSサービス分割・ClickHouse構成・アップグレード**: [Dify・Langfuseマルチコンテナ運用・アップグレード戦略](./06_multicontainer_operations.md)
* **論理DB（`langfuse_core`）・S3バケット分離**: [データベース・非同期同期・ストレージ・Lambda設計](./03_data_storage_and_lambda.md)
* **Web画面のアクセス制御（`langfuse.{env}.example.com`）**: [アクセス制御・攻撃防御・ネットワーク設計](./01_security_and_network.md)
