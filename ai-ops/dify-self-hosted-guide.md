# Xserver VPS Dify 구축 및 운영 매뉴얼

> 🇰🇷 한국어 | [🇯🇵 日本語](../ja/ai-ops/dify-self-hosted-guide.md)

## 1. Context (배경)

Xserver VPS 환경에서 LLM Ops 플랫폼인 **Dify**를 자체 호스팅(Self-Hosted)하여 운영하는 구축·운영 매뉴얼. Docker Compose 기반으로 배포되며, 초기 설정 및 운영 과정에서 발생한 트러블슈팅을 기록한다.

## 2. 트러블슈팅 1: 업로드 용량 제한

### Problem

Dify 설치 후 Knowledge Base(지식 베이스)에 파일을 업로드할 때, **기본 업로드 용량이 15MB로 제한**되어 있어 대용량 문서 업로드가 불가한 현상.

### Cause

Dify의 `.env` 파일에 설정된 `UPLOAD_FILE_SIZE_LIMIT` 기본값이 15(MB)로 설정되어 있음.

### Solution

`.env` 파일을 수정하여 업로드 용량을 확장한 후, Docker Compose를 재기동한다.

```bash
# 1. .env 파일 편집
vi /root/dify/docker/.env
```

```ini
# ------------------------------
# Knowledge Configuration
# ------------------------------

# Upload file size limit, default 15M.
UPLOAD_FILE_SIZE_LIMIT=1024
```

```bash
# 2. Docker Compose 재기동
cd /root/dify/docker
docker compose down
docker compose up -d
```

---

## 3. 트러블슈팅 2: 관리자 계정 생성 불가

### Problem

`.env` 파일에서 `ENABLE_SIGNUP=true`를 설정했음에도 불구하고, 로그인 화면에 **"Sign up(등록)" 버튼이 표시되지 않는** 현상. 시스템 설정 오류로 인해 정규 수순으로 초기 관리자 계정을 생성할 수 없는 상황.

### Cause

`docker-compose.yaml`의 `api`, `worker` 서비스 환경 변수에 설정이 반영되지 않은 경우가 있음. `.env` 파일의 설정만으로는 불충분하며, `docker-compose.yaml`의 `environments` 섹션에 직접 기재해야 할 수 있다.

### Solution

3단계 프로세스로 관리자 계정을 강제 생성한다.

---

### Step 1: 환경 변수 확인

```bash
# .env 파일 확인
cat /root/dify/docker/.env | grep -E "ENABLE_SIGNUP|LIMIT_ONE_TENANT"
```

```ini
# 아래 두 항목이 설정되어 있는지 확인
ENABLE_SIGNUP=true
LIMIT_ONE_TENANT_PER_USER=false
```

```text
⚠️ 주의: .env뿐만 아니라 docker-compose.yaml의 
   api/worker 서비스의 environments 섹션에도 직접 기재가 필요할 수 있음

확인 후 컨테이너 재기동:
  docker compose down
  docker compose up -d
```

---

### Step 2: DB에 관리자 계정 직접 주입 (PostgreSQL)

UI를 경유하지 않고 데이터베이스에 Account, Tenant(워크스페이스), 관리자 Role을 직접 등록한다.

```bash
# DB 컨테이너 접속
docker exec -it docker-db-1 psql -U postgres -d dify
```

```sql
DO $$
DECLARE
    new_account_id UUID := gen_random_uuid();
    new_tenant_id UUID := gen_random_uuid();
    -- ▼ 사용할 이메일 주소를 입력 ▼
    my_email VARCHAR := 'YOUR_EMAIL@example.com';
    my_name VARCHAR := 'Admin User';
BEGIN
    -- 1. 계정 생성 (password_salt 포함 — 에러 방지)
    INSERT INTO accounts (id, name, email, password, password_salt, status, created_at, updated_at, initialized_at)
    VALUES (new_account_id, my_name, my_email, 'temp_pass', 'MTIzNDU2Nzg=', 'active', now(), now(), now());

    -- 2. 워크스페이스 생성
    INSERT INTO tenants (id, name, status, created_at, updated_at)
    VALUES (new_tenant_id, my_name || '''s Workspace', 'normal', now(), now());

    -- 3. 계정과 워크스페이스 연결 (관리자 권한 부여)
    INSERT INTO tenant_account_joins (tenant_id, account_id, role, created_at, updated_at)
    VALUES (new_tenant_id, new_account_id, 'admin', now(), now());

    RAISE NOTICE '생성 완료! Email: %', my_email;
END $$;
```

```bash
# DB 접속 종료
\q
```

---

### Step 3: 비밀번호 재설정 (Flask CLI)

DB에 주입된 임시 비밀번호는 암호화되지 않은 상태이므로 사용할 수 없다. Dify의 정규 CLI 명령으로 비밀번호를 재설정한다.

```bash
# 비밀번호 변경 명령 실행
docker exec -it docker-api-1 flask reset-password
```

```text
대화형 프롬프트에 따라 입력:
  Email: (Step 2에서 설정한 이메일 주소)
  New password: (새 비밀번호 입력)
  Password confirm: (비밀번호 재입력)

성공 시 출력:
  "Password reset successfully."
```

```text
⚠️ 주의: flask reset-password 명령 뒤에 
   이메일 주소 등을 인자로 입력하지 않는다.
   명령 실행 후 대화형 프롬프트에서 입력해야 한다.
```

---

### Step 4: 최종 로그인 및 설정 확인

```text
1. 브라우저에서 접속: http://YOUR_SERVER_ADDRESS/signin
2. Step 2에서 생성한 이메일 + Step 3에서 설정한 비밀번호로 로그인
3. [우측 상단 프로필 아이콘] → [Admin Panel] 접속
4. 필요 시 시스템 설정(회원가입 허용 등)을 UI에서 변경
```

## 4. 트러블슈팅 프로세스 다이어그램

```mermaid
flowchart TD
    A[Dify 로그인 화면 접속] --> B{Sign up 버튼 존재?}
    B -->|Yes| C[정상 회원가입 진행]
    B -->|No| D[.env 설정 확인]
    D --> E{ENABLE_SIGNUP=true?}
    E -->|No| F[.env 수정 후 재기동]
    F --> B
    E -->|Yes| G[docker-compose.yaml<br/>environments 직접 기재]
    G --> H[docker compose 재기동]
    H --> I{Sign up 버튼 존재?}
    I -->|Yes| C
    I -->|No| J[DB 직접 주입<br/>Step 2-3 실행]
    J --> K[Flask CLI로<br/>비밀번호 재설정]
    K --> L[로그인 성공]
```

## 5. Outcome & Insights (성과 및 인사이트)

- **성과:** Dify 자체 호스팅 환경에서 발생 가능한 주요 이슈(업로드 용량, 계정 생성 불가)에 대한 해결 매뉴얼을 구축. 팀원 누구라도 동일한 문제 발생 시 이 가이드를 참고하여 독립적으로 해결 가능.
- **인사이트:** Docker 기반 SaaS를 자체 호스팅할 경우, 공식 문서에서 다루지 않는 엣지 케이스(환경 변수 미반영, UI 버그 등)가 빈번히 발생한다. "DB 직접 조작 + CLI 도구"라는 우회 경로를 숙지하는 것이 운영 안정성 확보의 핵심이다.
