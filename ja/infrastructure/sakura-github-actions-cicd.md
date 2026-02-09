# さくらレンタルサーバー CI/CD パイプライン（GitHub Actions）

> [🇰🇷 한국어](../../infrastructure/sakura-github-actions-cicd.md) | 🇯🇵 日本語

## 1. Context（背景）

さくらレンタルサーバー（FreeBSD）環境において、フロントエンド（Next.js）とバックエンド（Express）をそれぞれ独立してデプロイする必要がある状況。GitHub Actions を活用した CI/CD パイプラインを構築し、手動デプロイのリスクを軽減しつつデプロイ自動化を達成する必要があった。

- **フロントエンド:** Next.js — Static Build 後にサーバーへアップロード
- **バックエンド:** Express — Build 後にアップロード、サーバーでプロセス再起動が必要
- **制約:** SSH キーの発行方式に注意が必要、FreeBSD 互換性を考慮

## 2. Architecture

```mermaid
flowchart TD
    subgraph GitHub
        A[Push to main branch] --> B{Changed files?}
        B -->|Frontend 変更| C[Frontend Workflow]
        B -->|Backend 変更| D[Backend Workflow]
    end

    subgraph Frontend_Deploy[Frontend Deployment]
        C --> C1[npm install]
        C1 --> C2[next build / next export]
        C2 --> C3[SCP: 静的ファイルアップロード]
        C3 --> C4[デプロイ完了通知]
    end

    subgraph Backend_Deploy[Backend Deployment]
        D --> D1[npm install --production]
        D1 --> D2[Build]
        D2 --> D3[SCP: ビルド成果物アップロード]
        D3 --> D4[SSH: 既存プロセス整理]
        D4 --> D5[SSH: サーバー再起動]
        D5 --> D6[デプロイ完了通知]
    end

    C4 --> E[Talknote 通知]
    D6 --> E
```

## 3. SSH キー発行戦略

### 3.1 Problem

さくらレンタルサーバーに GitHub Actions が SSH で接続するためのキーペアが必要である。

### 3.2 Solution

```text
⚠️ 注意: CLI で ssh-keygen により直接生成したキーは正常に動作しない可能性がある。

✅ 推奨方法:
  1. さくらサーバーコントロールパネルにログイン
  2. コントロールパネルの SSH キー発行機能を使用
  3. 発行されたプライベートキーを GitHub Secrets に登録
```

## 4. GitHub Secrets 登録

デプロイに必要な機密情報を GitHub Repository Secrets に登録する。

```text
必須登録項目:
  ├── SSH_PRIVATE_KEY     # さくら SSH プライベートキー
  ├── SSH_HOST            # サーバーホストアドレス
  ├── SSH_USERNAME        # SSH 接続ユーザー名
  ├── SSH_PORT            # SSH ポート（デフォルト値と異なる場合あり）
  └── ENV_FILE            # .env ファイルの内容（環境変数）
```

## 5. フロントエンドデプロイ Workflow

```yaml
# .github/workflows/deploy-frontend.yml（構成例）
name: Deploy Frontend

on:
  push:
    branches: [main]
    paths:
      - 'frontend/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20.9.0'  # バージョン固定必須

      - name: Install Dependencies
        run: npm install
        working-directory: ./frontend

      - name: Build (Static Export)
        run: npm run build
        working-directory: ./frontend

      - name: Deploy via SCP
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: ${{ secrets.SSH_PORT }}
          source: "frontend/out/*"
          target: "/path/to/public_html"

      - name: Notify Deployment Result
        if: always()
        # デプロイ結果を外部メッセンジャーに通知
        run: |
          # Gmail → Talknote 通知戦略
          echo "Deployment completed with status: ${{ job.status }}"
```

## 6. バックエンドデプロイ Workflow

```yaml
# .github/workflows/deploy-backend.yml（構成例）
name: Deploy Backend

on:
  push:
    branches: [main]
    paths:
      - 'backend/**'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20.9.0'

      - name: Install Dependencies
        run: npm install --production
        working-directory: ./backend

      - name: Deploy via SCP
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: ${{ secrets.SSH_PORT }}
          source: "backend/*"
          target: "/path/to/backend"

      - name: Restart Server
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          port: ${{ secrets.SSH_PORT }}
          script: |
            # 既存プロセスの安全な終了
            pkill -f "node.*server" || true
            # サーバー再起動
            cd /path/to/backend
            nohup node server.js > /dev/null 2>&1 &

      - name: Notify Deployment Result
        if: always()
        run: echo "Backend deployment: ${{ job.status }}"
```

## 7. デプロイ通知戦略

```mermaid
sequenceDiagram
    participant GA as GitHub Actions
    participant GM as Gmail
    participant TN as Talknote

    GA->>GA: デプロイ完了（成功/失敗）
    GA->>GM: ビルド結果メール送信
    GM->>TN: メール連携で通知転送
    Note over TN: チーム全体に<br/>デプロイ結果を共有
```

- GitHub Actions のビルド結果を **Gmail** で送信
- Gmail と **Talknote**（社内メッセンジャー）を連携し、チームにデプロイ結果を自動通知

## 8. 注意事項（Operational Constraints）

| 項目 | 注意内容 |
|------|---------|
| Node.js バージョン | **20.9.0 に固定**必須。他バージョンでは FreeBSD 互換性が保証されない |
| ライブラリ検証 | 全ての npm パッケージは FreeBSD 環境で事前検証必須 |
| SSH キー | コントロールパネルで発行したキーのみ使用。CLI 生成のキーは非互換の可能性 |
| バックエンドデプロイ | プロセス再起動が必要なため、フロントエンドデプロイよりリスクが高い |

## 9. Outcome & Insights（成果とインサイト）

- **成果:** 手動デプロイを完全自動化し、デプロイ所要時間の短縮およびヒューマンエラーの排除を実現。フロントエンドとバックエンドの独立デプロイにより変更影響度を最小化。
- **インサイト:** クラウドネイティブ CI/CD とは異なり、レガシー環境では SSH + SCP という伝統的な方式が最も安定的である。デプロイパイプラインの複雑度を下げることが、むしろ安定性を高める結果につながる。
