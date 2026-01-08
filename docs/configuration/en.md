# Configuration Reference

Comprehensive guide to environment variables, settings files, and configuration options.

## Settings File

Configuration is stored in `~/.claude-mem/settings.json` (default settings are automatically created on first run).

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
    "show_token_counts": true,
    "include_user_prompts": true,
    "timeline_format": "chronological"
  }
}
```

## Configuration Options

### AI Model

```json
{
  "ai_model": "claude-3-5-sonnet-20241022"
}
```

Supported models:
- `claude-3-5-sonnet-20241022` (recommended)
- `claude-3-opus-20240229`
- `claude-3-haiku-20240307`

### Worker Service

```json
{
  "worker_port": 37777
}
```

Port for the worker service to listen on. Requires worker restart after changes.

### Data Directory

```json
{
  "data_dir": "~/.claude-mem"
}
```

Storage location for database, logs, and settings.

### Log Level

```json
{
  "log_level": "info"
}
```

Available values:
- `debug` - Detailed debugging information
- `info` - General information (recommended)
- `warn` - Warning messages
- `error` - Errors only

### Context Configuration

#### Maximum Observations

```json
{
  "context": {
    "max_observations": 50
  }
}
```

Maximum number of observations to inject at session start (default: 50).

#### Session History Depth

```json
{
  "context": {
    "session_history_depth": 10
  }
}
```

How many recent session summaries to load (default: 10).

#### Show Summary Details

```json
{
  "context": {
    "show_summary_details": true
  }
}
```

Whether to show full details in session summaries (default: true).

#### Observation Type Filtering

```json
{
  "context": {
    "observation_types": ["decision", "bugfix", "feature"]
  }
}
```

Include only specified observation types. Omit to include all types.

#### Group by File

```json
{
  "context": {
    "group_by_file": true
  }
}
```

Group observations by file in context (default: true).

#### Show Token Counts

```json
{
  "context": {
    "show_token_counts": true
  }
}
```

Display token count for each observation in the index (default: true).

## Environment Variables

### CLAUDE_MEM_DATA_DIR

Override data directory location:

```bash
export CLAUDE_MEM_DATA_DIR=/custom/path
```

### ANTHROPIC_API_KEY

API key for Claude Agent SDK:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

## Configuration Best Practices

1. **Start with defaults**: Use default settings and adjust as needed
2. **Adjust incrementally**: Change one setting at a time and observe the effects
3. **Backup configurations**: Save working configuration combinations
4. **Monitor impact**: Pay attention to token usage and performance changes

## Common Configuration Scenarios

### Scenario 1: Minimal Token Usage

```json
{
  "context": {
    "max_observations": 20,
    "session_history_depth": 3,
    "show_summary_details": false
  }
}
```

### Scenario 2: Maximum Context

```json
{
  "context": {
    "max_observations": 100,
    "session_history_depth": 20,
    "show_summary_details": true
  }
}
```

### Scenario 3: Critical Observations Only

```json
{
  "context": {
    "observation_types": ["decision", "gotcha", "trade-off"],
    "max_observations": 30
  }
}
```

## Next Steps

- [Context Configuration](/usage/context-configuration) - Configuration usage guide
- [Progressive Disclosure](/core-concepts/progressive-disclosure) - Understanding context strategy