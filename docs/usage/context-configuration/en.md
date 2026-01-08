# Context Configuration

Fine-tune context injection behavior with 11 configuration settings.

## Configuration File Location

Settings are stored in `~/.claude-mem/settings.json` (default settings are automatically created on first run).

## Context Injection Settings

### Observation Limits

```json
{
  "context": {
    "max_observations": 50
  }
}
```

Controls the maximum number of observations injected at the start of a session.

### Session History Depth

```json
{
  "context": {
    "session_history_depth": 10
  }
}
```

Controls how many recent session summaries to load.

### Summary Display

```json
{
  "context": {
    "show_summary_details": true
  }
}
```

Controls whether to display full details of session summaries.

## Complete Configuration Example

```json
{
  "ai_model": "claude-3-5-sonnet-20241022",
  "worker_port": 37777,
  "data_dir": "~/.claude-mem",
  "log_level": "info",
  "context": {
    "max_observations": 50,
    "session_history_depth": 10,
    "show_summary_details": true,
    "observation_types": ["decision", "bugfix", "feature", "discovery"],
    "group_by_file": true,
    "show_token_counts": true
  }
}
```

## Available Settings

- `ai_model` - AI model used for processing
- `worker_port` - Worker service port (default: 37777)
- `data_dir` - Data storage directory
- `log_level` - Logging level (debug, info, warn, error)
- `context.max_observations` - Maximum number of observations
- `context.session_history_depth` - Session history depth
- `context.show_summary_details` - Show summary details
- `context.observation_types` - Observation types to include
- `context.group_by_file` - Group observations by file
- `context.show_token_counts` - Show token counts

## Next Steps

- [Configuration Reference](/configuration) - Complete configuration documentation
- [Progressive Disclosure](/core-concepts/progressive-disclosure) - Understand context strategy