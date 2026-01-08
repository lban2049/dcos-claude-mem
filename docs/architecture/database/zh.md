# 数据库设计

Claude-Mem 使用 SQLite 3 数据库存储会话、观察和摘要，支持 FTS5 全文搜索。

## 数据库技术

- **驱动**：bun:sqlite（原生 Bun SQLite 驱动）
- **位置**：`~/.claude-mem/claude-mem.db`
- **大小**：典型使用下 < 100MB
- **备份**：自动 WAL 模式

## 核心表

### sessions

存储会话元数据：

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

存储工具使用观察：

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

存储会话摘要：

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

## FTS5 全文搜索

使用 SQLite FTS5 虚拟表加速搜索：

```sql
CREATE VIRTUAL TABLE observations_fts USING fts5(
  title,
  narrative,
  facts,
  content=observations,
  content_rowid=id
);
```

### 搜索查询

```sql
SELECT * FROM observations_fts
WHERE observations_fts MATCH 'authentication bug'
ORDER BY rank;
```

## 索引

优化查询性能的索引：

```sql
CREATE INDEX idx_observations_session ON observations(session_id);
CREATE INDEX idx_observations_timestamp ON observations(timestamp);
CREATE INDEX idx_observations_project ON observations(project);
CREATE INDEX idx_observations_type ON observations(type);
```

## 数据流

<!-- afs:image id="database-flow" key="db-flow" desc="数据库数据流图，展示从钩子写入、Worker 处理、索引更新到查询检索的完整流程" -->

```
钩子写入
    ↓
SQLite 表
    ↓
FTS5 索引更新
    ↓
Worker 处理
    ↓
更新表
    ↓
查询检索
```

## 备份和维护

### 自动备份

WAL 模式提供崩溃恢复：

```sql
PRAGMA journal_mode=WAL;
```

### 手动备份

```bash
cp ~/.claude-mem/claude-mem.db ~/.claude-mem/backups/
```

### 数据库清理

```bash
sqlite3 ~/.claude-mem/claude-mem.db "VACUUM;"
```

## 性能优化

- WAL 模式减少锁定
- FTS5 加速全文搜索
- 适当的索引覆盖查询
- 批量插入减少开销

## 下一步

- [搜索架构](/architecture/search) - 搜索实现细节
- [Worker 服务](/architecture/worker-service) - 数据处理流程
- [系统概述](/architecture/overview) - 完整架构视图
