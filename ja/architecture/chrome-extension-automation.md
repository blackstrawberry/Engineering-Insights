# Chrome Extension データアグリゲーション戦略

> [🇰🇷 한국어](../../architecture/chrome-extension-automation.md) | 🇯🇵 日本語

## 1. Context（背景）

複数のECサイトに分散した商品データを中央で一元管理する必要があるビジネス要件があった。各ECサイトの商品情報（商品名、価格、オプション、画像等）を収集し、WordPress ベースの管理システムに統合する必要があった。

- **ビジネスニーズ:** マルチECサイトの商品データの中央集中管理
- **技術的課題:** 各ECサイトのボット検知（Bot Detection）を考慮した安定的なデータ収集

## 2. Decision（決定）

### 2.1 Chrome Extension ベースの収集を選択した理由

```text
サーバーサイドクローラー vs Chrome Extension の比較:

サーバーサイドクローラー:
  ❌ ボット検知（Bot Detection）による遮断リスク
  ❌ User-Agent、IP 偽装の必要性 → 倫理的課題
  ❌ 動的レンダリング（JavaScript）処理が複雑

Chrome Extension:
  ✅ 実際のブラウザ環境で動作 → 正常なユーザーセッションを活用
  ✅ JavaScript の動的レンダリングを自然に処理
  ✅ 別途の User-Agent 偽装が不要
```

### 2.2 WordPress API 連携パイプライン

収集されたデータを WordPress REST API を通じてサーバーにアップロードし、WordPress 管理画面でデータを確認・管理する構成を採用した。

```mermaid
sequenceDiagram
    participant User as 運営者（ブラウザ）
    participant Ext as Chrome Extension
    participant Site as 対象ECサイト
    participant WP_API as WordPress REST API
    participant WP_DB as WordPress DB
    participant WP_Admin as WP 管理画面

    User->>Ext: 収集開始
    Ext->>Site: ページ HTML 構造の把握
    Site-->>Ext: 商品データ（DOM）
    
    Note over Ext: Rate Limiting 適用<br/>（過度なリクエスト防止）
    
    Ext->>WP_API: 商品データアップロード<br/>（商品写真、商品情報）
    WP_API->>WP_DB: データ保存
    
    User->>WP_Admin: 収集データの確認・管理
```

## 3. 倫理的データ収集原則（Ethical Data Collection）

### 3.1 Rate Limiting

```text
データ収集頻度の制限原則:

  ❌ 禁止: 1秒以内に数十回以上の連続リクエスト
  ✅ 推奨: リクエスト間に適切なインターバル（Interval）を設定
  
  → 対象サービスの正常な運営に影響を与えない範囲で収集
  → 過度なリクエスト時にアクセス遮断（IP Ban）の可能性あり
```

### 3.2 収集範囲の制限

- 公開的にアクセス可能な商品情報のみを収集
- 認証が必要な非公開データは収集対象から除外
- ユーザー体験を損なわない範囲でのデータ収集（Rate Limiting 遵守）

## 4. 技術的注意事項（Technical Constraints）

### 4.1 動的レンダリング対応

```text
Problem: 
  商品オプション（サイズ、カラー等）が静的 HTML に含まれず、
  ユーザーのクリックインタラクション後に JavaScript で動的にレンダリングされるケースがある。

Solution:
  各ECサイト毎にクリックシナリオ（Interaction Scenario）を登録する。
  
  例:
    ECサイト A: 「サイズ選択」ドロップダウンクリック → オプション一覧レンダリング待機 → 収集
    ECサイト B: 「商品詳細」タブクリック → 詳細情報レンダリング待機 → 収集
  
  → ECサイト毎に HTML 構造とインタラクションパターンが異なるため、
    個別シナリオの定義が必須
```

### 4.2 ECサイト別シナリオ管理

```text
シナリオ管理構成（Pseudo）:

scenarios/
  ├── shop-a.json    # ECサイト A の DOM セレクタおよびクリックシナリオ
  ├── shop-b.json    # ECサイト B の DOM セレクタおよびクリックシナリオ
  └── shop-c.json    # ECサイト C の DOM セレクタおよびクリックシナリオ

各シナリオに含まれる情報:
  - 商品名セレクタ
  - 価格セレクタ
  - 画像セレクタ
  - オプションロードのためのクリックシナリオ
  - ページネーション処理方法
```

### 4.3 WordPress API 認証

```text
⚠️ WordPress REST API 連携時の認証戦略:

  - 別途 API キーを発行して使用
  - Application Passwords または JWT トークンベースの認証
  - API キーは Chrome Extension の設定画面で管理
  
  → 絶対にソースコードにハードコーディングしないこと
```

## 5. Consequences（結果）

### メリット
- ボット検知回避ではなく、正常なブラウザ環境の活用で安定的な収集を実現
- 動的レンダリングコンテンツも実際のブラウザで自然に処理
- WordPress 管理画面を通じた収集データの直感的な管理

### デメリット / Trade-off
- ECサイト別シナリオ定義に追加の開発工数が必要
- 対象サイトの HTML 構造変更時にシナリオのアップデートが必要
- 大量収集には限界あり（Rate Limiting による速度制限）

## 6. Outcome & Insights（成果とインサイト）

- **成果:** マルチECサイトの商品データを WordPress ベースで中央集中管理する体制を構築。手動データ入力と比較して運用効率を大幅に改善。
- **インサイト:** Chrome Extension をデータ収集ツールとして活用するアプローチは、ボット検知回避という技術的利便性よりも**「実際のユーザー環境で動作する」というアーキテクチャ的なメリット**の方が大きい。動的レンダリング処理、認証セッション活用等、サーバーサイドクローラーでは実装が複雑な部分が自然に解決される。
