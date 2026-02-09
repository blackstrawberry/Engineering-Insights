# Chrome Extension 데이터 어그리게이션 전략

> 🇰🇷 한국어 | [🇯🇵 日本語](../ja/architecture/chrome-extension-automation.md)

## 1. Context (배경)

여러 쇼핑몰에 분산된 상품 데이터를 중앙에서 일원화하여 관리해야 하는 비즈니스 요건이 있었다. 각 쇼핑몰의 상품 정보(상품명, 가격, 옵션, 이미지 등)를 수집하여 WordPress 기반 관리 시스템에 통합해야 했다.

- **비즈니스 니즈:** 멀티 쇼핑몰 상품 데이터의 중앙 집중 관리
- **기술적 과제:** 각 쇼핑몰의 봇 탐지(Bot Detection)를 고려한 안정적 데이터 수집

## 2. Decision (결정)

### 2.1 Chrome Extension 기반 수집을 선택한 이유

```text
일반 서버사이드 크롤러 vs Chrome Extension 비교:

서버사이드 크롤러:
  ❌ 봇 탐지(Bot Detection)에 의한 차단 리스크
  ❌ User-Agent, IP 위장 필요 → 윤리적 문제
  ❌ 동적 렌더링(JavaScript) 처리 복잡

Chrome Extension:
  ✅ 실제 브라우저 환경에서 동작 → 정상적인 사용자 세션 활용
  ✅ JavaScript 동적 렌더링 자연스럽게 처리
  ✅ 별도의 User-Agent 위장 불필요
```

### 2.2 WordPress API 연동 파이프라인

수집된 데이터를 WordPress REST API를 통해 서버에 업로드하고, WordPress 관리 화면에서 데이터를 확인·관리하는 구조를 채택했다.

```mermaid
sequenceDiagram
    participant User as 운영자 (브라우저)
    participant Ext as Chrome Extension
    participant Site as 대상 쇼핑몰
    participant WP_API as WordPress REST API
    participant WP_DB as WordPress DB
    participant WP_Admin as WP 관리 화면

    User->>Ext: 수집 시작
    Ext->>Site: 페이지 HTML 구조 파악
    Site-->>Ext: 상품 데이터 (DOM)
    
    Note over Ext: Rate Limiting 적용<br/>(과도한 요청 방지)
    
    Ext->>WP_API: 상품 데이터 업로드<br/>(상품 사진, 상품 정보)
    WP_API->>WP_DB: 데이터 저장
    
    User->>WP_Admin: 수집된 데이터 확인·관리
```

## 3. 윤리적 데이터 수집 원칙 (Ethical Data Collection)

### 3.1 Rate Limiting

```text
데이터 수집 빈도 제한 원칙:

  ❌ 금지: 1초 이내에 수십 회 이상의 연속 요청
  ✅ 권장: 요청 간 적절한 인터벌(Interval) 설정
  
  → 대상 서비스의 정상적인 운영에 영향을 주지 않는 범위에서 수집
  → 과도한 요청 시 접속 차단(IP Ban) 가능성 있음
```

### 3.2 수집 범위 제한

- 공개적으로 접근 가능한 상품 정보만 수집
- 인증이 필요한 비공개 데이터는 수집 대상에서 제외
- 사용자 경험을 해치지 않는 선에서의 데이터 수집 (Rate Limiting 준수)

## 4. 기술적 주의사항 (Technical Constraints)

### 4.1 동적 렌더링 대응

```text
Problem: 
  상품 옵션(사이즈, 색상 등)이 정적 HTML에 포함되지 않고,
  사용자의 클릭 인터랙션 이후 JavaScript로 동적 렌더링되는 경우가 있다.

Solution:
  각 쇼핑몰별로 클릭 시나리오(Interaction Scenario)를 등록한다.
  
  예시:
    쇼핑몰 A: "사이즈 선택" 드롭다운 클릭 → 옵션 목록 렌더링 대기 → 수집
    쇼핑몰 B: "상품 상세" 탭 클릭 → 상세 정보 렌더링 대기 → 수집
  
  → 쇼핑몰마다 HTML 구조와 인터랙션 패턴이 다르므로,
    개별 시나리오 정의가 필수
```

### 4.2 쇼핑몰별 시나리오 관리

```text
시나리오 관리 구조 (Pseudo):

scenarios/
  ├── shop-a.json    # 쇼핑몰 A의 DOM 셀렉터 및 클릭 시나리오
  ├── shop-b.json    # 쇼핑몰 B의 DOM 셀렉터 및 클릭 시나리오
  └── shop-c.json    # 쇼핑몰 C의 DOM 셀렉터 및 클릭 시나리오

각 시나리오에 포함되는 정보:
  - 상품명 셀렉터
  - 가격 셀렉터
  - 이미지 셀렉터
  - 옵션 로딩을 위한 클릭 시나리오
  - 페이지네이션 처리 방법
```

### 4.3 WordPress API 인증

```text
⚠️ WordPress REST API 연동 시 인증 전략:

  - 별도의 API 키를 발급받아 사용
  - Application Passwords 또는 JWT 토큰 기반 인증
  - API 키는 Chrome Extension의 설정 화면에서 관리
  
  → 절대 소스 코드에 하드코딩하지 않는다
```

## 5. Consequences (결과)

### 장점
- 봇 탐지 우회가 아닌, 정상적인 브라우저 환경 활용으로 안정적 수집
- 동적 렌더링 콘텐츠도 실제 브라우저에서 자연스럽게 처리
- WordPress 관리 화면을 통한 수집 데이터의 직관적 관리

### 단점 / Trade-off
- 쇼핑몰별 시나리오 정의에 추가 개발 공수 필요
- 대상 사이트의 HTML 구조 변경 시 시나리오 업데이트 필요
- 대량 수집에는 한계 (Rate Limiting으로 인한 속도 제한)

## 6. Outcome & Insights (성과 및 인사이트)

- **성과:** 멀티 쇼핑몰의 상품 데이터를 WordPress 기반으로 중앙 집중 관리하는 체계를 구축. 수동 데이터 입력 대비 운영 효율을 대폭 개선.
- **인사이트:** Chrome Extension을 데이터 수집 도구로 활용하는 접근은, 봇 탐지 회피라는 기술적 편의보다도 **"실제 사용자 환경에서 동작한다"는 아키텍처적 장점**이 더 크다. 동적 렌더링 처리, 인증 세션 활용 등 서버사이드 크롤러로는 구현이 복잡한 부분이 자연스럽게 해결된다.
