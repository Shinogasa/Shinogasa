# Hi there 👋


<a href="https://github.com/anuraghazra/github-readme-stats">
  <img height=200 align="center" src="https://github-readme-stats-xi-sooty.vercel.app/api?username=shinogasa&&rank_icon=github&theme=tokyonight" />
</a>
<a href="https://github.com/anuraghazra/convoychat">
  <img height=200 align="center" src="https://github-readme-stats.vercel.app/api/top-langs?username=shinogasa&layout=compact&langs_count=8&card_width=320&theme=tokyonight" />
</a>


# 職務経歴書 / Resume

## 基本情報

- **氏名**：佐々木 望（Sasaki Nozomi） / ハンドルネーム：しののめ（Shinonome）
- **拠点**：秋田県（リモートワーク中心・定期的な東京出張に対応）
- **領域**：バックエンド開発 / クラウドインフラ設計・構築（AWS・IaC） / 開発・運用イネーブリング

---

## 概要

Web・クラウド領域で11年半の経験を持つバックエンドエンジニアです。AWSを中心としたインフラ設計・構築（Terraform / CloudFormation）、コンテナ基盤運用、CI/CDパイプライン整備からアプリケーション設計・実装、障害対応まで一貫して担える点を強みとしています。

現在は大規模マンガアプリにおいて、Kotlin（Ktor / Arrow-kt）を用いたBFFの新規立ち上げから設計・開発・運用まで3年半以上推進しつつ、Go製バックエンドの内製化・運用改善にも越境参画しています。

### 強み・注力領域

- **0→1の基盤構築と堅牢なAPI設計**：AWS ECS基盤のIaC設計やCI/CDパイプラインの立ち上げ、スパイク負荷を見据えた性能検証（Gatling）、モバイルアプリの旧バージョン互換性を担保するAPI設計まで一貫して推進
- **安全設計と定量評価を備えたAI活用・DX改善**：最小権限設計（読み取り専用）やクエリ走査コストの定量評価を組み込んだAIエージェント活用ワークフローの構築、SSMを用いたセキュアなローカル開発環境の整備
- **レイヤー横断の課題解決と再現性の構築**：フロントエンド・BFF・バックエンド・DBをまたぐボトルネック特定、実装と仕様の突合によるドキュメント体系化、IaCによる構成ガバナンスの維持

---

## 技術スタック

| カテゴリ | 技術要素（経験年数） |
|---|---|
| **言語・フレームワーク** | Kotlin / Ktor（約3年半）、Python（約3年）、Ruby（約2年 / Ruby on Rails 約1年半）、JavaScript（約2年 / TypeScript・React.js 約半年）、Go（約半年） |
| **クラウド・インフラ** | AWS（約8年半：ECS, Lambda, API Gateway, Aurora PostgreSQL, RDS, DynamoDB, ElastiCache, S3, SQS, EventBridge, Cognito, WAF, Systems Manager, CloudWatch, IAM Identity Center 等） |
| **IaC・コンテナ** | Docker（約6年半）、Terraform（約4年半）、CloudFormation |
| **CI/CD・監視・その他** | GitHub Actions, CircleCI, New Relic, Datadog, Grafana, Gatling, Claude Code / Codex |

---

## 職務経歴

### 2022/04 ~ 現在 : 株式会社ドワンゴ（旧株式会社ブックウォーカー）
※2022/04 株式会社ブックウォーカー入社、2025/04 吸収合併により移籍

#### 1. マンガアプリBFFの新規立ち上げ・設計開発・運用（2023/05 ~ 現在）
新規マンガアプリの立ち上げ期から参画し、BFF領域のインフラ構築からAPI開発・運用改善まで一貫して担当。
- **インフラ・CI/CD構築とDX改善**：AWS ECSを基盤としたBFF用インフラの新規設計・Terraform化、およびGitHub ActionsによるCI/CDパイプラインをゼロから構築。VPC内のプライベートAPIへローカル環境からセキュアに疎通する仕組み（SSM Session Manager活用）を整備し、開発効率を向上
- **型安全なAPI開発と後方互換性の担保**：Kotlin（Ktor）およびArrow-kt（Either / Option型）を用いた異常系を型で明示するAPI実装を推進。モバイルアプリのバージョン差異による型不整合を防ぐ後方互換設計を担当
- **性能検証・横断運用**：正式リリース前の大規模スパイクを想定した負荷試験（Gatling）の設計・実施とキャパシティ設計、複数レイヤーを横断したパフォーマンス調査、エッジ層〜コンテナ基盤のセキュリティ強化・構成ドリフト防止を推進
- **主な技術**：Kotlin (Ktor, Arrow-kt), AWS (ECS, ALB, WAF, Systems Manager, Aurora PostgreSQL 等), Terraform, Docker, GitHub Actions, New Relic, Gatling

#### 2. マンガアプリ バックエンドの内製化推進・運用改善（2026/08 ~ 現在）
Go製バックエンドの内製化フェーズに参画し、仕様の体系化および運用負荷の削減を推進。
- **AIエージェントを用いた一次調査フローの構築**：バッチアラート調査において、読み取り専用権限による安全設計に加え、過去事例を用いた精度検証と監視クエリ走査量の実測評価を実施。クエリ消費コストを適正化しつつ過学習を避けた調査ワークフローを構築
- **主要ドメインの体系化とバッチ改修**：複数領域（課金・会員等）の既存ドキュメントとGo実装コードを突合し、アーキテクチャと運用リスクを整理した技術資料を整備。TDDによるバッチ処理の根本改修とアラート設計の適正化を実施
- **主な技術**：Go, AWS (ECS, Aurora PostgreSQL, ElastiCache Redis, S3, SQS, EventBridge, IAM Identity Center 等), Terraform, Docker, GitHub Actions, New Relic, Claude Code, Codex

#### 3. Webコミックサイトの開発・運用保守（2022/04 ~ 2023/10）
Next.js + Ruby on Rails構成のWebコミックサイトにおけるバックエンド開発・インフラ運用を担当。
- Ruby on Rails / RSpecを用いたTDDによる機能開発、TerraformによるAWS環境のコード化、GitHub Actions / CircleCIによるCI/CD整備、New Relic + Slackによる監視体制構築を実施

---

### 2021/04 ~ 2022/03 : 株式会社デジタルハーツ
- **統合認証（SSO）・権限管理基盤の要件定義・設計**：複数サービスのSSO化に向け、既存調査・PoC検証、AWS Cognito・外部IdP連携およびAPI Gateway + Lambda構成の要件定義・アーキテクチャ設計を担当。並行してオンプレミス環境のAWS移行設計・コスト試算を実施
- **主な技術**：AWS (Cognito, API Gateway, Lambda, EC2, RDS, CloudFormation), Firebase, Python, PHP

---

### 2018/03 ~ 2021/03 : グラビティ株式会社（SES）
- **APIのサーバーレス刷新（6ヶ月）**：EC2ベースのAPI基盤をAPI Gateway + Lambda + DynamoDB（Python）構成へ移行する設計・実装、Docker開発環境と自動テストの整備を担当
- **音声操作ログ分析基盤（ETL）の構築・ECS移行（1年6ヶ月）**：PythonによるETLパイプライン開発においてEC2からAWS ECSへの構成変更を提案・実装し、CloudFormation + CodePipelineでCI/CDを構築
- **大規模視聴データ処理基盤の運用最適化（2年）**：Datadog / Grafana / CloudWatchを用いた24時間監視・障害対応、リザーブドインスタンス分析によるコスト最適化提案・スケーリング設計を担当
- **その他開発案件（計9ヶ月）**：WebRTCビデオチャットシステム開発（Java / Spring Boot / TypeScript）、業務用機器UI実装（React.js / Redux / TypeScript）に従事

---

### 2015/04 ~ 2018/02 : キャリア初期
- **株式会社アップステアーズ（2017/05 ~ 2018/02）**：AWS（Lightsail, Route53）を用いたCMS移行の単独完遂、EC2保守、WebメディアのSEO改善運用を担当
- **株式会社GENOVA（2015/04 ~ 2017/04）**：AWS Lambda + DynamoDB + S3を用いたサーバーレス稼働監視ツールの単独企画・開発、および自社CMS製品の運用保守・インフラ保守・QA検証に従事

---

## アウトプット
※執筆名義：しののめ

- **技術記事**
  - 2026/03：[SSM Session Managerを利用してローカルからVPC内のプライベートAPIを利用する - カドコミBFF開発における活用法](https://developers.bookwalker.jp/entry/2026/03/11/100724)
- **カンファレンス参加レポート**
  - 2024/07：[AWS Summit Japan 2024 参加レポート](https://developers.bookwalker.jp/entry/2024/07/01/151727)
  - 2024/03：[JAWS DAYS 2024 イベント参加レポート](https://developers.bookwalker.jp/entry/jaws-days-2024)
  - 2023/07：[AWS Dev Day 参加レポート](https://developers.bookwalker.jp/entry/2023/07/03/110024)

---

## 資格・学歴

- **資格**
  - 2024/01：TOEIC Listening & Reading Test 605点
  - 2020/02：AWS Certified Solutions Architect - Associate 取得（※2023/02 有効期限満了）
  - 2014/10：基本情報技術者試験 合格
- **学歴**
  - 2015/03：秋田県立大学 システム科学技術学部 電子情報システム学科 卒業

---

## 関心領域・目指すエンジニア像

AWSインフラからアプリケーション実装・運用監視までを一貫して捉え、AIエージェントの安全な業務統合やドキュメント・IaC整備を通じて **「チーム全体が安全かつ高速に開発・運用できる再現性の高い土壌（イネーブリング）」** を作ることに強い関心を持っています。  
技術設計やペア作業・レビューを通じて知見をチームへ還元し、プロダクトの持続的な成長とメンバーの生産性向上の双方に貢献できるエンジニアを目指しています。
