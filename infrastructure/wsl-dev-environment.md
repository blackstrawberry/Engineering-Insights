# Windows WSL 개발 환경 최적화

> 🇰🇷 한국어 | [🇯🇵 日本語](../ja/infrastructure/wsl-dev-environment.md)

## 1. Context (배경)

Windows 로컬 환경에서 Docker를 사용하여 개발할 때, Windows 파일시스템(NTFS)과 Docker 컨테이너 내부의 Linux 파일시스템 간의 I/O 성능 차이로 인해 **최대 약 15배의 성능 저하**가 발생했다. 이를 해결하기 위해 WSL(Windows Subsystem for Linux)을 도입하여 개발 환경을 최적화했다.

## 2. Problem Analysis

### I/O 성능 저하 원인

```mermaid
graph TD
    subgraph Windows_Native[Windows 네이티브 환경]
        A[VS Code] --> B[Windows NTFS<br/>파일시스템]
        B -->|9P Protocol<br/>파일시스템 변환| C[Docker Container<br/>Linux ext4]
    end

    subgraph WSL_Env[WSL 환경]
        D[VS Code<br/>Remote - WSL] --> E[Linux ext4<br/>파일시스템]
        E -->|동일 파일시스템<br/>직접 접근| F[Docker Container<br/>Linux ext4]
    end

    style Windows_Native fill:#fee,stroke:#c00
    style WSL_Env fill:#efe,stroke:#0a0
```

| 환경 | 파일시스템 변환 | 상대 성능 |
|------|----------------|-----------|
| Windows → Docker | NTFS ↔ ext4 (9P Protocol) | **1x** (기준, 매우 느림) |
| WSL → Docker | ext4 → ext4 (네이티브) | **~15x** (드라마틱한 개선) |

Docker 컨테이너 내부 환경은 Linux이므로, 같은 Linux 파일시스템(ext4)에서 작업하면 I/O 변환 오버헤드가 사라져 **드라마틱한 성능 개선**을 달성할 수 있다.

## 3. Solution: WSL 도입

### 설치 가이드

```text
Step 1: Microsoft Store 접속
Step 2: "Ubuntu" 검색
Step 3: 원하는 버전의 Ubuntu 설치 (LTS 권장)
Step 4: Ubuntu 기동 후 터미널에서 환경 설정 진행
```

### 개발 환경 구성

```text
WSL + Docker Desktop 연동:
  1. Docker Desktop 설정에서 "Use the WSL 2 based engine" 활성화
  2. Settings → Resources → WSL Integration에서 Ubuntu 활성화
  3. 이후 WSL 터미널에서 docker 명령어 직접 사용 가능
```

## 4. 주의사항 (Troubleshooting)

### 4.1 환경 격리

```text
⚠️ Windows 환경과 WSL 환경은 격리되어 있다.

  문제 상황:
    Windows에서 mise(버전 매니저) 등을 설치해도,
    WSL 환경에서는 별도 설치가 필요하다.
  
  원칙:
    - 패키지 매니저, 버전 매니저(nvm, mise 등)는 각 환경별 개별 설정
    - 환경 변수도 각각 설정해야 함
    - 가능하면 개발 작업은 WSL 내부에서 일원화하는 것을 권장
```

### 4.2 Zone.Identifier 파일 문제

```text
Problem:
  Windows에서 WSL로 파일을 복사/이동하면, 
  원본 파일과 동일한 이름에 ":Zone.Identifier" 접미사가 붙은
  메타 정보 파일이 자동으로 생성된다.
  
  예시:
    원본: script.sh
    생성됨: script.sh:Zone.Identifier
  
  이 파일은 Windows에서는 보이지 않지만,
  WSL(Linux) 환경에서는 보이며, git 추적 대상이 될 수 있다.

Cause:
  Windows의 보안 기능(Alternate Data Streams)으로,
  외부에서 수신한 파일에 자동으로 메타 정보를 첨부하는 동작.

Solution:
  .gitignore에 사전 등록하여 커밋되지 않도록 방지

  # .gitignore
  *:Zone.Identifier
```

## 5. Outcome & Insights (성과 및 인사이트)

- **성과:** Docker 기반 개발 환경의 I/O 성능을 약 15배 개선. `npm install`, Webpack 빌드, Hot Module Reload 등 파일시스템 의존 작업의 체감 속도가 드라마틱하게 향상.
- **인사이트:** WSL은 단순한 "Linux 에뮬레이터"가 아니라 Windows 개발 환경의 근본적인 성능 병목을 해결하는 인프라 레벨의 도구이다. Docker와 함께 사용할 경우 반드시 WSL 내부에서 프로젝트를 관리해야 하며, Windows 파일시스템에 프로젝트를 두고 Docker로 마운트하는 것은 지양해야 한다.
