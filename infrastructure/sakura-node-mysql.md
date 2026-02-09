# FreeBSD 환경 Node.js-MySQL 통신 전략

> 🇰🇷 한국어 | [🇯🇵 日本語](../ja/infrastructure/sakura-node-mysql.md)

## 1. Context (배경)

사쿠라 렌탈 서버(FreeBSD)에서는 기본적으로 PHP를 통한 MySQL 접속이 표준이다. 그러나 Node.js 기반 백엔드에서 MySQL과 통신해야 하는 요건이 있었으며, 외부 포트가 닫혀 있어 직접적인 DB 접속이 불가한 제약이 존재했다.

- **제약 사항:**
  - 외부 포트를 통한 MySQL 직접 접속 불가
  - PHP 이외의 런타임에서 DB 접속에 대한 공식적인 지원이 없음
  - 프론트엔드에서 DB 접속 로직이 노출되어서는 안 됨

## 2. Decision (결정)

### 2.1 라이브러리 선정: mysql2

```text
선정 기준:
  ✅ FreeBSD에서의 네이티브 호환성
  ✅ Prepared Statement 지원 (SQL Injection 방지)
  ✅ Promise 기반 API 지원
  ✅ Connection Pooling 지원
```

### 2.2 내부 REST API 레이어를 통한 간접 통신

프론트엔드에서 DB로의 직접 통신을 차단하고, 내부 REST API 레이어를 경유하는 구조를 채택했다.

```mermaid
sequenceDiagram
    participant Client as Client (Browser)
    participant Frontend as Next.js Frontend<br/>(:3000)
    participant Backend as Express Backend<br/>(:4000)
    participant DB as MySQL

    Client->>Frontend: HTTP Request
    Frontend->>Backend: Internal REST API Call<br/>(localhost:4000)
    Backend->>Backend: Parameter Escape<br/>(SQL Injection 방지)
    Backend->>DB: mysql2 Query<br/>(Prepared Statement)
    DB-->>Backend: Query Result
    Backend-->>Frontend: JSON Response
    Frontend-->>Client: Rendered HTML
```

### 2.3 포트 분리 전략

| 서비스 | 포트 | 역할 | 외부 접근 |
|--------|------|------|-----------|
| Next.js Frontend | `:3000` | 정적 페이지 서빙 및 API Proxy | 허용 (Nginx 경유) |
| Express Backend | `:4000` | DB 통신 전용 REST API | **차단** (localhost only) |
| MySQL | 기본 포트 | 데이터 저장소 | **차단** |

Express 백엔드를 `:4000` 포트에서 운영하여, 프론트엔드에서는 요청만 보내고 **백엔드 처리 로직은 완전히 은닉**한다.

## 3. 보안 전략 (Security)

### 3.1 SQL Injection 방지

파라미터를 수신하면 그대로 쿼리에 삽입하지 않고, **반드시 이스케이프 처리 후 삽입**한다.

```text
# Pseudo-code: 파라미터 이스케이프 적용 예시

❌ 위험한 패턴 (Raw Parameter Injection)
  query = "SELECT * FROM products WHERE id = " + userInput
  → SQL Injection 가능

✅ 안전한 패턴 (Prepared Statement)
  query = "SELECT * FROM products WHERE id = ?"
  params = [escapedUserInput]
  → mysql2의 Prepared Statement 기능으로 자동 이스케이프
```

### 3.2 접근 제어

```text
보안 레이어 구성:
  1. Nginx: 외부 → :3000만 허용, :4000은 차단
  2. Express: localhost 이외의 Origin 거부
  3. mysql2: Connection Pool 크기 제한으로 과도한 접속 방지
```

## 4. Consequences (결과)

### 장점
- 프론트엔드에서 DB 접속 로직 완전 은닉 — 보안 강화
- REST API 레이어를 통한 데이터 접근 표준화
- Prepared Statement 적용으로 SQL Injection 원천 차단

### 단점 / Trade-off
- 내부 HTTP 통신으로 인한 미세한 레이턴시 추가
- API 엔드포인트 개발·유지보수에 추가 공수 발생
- 단일 서버 내 두 개의 Node.js 프로세스 운영 필요

## 5. Outcome & Insights (성과 및 인사이트)

- **성과:** PHP 종속 환경에서 Node.js 기반 DB 통신 체계를 성공적으로 구축. 보안 사고 없이 안정적으로 운영 중.
- **인사이트:** 직접 DB 접속이 차단된 환경에서 REST API 레이어를 중간에 두는 것은 제약이 아닌 오히려 보안 아키텍처의 강제적인 개선으로 작용했다. 포트 분리를 통해 프론트엔드와 백엔드의 관심사 분리(Separation of Concerns)가 자연스럽게 달성되었다.
