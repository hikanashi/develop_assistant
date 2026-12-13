# 目的
別部署が管理する共通LiteLLMに対してProd環境からの接続許可および本番用Virtual Key（`prod-dify`：本番RPM/TPM・予算上限）の発行を申請し、Prod VPC側の接続設定とSecrets Manager登録・疎通確認を完了させる。
（親issue: #300 / 前提: #324 / 目安工数: 1〜1.5日 ※別部署調整リードタイム除く）

## 背景
Dev（#308）・Stg（#322）はVirtual Keyが発行済みで接続許可申請のみだったが、**Prod用のVirtual Keyは未発行**のため、Prod環境構築後に別部署へ「接続許可」と「Prod用Virtual Keyの新規発行」の両方を申請する。共通LiteLLMの内部構成は別部署管理のため、利用条件（レート制限・変更影響・応答速度）が本番要件を満たさない場合は [04_common_litellm_policy.md](./aws/architecture_references/04_common_litellm_policy.md) に従い環境分離構成へ切り替えられるようエンドポイント・キーをSecrets Managerで抽象化管理する。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] Prod環境のVPC内から別部署管理の共通LiteLLM ProxyへPrivateLink等で完全閉域接続でき、LLMおよびEmbeddingが応答すること
- [ ] 新規発行されたProd専用のVirtual Key（`prod-dify`）がDev/Stgと完全分離され、本番運用に見合うRPM/TPMおよび予算上限が設定されていること
- [ ] Prodの機密キー・認証情報がすべてProdアカウントのSecrets Manager（KMS暗号化）で厳格に管理されていること

# 対応内容
1. #308・#322 の申請フォーマットに基づき、別部署へProd環境の接続情報（ProdアカウントID、VPC ID、Private Subnet ID、本番用Virtual Key `prod-dify` 新規発行依頼、想定ピークトラフィックに基づくRPM/TPMおよび月間予算上限）を申請する。
2. 別部署承認後、提示された接続方式に従い `envs/prod` のTerraformへProd向け接続設定を反映して `terraform apply` を実行する。
3. 受領したProd用Virtual Key・LiteLLMエンドポイントURLおよびDify本番用APIキー等のシークレットをProdアカウントのSecrets Managerへ登録する。
4. ProdのPrivate Subnet内から共通LiteLLM Proxyへのヘルスチェック・LLM推論・Embedding生成の閉域疎通を確認し、Dev/Stgキーが混入していないことをチェックする。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Prod VPCのPrivate Subnet内から共通LiteLLM Proxyへ閉域接続でき、LLM推論およびEmbedding生成が200 OKで応答することを確認した
- [ ] ProdのSecrets Managerに登録されたVirtual Keyが新規発行されたProd専用キー（Dev/Stgキーではないこと）であり、本番用RPM/TPM・予算上限の合意値が記録されている
- [ ] `envs/prod` の `terraform plan` が差分ゼロであることを確認した
