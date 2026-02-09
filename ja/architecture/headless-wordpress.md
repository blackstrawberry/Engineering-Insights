# Next.js + WordPress Headless CMS アーキテクチャ

> [🇰🇷 한국어](../../architecture/headless-wordpress.md) | 🇯🇵 日本語

## 1. Context（背景）

コンテンツ管理（CMS）の利便性とフロントエンドのパフォーマンスを両立させる必要がある状況。WordPress のコンテンツ管理機能と Next.js の SSG（Static Site Generation）性能を組み合わせ、**超高速 SEO 最適化ブログ**を実現することを目指した。

- **ビジネス要件:** 非エンジニア職の運営者がコンテンツを管理できること（WordPress 管理画面）
- **技術要件:** 静的ビルドによるページロード速度の最適化および SEO の最大化

## 2. Decision（決定）

### 2.1 アーキテクチャ構成

| 役割 | 技術 | 備考 |
|------|------|------|
| CMS（Backend） | WordPress | コンテンツ管理、メディアアップロード |
| API Layer | WPGraphQL プラグイン | GraphQL エンドポイント自動生成 |
| Frontend | Next.js（SSG） | 静的ビルド、SEO 最適化 |

```mermaid
graph LR
    subgraph CMS[WordPress Backend]
        A[管理者画面] --> B[コンテンツ作成/編集]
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

### 2.2 GraphQL 選定理由

```text
REST API vs GraphQL の比較:

REST API:
  - エンドポイント毎に固定されたレスポンス構造
  - Over-fetching 発生（不要なデータまで受信）
  - カスタムフィールド毎に API 開発が必要

GraphQL（WPGraphQL プラグイン）:
  ✅ 必要なデータのみ選択的にリクエスト → Over-fetching 排除
  ✅ プラグインのインストールのみで自動スキーマ生成
  ✅ カスタムフィールドも自動的に GraphQL スキーマに反映
  ✅ 単一エンドポイントで全データにアクセス
```

## 3. 運用コスト vs 開発コストの比較

| 項目 | Headless WordPress | 通常の WordPress |
|------|-------------------|-----------------|
| 初期開発コスト | **高い**（WP API + Next.js 二重開発） | 低い（テーマカスタマイズ） |
| コンテンツ運用コスト | **低い**（WP 管理画面をそのまま活用） | 低い |
| ページ速度 | **非常に速い**（静的ファイル配信） | 普通（PHP 動的レンダリング） |
| SEO 最適化 | **優秀**（SSG + メタタグ完全制御） | 普通（プラグイン依存） |
| 構造変更の柔軟性 | **低い**（両方の修正が必要） | 高い（テーマ修正のみで可能） |
| プレビュー機能 | **不可**（別途 PHP 開発が必要） | 標準提供 |

### 核心的な判断

> 初期セットアップさえ適切に行えば、通常の WordPress を運用するように超高速 SEO 最適化ブログの運用が可能。ただし、**構造変更の煩雑さ**と**二重開発コスト**は Trade-off として受容する必要がある。

## 4. CMS 開発原則

```text
核心原則:
  CMS 側でどのような作業を行っても、必ず REST API または GraphQL に
  登録して、ビルド時に該当ページの情報を取得できるようにすること。

  → 「API に露出していないデータはフロントエンドからアクセス不可」
  → カスタム投稿タイプ、カスタムフィールド追加時に GraphQL スキーマへの反映確認必須
```

## 5. 運用上の注意事項（Operational Constraints）

### 5.1 管理画面のセキュリティ

```text
WordPress 管理画面のセキュリティ戦略:

  問題: wp-admin が外部に露出すると Brute Force 攻撃の対象になる
  
  解決策:
    1. リバースプロキシによるアクセス制限（IP ホワイトリスト）
    2. wp-admin パスを外部からアクセス不可に設定
    3. Headless 構成のメリット: フロントエンドドメインと WP ドメインの分離が可能
       → WordPress 自体が外部に直接露出する必要がない
```

### 5.2 プレビュー機能の制限

```text
⚠️ Headless 環境では WordPress のプレビュー（Preview）機能は使用できない。
  
  原因: プレビューは PHP ベースのテーマレンダリングに依存するため
  
  代替案:
    1. プレビューが必須の場合は PHP ベースのプレビューページを別途開発
    2. 実用的な代替案: ステージング環境でビルド後に確認
```

### 5.3 メディアアップロード — 日本語ファイル名の問題

```text
Problem:
  日本語（または非ASCII）のファイル名でメディアをアップロードすると、
  WPGraphQL API から返却される画像 URL がエスケープされていない状態の場合がある。
  
  例:
    アップロードファイル: 商品写真.jpg
    APIレスポンスURL: /wp-content/uploads/商品写真.jpg（エスケープ未適用）
    → フロントエンドで 404 エラー発生の可能性
  
Cause:
  WordPress メディアライブラリのプラグインがファイル名を処理するが、
  API レベルではエスケープ処理が漏れる場合がある

Solution:
  方法1: アップロードルールの強制 — 日本語ファイル名禁止、英数字のみ許可
  方法2: API レスポンス受信時にフロントエンドで URL エスケープ処理を適用
  
  → 推奨: 方法1（運用ルールで根本的に防止）
```

## 6. Outcome & Insights（成果とインサイト）

- **成果:** WordPress のコンテンツ管理の利便性を維持しながら、Next.js SSG による高速ページロードと SEO 最適化を同時に達成。運営者は既存の WordPress 管理画面をそのまま活用しつつ、エンドユーザーには静的サイトレベルのパフォーマンスを提供。
- **インサイト:** Headless CMS の導入は「開発時のコスト増加」と「運用時のコスト削減」という明確な Trade-off が存在する。GraphQL プラグイン（WPGraphQL）の導入がこの Trade-off のバランスポイントを大幅に改善する核心的な要因であることを確認。
