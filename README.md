## About Me

AWSを中心としたクラウドインフラの設計・検証に取り組んでいます。  
前職までの現場オペレーション改善・業務標準化の経験を活かし、「**再現性の高いインフラ構築**」「**最小権限とコスト効率のバランス**」「**属人化を防ぐ運用保守性**」を軸にIaC（CloudFormation）と自動化パイプラインの構築を進めています。

- **Focus:** AWS Infrastructure / CloudFormation (IaC) / CI/CD (GitHub Actions + OIDC) / Security & Cost Optimization
- **Environment:** macOS (M2) / VS Code / AWS CLI v2 / Google Antigravity
- **Languages:** Japanese (Native) / English (Technical Documentation) / German (B1–B2)

---

## Featured Projects

### 1. [aws-3tier-cfn](https://github.com/Harmoniccolors/aws-3tier-cfn)
[![CloudFormation CI](https://github.com/Harmoniccolors/aws-3tier-cfn/actions/workflows/cfn-ci.yml/badge.svg)](https://github.com/Harmoniccolors/aws-3tier-cfn/actions/workflows/cfn-ci.yml)

**CloudFormationによる3層Web基盤の4スタック分割構築 ＋ GitHub Actions（OIDC）自動検証**

- **責務・ライフサイクル別の4スタック分割:** ネットワーク / セキュリティ / コンピュート / DB・監視を各170行以内で分離し、変更時の影響範囲とレビュー負荷を最小化。
- **最小権限・SSH完全廃止:** 22番ポートと踏み台サーバを排除し、SSM Session Manager経由でのEC2接続およびPrivate RDSへの疎通を実環境で検証。
- **長期アクセスキー不要のCI/CD:** GitHub OIDC認証と最小権限IAMロール（`cloudformation:ValidateTemplate` のみ許可）により、PR・マージ時に `cfn-lint` と構文検証を自動実行。
- **手動構築 × AI出力の比較監査:** 設計判断とトレードオフの検証ログをZennにて公開。

> 📘 **設計意図・実環境検証ログ（Zenn）:**  
> [CloudFormationで3層Web構成を4スタック分割した設計判断とAI出力の比較監査](https://zenn.dev/harmoniccolors/articles/c44502fe266e4e)

---

## Tech Stack

- **Cloud (AWS):** VPC, EC2, ALB, RDS (MySQL), S3, IAM, Systems Manager (Session Manager / Parameter Store), CloudWatch (Logs / Alarms), SNS
- **IaC / Automation:** AWS CloudFormation (YAML), GitHub Actions, AWS OIDC, `cfn-lint`, AWS CLI v2
- **Learning / Next:** Terraform, AWS Lambda (Python), CloudTrail, AWS Config, CloudFront, AWS WAF

---

## Background & Strengths

- **業務標準化・仕組み化:** 複雑な現場オペレーションを標準化し、マルチオペレーション体制を構築。欠員時でも通常稼働を維持できる運用へ改善。
- **実務目線の監査・検証:** ツールやAIの出力を鵜呑みにせず、デフォルト設定のリスクやスタック間の整合性を実環境で検証・言語化。
- **海外実務・学習経験:** 海外滞在約7年（うちドイツで5年以上の就労経験）。大学院にてMBA課程を履修（組織・経営戦略領域）。

---

## Links

- **Zenn（技術ブログ）:** [https://zenn.dev/harmoniccolors](https://zenn.dev/harmoniccolors)
- **Main Repository:** [https://github.com/Harmoniccolors/aws-3tier-cfn](https://github.com/Harmoniccolors/aws-3tier-cfn)
