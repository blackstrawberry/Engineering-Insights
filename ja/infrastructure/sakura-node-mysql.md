# FreeBSD 環境における Node.js-MySQL 通信戦略

> [🇰🇷 한국어](../../infrastructure/sakura-node-mysql.md) | 🇯🇵 日本語

## 1. Context（背景）

さくらレンタルサーバー（FreeBSD）では、PHP を通じた MySQL 接続が標準である。しかし、Node.js ベースのバックエンドで MySQL と通信する要件があり、外部ポートが閉じられているため直接的な DB 接続が不可という制約が存在した。

- **制約事項:**
  - 外部ポートを通じた MySQL 直接接続不可
  - PHP 以外のランタイムからの DB 接続について公式サポートなし
  - フロントエンドから DB 接続ロジックが露出してはならない

## 2. Decision（決定）

### 2.1 ライブラリ選定: mysql2

```text
選定基準:
  ✅ FreeBSD でのネイティブ互換性
  ✅ Prepared Statement 対応（SQL Injection 防止）
  ✅ Promise ベース API 対応
  ✅ Connection Pooling 対応
```

### 2.2 内部 REST API レイヤーを介した間接通信

フロントエンドから DB への直接通信を遮断し、内部 REST API レイヤーを経由する構成を採用した。

```mermaid
sequenceDiagram
    participant Client as Client (Browser)
    participant Frontend as Next.js Frontend<br/>(:3000)
    participant Backend as Express Backend<br/>(:4000)
    participant DB as MySQL

    Client->>Frontend: HTTP Request
    Frontend->>Backend: Internal REST API Call<br/>(localhost:4000)
    Backend->>Backend: Parameter Escape<br/>(SQL Injection 防止)
    Backend->>DB: mysql2 Query<br/>(Prepared Statement)
    DB-->>Backend: Query Result
    Backend-->>Frontend: JSON Response
    Frontend-->>Client: Rendered HTML
```

### 2.3 ポート分離戦略

| サービス | ポート | 役割 | 外部アクセス |
|---------|--------|------|-------------|
| Next.js Frontend | `:3000` | 静的ページ配信および API Proxy | 許可（Nginx 経由） |
| Express Backend | `:4000` | DB 通信専用 REST API | **遮断**（localhost のみ） |
| MySQL | デフォルトポート | データストア | **遮断** |

Express バックエンドを `:4000` ポートで運用し、フロントエンドからはリクエストのみを送信し、**バックエンド処理ロジックは完全に隠蔽**する。

## 3. セキュリティ戦略（Security）

### 3.1 SQL Injection 防止

パラメータを受信した場合、そのままクエリに挿入せず、**必ずエスケープ処理後に挿入**する。

```text
# Pseudo-code: パラメータエスケープ適用例

❌ 危険なパターン（Raw Parameter Injection）
  query = "SELECT * FROM products WHERE id = " + userInput
  → SQL Injection の可能性あり

✅ 安全なパターン（Prepared Statement）
  query = "SELECT * FROM products WHERE id = ?"
  params = [escapedUserInput]
  → mysql2 の Prepared Statement 機能で自動エスケープ
```

### 3.2 アクセス制御

```text
セキュリティレイヤー構成:
  1. Nginx: 外部 → :3000 のみ許可、:4000 は遮断
  2. Express: localhost 以外の Origin を拒否
  3. mysql2: Connection Pool サイズ制限で過度な接続防止
```

## 4. Consequences（結果）

### メリット
- フロントエンドから DB 接続ロジックの完全隠蔽 — セキュリティ強化
- REST API レイヤーを介したデータアクセスの標準化
- Prepared Statement 適用による SQL Injection の原則的遮断

### デメリット / Trade-off
- 内部 HTTP 通信による微細なレイテンシ追加
- API エンドポイントの開発・保守に追加工数が発生
- 単一サーバー内で2つの Node.js プロセスの運用が必要

## 5. Outcome & Insights（成果とインサイト）

- **成果:** PHP 依存環境において Node.js ベースの DB 通信体制を成功裏に構築。セキュリティインシデントなく安定的に運用中。
- **インサイト:** 直接 DB 接続が遮断された環境で REST API レイヤーを中間に配置することは、制約ではなくむしろセキュリティアーキテクチャの強制的な改善として作用した。ポート分離により、フロントエンドとバックエンドの関心の分離（Separation of Concerns）が自然に達成された。
