# Engineering Insights

> [🇰🇷 한국어](../README.md) | 🇯🇵 日本語

![Node.js](https://img.shields.io/badge/Node.js-20.9.0-339933?style=flat-square&logo=node.js&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-SSG-000000?style=flat-square&logo=next.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-Backend-000000?style=flat-square&logo=express&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-Headless_CMS-21759B?style=flat-square&logo=wordpress&logoColor=white)
![FreeBSD](https://img.shields.io/badge/FreeBSD-Sakura_Rental-AB2B28?style=flat-square&logo=freebsd&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-S3-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI/CD-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=flat-square&logo=postgresql&logoColor=white)

---

## Overview

実務で経験した技術的な難題と、それを解決するための**アーキテクチャ設計、運用戦略、トラブルシューティングのノウハウ**を記録したナレッジリポジトリです。

セキュリティ上の理由から実際のビジネスロジックコードの公開が難しい状況において、**設計意思決定記録（Architecture Decision Records）**、**トラブルシューティングガイド**、**運用ノウハウ**をドキュメント化し、エンジニアリング力を証明することを目的としています。コードの代わりに Shell Script、設定ファイル、疑似コード、SQL、Mermaid ダイアグラムを活用して具体性を確保しています。

---

## Highlights

- **🖥️ FreeBSD レンタルサーバーで Node.js を運用** — root 権限のない共有ホスティングで Cron + Bash ベースの自前プロセス管理体制を構築
- **🚀 レガシー環境の CI/CD 自動化** — GitHub Actions + SSH/SCP で FreeBSD サーバーへのデプロイパイプラインを実装
- **📝 Next.js + WordPress Headless CMS** — 超高速 SEO 最適化ブログアーキテクチャの設計と運用上の Trade-off 分析
- **🤖 Dify セルフホスティング運用ガイド** — VPS 上での LLM Ops プラットフォーム構築およびトラブルシューティングマニュアル

---

## Index

### 📁 Infrastructure（インフラ・サーバー運用）

| ドキュメント | 主な内容 |
|-------------|---------|
| [さくらサーバー Node.js 運用戦略](infrastructure/sakura-rental-node.md) | FreeBSD 環境の制約、ヘルスチェック自動化、プロセス管理 |
| [さくらサーバー CI/CD パイプライン](infrastructure/sakura-github-actions-cicd.md) | GitHub Actions 連携、フロント/バックエンド分離デプロイ、通知戦略 |
| [FreeBSD Node.js-MySQL 通信戦略](infrastructure/sakura-node-mysql.md) | mysql2、内部 REST API レイヤー、SQL Injection 防止 |
| [AWS S3 Presigned URL 戦略](infrastructure/aws-s3-presigned-url.md) | Private Bucket リソース配信、時間制限付き URL |
| [Windows WSL 開発環境の最適化](infrastructure/wsl-dev-environment.md) | Docker I/O パフォーマンス 15 倍改善、Zone.Identifier 問題 |

### 📁 Architecture（アーキテクチャ設計）

| ドキュメント | 主な内容 |
|-------------|---------|
| [Next.js + WordPress Headless CMS](architecture/headless-wordpress.md) | Headless アーキテクチャ、GraphQL 導入、運用コスト分析 |
| [Chrome Extension データアグリゲーション](architecture/chrome-extension-automation.md) | マルチECサイトの商品データ自動収集、倫理的収集原則 |

### 📁 AI Ops（AI 運用）

| ドキュメント | 主な内容 |
|-------------|---------|
| [Xserver VPS Dify 構築・運用マニュアル](ai-ops/dify-self-hosted-guide.md) | Self-Hosted Dify、アップロード容量設定、管理者アカウント強制作成 |

---

## ドキュメント作成方針

- **STAR 手法**: Situation → Task → Action → Result の構成で記述
- **標準用語**: Node.js Best Practices および AWS Well-Architected 基準の用語を使用
- **ビジュアライゼーション**: 複雑な構成は Mermaid ダイアグラムで表現
- **セキュリティ**: 実際のドメイン、API Key、パスワードはマスキング処理
