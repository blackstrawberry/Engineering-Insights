# Next.js + WordPress Headless CMS 아키텍처

> 🇰🇷 한국어 | [🇯🇵 日本語](../ja/architecture/headless-wordpress.md)

## 1. Context (배경)

콘텐츠 관리(CMS)의 편의성과 프론트엔드 퍼포먼스를 동시에 확보해야 하는 상황. 워드프레스의 콘텐츠 관리 기능과 Next.js의 SSG(Static Site Generation) 성능을 결합하여 **초고속 SEO 최적화 블로그**를 구현하고자 했다.

- **비즈니스 요건:** 비개발직 운영자가 콘텐츠를 관리할 수 있어야 함 (WordPress 관리 화면)
- **기술 요건:** 정적 빌드를 통한 페이지 로딩 속도 최적화 및 SEO 극대화

## 2. Decision (결정)

### 2.1 아키텍처 구성

| 역할 | 기술 | 비고 |
|------|------|------|
| CMS (Backend) | WordPress | 콘텐츠 관리, 미디어 업로드 |
| API Layer | WPGraphQL 플러그인 | GraphQL 엔드포인트 자동 생성 |
| Frontend | Next.js (SSG) | 정적 빌드, SEO 최적화 |

```mermaid
graph LR
    subgraph CMS[WordPress Backend]
        A[관리자 화면] --> B[콘텐츠 작성/편집]
        B --> C[WPGraphQL Plugin]
    end

    subgraph Build[Build Process]
        C -->|GraphQL API| D[Next.js Build]
        D --> E[Static HTML/CSS/JS]
    end

    subgraph Serve[Production]
        E --> F[CDN / Web Server]
        F --> G[Client Browser]
    end
```

### 2.2 GraphQL 선택 근거

```text
REST API vs GraphQL 비교:

REST API:
  - 엔드포인트 별 고정된 응답 구조
  - Over-fetching 발생 (불필요한 데이터까지 수신)
  - 커스텀 필드마다 API 개발 필요

GraphQL (WPGraphQL 플러그인):
  ✅ 필요한 데이터만 선택적 요청 → Over-fetching 제거
  ✅ 플러그인 설치만으로 자동 스키마 생성
  ✅ 커스텀 필드도 자동으로 GraphQL 스키마에 반영
  ✅ 하나의 엔드포인트로 모든 데이터 접근
```

## 3. 운영 코스트 vs 개발 코스트 비교

| 항목 | Headless WordPress | 일반 WordPress |
|------|-------------------|----------------|
| 초기 개발 코스트 | **높음** (WP API + Next.js 이중 개발) | 낮음 (테마 커스터마이징) |
| 콘텐츠 운영 코스트 | **낮음** (WP 관리 화면 그대로 활용) | 낮음 |
| 페이지 속도 | **매우 빠름** (정적 파일 서빙) | 보통 (PHP 동적 렌더링) |
| SEO 최적화 | **우수** (SSG + 메타 태그 완전 제어) | 보통 (플러그인 의존) |
| 구조 변경 유연성 | **낮음** (양쪽 모두 수정 필요) | 높음 (테마 수정만으로 가능) |
| 미리보기 기능 | **불가** (별도 PHP 개발 필요) | 기본 제공 |

### 핵심 판단

> 초기 셋업만 잘 된다면, 평범하게 워드프레스를 운영하듯 초고속 SEO 최적화 블로그를 운영할 수 있다. 단, **구조 변경에 대한 번거로움**과 **이중 개발 코스트**는 Trade-off로 감수해야 한다.

## 4. CMS 개발 원칙

```text
핵심 원칙:
  CMS 측에서 어떤 작업을 하더라도, 반드시 REST API 또는 GraphQL에
  등록하여 빌드 시에 해당 페이지에 대한 정보를 받아올 수 있게 해야 한다.

  → "API에 노출되지 않은 데이터는 프론트엔드에서 접근 불가"
  → 커스텀 포스트 타입, 커스텀 필드 추가 시 GraphQL 스키마 반영 확인 필수
```

## 5. 운영 주의사항 (Operational Constraints)

### 5.1 관리자 화면 보안

```text
WordPress 관리자 화면 보안 전략:

  문제: wp-admin이 외부에 노출되면 Brute Force 공격 대상이 됨
  
  해결:
    1. 리버스 프록시를 통한 접근 제한 (IP 화이트리스트)
    2. wp-admin 경로를 외부에서 접근 불가하도록 설정
    3. Headless 구조 이점: 프론트엔드 도메인과 WP 도메인 분리 가능
       → WordPress 자체가 외부에 직접 노출될 필요가 없음
```

### 5.2 미리보기 기능 제한

```text
⚠️ Headless 환경에서는 WordPress의 미리보기(Preview) 기능을 사용할 수 없다.
  
  원인: 미리보기는 PHP 기반 테마 렌더링에 의존하기 때문
  
  대안:
    1. 미리보기가 필수라면 PHP 기반 프리뷰 페이지를 별도 개발
    2. 실용적 대안: 스테이징 환경에서 빌드 후 확인
```

### 5.3 미디어 업로드 — 일본어 파일명 이슈

```text
Problem:
  일본어(또는 비ASCII) 파일명으로 미디어를 업로드하면,
  WPGraphQL API에서 반환하는 이미지 URL이 이스케이프되지 않은 상태일 수 있다.
  
  예시:
    업로드 파일: 商品写真.jpg
    API 응답 URL: /wp-content/uploads/商品写真.jpg  (이스케이프 미적용)
    → 프론트엔드에서 404 에러 발생 가능

Cause:
  WordPress 미디어 라이브러리 플러그인이 파일명을 처리하나,
  API 레벨에서는 이스케이프 처리가 누락될 수 있음

Solution:
  방안 1: 업로드 규칙 강제 — 일본어 파일명 금지, 영문+숫자만 허용
  방안 2: API 응답 수신 시 프론트엔드에서 URL 이스케이프 처리 적용
  
  → 권장: 방안 1 (운영 규칙으로 원천 차단)
```

## 6. Outcome & Insights (성과 및 인사이트)

- **성과:** WordPress의 콘텐츠 관리 편의성을 유지하면서 Next.js SSG를 통한 고속 페이지 로딩 및 SEO 최적화를 동시에 달성. 운영자는 기존 WordPress 관리 화면을 그대로 활용하면서도 최종 사용자에게는 정적 사이트 수준의 퍼포먼스를 제공.
- **인사이트:** Headless CMS 도입은 "개발 시점의 코스트 증가"와 "운영 시점의 코스트 감소"라는 명확한 Trade-off가 존재한다. GraphQL 플러그인(WPGraphQL)의 도입이 이 Trade-off의 균형점을 크게 개선하는 핵심 인자임을 확인.
