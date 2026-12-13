# 目的
設計書第6.4節のトレース3系統（①Dify→Langfuse、②Backend［FastAPI/FastMCP］→Langfuse SDK、③別部署管理の共通LiteLLM Proxy→Langfuse環境別メタデータ連携）を実装・設定し、Dev環境のLangfuse上でE2Eのトレース・コスト・RAGスコアが可視化されることを確認する。
（親issue: #500 / 前提: #508 / 目安工数: 1〜1.5日 ※別部署調整リードタイム除く）

## 背景
LLMOpsの効果を最大化するため、LLM呼び出し単体だけでなく、Backend（REST/MCPツール実行・Cognito `sub` 相関）→ Dify（ワークフロー各ノード・RAG評価）→ 共通LiteLLM（モデル・トークン・コスト）を一貫してLangfuseへ記録する。なお共通LiteLLMは別部署管理のため、環境別メタデータ（`environment: dev / stg / prod`）付与および送信先連携は管理部署との調整・設定依頼で実現する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Backend（FastAPI/FastMCP）でのツール・API実行、Difyワークフロー実行、および共通LiteLLM推論のトレースがすべてLangfuse上で確認できること
- [ ] 共通LiteLLMからのトレースが環境メタデータ（`dev` / `stg` / `prod`）で分離記録され、環境間で混在しないこと
- [ ] トレースにリクエストIDやユーザー識別子（`sub`）が紐づき、CloudWatch Logsと突合して障害・品質分析できること（機密情報のマスキング方針含む）

# 対応内容
1. Dev Langfuseでプロジェクト・APIキー（Public/Secret Key）を発行し、Dev Secrets Managerへ登録する。
2. **系統1（Dify → Langfuse）**：Dev Difyのトレーシング設定にVPC内閉域の `langfuse-web` エンドポイント（Service Connect DNS）およびAPIキーを設定し、ワークフロー実行・ノード別レイテンシ・RAG検索結果が記録されることを確認する。
3. **系統2（Backend FastAPI/FastMCP → Langfuse SDK）**：BackendへLangfuse Python SDKを組み込み、環境変数フラグで有効化・閉域エンドポイントへ非同期送信できるようにする。Backend権限コンテキスト（#309、MCP導入後は #421 の `CognitoAuthzMiddleware`）と連携し、`trace_id` / `request_id` / `sub` / `groups` / ツール名等を記録（シークレットや個人情報フィールドのマスク処理含む）。
4. **系統3（共通LiteLLM → Langfuse）**：別部署管理の共通LiteLLM Proxyに対して、環境別Virtual Keyメタデータ（`environment: dev / stg / prod`）付与およびLangfuseコールバック連携（ネットワーク到達方式の合意含む）を申請・設定し、疎通確認する（閉域送信制約がある場合はDify/Backend側からのトークン・コスト記録で補完するフォールバック方針も記録）。
5. Dev環境でFrontend→Backend→Dify→LiteLLMの一連リクエストを実行し、Langfuse UI上でトレース・トークン数・コスト・CloudWatch Logsとの相関を確認する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Difyワークフロー実行時に、各ノードの入出力・RAGスコア・レイテンシがDev Langfuse UIに記録されることを確認した
- [ ] Backend（FastAPI/FastMCP）のツール実行時に、`sub`・`request_id`・ツール名を含むトレースがDev Langfuseへ非同期記録され、リクエスト応答遅延への影響が軽微であることを確認した
- [ ] 共通LiteLLMからのトレース連携（または別部署協議に基づく合意方式）で `environment: dev` のメタデータ付きトークン・コスト記録が確認できた
- [ ] Langfuse送信内容にパスワード・APIキー等の機密情報が平文混入しないことを単体テストおよび実トレースで確認した
