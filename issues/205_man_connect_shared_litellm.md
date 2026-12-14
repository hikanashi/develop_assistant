# 目的
別部署が管理する共通LiteLLMに対してman環境からの接続仕様確認・接続許可申請を行い、発行済みのman用Virtual KeyをSecrets Manager（`man/` プレフィックスで分離）へ登録して、LLM/Embedding呼び出しの疎通を確認する。
（親issue: #200 / 前提: #201 / 目安工数: 0.5〜1日 ※別部署調整リードタイム除く）

## 背景
共通LiteLLMは別部署が管理しており、内部構成（冗長化・Guardrails有無・接続方式等）は現時点で不明である。`man` 環境はDevと同一AWSアカウント内の学習用環境であるため、**別部署への接続許可申請やVirtual Keyの利用は `#300`（Dev）を最優先** とする。`man` 用のVPC接続許可が別途不要な場合（HTTPS経由等）はレート制限・予算に配慮して疎通確認を行い、VPC単位の別部署申請がボトルネックになる場合は `man` ではモック／スキップとして `#300` へ影響させない。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] man環境のVPC内から、別部署管理の共通LiteLLM Proxy経由でLLMおよびEmbeddingモデルを呼び出せること
- [ ] 発行済みのman用Virtual KeyおよびエンドポイントURLがSecrets Managerで安全に管理され、ソースコードに直書きされないこと

# 対応内容
1. 別部署へ接続仕様（PrivateLink / HTTPS経由等の接続方式、利用可能モデル、レート制限、Langfuse連携・ガードレール有無、メンテナンス通知フロー）を確認し、必要なman環境情報（アカウントID、VPC ID、Subnet CIDR、NAT EIP等）を添えてman環境からの接続許可を申請する（Virtual Keyは発行済みのため新規発行依頼は不要）。
2. 別部署から提示・承認された接続方式に従い、man VPC（`man-vpc`）側のネットワーク設定（必要に応じInterface VPCエンドポイントまたはNAT経由・Security Group）を構成する。
3. 発行済みのman用Virtual KeyおよびLiteLLMエンドポイントURLをSecrets Manager（`man/` プレフィックスで分離）へ登録する。
4. man VPCのPrivate Subnet内からLiteLLMのヘルスチェック・モデル一覧取得（`/v1/models`）・チャット補完（`/v1/chat/completions`）・Embedding生成（`/v1/embeddings`）を実行し、正常応答を確認する。
5. 申請フォーマット・設定手順をドキュメント化し、後続のStg（#321：接続許可申請）およびProd（#324：接続許可＋Virtual Key新規発行申請）に再利用できるようにする。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] man VPC（`man-vpc`）のPrivate Subnet内から共通LiteLLM Proxyへ接続し、LLM推論およびEmbedding生成のAPI呼び出しが200 OKで応答することを確認した
- [ ] 発行済みのman用Virtual KeyがSecrets Managerに格納され、無効なキーでは401エラーで拒否されることを確認した
- [ ] Stg / Prod 申請時に再利用できる接続申請チェックリスト・手順書が作成されている
