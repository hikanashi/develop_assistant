# 目的
Prod環境のECS Fargateサービス（Frontend・Backend・Dify）に対するAuto Scaling設定、Stgワーカー系（`dify-worker` 等）に対するFargate Spot活用、およびStg環境での負荷試験・RDS負荷競合確認を実施し、将来のRDSインスタンス分離基準を策定する。
（親issue: #400 / 前提: #414, #415, #416 / 目安工数: 1〜1.5日）

## 背景
今年度は固定タスク数で構築したが、利用拡大に伴うアクセス集中への自動追従（Prod Auto Scaling）とStg固定費削減（Fargate Spot）を実現するため、設計書第8章・第9章のスケール設定を適用する。また、1つのRDSインスタンスに複数論理DB（`idb_app_core`, `idb_app_search`, `dify_core`, `dify_vector`, `langfuse_core`）が同居することによる負荷競合の有無を負荷試験で実測し、将来のインスタンス分離判断基準を確定させる。

# 要求(ユーザー視点で満たしたいこと。曖昧な内容でよい。チェックボックスで箇条書き。)
- [ ] ProdのFrontend・Backend・Dify主要サービスがCPU/メモリ/リクエスト数閾値に応じて自動スケールアウト／スケールインすること（ただし `dify-worker-beat` は常に `1` 固定）
- [ ] Stgのステートレスなワーカー系（`dify-worker`, `langfuse-worker`等）でFargate Spot（＋オンデマンドフォールバック）が活用され、コストが抑えられていること
- [ ] 負荷試験により現在のRDSスペックでの限界値と、将来 `idb_app_search` や `dify_vector` を別RDSインスタンスへ分離すべき閾値（基準）が明確になっていること

# 対応内容
1. Terraform `modules/ecs_cluster`, `modules/ecs_app`, `modules/ecs_dify`（および `ecs_langfuse`）を拡張する：
   - Prod向け `aws_appautoscaling_target` / `policy`（CPU/Memoryターゲット追跡、ALB RequestCountPerTarget等、最小/最大タスク数設定、`dify-worker-beat` は対象外で `1` 固定）
   - Stgワーカー系サービス向けにキャパシティプロバイダ戦略（`FARGATE_SPOT` 主体＋ベースオンデマンド）を選択できる変数追加
2. Stg環境へ適用し、負荷テストツール（k6 / Locust等、CodeBuildまたはVPC内から実行）を用いて、通常時〜想定ピークの2〜3倍相当の負荷（Web・REST・MCP・Dify・`idb_app_search` 同時アクセス）をかける。
3. 負荷試験中のメトリクス（ECSタスク数の自動スケール挙動、ALBレイテンシ、RDS CPU・IOPS・メモリ・接続数・スロークエリ、`pgvector`/`pg_bigm` による他DBへの応答劣化有無）を計測・分析する。
4. 将来的な論理DBの別RDSインスタンス分離トリガー基準（CPU使用率、Read/Writeレイテンシ、IOPS、DBサイズ上限等）と分離手順骨子をドキュメント化し、ProdへAuto Scaling設定を昇格適用する。

# 受け入れ基準(issueを完了にする条件。評価可能な内容。チェックボックスで箇条書き。)
- [ ] Stg負荷試験中にECS Auto Scalingによるスケールアウトおよび負荷低下後のスケールインが正常動作し、`dify-worker-beat` は常に `1` のまま維持されることを確認した
- [ ] Stgワーカー系サービスが `FARGATE_SPOT` キャパシティプロバイダ戦略で安定稼働していることを確認した
- [ ] 負荷試験レポート（スループット・P95レイテンシ・RDS負荷競合の有無）および将来のRDSインスタンス分離判断基準がドキュメント化されている
- [ ] Prod環境へAuto Scaling設定が適用され、3環境の `terraform plan` が差分ゼロであることを確認した
