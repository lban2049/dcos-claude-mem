# Web Viewer

Claude-Mem provides a Web Viewer interface that allows you to visualize and browse the memory stream in real-time at http://localhost:37777.

## Feature Overview

### Real-time Memory Stream

- Real-time SSE (Server-Sent Events) updates
- Infinite scrolling through historical observations
- Filter by project, type, date
- Search observations and sessions

### Observation Details

View complete details for each observation:
- Title and subtitle
- Detailed narrative
- Key facts
- Related concepts and tags
- List of modified files
- Timestamp and type

### Session Summaries

Browse session summaries, including:
- User requests
- What was investigated
- What was learned
- Work completed
- Next steps planned

### Settings Management

Manage Claude-Mem settings through the Web interface:
- AI model selection
- Worker port configuration
- Data directory path
- Log level
- Context injection settings

## Accessing the Web Viewer

The Web Viewer is automatically available when the Worker service starts:

```
http://localhost:37777
```

The default port is 37777. It can be configured in `~/.claude-mem/settings.json`.

## API Endpoints

The Web Viewer also provides REST API endpoints:

- `GET /api/observations` - Get list of observations
- `GET /api/observation/:id` - Get a single observation
- `GET /api/sessions` - Get list of sessions
- `GET /api/session/:id` - Get session details
- `GET /api/search` - Search observations

## Next Steps

- [Context Configuration](/usage/context-configuration) - Customize context injection behavior
- [Architecture: Worker Service](/architecture/worker-service) - Learn about Worker service implementation