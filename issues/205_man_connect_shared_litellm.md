# 目的
別部署が管理する共通LiteLLMに対してman環境（12月末までのDev相当・手動学習用）からの接続仕様確認・接続許可申請を行い、発行済みのman用Virtual KeyをDevアカウントのSecrets Managerへ登録して、LLM/Embedding呼び出しの疎通を確認する。
（親issue: #200 / 前提: #304 / 目安工数: 0.5〜1日 ※別部署調整リードタイム除く）

## 背景
共通LiteLLMは別部署が管理しており、内部構成（冗長化・Guardrails有無・接続方式等）は現時点で不明である（詳細は [04_common_litellm_policy.md](../design/system_configration/architecture_references/04_common_litellm_policy.md) 参照）。なお、**man用のVirtual Key自体はすでに発行済み**であるため、man環境（12月末までのDev相当・手動学習用）を構築したタイミングで別部署へ接続仕様の確認と接続許可を申請し、疎通確認を完了させる。また、将来的に共通利用が許容できない状態になった場合にDev / Stg / Prod個別分離へ速やかに切り替えられるよう、エンドポイントURLとキーをSecrets Managerで抽象化管理する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] man環境（12月末までのDev相当・手動学習用）のVPC内から、別部署管理の共通LiteLLM Proxy経由でLLMおよびEmbeddingモデルを呼び出せること
- [ ] 発行済みのman用Virtual KeyおよびエンドポイントURLがSecrets Managerで安全に管理され、ソースコードに直書きされないこと

# 対応内容
1. 別部署へ接続仕様（PrivateLink / HTTPS経由等の接続方式、利用可能モデル、レート制限、Langfuse連携・ガードレール有無、メンテナンス通知フロー）を確認し、必要なman環境（12月末までのDev相当・手動学習用）情報（アカウントID、VPC ID、Subnet CIDR、NAT EIP等）を添えてman環境（12月末までのDev相当・手動学習用）からの接続許可を申請する（Virtual Keyは発行済みのため新規発行依頼は不要）。
2. 別部署から提示・承認された接続方式に従い、Dev VPC側のネットワーク設定（必要に応じInterface VPCエンドポイントまたはNAT経由・Security Group）を構成する。
3. 発行済みのman用Virtual KeyおよびLiteLLMエンドポイントURLをDevアカウントのSecrets Managerへ登録する。
4. DevのPrivate Subnet内からLiteLLMのヘルスチェック・モデル一覧取得（`/v1/models`）・チャット補完（`/v1/chat/completions`）・Embedding生成（`/v1/embeddings`）を実行し、正常応答を確認する。
5. 申請フォーマット・設定手順をドキュメント化し、後続のStg（#321：接続許可申請）およびProd（#324：接続許可＋Virtual Key新規発行申請）に再利用できるようにする。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Dev VPCのPrivate Subnet内から共通LiteLLM Proxyへ接続し、LLM推論およびEmbedding生成のAPI呼び出しが200 OKで応答することを確認した
- [ ] 発行済みのman用Virtual KeyがSecrets Managerに格納され、無効なキーでは401エラーで拒否されることを確認した
- [ ] Stg / Prod 申請時に再利用できる接続申請チェックリスト・手順書が作成されている
