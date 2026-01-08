# クイックスタート

## クイック インストール

プラグイン マーケットプレースから直接 Claude-Mem をインストールします：

```bash
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

これだけです！プラグインは自動的に：
- ビルド済みバイナリをダウンロード（コンパイル不要）
- すべての依存関係をインストール（SQLite バイナリを含む）
- セッション ライフサイクル管理用のフックを設定
- 初回セッション時に Worker サービスを自動起動

新しい Claude Code セッションを開始すると、以前のセッションからのコンテキストが自動的に読み込まれます。

## システム要件

- **Node.js**: 18.0.0 以上
- **Claude Code**: プラグインをサポートする最新バージョン
- **Bun**: JavaScript ランタイムおよびプロセス マネージャー（不足している場合は自動インストール）
- **SQLite 3**: 永続化ストレージ用（組み込み済み）

## 高度なインストール

開発またはテストのために、ソースコードからクローンしてビルドできます：

### クローンとビルド

```bash
# リポジトリをクローン
git clone https://github.com/thedotmack/claude-mem.git
cd claude-mem

# 依存関係をインストール
npm install

# フックと Worker サービスをビルド
npm run build

# Worker サービスは初回 Claude Code セッション時に自動起動します
# または手動で起動：
npm run worker:start

# Worker が実行中であることを確認
npm run worker:status
```

### インストール後の検証

#### 1. 依存関係の自動インストール

依存関係はプラグインのインストール中に自動的にインストールされます。SessionStart フックは、各セッション開始時に依存関係が最新であることも保証します（このプロセスは高速かつ冪等です）。Windows、macOS、Linux のクロスプラットフォームをサポートしています。

#### 2. プラグインのインストール確認

Claude Code でフックが設定されているか確認します：
```bash
cat plugin/hooks/hooks.json
```

#### 3. データ ディレクトリの場所

データは `~/.claude-mem/` に保存されます：
- データベース：`~/.claude-mem/claude-mem.db`
- PID ファイル：`~/.claude-mem/.worker.pid`
- ポート ファイル：`~/.claude-mem/.worker.port`
- ログ：`~/.claude-mem/logs/worker-YYYY-MM-DD.log`
- 設定：`~/.claude-mem/settings.json`

環境変数を使用してオーバーライドします：
```bash
export CLAUDE_MEM_DATA_DIR=/custom/path
```

#### 4. Worker ログの表示

```bash
npm run worker:logs
```

#### 5. コンテキスト検索のテスト

```bash
npm run test:context
```

## アップグレード

プラグイン マーケットプレース経由での更新時に自動的にアップグレードされます。最近のバージョンの主な変更点：

**v7.1.0**: PM2 に代わってネイティブ Bun プロセス管理を使用。フックの初回トリガー時に自動移行されます。

**v7.0.0+**: 11 個の設定項目、デュアル タグ プライバシー システム。

**v5.4.0+**: MCP ツールに代わってスキル ベースの検索を採用し、セッションあたり約 2,250 トークンを削減。

完全なバージョン履歴については [CHANGELOG](https://github.com/thedotmack/claude-mem/blob/main/CHANGELOG.md) を参照してください。

## 次のステップ

- [入門チュートリアル](/usage/getting-started) - Claude-Mem が自動的にどのように動作するかを学習
- [MCP 検索ツール](/usage/search-tools) - プロジェクトの過去の記憶をクエリ
- [設定リファレンス](/configuration) - Claude-Mem の動作をカスタマイズ
- [アーキテクチャ概要](/architecture/overview) - システム設計を理解