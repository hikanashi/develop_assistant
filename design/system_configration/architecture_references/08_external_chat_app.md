# 外部提供アプリ設計（アクセス制御・API連携・安全な描画＆ダウンロード）

> 上位ドキュメント: [AWS AI駆動開発システム アーキテクチャ設計書](../aws_ai_dev_architecture_design.md)

本ドキュメントは、外部顧客向けチャットアプリ（`idb-chat-ext.{env}.example.com`）のアクセス制御・認証・VPC内閉域接続、API連携によるリッチ表示（SVG / Mermaid / ストリーミング）、および安全なファイルダウンロード設計をまとめた詳細リファレンスです。

---

## 1. アクセス制御・認証・閉域接続の実現方式と設定内容

1. **IP制限とWAFバイパス防止**:
   * `Route 53` → `CloudFront` (+ `AWS WAF (Global / us-east-1)`) → `Lambda Function URLs`（VPC内配置のLambda Web Function）の構成とする。
   * 外部用WAFのIP Setには「開発組織のグローバルIP」＋「指定した外部顧客のグローバルIP」のみを登録し、顧客IP変更時はIaCパラメータ（PRレビュー＋承認）で更新する（WAF共通ルール評価順序は [アクセス制御・攻撃防御・ネットワーク設計](./01_security_and_network.md#2-第三者からの攻撃を拒否するための多層防御設定) を参照）。
   * Lambda Function URLへの直接アクセス（WAFバイパス）を防ぐため、CloudFrontのカスタムオリジンヘッダにSecrets Manager管理のシークレットトークン（例：`X-Origin-Verify`）を付与し、Lambda側で不一致リクエストを `403` で即時拒否する（またはCloudFront OAC＋`AWS_IAM`認証を採用）。
2. **外部提供アプリ専用のCognito認証（User Pool完全分離）**:
   * 社内用とは完全に独立した**外部提供アプリ専用のCognito User Pool**を作成する。これにより、万が一外部顧客アカウントが漏洩しても社内システム（Issuerが異なる）へのアクセスを構造的に不可能にする。
   * セルフサインアップは無効化し、管理者が作成したアカウントのみログイン可能とする。コールバックURLは外部提供アプリのドメインのみに限定し、Lambda Web Function側でOIDCログインを必須化する。
3. **内部Dify（`dify-api`）への最小権限閉域接続（Lambda Web Functionによる別コンピュート分離）**:
   * ECS Fargate（社内基盤）とは別のサーバーレスコンピュートである **Lambda Web Function** を各環境（Dev / Stg / Prod）の同一VPC内プライベートサブネットに配置し、**VPC内閉域通信で内部の `dify-api` へ接続**する（別VPC/別アカウント分離によるネットワーク複雑化・コスト増を避けつつ、最小権限SGと独立Cognitoで境界を担保）。
   * **Security Groupの最小権限化**: Lambda Web FunctionのSGからは **`dify-api` の特定ポートのみ**（およびS3 Gateway VPCE）へアウトバウンド通信を許可し、Backend・RDS・ElastiCache・他コンテナへの到達を構造的に遮断する。
   * **専用APIキーの分離**: Lambdaへ注入するDify APIキーは「外部顧客向けチャットフロー専用アプリ」のキーのみに限定し、社内ワークフローや内部ナレッジベースへアクセスできないようにする。

---

## 2. 採用方式：API連携型（`iframe` 非採用の理由）とAI攻撃防御

社内Dify（`dify.{env}.example.com`）は開発組織IP限定＋社内Cognito認証＋`X-Frame-Options: DENY` で保護されているため、外部提供アプリへの `iframe` 埋め込みは行わず、**Lambda Web Function（軽量チャットUI＋BFF）からVPC内閉域で `dify-api`（`/v1/chat-messages`）を呼び出すAPI連携型**を採用します。

* **内部成果物隠蔽とAI攻撃防御**: Dify側では公開フラグによるデータ分離に加え、チャットフローの前後で後段フィルタリングLLM等を適用し、プロンプトインジェクションや内部機密の混入を遮断する（ガードレール機能の利用可否は共通LiteLLM管理部署へ確認し、必要に応じて自環境側で追加対策を行う）。
* **会話履歴の分離**: Lambda側で外部専用Cognitoの `sub` をDify APIの `user` パラメータに強制セットし、他顧客の履歴参照を防止。また、`dify-api` のエラー詳細は顧客へ直接返さず汎用メッセージへ変換する。

---

## 3. Dify標準チャット同等のリッチ表示（SVG / Mermaid / ストリーミング）

| 機能 | `dify-api` からの返却形式 | 外部提供アプリ側での実装・セキュリティ対策 |
| :--- | :--- | :--- |
| **ストリーミング応答** | `response_mode: "streaming"`（SSE） | Lambda Web Function の **Response Streaming** を有効化し、Difyからのチャンクをリアルタイム中継。 |
| **処理中ステータス表示** | `node_started` / `node_finished` イベント | SSEイベントを解釈し、「分析中…」「図を生成中…」等の進捗をUI表示。 |
| **Markdown / 表 / コード** | `message` イベントの `answer` | `react-markdown` + `remark-gfm` 等で描画。 |
| **Mermaid図** | ```` ```mermaid ... ``` ```` コードブロック | `mermaid.js` でSVG描画。XSS防止のため **`securityLevel: 'strict'`** を必須指定。 |
| **SVG画像** | ```` ```svg ... ``` ```` または `<svg>...</svg>` | **DOMPurify** 等で `<script>` やイベントハンドラ（`onload`等）を確実に除去して描画（または `Blob URL` 化して `<img>` 表示）。 |

---

## 4. ファイルダウンロードの安全な設計（WAF整合・期限切れ防止）

Difyの応答にS3署名付きURLを直接埋め込むと、過去履歴でのURL期限切れや、S3直接アクセスによるCloudFront WAF（顧客IP制限）のバイパスが発生するため、Difyは **外部提供専用のS3バケット**（社内成果物バケットとは完全分離）へ保存し、チャット応答には **ファイルID（例：`/api/download/{file_id}`）** のみを返却します。ダウンロード時はファイルサイズに応じて以下のいずれかで返却します。

* **方式A（数MB以下のSVG / PDF / HTML / テキスト向け・推奨）**: Lambda Web Functionが外部Cognitoセッションと所有者権限を検証後、**Gateway型VPCエンドポイント経由でS3からファイルを取得**し、`Content-Disposition: attachment` および `X-Content-Type-Options: nosniff` ヘッダを付与して直接ストリーミング返却する（同一オリジン上でのスクリプト実行リスクを遮断）。
* **方式B（大容量ファイル向け）**: Lambda Web Functionが認証・認可を検証した上で、その場で短命な **CloudFront署名付きURL** をオンデマンド発行してリダイレクトする（外部用WAFのIP制限を維持しつつ何度でも再ダウンロード可能）。
