# Hi, I'm HITOSHI CHIBA (@Harmoniccolors) 

業務プロセスの標準化・コスト最適化の経験を基盤に、**「再現性の高いインフラ構築」「最小権限のセキュリティ設計」「運用負荷を下げる自動化」**を重視するクラウドインフラエンジニアです。  
属人的な手作業を排除し、コードによる品質担保（IaC × CI/CD）を通じてビジネス価値を安定稼働させるアーキテクチャ設計に取り組んでいます。

---

## 📌 Featured Projects

### 1. AWS 高可用性3層インフラ自動構築基盤（IaC & CI/CD）

<!-- ▼ 作成した構成図の画像を配置（白背景PNG/SVG推奨） ▼ -->
![AWS 3-Tier Architecture](./docs/architecture.png)

* **🔗 Repositories:** [CloudFormation版 (aws-study-cfn)](https://github.com/Harmoniccolors/aws-study-cfn) / [Terraform版 (aws-study-terraform)](https://github.com/Harmoniccolors/aws-study-terraform)

本番運用を見据えたマルチAZ構成の3層Webインフラを、CloudFormation（4スタック分割構成）およびTerraformの双方でコード化・自動検証した基盤です。

#### 💡 設計意図とトレードオフの判断
* **アーキテクチャ選定理由（疎結合なレイヤー分割）:**
  ネットワーク（VPC）・セキュリティ（SG/IAM）・コンピュート（ALB/EC2）・データベース（RDS）を独立したスタック／モジュールに分割。変更時の影響範囲を局所化し、保守性と再利用性を高めています。
* **セキュリティ設計（ゼロトラスト・最小権限）:**
  * インターネットからの直接接続（SSH / ポート22）を完全に遮断し、**AWS Systems Manager (Session Manager)** による踏み台レスの安全な管理接続を採用。
  * **Security Groupの多段参照**（ALB → EC2 → RDS）を徹底し、必要なプロトコル・ポート以外を原則拒否。
  * IAMロールの最小権限設計およびS3バケットのパブリックアクセスブロック・暗号化を標準適用。
* **コスト最適化（検証環境としての合理性）:**
  * 検証時の時間課金コストを抑えるため、NAT GatewayはシングルAZ配置（またはVPCエンドポイント活用）としつつ、本番移行時にマルチAZへ即座に切り替え可能なパラメータ設計を採用。
  * IaCによる環境の作成・破棄（`deploy` / `destroy`）を自動化し、不要なリソースの放置による課金をゼロ化。
* **品質担保（CI/CDによる静的解析）:**
  * GitHub Actions を組み込み、Push / Pull Request 時に `cfn-lint` や `terraform validate` / `fmt` を自動実行。構文エラーやセキュリティ上のアンチパターンをマージ前に検知。

---

### 2. Daily Observer（現場リスク観察・カイゼン構造化プロトタイプ）

現場業務（製造・物流・店舗運営）における「日常の小さな違和感や暗黙知」をデータ化し、ヒューマンエラーの未然防止と改善アクションへ繋げるWebアプリケーションのプロトタイプです。

* **課題とアプローチ:** 現場のナレッジが個人の経験則に留まり、属人化・再発防止の遅れを招く課題を解決するため、直感的な観察記録と傾向分析を両立するUI/UXとデータ構造を設計。

---

## 🛠 Tech Stack & Engineering Focus

| カテゴリ | 技術・ツール | 実践内容・注力ポイント |
| :--- | :--- | :--- |
| **Cloud (AWS)** | VPC, EC2, ALB, RDS, S3, IAM, SSM, CloudWatch, Lambda | マルチAZ冗長化、ネットワーク分離、踏み台レス運用、イベント駆動処理 |
| **IaC** | CloudFormation, Terraform (S3 Backend) | スタック／モジュール分割設計、ステート管理、環境再現性の担保 |
| **CI/CD & DevOps** | GitHub Actions, Git, cfn-lint, tflint | 静的解析・フォーマット検証の自動化によるレビュー負荷削減 |
| **OS / Scripting** | Linux (Amazon Linux), Bash, Python (Boto3) | サーバー基本操作、ログ調査、AWSリソース操作の自動化 |

---

## 🔍 Troubleshooting & Verification Log（構築時の検証・課題解決記録）

実務での自走力を高めるため、構築プロセスで発生したエラーの原因特定と解決策をドキュメント化しています。

* **CloudFormation スタック間の循環参照エラー解消:** ネットワーク層とセキュリティ層の依存関係を整理し、`Export / ImportValue` の粒度を見直すことで独立したデプロイ・削除を実現。
* **SSM Session Manager 接続不可の切り分け:** プライベートサブネット内のEC2がSSMエンドポイントへ到達できない事象に対し、IAMインスタンスプロファイル・ルートテーブル・VPCエンドポイント用SGの通信要件を順に検証し復旧。
* **Terraform State ロック競合の防止:** S3バックエンドにおけるステート管理の設計と、チーム開発を想定した安全なロック運用の検証。

---

### 📜 Certifications & Education

* **AWS Certified Cloud Practitioner (CLF):** 受験準備中（ハンズオン・試験範囲網羅済み）
* **Next Target:** AWS Certified Solutions Architect - Associate (SAA) / AWS Certified AI Practitioner
* **Training:** RaiseTech AWSコース完走（動画カリキュラム修了・IaC/CI/CD実践課題実装完了）
* **Education:** 英国国立ウェールズ大学トリニティ・セント・デイビッド 日本語MBAプログラム全カリキュラム修了（組織・リーダーシップ・経営戦略領域）

---

### 🌐 Links

* **Wantedly Profile:** [Chiba Hitoshi - Wantedly](https://www.wantedly.com/id/chiba_hitoshi_HC)
