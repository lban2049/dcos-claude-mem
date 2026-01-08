# Getting Started

## Automatic Operation

Claude-Mem works automatically once installed. No manual intervention required!

### Complete Cycle

1. **Start Claude Code** - Context from the last 10 sessions appears automatically
2. **Work Normally** - Every tool execution is captured
3. **Claude Completes Response** - Stop hook automatically generates and saves summary
4. **Next Session** - Previous work appears in context

### What Gets Captured

Every time Claude uses a tool, claude-mem captures it:

- **Read** - File reads and content access
- **Write** - New file creation
- **Edit** - File modifications
- **Bash** - Command execution
- **Glob** - File pattern searches
- **Grep** - Content searches
- And all other Claude Code tools

### What Gets Processed

The worker service processes tool observations and extracts:

- **Title** - Brief description of what happened
- **Subtitle** - Additional context
- **Narrative** - Detailed explanation
- **Facts** - Key learnings as bullet points
- **Concepts** - Related tags and categories
- **Type** - Classification (decision, bugfix, feature, etc.)
- **Files** - Which files were read or modified

### Session Summaries

When Claude completes a response (triggering the Stop hook), a summary is automatically generated, including:

- **Request** - Your request
- **Investigated** - What Claude explored
- **Learned** - Key findings and insights
- **Completed** - What was accomplished
- **Next Steps** - What to do next

### Context Injection

When you start a new Claude Code session, the SessionStart hook:

1. Queries the database for recent observations in the project (default: 50)
2. Retrieves recent session summaries for context
3. Displays observations in a timeline with session markers
4. Shows full summary details (Investigated, Learned, Completed, Next Steps) **only if the summary was generated after the last observation**
5. Injects the formatted context into Claude's initial context

**Summary Display Logic:**

Full details of the most recent summary appear at the end of the context display **only if** the summary was generated after the most recent observation. This ensures you see summary details when the summary represents the latest state of the project, but not when new observations have been captured since the last summary.

For example:
- ✅ **Show Summary**: Last observation at 2:00 PM, summary generated at 2:05 PM → Summary details appear
- ❌ **Hide Summary**: Summary generated at 2:00 PM, new observation at 2:05 PM → Summary details hidden (stale)

This prevents showing stale summaries when new work has been captured but not yet summarized.

This means Claude "remembers" what happened in previous sessions!

## Manual Commands (Optional)

### Worker Management

v4.0+ automatically starts the worker on first session. The following manual commands are optional.

```bash
# Start worker service (optional - starts automatically)
npm run worker:start

# Stop worker service
npm run worker:stop

# Restart worker service
npm run worker:restart

# View worker logs
npm run worker:logs

# Check worker status
npm run worker:status
```

## How It Works

### Lifecycle Hooks

Claude-Mem uses 4 lifecycle hooks to integrate with Claude Code:

1. **SessionStart** - Inject context
2. **UserPromptSubmit** - Save user prompt
3. **PostToolUse** - Capture observations
4. **Stop** - Generate summary

These hooks are automatically triggered during Claude Code's normal workflow.

### Worker Service

The worker service runs in the background, handling:

- Observation extraction and classification
- Session summary generation
- Database storage and indexing
- Web viewer API

### Data Storage

All data is stored in `~/.claude-mem/`:
- Database: `claude-mem.db` (SQLite)
- Logs: `logs/worker-YYYY-MM-DD.log`
- Settings: `settings.json`

## Next Steps

- [MCP Search Tools](/usage/search-tools) - Query project history
- [Web Viewer](/usage/web-viewer) - Visual browsing of memory stream
- [Context Configuration](/usage/context-configuration) - Customize behavior
- [Architecture Overview](/architecture/overview) - Deep dive into system design