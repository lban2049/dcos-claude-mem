# データベース設計

Claude-Mem は SQLite 3 データベースを使用してセッション、観察、サマリーを保存し、FTS5 全文検索をサポートしています。

## データベース技術

- **ドライバ**:bun:sqlite(ネイティブ Bun SQLite ドライバ)
- **場所**:`~/.claude-mem/claude-mem.db`
- **サイズ**:通常の使用で < 100MB
- **バックアップ**:自動 WAL モード

## コアテーブル

### sessions

セッションメタデータを保存:

```sql
CREATE TABLE sessions (
  id INTEGER PRIMARY KEY,
  session_id TEXT UNIQUE,
  project TEXT,
  request TEXT,
  started_at INTEGER,
  ended_at INTEGER
);
```

### observations

ツール使用の観察を保存:

```sql
CREATE TABLE observations (
  id INTEGER PRIMARY KEY,
  session_id TEXT,
  tool_name TEXT,
  tool_input TEXT,
  tool_output TEXT,
  title TEXT,
  narrative TEXT,
  facts TEXT,
  concepts TEXT,
  type TEXT,
  files TEXT,
  timestamp INTEGER
);
```

### summaries

セッションサマリーを保存:

```sql
CREATE TABLE summaries (
  id INTEGER PRIMARY KEY,
  session_id TEXT UNIQUE,
  request TEXT,
  investigated TEXT,
  learned TEXT,
  completed TEXT,
  next_steps TEXT,
  timestamp INTEGER
);
```

## FTS5 全文検索

SQLite FTS5 仮想テーブルを使用して検索を高速化:

```sql
CREATE VIRTUAL TABLE observations_fts USING fts5(
  title,
  narrative,
  facts,
  content=observations,
  content_rowid=id
);
```

### 検索クエリ

```sql
SELECT * FROM observations_fts
WHERE observations_fts MATCH 'authentication bug'
ORDER BY rank;
```

## インデックス

クエリパフォーマンスを最適化するインデックス:

```sql
CREATE INDEX idx_observations_session ON observations(session_id);
CREATE INDEX idx_observations_timestamp ON observations(timestamp);
CREATE INDEX idx_observations_project ON observations(project);
CREATE INDEX idx_observations_type ON observations(type);
```

## データフロー

<!-- afs:image id="database-flow" key="db-flow" desc="データベースデータフロー図、フックからの書き込み、Worker 処理、インデックス更新、クエリ検索までの完全なフローを表示" -->

```
フック書き込み
    ↓
SQLite テーブル
    ↓
FTS5 インデックス更新
    ↓
Worker 処理
    ↓
テーブル更新
    ↓
クエリ検索
```

## バックアップとメンテナンス

### 自動バックアップ

WAL モードでクラッシュリカバリを提供:

```sql
PRAGMA journal_mode=WAL;
```

### 手動バックアップ

```bash
cp ~/.claude-mem/claude-mem.db ~/.claude-mem/backups/
```

### データベースクリーンアップ

```bash
sqlite3 ~/.claude-mem/claude-mem.db "VACUUM;"
```

## パフォーマンス最適化

- WAL モードでロックを削減
- FTS5 で全文検索を高速化
- 適切なインデックスでクエリをカバー
- バッチ挿入でオーバーヘッドを削減

## 次のステップ

- [検索アーキテクチャ](/architecture/search) - 検索実装の詳細
- [Worker サービス](/architecture/worker-service) - データ処理フロー
- [システム概要](/architecture/overview) - 完全なアーキテクチャビュー