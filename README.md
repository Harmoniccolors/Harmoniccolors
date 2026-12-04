# Hi, I'm HITOSHI CHIBA (@Harmoniccolors) 👋

AWS環境構築および **IaC（CloudFormation / Terraform）** と **CI/CD（GitHub Actions）** を中心としたクラウドインフラの設計・自動化に取り組んでいます。

製造・物流・店舗運営の現場で15年以上培った「業務標準化・コスト最適化・ボトルネック解消」の視点を活かし、**手作業による属人化を排除した、再現性と運用保守性の高いインフラ基盤**の構築を目指しています。

---

### 🛠 Tech Stack & Tools

| Category | Technologies & Tools |
| :--- | :--- |
| **Cloud (AWS)** | VPC, EC2, ALB, RDS (MySQL), S3, IAM, Route 53, ACM, CloudWatch, SNS, SSM Session Manager |
| **IaC & CI/CD** | Terraform (v1.17.2 / S3 Backend), AWS CloudFormation (YAML/JSON), GitHub Actions, `cfn-lint` |
| **OS & Network** | Linux (Amazon Linux 2023), macOS (zsh), TCP/IP, DNS, SSL/TLS, Security Group |
| **Dev & Scripting** | Git, GitHub, VS Code, Python (Basic / paiza Rank D) |

---

### 📌 Featured Repositories & Projects

#### 1. [AWS 高可用性3層インフラ自動構築基盤（IaC & CI/CD）](https://github.com/Harmoniccolors/aws-study-cfn)
* **概要:** 単一障害点（SPOF）を排除したマルチAZ構成のWebアプリケーション基盤を、**CloudFormation** および **Terraform** にてコード化・自動構築。
* **こだわり・実装ポイント:**
  * **高可用性・ネットワーク分離:** パブリック層（ALB / NAT Gateway）とプライベート層（EC2 / RDS）をマルチAZで分離し、可用性を担保。
  * **堅牢なセキュリティ設計:** 踏み台サーバーおよびSSHポート開放を廃止し、**SSM Session Manager** による安全な接続と、Security Groupの多段参照による最小権限通信を実現。
  * **CI/CDによる品質自動化:** **GitHub Actions** を導入し、プッシュ時に `cfn-lint` や構文チェック・フォーマット検証を自動実行。
  * **運用監視・証跡管理:** ALBアクセスログのS3出力、Route 53 / ACM によるHTTPS化、CloudWatch Alarms + SNS による障害通知を実装。

#### 2. Daily Observer（安全・リスク観察力トレーニングWebアプリ プロトタイプ）
* **概要:** 職場や日常の「違和感・安全リスクに対する観察力」をトレーニングするWebアプリケーションプロトタイプ。
* **ポイント:**
  * 製造・物流現場での安全管理・ヒューマンエラー防止の知見をシステム要件へ落とし込み、生成AIを活用して設計・実装。
  * 視覚特性に配慮したカラープロファイル切替機能や、ランダム出題の4択クイズロジックを組み込み、現場教育への応用を検証。

---

### 📜 Certifications & Education

* **AWS Certified Cloud Practitioner (CLF):** 受験準備中（ハンズオン・試験範囲網羅済み）
* **Next Target:** AWS Certified Solutions Architect - Associate (SAA) / AWS Certified AI Practitioner
* **Training:** RaiseTech AWSコース（動画カリキュラム修了・IaC/CI/CD実践課題実装完了）
* **Education:** 英国国立ウェールズ大学トリニティ・セント・デイビッド 日本語MBAプログラム全カリキュラム修了（組織・リーダーシップ・経営戦略領域）

---

### 🌐 Links

* **Wantedly Profile:** [Chiba Hitoshi - Wantedly](https://www.wantedly.com/id/chiba_hitoshi_HC)
