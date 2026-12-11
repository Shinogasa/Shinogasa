# Hi there 👋


<a href="https://github.com/anuraghazra/github-readme-stats">
  <img height=200 align="center" src="https://github-readme-stats-xi-sooty.vercel.app/api?username=shinogasa&&rank_icon=github&theme=tokyonight" />
</a>
<a href="https://github.com/anuraghazra/convoychat">
  <img height=200 align="center" src="https://github-readme-stats.vercel.app/api/top-langs?username=shinogasa&layout=compact&langs_count=8&card_width=320&theme=tokyonight" />
</a>


# しののめ (Shinonome)

Backend / Cloud Infrastructure Engineer

AWSを中心としたクラウドインフラ設計・構築（IaC）、コンテナ基盤運用、CI/CD整備からバックエンド実装・運用改善まで一貫して担当しているエンジニアです。開発と運用の再現性を高める仕組みづくり（オブザーバビリティ整備、ガードレールを設けたAIエージェントの業務活用、ドキュメント体系化）に関心があります。

---

## Focus Areas

- **Backend Development**
  - Kotlin（Ktor / Arrow-kt）を用いた関数型エラーハンドリング設計・API開発、GoおよびRuby on Railsによるバックエンド開発・保守
  - 後方互換性を考慮したAPIバージョニング設計、Gatlingを用いた負荷試験の設計・実施
- **Cloud Infrastructure & IaC**
  - AWS（ECS, Lambda, Aurora, ElastiCache, DynamoDB, Cognito, WAF 等）を用いたアーキテクチャ設計・構築・移行
  - Terraform / CloudFormationによるインフラのコード化、構成ドリフト防止、GitHub ActionsによるCI/CD自動化
- **Observability & AI-Assisted Operations**
  - New Relic / CloudWatch / Performance Insightsを活用した監視設計およびレイヤー横断でのパフォーマンス・障害分析
  - 最小権限設計（読み取り専用IAM）と定量的な評価基準に基づく、AIエージェントを活用した運用・一次調査ワークフローの構築

---

## Tech Stack

| Category | Technologies |
|---|---|
| **Languages & Frameworks** | Kotlin (Ktor, Arrow-kt), Go, Ruby (Ruby on Rails), Python, TypeScript / JavaScript (React, Next.js) |
| **Cloud (AWS)** | ECS, ECR, Lambda, API Gateway, Aurora PostgreSQL, RDS, DynamoDB, ElastiCache, S3, SQS, EventBridge, Cognito, WAF, CloudWatch, GuardDuty, IAM Identity Center |
| **IaC & Containers** | Terraform, CloudFormation, Docker |
| **CI/CD, Monitoring & Tools** | GitHub Actions, CircleCI, New Relic, Datadog, Grafana, Gatling, Claude Code, Codex |

---

## Experience

### 2022/04 - Present | 株式会社ドワンゴ（旧株式会社ブックウォーカー）
**Backend Engineer**
- **マンガアプリ開発・運用（Kotlin / Go / AWS）**
  - 新規マンガアプリ向けBFF（Kotlin / Ktor / Arrow-kt）の立ち上げから参画し、AWS ECS基盤のインフラ設計（Terraform）、API実装、CI/CD整備、負荷試験（Gatling）、監視体制構築まで一貫して担当
  - バックエンド（Go）の内製化推進における仕様・アーキテクチャの体系化、バッチ処理改修（TDD）、リリース進行を担当
  - サービス横断でのパフォーマンス分析、AWS WAF等を用いたセキュリティ対策、AIエージェントを活用したアラート一次調査の仕組み化を推進
- **Webコミックサイト開発・運用（Ruby on Rails / AWS）**
  - Rails + RSpecによるTDDでのバックエンド開発、TerraformによるIaC管理、CI/CDおよび監視体制の整備を担当

### 2021/04 - 2022/03 | 株式会社デジタルハーツ
**Cloud / Backend Engineer**
- AWS Cognitoおよび外部IdP連携を用いた複数サービス向けシングルサインオン（SSO）・統合認証基盤の要件定義、PoC推進、サーバーレスアーキテクチャ（API Gateway + Lambda）設計を担当
- オンプレミスWebサービスのAWS移行設計およびコスト試算を実施

### 2018/03 - 2021/03 | グラビティ株式会社
**Backend / Infrastructure Engineer**
- 既存API基盤のフルサーバーレス刷新（API Gateway + Lambda + DynamoDB / Python）の設計・実装
- 音声操作ログETL・分析基盤の開発およびEC2からAWS ECSへのコンテナ移行提案・CI/CD構築
- 大規模視聴データ処理基盤（EMR / DynamoDB / EC2）の監視運用（Datadog / Grafana）およびコスト最適化・スケーリング設計

### 2015/04 - 2018/02 | 株式会社アップステアーズ / 株式会社GENOVA
**Web / Infrastructure Engineer**
- AWS（Lightsail, EC2, ELB, Route53）を用いたWebインフラ構築・CMS移行および運用保守
- 自社サービスの稼働状況を可視化するサーバーレス監視ツール（Lambda + DynamoDB + S3）の単独設計・実装

---

## Articles & Reports

### Tech Blog
- [SSM Session Managerを利用してローカルからVPC内のプライベートAPIを利用する - カドコミBFF開発における活用法](https://developers.bookwalker.jp/entry/2026/03/11/100724) (2026/03)

### Event Reports
- [AWS Summit Japan 2024に参加してきました](https://developers.bookwalker.jp/entry/2024/07/01/151727) (2024/07)
- [JAWS DAYS 2024 イベント参加レポート](https://developers.bookwalker.jp/entry/jaws-days-2024) (2024/03)
- [AWS Dev Dayに参加してきました](https://developers.bookwalker.jp/entry/2023/07/03/110024) (2023/07)
