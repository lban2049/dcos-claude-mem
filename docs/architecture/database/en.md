# Database Design

Claude-Mem uses SQLite 3 database to store sessions, observations, and summaries, with FTS5 full-text search support.

## Database Technology

- **Driver**: bun:sqlite (native Bun SQLite driver)
- **Location**: `~/.claude-mem/claude-mem.db`
- **Size**: < 100MB under typical usage
- **Backup**: Automatic WAL mode

## Core Tables

### sessions

Stores session metadata:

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

Stores tool usage observations:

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

Stores session summaries:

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

## FTS5 Full-Text Search

Uses SQLite FTS5 virtual tables to accelerate search:

```sql
CREATE VIRTUAL TABLE observations_fts USING fts5(
  title,
  narrative,
  facts,
  content=observations,
  content_rowid=id
);
```

### Search Queries

```sql
SELECT * FROM observations_fts
WHERE observations_fts MATCH 'authentication bug'
ORDER BY rank;
```

## Indexes

Indexes to optimize query performance:

```sql
CREATE INDEX idx_observations_session ON observations(session_id);
CREATE INDEX idx_observations_timestamp ON observations(timestamp);
CREATE INDEX idx_observations_project ON observations(project);
CREATE INDEX idx_observations_type ON observations(type);
```

## Data Flow

<!-- afs:image id="database-flow" key="db-flow" desc="Database data flow diagram showing the complete process from hook writes, Worker processing, index updates to query retrieval" -->

```
Hook Writes
    ↓
SQLite Tables
    ↓
FTS5 Index Update
    ↓
Worker Processing
    ↓
Update Tables
    ↓
Query Retrieval
```

## Backup and Maintenance

### Automatic Backup

WAL mode provides crash recovery:

```sql
PRAGMA journal_mode=WAL;
```

### Manual Backup

```bash
cp ~/.claude-mem/claude-mem.db ~/.claude-mem/backups/
```

### Database Cleanup

```bash
sqlite3 ~/.claude-mem/claude-mem.db "VACUUM;"
```

## Performance Optimization

- WAL mode reduces locking
- FTS5 accelerates full-text search
- Appropriate indexes cover queries
- Batch inserts reduce overhead

## Next Steps

- [Search Architecture](/architecture/search) - Search implementation details
- [Worker Service](/architecture/worker-service) - Data processing workflow
- [System Overview](/architecture/overview) - Complete architecture view