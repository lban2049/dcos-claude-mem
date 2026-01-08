# Worker Service

The Worker service is Claude-Mem's background processing engine, providing HTTP API, observation processing, and session summary generation.

## Core Features

### HTTP API

The Worker service runs on port 37777, providing:

- REST API endpoints (10 search endpoints)
- Web viewer interface
- SSE real-time updates
- MCP tool integration

### Observation Processing

Processing tool usage observations:

1. Read raw observations from database
2. Process through Claude Agent SDK
3. Extract titles, narratives, facts, concepts
4. Classify observation types
5. Update database

### Session Summaries

Generate session summaries:

1. Aggregate all observations in a session
2. Extract requests, investigations, learnings, completions
3. Identify next actions
4. Store summaries for future use

## Technical Implementation

### Bun Process Management

- Uses native Bun as alternative to PM2
- PID file: `~/.claude-mem/.worker.pid`
- Port file: `~/.claude-mem/.worker.port`
- Automatic restart and health checks

### Express.js Server

```typescript
const app = express();
app.listen(37777);
```

Routes:
- `/api/observations` - Observation queries
- `/api/sessions` - Session queries
- `/api/search/*` - Search endpoints
- `/` - Web viewer

### Claude Agent SDK

Uses `@anthropic-ai/claude-agent-sdk` to handle AI tasks:

```typescript
const response = await agent.process({
  prompt: extractionPrompt,
  context: observation
});
```

## API Endpoints

### Search Endpoints

- `POST /api/search/observations` - Search observations
- `POST /api/search/sessions` - Search sessions
- `POST /api/search/timeline` - Timeline queries
- `POST /api/search/files` - Search by file

### Data Endpoints

- `GET /api/observations` - Get observation list
- `GET /api/observation/:id` - Get single observation
- `GET /api/sessions` - Get session list
- `GET /api/session/:id` - Get session details

## Worker Management

### Start

```bash
npm run worker:start
```

Or auto-start (SessionStart hook)

### Stop

```bash
npm run worker:stop
```

### Restart

```bash
npm run worker:restart
```

### Status

```bash
npm run worker:status
```

## Logs

Logs are stored in `~/.claude-mem/logs/`:

```
worker-2025-01-08.log
```

View logs:

```bash
npm run worker:logs
```

Real-time monitoring:

```bash
npm run worker:tail
```

## Next Steps

- [Database Design](/architecture/database) - Learn about data storage
- [Search Architecture](/architecture/search) - Search implementation details
- [System Overview](/architecture/overview) - Complete architecture view