# Engineering Insights

> 🇰🇷 한국어 | [🇯🇵 日本語](ja/README.md)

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

실무에서 경험한 기술적 난관과 이를 해결하기 위한 **아키텍처 설계, 운영 전략, 트러블슈팅 노하우**를 기록한 지식 저장소입니다.

보안상 실제 비즈니스 로직 코드를 공개할 수 없는 상황에서, **설계 의사결정(Architecture Decision Records)**, **트러블슈팅 가이드**, **운영 노하우**를 문서화하여 엔지니어링 역량을 증명하는 것을 목적으로 합니다. 코드 대신 Shell Script, 설정 파일, 의사 코드, SQL, Mermaid 다이어그램을 활용하여 구체성을 확보했습니다.

---

## Highlights

- **🖥️ FreeBSD 렌탈 서버에서 Node.js 운영** — 루트 권한 없는 공유 호스팅에서 Cron + Bash 기반 자체 프로세스 관리 체계 구축
- **🚀 레거시 환경 CI/CD 자동화** — GitHub Actions + SSH/SCP로 FreeBSD 서버 배포 파이프라인 구현
- **📝 Next.js + WordPress Headless CMS** — 초고속 SEO 최적화 블로그 아키텍처의 설계와 운영 Trade-off 분석
- **🤖 Dify 자체 호스팅 운영 가이드** — VPS에서의 LLM Ops 플랫폼 구축 및 트러블슈팅 매뉴얼

---

## Index

### 📁 Infrastructure (인프라 및 서버 운영)

| 문서 | 핵심 내용 |
|------|-----------|
| [사쿠라 서버 Node.js 운영 전략](infrastructure/sakura-rental-node.md) | FreeBSD 환경 제약, Health Check 자동화, 프로세스 관리 |
| [사쿠라 서버 CI/CD 파이프라인](infrastructure/sakura-github-actions-cicd.md) | GitHub Actions 연동, 프론트/백엔드 분리 배포, 알림 전략 |
| [FreeBSD Node.js-MySQL 통신 전략](infrastructure/sakura-node-mysql.md) | mysql2, 내부 REST API 레이어, SQL Injection 방지 |
| [AWS S3 Presigned URL 전략](infrastructure/aws-s3-presigned-url.md) | Private Bucket 리소스 서빙, 시간 제한 URL |
| [Windows WSL 개발 환경 최적화](infrastructure/wsl-dev-environment.md) | Docker I/O 성능 15배 개선, Zone.Identifier 이슈 |

### 📁 Architecture (아키텍처 설계)

| 문서 | 핵심 내용 |
|------|-----------|
| [Next.js + WordPress Headless CMS](architecture/headless-wordpress.md) | Headless 아키텍처, GraphQL 도입, 운영 코스트 분석 |
| [Chrome Extension 데이터 어그리게이션](architecture/chrome-extension-automation.md) | 멀티 쇼핑몰 상품 데이터 자동 수집, 윤리적 수집 원칙 |

### 📁 AI Ops (AI 운영)

| 문서 | 핵심 내용 |
|------|-----------|
| [Xserver VPS Dify 구축·운영 매뉴얼](ai-ops/dify-self-hosted-guide.md) | Self-Hosted Dify, 업로드 용량 설정, 관리자 계정 강제 생성 |

---

## 문서 작성 원칙

- **STAR 기법**: Situation → Task → Action → Result 구조로 서술
- **표준 용어**: Node.js Best Practices 및 AWS Well-Architected 기준 용어 사용
- **시각화**: 복잡한 구조는 Mermaid 다이어그램으로 표현
- **보안**: 실제 도메인, API Key, 비밀번호는 마스킹 처리
