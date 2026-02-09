# Xserver VPS Dify 構築・運用マニュアル

> [🇰🇷 한국어](../../ai-ops/dify-self-hosted-guide.md) | 🇯🇵 日本語

## 1. Context（背景）

Xserver VPS 環境で LLM Ops プラットフォームである **Dify** をセルフホスティング（Self-Hosted）で運用するための構築・運用マニュアル。Docker Compose ベースでデプロイされ、初期設定および運用過程で発生したトラブルシューティングを記録する。

## 2. トラブルシューティング 1: アップロード容量制限

### Problem

Dify インストール後、Knowledge Base（ナレッジベース）にファイルをアップロードする際、**デフォルトのアップロード容量が 15MB に制限**されており、大容量ドキュメントのアップロードが不可な現象。

### Cause

Dify の `.env` ファイルに設定された `UPLOAD_FILE_SIZE_LIMIT` のデフォルト値が 15（MB）に設定されている。

### Solution

`.env` ファイルを修正してアップロード容量を拡張した後、Docker Compose を再起動する。

```bash
# 1. .env ファイルの編集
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
# 2. Docker Compose 再起動
cd /root/dify/docker
docker compose down
docker compose up -d
```

---

## 3. トラブルシューティング 2: 管理者アカウント作成不可

### Problem

`.env` ファイルで `ENABLE_SIGNUP=true` を設定しているにもかかわらず、ログイン画面に **「Sign up（登録）」ボタンが表示されない**現象。システム設定のエラーにより正規の手順で初期管理者アカウントを作成できない状況。

### Cause

`docker-compose.yaml` の `api`、`worker` サービスの環境変数に設定が反映されていない場合がある。`.env` ファイルの設定だけでは不十分で、`docker-compose.yaml` の `environments` セクションに直接記載する必要がある場合がある。

### Solution

3段階のプロセスで管理者アカウントを強制作成する。

---

### Step 1: 環境変数の確認

```bash
# .env ファイルの確認
cat /root/dify/docker/.env | grep -E "ENABLE_SIGNUP|LIMIT_ONE_TENANT"
```

```ini
# 以下の2項目が設定されているか確認
ENABLE_SIGNUP=true
LIMIT_ONE_TENANT_PER_USER=false
```

```text
⚠️ 注意: .env だけでなく、docker-compose.yaml の
   api/worker サービスの environments セクションにも直接記載が必要な場合あり

確認後にコンテナを再起動:
  docker compose down
  docker compose up -d
```

---

### Step 2: DB へのアカウント強制注入（PostgreSQL）

UI を経由せず、データベースに直接 Account、Tenant（ワークスペース）、管理者 Role を一括登録する。

```bash
# DB コンテナに接続
docker exec -it docker-db-1 psql -U postgres -d dify
```

```sql
DO $$
DECLARE
    new_account_id UUID := gen_random_uuid();
    new_tenant_id UUID := gen_random_uuid();
    -- ▼ 使用するメールアドレスを入力してください ▼
    my_email VARCHAR := 'YOUR_EMAIL@example.com';
    my_name VARCHAR := 'Admin User';
BEGIN
    -- 1. アカウント作成（password_salt 含む — エラー回避）
    INSERT INTO accounts (id, name, email, password, password_salt, status, created_at, updated_at, initialized_at)
    VALUES (new_account_id, my_name, my_email, 'temp_pass', 'MTIzNDU2Nzg=', 'active', now(), now(), now());

    -- 2. ワークスペース作成
    INSERT INTO tenants (id, name, status, created_at, updated_at)
    VALUES (new_tenant_id, my_name || '''s Workspace', 'normal', now(), now());

    -- 3. アカウントとワークスペースの紐付け（管理者権限の付与）
    INSERT INTO tenant_account_joins (tenant_id, account_id, role, created_at, updated_at)
    VALUES (new_tenant_id, new_account_id, 'admin', now(), now());

    RAISE NOTICE '作成完了! Email: %', my_email;
END $$;
```

```bash
# DB 接続終了
\q
```

---

### Step 3: パスワードの再設定（Flask CLI）

DB に注入した一時パスワードは暗号化されていないため使用できない。Dify の正規コマンドを使用してパスワードを再設定する。

```bash
# パスワード変更コマンドの実行
docker exec -it docker-api-1 flask reset-password
```

```text
対話型プロンプトに従って入力:
  Email: （Step 2 で設定したメールアドレス）
  New password: （新しいパスワードを入力）
  Password confirm: （パスワードの再入力）

成功時の出力:
  "Password reset successfully."
```

```text
⚠️ 注意: flask reset-password コマンドの後ろに
   メールアドレス等を引数として入力しないでください。
   コマンド実行後の対話型プロンプトで入力する必要があります。
```

---

### Step 4: 最終ログインと設定確認

```text
1. ブラウザでアクセス: http://YOUR_SERVER_ADDRESS/signin
2. Step 2 で作成したメールアドレス + Step 3 で設定したパスワードでログイン
3. [右上のプロフィールアイコン] → [Admin Panel] にアクセス
4. 必要に応じてシステム設定（会員登録許可など）を UI 上から変更
```

## 4. トラブルシューティングプロセス図

```mermaid
flowchart TD
    A[Dify ログイン画面にアクセス] --> B{Sign up ボタンは存在?}
    B -->|Yes| C[正常に会員登録を実行]
    B -->|No| D[.env 設定を確認]
    D --> E{ENABLE_SIGNUP=true?}
    E -->|No| F[.env 修正後に再起動]
    F --> B
    E -->|Yes| G[docker-compose.yaml<br/>environments に直接記載]
    G --> H[docker compose 再起動]
    H --> I{Sign up ボタンは存在?}
    I -->|Yes| C
    I -->|No| J[DB 直接注入<br/>Step 2-3 を実行]
    J --> K[Flask CLI で<br/>パスワード再設定]
    K --> L[ログイン成功]
```

## 5. Outcome & Insights（成果とインサイト）

- **成果:** Dify セルフホスティング環境で発生し得る主要イシュー（アップロード容量、アカウント作成不可）に対する解決マニュアルを構築。チームメンバーの誰もが同一の問題発生時にこのガイドを参照して独立的に解決可能。
- **インサイト:** Docker ベースの SaaS をセルフホスティングする場合、公式ドキュメントでカバーされていないエッジケース（環境変数の未反映、UI バグ等）が頻繁に発生する。「DB 直接操作 + CLI ツール」という迂回経路を熟知することが運用安定性確保の鍵となる。
