# さくらレンタルサーバー(FreeBSD) Node.js 運用戦略

> [🇰🇷 한국어](../../infrastructure/sakura-rental-node.md) | 🇯🇵 日本語

## 1. Context（背景）

root 権限のない共有ホスティング環境（FreeBSD）において、Node.js バックエンドを安定的に運用する必要がある状況。

- **ビジネス背景:** コスト削減および既存レガシーインフラの活用のため、さくらレンタルサーバーを採用。AWS 等のクラウドと比較して固定費が低く、既に PHP ベースのサービスが稼働中の環境に Node.js バックエンドを追加する要件があった。
- **技術的制約:**
  - root 権限なし — システムレベルのパッケージインストール不可
  - OS が FreeBSD — Linux 専用バイナリおよび一部 npm パッケージが非互換
  - PM2 等の標準プロセスマネージャー使用不可
  - ホスティング事業者側で過負荷と判断した場合、プロセスを強制終了（Kill）される可能性あり

## 2. Architecture

```mermaid
graph LR
    A[Client Browser] -->|HTTPS| B(Nginx Reverse Proxy)
    B -->|localhost:3000| C{Node.js Process}
    C -->|REST API :4000| D[Express Backend]
    D -->|mysql2| E[(MySQL)]
    C -->|Static Files| F[Next.js SSG Output]
```

## 3. 運用上の注意事項（Operational Constraints）

### 3.1 サーバー負荷管理ポリシー

さくらレンタルサーバーは共有ホスティングであるため、他のユーザーに影響を与える程度のリソース使用が検知された場合、ホスティング事業者側で**プロセスを強制終了**する。以下の原則を遵守する必要がある。

| 項目 | 原則 | 理由 |
|------|------|------|
| CPU 使用率 | 持続的な高負荷処理の禁止 | 共有ホスティングポリシー違反の可能性 |
| メモリ | Node.js ヒープサイズを保守的に設定 | OOM によるプロセス Kill 防止 |
| ディスク I/O | ログファイルローテーション適用 | 過度なディスク使用の防止 |

### 3.2 `npm ci` の回避

```bash
# ❌ 非推奨: CI環境用コマンド、node_modulesを完全削除後に再インストール
npm ci

# ✅ 推奨: 既存のnode_modulesを活用し、差分のみインストール
npm install --production
```

`npm ci` は `node_modules` を全削除後に再インストールするため、共有ホスティング環境ではディスク I/O および CPU 負荷が急激に増加する。`npm install --production` で差分のみインストールし、サーバー負荷を最小化する。

### 3.3 Node.js バージョン固定

```bash
# 必ず検証済みのバージョンを固定して使用
node -v  # v20.9.0
```

- FreeBSD 環境では全ての Node.js バージョンが正常動作するとは限らない。
- **v20.9.0** に固定して運用する。
- 全ての npm パッケージは FreeBSD での事前検証が必須 — ネイティブバイナリを含むパッケージは互換性がない可能性がある。
- そのため、プロダクション環境としての限界があり、当該環境に特化したライブラリ選定基準を別途策定する必要がある。

## 4. ヘルスチェック自動化戦略

### 4.1 Problem

ホスティング事業者がサーバー負荷を自主的に判断し、Node.js プロセスを強制終了する現象が周期的に発生する。PM2 のようなプロセスマネージャーを使用できない環境において、**自前のプロセス監視・自動復旧体制**が必要。

### 4.2 Solution

Cron と Bash スクリプトを組み合わせた **5分間隔のヘルスチェック・自動再起動システム**を構築する。

```bash
#!/bin/bash
# health_check.sh — Node.js プロセスのヘルスチェックおよび自動再起動スクリプト  
# Cron登録: */5 * * * * /path/to/health_check.sh

LOG_DIR="/path/to/logs"
HEALTH_LOG="${LOG_DIR}/health_check.log"
RESTART_LOG="${LOG_DIR}/restart.log"
APP_DIR="/path/to/app"
PORT=3000

TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')

# ヘルスチェック実行: 指定ポートの応答確認
if nc -z localhost $PORT 2>/dev/null; then
    echo "[${TIMESTAMP}] OK — Server is running on port ${PORT}" >> "$HEALTH_LOG"
else
    echo "[${TIMESTAMP}] DOWN — Server not responding on port ${PORT}" >> "$HEALTH_LOG"
    echo "[${TIMESTAMP}] RESTART — Attempting to restart server..." >> "$RESTART_LOG"

    # 既存プロセスの整理
    pkill -f "node.*server" 2>/dev/null

    # サーバー再起動
    cd "$APP_DIR"
    nohup node server.js >> "${LOG_DIR}/app.log" 2>&1 &

    echo "[${TIMESTAMP}] RESTART — Server restart initiated (PID: $!)" >> "$RESTART_LOG"
fi
```

### 4.3 Cron 登録

```bash
# crontab -e
# 5分間隔でヘルスチェック実行
*/5 * * * * /path/to/health_check.sh
```

### 4.4 ロギング戦略

| ログファイル | 記録内容 | 目的 |
|-------------|---------|------|
| `health_check.log` | 各 Cron 実行時のサーバー状態（OK/DOWN） | 稼働率モニタリング |
| `restart.log` | サーバー再起動発生時刻および PID | 障害頻度分析 |
| `app.log` | Node.js アプリケーション標準出力/エラー | アプリケーションデバッグ |

## 5. Outcome & Insights（成果とインサイト）

- **成果:** Cron ベースのヘルスチェック導入後、サーバーダウンタイムを大幅に削減。プロセス強制終了発生時に5分以内で自動復旧する体制を確立。
- **インサイト:** クラウド（AWS, GCP）環境ではないレガシー共有ホスティングでも、シェルスクリプトと Cron という基本ツールだけで十分なレベルのプロセス管理が可能。制約の多い環境ほど基本に忠実な運用戦略が重要であることを実感。
