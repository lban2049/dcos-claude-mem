# Claude-Mem

**Persistent Memory Compression System Built for Claude Code**

Claude-Mem seamlessly preserves context across sessions by automatically capturing tool usage observations, generating semantic summaries, and making them available for future sessions. This enables Claude to maintain knowledge continuity about projects even after sessions end or reconnect.

![Claude-Mem Preview](../../sources/claude-mem/docs/public/cm-preview.gif)

## Quick Start

Start a new Claude Code session in your terminal and enter the following commands:

```bash
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

Restart Claude Code. Context from previous sessions will automatically appear in new sessions.

## Core Features

- 🧠 **Persistent Memory** - Context is preserved across sessions
- 📁 **Folder Context** - Automatically generates `CLAUDE.md` in project folders with activity timeline
- 🌐 **Multilingual Mode** - Supports 28 languages (Spanish, Chinese, French, Japanese, etc.)
- 🎭 **Mode System** - Switch between different workflows (code, email investigation, casual)
- 🔍 **MCP Search Tool** - Query project history using natural language
- 🌐 **Web Viewer Interface** - Visualize memory streams in real-time at http://localhost:37777
- 🔒 **Privacy Controls** - Exclude sensitive content from storage using `<private>` tags
- ⚙️ **Context Configuration** - Fine-grained control over injected context content
- 🤖 **Automatic Operation** - No manual intervention required
- 📊 **FTS5 Search** - Fast full-text search of observation records
- 🔗 **References** - Reference past observations using IDs

## How It Works

<!-- afs:image id="workflow-diagram" key="claude-mem-workflow" desc="Claude-Mem workflow diagram showing the complete flow from session start, user prompts, tool execution, worker processing to session end" -->

**Data Flow:**

1. **Session Start** → Inject context from the last 10 sessions
2. **User Prompt** → Create session, save user prompt
3. **Tool Execution** → Capture observations (read, write operations, etc.)
4. **Worker Processing** → Extract learnings via Claude Agent SDK
5. **Session End** → Generate summary, prepare for next session use

**Core Components:**

1. **4 Lifecycle Hooks** - SessionStart, UserPromptSubmit, PostToolUse, Stop
2. **Smart Installation** - Cached dependency checker (pre-hook script)
3. **Worker Service** - HTTP API on port 37777, managed by Bun
4. **SQLite Database** - Stores sessions, observations, summaries with FTS5 full-text search support
5. **MCP Search Tool** - Query historical context using natural language
6. **Web Viewer Interface** - Real-time visualization via SSE and infinite scroll

See [Architecture Overview](/architecture/overview) for details.

## System Requirements

- **Node.js**: 18.0.0 or higher
- **Claude Code**: Latest version with plugin support
- **Bun**: JavaScript runtime and process manager (auto-installed if missing)
- **SQLite 3**: For persistent storage (built-in)

## Latest Changes

**v9.0.0 - Real-time Context:**
- **Folder Context Files**: Automatically generates `CLAUDE.md` in project folders with activity timeline
- **Worktree Support**: Unified context from parent repository and git worktrees
- **Configurable Observation Limits**: Control the number of observations displayed in context
- **Windows Fixes**: Resolved IPC detection and hook execution issues
- **Auto-creation of Settings**: Automatically creates `settings.json` on first run
- **MCP Tool Naming**: Updated from "mem-search skill" to "MCP tool" terminology

**v7.1.0 - Bun Migration:**
- Replaced PM2 with native Bun process management
- Switched from better-sqlite3 to bun:sqlite for faster database access
- Simplified cross-platform support

**v7.0.0 - Context Configuration:**
- 11 settings for fine-grained control over context injection
- Dual-tag privacy system (`<private>` tags)

## Next Steps

- [Quick Start](/quick-start) - Installation and first use guide
- [Getting Started](/usage/getting-started) - Learn how Claude-Mem works automatically
- [MCP Search Tool](/usage/search-tools) - Query project history memories
- [Architecture Overview](/architecture/overview) - Deep dive into system design