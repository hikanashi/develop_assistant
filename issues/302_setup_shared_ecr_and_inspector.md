# 目的
Sharedアカウントに3環境共通のプライベートコンテナレジストリ（Amazon ECR）とAmazon Inspector脆弱性スキャンを構築し、不変タグ（`@sha256`固定）で安全にイメージ配信できる仕組みを確立する。
（親issue: #300 / 前提: #301 / 目安工数: 0.5日）

## 背景
設計書（第7.2節・第9.2節）では、Dev検証用の新イメージが本番へ誤混入する事故を防ぐため、共有ECRのタグ不変性（Immutability）を有効化し、`latest`タグを禁止した上でコミットSHAや`@sha256`ダイジェストによる厳格なバージョン管理を行う方針としている。また、ホストOS管理をFargateへ委任する一方、コンテナイメージ内の脆弱性検知はAmazon Inspectorで行う必要がある。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] 自社アプリ（Frontend/Backend）・Dify（`dify-auth-proxy` 含む）用のプライベートECRリポジトリがSharedアカウントに集約されていること（※テスト用 `playwright-runner` リポジトリはPhase 4 `#404` で追加）
- [ ] イメージの上書き（タグ改ざん）が禁止されており、Dev / Stg / Prodアカウントから読み取り専用でPullできること
- [ ] ECRへプッシュされたイメージの脆弱性がAmazon Inspectorで自動スキャン・可視化されること

# 対応内容
1. Sharedアカウントに以下のプライベートECRリポジトリを作成する（暗号化: KMSまたはAES256、タグのイミュータビリティ: `IMMUTABLE`）。
   - 自社アプリ用: `app-frontend`, `app-backend`
   - Dify用: `dify-web`, `dify-api`, `dify-plugin-daemon`, `dify-sandbox`, `dify-ssrf-proxy`, `dify-auth-proxy`（※`worker`/`worker-beat`は`dify-api`と同一イメージ）
   - ※テスト用 `playwright-runner` リポジトリはPhase 4 `#404` で追加、来年度拡張用（外部公開アプリ・Langfuse等）は来年度 `#501`・`#507` 等で追加
2. 各リポジトリにリポジトリポリシーを設定し、Dev / Stg / Prod のAWSアカウントからの `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`, `ecr:BatchCheckLayerAvailability` のみを許可する（Push権限はShared管理者のみ。CI/CDロールからのPush許可はPhase 4 `#402` で追加）。
3. 古い未参照イメージの肥大化を防ぐライフサイクルポリシー（例: 直近N世代保持、本番稼働中タグの保護方針明記）を設定する。
4. Sharedアカウントで Amazon Inspector（ECR拡張スキャン：プッシュ時＋継続スキャン）を有効化する。
5. リポジトリ内にコンテナバージョン固定ファイル（例: `infra/versions.json`）のフォーマットと更新ルールを作成する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] 全対象ECRリポジトリで `imageTagMutability: IMMUTABLE` が有効になっており、同一タグでの再Pushがエラーで拒否されることを確認した
- [ ] Dev / Stg / Prod 各アカウントの認証情報（またはテストロール）から共有ECRのテストイメージをPullでき、Pushは権限エラーで拒否されることを確認した
- [ ] テストイメージをPushした際に Amazon Inspector のスキャン結果がAWSコンソール/CLIで確認できることを確認した
- [ ] `versions.json` のスキーマ・運用ルールがリポジトリにコミットされている
