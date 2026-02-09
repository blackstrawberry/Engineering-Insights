# AWS S3 Private Bucket — Presigned URL 戦略

> [🇰🇷 한국어](../../infrastructure/aws-s3-presigned-url.md) | 🇯🇵 日本語

## 1. Context（背景）

AWS S3 バケットを **Private 設定**で運用しながら、保存された画像等のリソースをエンドユーザーに提供する必要がある状況。バケットを Public に変更するとセキュリティリスクが発生するため、認証済みのアクセスのみを許可する方式が必要だった。

- **セキュリティ要件:** S3 バケットの直接外部露出の禁止
- **サービス要件:** 画像、ドキュメント等のリソースをユーザーに正常に提供すること

## 2. Decision（決定）

**Presigned URL（事前署名付き URL）** 方式を採用し、サーバー側で時間制限付きの一回限りのアクセス URL を発行し、クライアントは当該 URL を通じてのみリソースにアクセスする構成とする。

```mermaid
sequenceDiagram
    participant Client as Client (Browser)
    participant Server as Backend Server
    participant S3 as AWS S3<br/>(Private Bucket)

    Client->>Server: 画像リクエスト
    Server->>S3: Presigned URL 生成リクエスト<br/>（有効期限含む）
    S3-->>Server: Presigned URL 返却
    Server-->>Client: Presigned URL 転送
    Client->>S3: Presigned URL で直接アクセス
    S3-->>Client: 画像データ返却
    
    Note over Client,S3: URL 有効期限後は<br/>同一 URL でアクセス不可
```

## 3. Consequences（結果）

### メリット

| 項目 | 説明 |
|------|------|
| バケットセキュリティ維持 | S3 バケットは Private 状態を維持、直接アクセス不可 |
| アクセス制御 | URL 有効期限設定による時間ベースのアクセス制御 |
| サーバー負荷分散 | 実際のファイル転送は S3 が直接処理 → サーバーは URL 生成のみ |

### デメリット / Trade-off

| 項目 | 説明 |
|------|------|
| URL 生成コスト | リクエスト毎に Presigned URL を生成する演算コスト |
| 有効期限管理 | URL 期限切れによるアクセス失敗の処理ロジックが必要 |
| キャッシュ制限 | URL が毎回変更されるため CDN キャッシュ戦略の別途検討が必要 |

## 4. Outcome & Insights（成果とインサイト）

- **成果:** S3 バケットを Public に変更することなく、安全にリソースを提供する構成を確立。
- **インサイト:** Presigned URL は AWS Well-Architected のセキュリティ原則（最小権限の原則）に合致するパターンであり、Private バケット運用の事実上の標準的アプローチである。URL の有効期限設定はサービス特性（画像ビューアー、ダウンロード等）に応じて適切に調整する必要がある。
