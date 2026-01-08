# Lifecycle Hooks

Claude-Mem uses 4 lifecycle hooks to seamlessly integrate with Claude Code's session management.

## Hook Overview

### 1. SessionStart

**Trigger Timing**: When a session starts

**Functions**:
- Start Worker service (if needed)
- Query recent observations from database
- Format and inject context into Claude
- Display progressive disclosure index

**Output Example**:
```markdown
### Recent Observations

| ID | Time | T | Title | Token |
|----|------|---|-------|--------|
| #123 | 2:00 PM | 🔴 | Hook timeout issue | ~150 |
| #124 | 2:05 PM | 🟡 | Fix Worker startup | ~200 |
```

### 2. UserPromptSubmit

**Trigger Timing**: When user submits a prompt

**Functions**:
- Create new session in database
- Save user's original prompt
- Record session metadata (timestamp, project)

### 3. PostToolUse

**Trigger Timing**: After Claude uses a tool

**Functions**:
- Capture tool name and parameters
- Capture tool output
- Filter content within `<private>` tags
- Queue observations for processing

**Captured Tools**:
- Read, Write, Edit
- Bash, Glob, Grep
- All Claude Code tools

### 4. Stop

**Trigger Timing**: When Claude completes a response

**Functions**:
- Generate session summary
- Extract key learnings and decisions
- Update database
- Prepare for next session use

## Hook Implementation

All hooks are TypeScript scripts, compiled to JavaScript and bundled by esbuild.

### Data Flow

<!-- afs:image id="hooks-data-flow" key="hooks-flow" desc="Hook data flow diagram showing data flow from Claude Code to hook scripts, database, and Worker service" -->

```
Claude Code
    ↓ (stdin/stdout)
Hook Scripts
    ↓ (SQL)
SQLite Database
    ↓ (HTTP)
Worker Service
    ↓ (Claude Agent SDK)
AI Processing
    ↓ (SQL)
Database Updates
```

## Hook Configuration

Hooks are configured in `plugin/hooks/hooks.json`:

```json
{
  "hooks": [
    {
      "name": "SessionStart",
      "script": "dist/hooks/context-hook.js"
    },
    {
      "name": "UserPromptSubmit",
      "script": "dist/hooks/user-prompt-hook.js"
    },
    {
      "name": "PostToolUse",
      "script": "dist/hooks/post-tool-use-hook.js"
    },
    {
      "name": "Stop",
      "script": "dist/hooks/stop-hook.js"
    }
  ]
}
```

## Best Practices

1. **Minimize hook execution time**: Respond quickly, avoid blocking
2. **Error handling**: Fail gracefully without affecting Claude Code
3. **Logging**: Detailed logs for debugging
4. **Database locks**: Properly handle concurrent access

## Next Steps

- [Worker Service](/architecture/worker-service) - Learn about background processing
- [Database Design](/architecture/database) - Data storage structure
- [System Overview](/architecture/overview) - Complete architecture view