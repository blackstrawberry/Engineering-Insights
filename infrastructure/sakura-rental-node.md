# 사쿠라 렌탈 서버(FreeBSD) Node.js 운영 전략

> 🇰🇷 한국어 | [🇯🇵 日本語](../ja/infrastructure/sakura-rental-node.md)

## 1. Context (배경)

루트 권한이 없는 공유 호스팅 환경(FreeBSD)에서 Node.js 백엔드를 안정적으로 운영해야 하는 상황.

- **비즈니스 배경:** 비용 절감 및 기존 레거시 인프라 활용을 위해 사쿠라 렌탈 서버를 채택. AWS 등 클라우드 대비 고정 비용이 낮고, 이미 PHP 기반 서비스가 동작 중인 환경에서 Node.js 백엔드를 추가 구동해야 하는 요건이 있었음.
- **기술적 제약:**
  - 루트(root) 권한 없음 — 시스템 레벨 패키지 설치 불가
  - OS가 FreeBSD — Linux 전용 바이너리 및 일부 npm 패키지 비호환
  - PM2 등 표준 프로세스 매니저 사용 불가
  - 호스팅 사 측에서 과부하 판단 시 프로세스를 강제 종료(Kill)할 수 있음

## 2. Architecture

```mermaid
graph LR
    A[Client Browser] -->|HTTPS| B(Nginx Reverse Proxy)
    B -->|localhost:3000| C{Node.js Process}
    C -->|REST API :4000| D[Express Backend]
    D -->|mysql2| E[(MySQL)]
    C -->|Static Files| F[Next.js SSG Output]
```

## 3. 운영상 주의사항 (Operational Constraints)

### 3.1 서버 부하 관리 정책

사쿠라 렌탈 서버는 공유 호스팅이므로, 다른 이용자에게 영향을 줄 정도의 리소스 사용이 감지되면 호스팅 사 측에서 **프로세스를 강제로 종료**한다. 따라서 아래 원칙을 준수해야 한다.

| 항목 | 원칙 | 이유 |
|------|------|------|
| CPU 사용률 | 지속적 고부하 작업 금지 | 공유 호스팅 정책 위반 가능 |
| 메모리 | Node.js 힙 사이즈를 보수적으로 설정 | OOM으로 인한 프로세스 Kill 방지 |
| 디스크 I/O | 로그 파일 로테이션 적용 | 과도한 디스크 사용 방지 |

### 3.2 `npm ci` 지양

```bash
# ❌ 지양: CI 환경용 명령어, clean install로 node_modules를 완전 삭제 후 재설치
npm ci

# ✅ 권장: 기존 node_modules를 활용하여 변경분만 설치
npm install --production
```

`npm ci`는 `node_modules`를 전부 삭제 후 재설치하기 때문에, 공유 호스팅 환경에서 디스크 I/O 및 CPU 부하가 급격히 증가한다. `npm install --production`으로 변경분만 설치하여 서버 부하를 최소화한다.

### 3.3 Node.js 버전 고정

```bash
# 반드시 검증된 버전을 고정하여 사용
node -v  # v20.9.0
```

- FreeBSD 환경에서 모든 Node.js 버전이 정상 동작하는 것은 아니다.
- **v20.9.0**으로 고정하여 운영한다.
- 모든 npm 패키지는 FreeBSD에서 사전 검증이 필수 — 네이티브 바이너리를 포함하는 패키지는 호환되지 않을 수 있다.
- 따라서 프로덕션 환경으로서의 한계가 있으며, 해당 환경에 특화된 라이브러리 선정 기준을 별도로 수립해야 한다.

## 4. Health Check 자동화 전략

### 4.1 Problem

호스팅 사에서 서버 부하를 스스로 판단하여 Node.js 프로세스를 강제 종료하는 현상이 주기적으로 발생한다. PM2와 같은 프로세스 매니저를 사용할 수 없는 환경에서 **자체적인 프로세스 감시 및 자동 복구 체계**가 필요하다.

### 4.2 Solution

Cron과 Bash 스크립트를 조합하여 **5분 간격의 헬스체크 및 자동 재시작 시스템**을 구축한다.

```bash
#!/bin/bash
# health_check.sh — Node.js 프로세스 헬스체크 및 자동 재기동 스크립트
# Cron 등록: */5 * * * * /path/to/health_check.sh

LOG_DIR="/path/to/logs"
HEALTH_LOG="${LOG_DIR}/health_check.log"
RESTART_LOG="${LOG_DIR}/restart.log"
APP_DIR="/path/to/app"
PORT=3000

TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')

# 헬스체크 실행: 지정 포트 응답 확인
if nc -z localhost $PORT 2>/dev/null; then
    echo "[${TIMESTAMP}] OK — Server is running on port ${PORT}" >> "$HEALTH_LOG"
else
    echo "[${TIMESTAMP}] DOWN — Server not responding on port ${PORT}" >> "$HEALTH_LOG"
    echo "[${TIMESTAMP}] RESTART — Attempting to restart server..." >> "$RESTART_LOG"

    # 기존 프로세스 정리
    pkill -f "node.*server" 2>/dev/null

    # 서버 재시작
    cd "$APP_DIR"
    nohup node server.js >> "${LOG_DIR}/app.log" 2>&1 &

    echo "[${TIMESTAMP}] RESTART — Server restart initiated (PID: $!)" >> "$RESTART_LOG"
fi
```

### 4.3 Cron 등록

```bash
# crontab -e
# 5분 간격 헬스체크 실행
*/5 * * * * /path/to/health_check.sh
```

### 4.4 로깅 전략

| 로그 파일 | 기록 내용 | 목적 |
|-----------|-----------|------|
| `health_check.log` | 매 Cron 실행 시 서버 상태 (OK/DOWN) | 가동률 모니터링 |
| `restart.log` | 서버 재시작 발생 시각 및 PID | 장애 빈도 분석 |
| `app.log` | Node.js 애플리케이션 표준 출력/에러 | 애플리케이션 디버깅 |

## 5. Outcome & Insights (성과 및 인사이트)

- **성과:** Cron 기반 헬스체크 도입 후 서버 다운타임을 대폭 감소시킴. 프로세스 강제 종료 발생 시 5분 이내에 자동 복구되는 체계를 확립.
- **인사이트:** 클라우드(AWS, GCP) 환경이 아닌 레거시 공유 호스팅에서도, 쉘 스크립트와 Cron이라는 기본 도구만으로 충분한 수준의 프로세스 관리가 가능하다. 제약이 많은 환경일수록 기본에 충실한 운영 전략이 중요함을 체감.
