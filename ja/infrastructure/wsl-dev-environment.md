# Windows WSL 開発環境の最適化

> [🇰🇷 한국어](../../infrastructure/wsl-dev-environment.md) | 🇯🇵 日本語

## 1. Context（背景）

Windows ローカル環境で Docker を使用して開発する際、Windows ファイルシステム（NTFS）と Docker コンテナ内部の Linux ファイルシステム間の I/O パフォーマンス差異により、**最大約 15 倍のパフォーマンス低下**が発生していた。これを解決するために WSL（Windows Subsystem for Linux）を導入し、開発環境を最適化した。

## 2. Problem Analysis

### I/O パフォーマンス低下の原因

```mermaid
graph TD
    subgraph Windows_Native[Windows ネイティブ環境]
        A[VS Code] --> B[Windows NTFS<br/>ファイルシステム]
        B -->|9P Protocol<br/>ファイルシステム変換| C[Docker Container<br/>Linux ext4]
    end

    subgraph WSL_Env[WSL 環境]
        D[VS Code<br/>Remote - WSL] --> E[Linux ext4<br/>ファイルシステム]
        E -->|同一ファイルシステム<br/>直接アクセス| F[Docker Container<br/>Linux ext4]
    end

    style Windows_Native fill:#fee,stroke:#c00
    style WSL_Env fill:#efe,stroke:#0a0
```

| 環境 | ファイルシステム変換 | 相対パフォーマンス |
|------|--------------------|--------------------|
| Windows → Docker | NTFS ↔ ext4（9P Protocol） | **1x**（基準、非常に遅い） |
| WSL → Docker | ext4 → ext4（ネイティブ） | **~15x**（劇的な改善） |

Docker コンテナ内部の環境は Linux であるため、同じ Linux ファイルシステム（ext4）で作業すれば I/O 変換のオーバーヘッドがなくなり、**劇的なパフォーマンス改善**を達成できる。

## 3. Solution: WSL の導入

### インストールガイド

```text
Step 1: Microsoft Store にアクセス
Step 2: 「Ubuntu」を検索
Step 3: 希望するバージョンの Ubuntu をインストール（LTS 推奨）
Step 4: Ubuntu を起動し、ターミナルで環境設定を実行
```

### 開発環境の構成

```text
WSL + Docker Desktop の連携:
  1. Docker Desktop の設定で「Use the WSL 2 based engine」を有効化
  2. Settings → Resources → WSL Integration で Ubuntu を有効化
  3. 以降、WSL ターミナルから docker コマンドを直接使用可能
```

## 4. 注意事項（Troubleshooting）

### 4.1 環境の隔離

```text
⚠️ Windows 環境と WSL 環境は隔離されている。

  問題の状況:
    Windows で mise（バージョンマネージャー）等をインストールしても、
    WSL 環境では別途インストールが必要。
  
  原則:
    - パッケージマネージャー、バージョンマネージャー（nvm, mise 等）は各環境別に個別設定
    - 環境変数もそれぞれ設定する必要あり
    - 可能であれば開発作業は WSL 内部で一元化することを推奨
```

### 4.2 Zone.Identifier ファイルの問題

```text
Problem:
  Windows から WSL にファイルをコピー/移動すると、
  元のファイルと同じ名前に ":Zone.Identifier" サフィックスが付いた
  メタ情報ファイルが自動的に生成される。
  
  例:
    元ファイル: script.sh
    生成: script.sh:Zone.Identifier
  
  このファイルは Windows では表示されないが、
  WSL（Linux）環境では表示され、git の追跡対象になる可能性がある。

Cause:
  Windows のセキュリティ機能（Alternate Data Streams）により、
  外部から受信したファイルに自動的にメタ情報を付与する動作。

Solution:
  .gitignore に事前登録してコミットされないように防止

  # .gitignore
  *:Zone.Identifier
```

## 5. Outcome & Insights（成果とインサイト）

- **成果:** Docker ベースの開発環境の I/O パフォーマンスを約 15 倍改善。`npm install`、Webpack ビルド、Hot Module Reload 等のファイルシステム依存タスクの体感速度が劇的に向上。
- **インサイト:** WSL は単なる「Linux エミュレーター」ではなく、Windows 開発環境の根本的なパフォーマンスボトルネックを解決するインフラレベルのツールである。Docker と併用する場合、必ず WSL 内部でプロジェクトを管理するべきであり、Windows ファイルシステムにプロジェクトを配置して Docker でマウントすることは避けるべきである。
