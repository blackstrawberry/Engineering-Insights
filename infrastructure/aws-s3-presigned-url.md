# AWS S3 Private Bucket — Presigned URL 전략

> 🇰🇷 한국어 | [🇯🇵 日本語](../ja/infrastructure/aws-s3-presigned-url.md)

## 1. Context (배경)

AWS S3 버킷을 **Private 설정**으로 운영하면서도, 저장된 이미지 등의 리소스를 최종 사용자에게 서비스해야 하는 상황. 버킷을 Public으로 전환하면 보안 리스크가 발생하므로, 인증된 접근만 허용하는 방식이 필요했다.

- **보안 요건:** S3 버킷의 직접 외부 노출 금지
- **서비스 요건:** 이미지, 문서 등의 리소스를 사용자에게 정상적으로 제공해야 함

## 2. Decision (결정)

**Presigned URL(사전 서명된 URL)** 방식을 채택하여, 서버 측에서 시간 제한이 있는 일회성 접근 URL을 발급하고, 클라이언트는 해당 URL을 통해서만 리소스에 접근하도록 한다.

```mermaid
sequenceDiagram
    participant Client as Client (Browser)
    participant Server as Backend Server
    participant S3 as AWS S3<br/>(Private Bucket)

    Client->>Server: 이미지 요청
    Server->>S3: Presigned URL 생성 요청<br/>(만료 시간 포함)
    S3-->>Server: Presigned URL 반환
    Server-->>Client: Presigned URL 전달
    Client->>S3: Presigned URL로 직접 접근
    S3-->>Client: 이미지 데이터 반환
    
    Note over Client,S3: URL 만료 후에는<br/>동일 URL로 접근 불가
```

## 3. Consequences (결과)

### 장점

| 항목 | 설명 |
|------|------|
| 버킷 보안 유지 | S3 버킷은 Private 상태 유지, 직접 접근 불가 |
| 접근 제어 | URL 만료 시간 설정으로 시간 기반 접근 제어 |
| 서버 부하 분산 | 실제 파일 전송은 S3가 직접 처리 → 서버는 URL 생성만 |

### 단점 / Trade-off

| 항목 | 설명 |
|------|------|
| URL 생성 비용 | 매 요청마다 Presigned URL을 생성해야 하는 연산 비용 |
| 만료 관리 | URL 만료로 인한 접근 실패 처리 로직 필요 |
| 캐싱 제한 | URL이 매번 변경되므로 CDN 캐싱 전략 별도 검토 필요 |

## 4. Outcome & Insights (성과 및 인사이트)

- **성과:** S3 버킷을 Public으로 전환하지 않고도 안전하게 리소스를 서비스하는 구조를 확립.
- **인사이트:** Presigned URL은 AWS Well-Architected의 보안 원칙(최소 권한 원칙)에 부합하는 패턴으로, Private 버킷 운영의 사실상 표준 접근법이다. URL 만료 시간 설정은 서비스 특성(이미지 뷰어, 다운로드 등)에 따라 적절히 조정해야 한다.
