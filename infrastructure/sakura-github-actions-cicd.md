# 사쿠라 렌탈 서버 CI/CD 파이프라인 (GitHub Actions)

> 🇰🇷 한국어 | [🇯🇵 日本語](../ja/infrastructure/sakura-github-actions-cicd.md)

## 1. Context (배경)

사쿠라 렌탈 서버(FreeBSD) 환경에서 프론트엔드(Next.js)와 백엔드(Express)를 각각 독립적으로 배포해야 하는 상황. GitHub Actions를 활용한 CI/CD 파이프라인을 구축하여 수동 배포의 리스크를 줄이고 배포 자동화를 달성해야 했다.

- **프론트엔드:** Next.js — Static Build 후 서버에 업로드
- **백엔드:** Express — Build 후 업로드, 서버에서 프로세스 재시작 필요
- **제약:** SSH 키 발급 방식에 주의 필요, FreeBSD 호환성 고려

## 2. Architecture

```mermaid
flowchart TD
    subgraph GitHub
        A[Push to main branch] --> B{Changed files?}
        B -->|Frontend 변경| C[Frontend Workflow]
        B -->|Backend 변경| D[Backend Workflow]
    end

    subgraph Frontend_Deploy[Frontend Deployment]
        C --> C1[npm install]
        C1 --> C2[next build / next export]
        C2 --> C3[SCP: 정적 파일 업로드]
        C3 --> C4[배포 완료 알림]
    end

    subgraph Backend_Deploy[Backend Deployment]
        D --> D1[npm install --production]
        D1 --> D2[Build]
        D2 --> D3[SCP: 빌드 결과물 업로드]
        D3 --> D4[SSH: 기존 프로세스 정리]
        D4 --> D5[SSH: 서버 재시작]
        D5 --> D6[배포 완료 알림]
    end

    C4 --> E[Talknote 알림]
    D6 --> E
```

## 3. SSH 키 발급 전략

### 3.1 Problem

사쿠라 렌탈 서버에서 GitHub Actions가 SSH로 접속하기 위한 키 페어가 필요하다.

### 3.2 Solution

```text
⚠️ 주의: CLI에서 ssh-keygen으로 직접 생성한 키는 정상 작동하지 않을 가능성이 있다.

✅ 권장 방법:
  1. 사쿠라 서버 컨트롤 패널에 로그인
  2. 컨트롤 패널의 SSH 키 발급 기능을 사용
  3. 발급된 프라이빗 키를 GitHub Secrets에 등록
```

## 4. GitHub Secrets 등록

배포에 필요한 민감 정보를 GitHub Repository Secrets에 등록한다.

```text
필수 등록 항목:
  ├── SSH_PRIVATE_KEY     # 사쿠라 SSH 프라이빗 키
  ├── SSH_HOST            # 서버 호스트 주소
  ├── SSH_USERNAME        # SSH 접속 유저명
  ├── SSH_PORT            # SSH 포트 (기본값과 다를 수 있음)
  └── ENV_FILE            # .env 파일 내용 (환경 변수)
```

## 5. 프론트엔드 배포 Workflow

```yaml
# .github/workflows/deploy-frontend.yml (구조 예시)
name: Deploy Frontend

on:
  push:
    branches: [main]
    paths:
      - 'frontend/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20.9.0'  # 버전 고정 필수

      - name: Install Dependencies
        run: npm install
        working-directory: ./frontend

      - name: Build (Static Export)
        run: npm run build
        working-directory: ./frontend

      - name: Deploy via SCP
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: ${{ secrets.SSH_PORT }}
          source: "frontend/out/*"
          target: "/path/to/public_html"

      - name: Notify Deployment Result
        if: always()
        # 배포 결과를 외부 메신저로 알림
        run: |
          # 구글 이메일 → Talknote 알림 전략
          echo "Deployment completed with status: ${{ job.status }}"
```

## 6. 백엔드 배포 Workflow

```yaml
# .github/workflows/deploy-backend.yml (구조 예시)
name: Deploy Backend

on:
  push:
    branches: [main]
    paths:
      - 'backend/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20.9.0'

      - name: Install Dependencies
        run: npm install --production
        working-directory: ./backend

      - name: Deploy via SCP
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: ${{ secrets.SSH_PORT }}
          source: "backend/*"
          target: "/path/to/backend"

      - name: Restart Server
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: ${{ secrets.SSH_PORT }}
          script: |
            # 기존 프로세스 안전하게 종료
            pkill -f "node.*server" || true
            # 서버 재시작
            cd /path/to/backend
            nohup node server.js > /dev/null 2>&1 &

      - name: Notify Deployment Result
        if: always()
        run: echo "Backend deployment: ${{ job.status }}"
```

## 7. 배포 알림 전략

```mermaid
sequenceDiagram
    participant GA as GitHub Actions
    participant GM as Gmail
    participant TN as Talknote

    GA->>GA: 배포 완료 (성공/실패)
    GA->>GM: 빌드 결과 이메일 발송
    GM->>TN: 이메일 연동으로 알림 전달
    Note over TN: 팀 전체에<br/>배포 결과 공유
```

- GitHub Actions의 빌드 결과를 **구글 이메일(Gmail)**로 발송
- Gmail과 **Talknote**(사내 메신저)를 연동하여 팀에 배포 결과를 자동 통지

## 8. 주의사항 (Operational Constraints)

| 항목 | 주의 내용 |
|------|-----------|
| Node.js 버전 | **20.9.0으로 고정** 필수. 다른 버전에서는 FreeBSD 호환성 미보장 |
| 라이브러리 검증 | 모든 npm 패키지는 FreeBSD 환경에서 사전 검증 필수 |
| SSH 키 | 컨트롤 패널에서 발급한 키만 사용. CLI 생성 키는 비호환 가능 |
| 백엔드 배포 | 프로세스 재시작이 필요하므로 프론트엔드 배포보다 리스크 높음 |

## 9. Outcome & Insights (성과 및 인사이트)

- **성과:** 수동 배포를 완전 자동화하여 배포 소요 시간 단축 및 휴먼 에러 제거. 프론트엔드와 백엔드의 독립 배포로 변경 영향도를 최소화.
- **인사이트:** 클라우드 네이티브 CI/CD와 달리 레거시 환경에서는 SSH + SCP라는 전통적인 방식이 가장 안정적이다. 배포 파이프라인의 복잡도를 낮추는 것이 오히려 안정성을 높인다.
