# System Overview

## System Components

Claude-Mem runs as a Claude Code plugin and consists of five core components:

1. **Plugin Hooks** - Capture lifecycle events (6 hook files)
2. **Smart Install** - Cached dependency checker (pre-hook script, runs before context-hook)
3. **Worker Service** - Handles observations + HTTP API via Claude Agent SDK (10 search endpoints)
4. **Database Layer** - Stores sessions and observations (SQLite + FTS5 + ChromaDB)
5. **mem-search Skill** - Skill-based search with progressive disclosure (v5.4.0+)
6. **Viewer UI** - Web-based real-time memory stream visualization

<!-- afs:image id="system-components" key="system-components" desc="System components diagram showing the architectural relationships between plugin hooks, worker service, database layer, MCP tools, and web viewer" -->

## Tech Stack

| Layer | Technology |
|------------------------|-------------------------------------------|
| **Language** | TypeScript (ES2022, ESNext modules) |
| **Runtime** | Node.js 18+ |
| **Database** | SQLite 3 with bun:sqlite driver |
| **Vector Store** | ChromaDB (optional, for semantic search) |
| **HTTP Server** | Express.js 4.18 |
| **Real-time** | Server-Sent Events (SSE) |
| **UI Framework** | React + TypeScript |
| **AI SDK** | @anthropic-ai/claude-agent-sdk |
| **Build Tool** | esbuild (TypeScript bundling) |
| **Process Manager** | Bun |
| **Testing** | Node.js built-in test runner |

## Data Flow

### Memory Pipeline

```
Hooks (stdin) → Database → Worker Service → SDK Processor → Database → Next Session Hook
```

1. **Input**: Claude Code sends tool execution data to hooks via stdin
2. **Storage**: Hooks write observations to SQLite database
3. **Processing**: Worker service reads observations, processes through SDK
4. **Output**: Processed summaries written back to database
5. **Retrieval**: Context hook for next session reads summaries from database

<!-- afs:image id="memory-pipeline" key="memory-pipeline" desc="Memory pipeline flowchart showing the complete flow from tool execution to database storage to next session retrieval" -->

### Search Pipeline

```
User Query → MCP Tool Invocation → HTTP API → SessionSearch Service → FTS5 Database → Search Results → Claude
```

1. **User Query**: User asks naturally: "What bugs did we fix?"
2. **MCP Tool Invocation**: Claude recognizes intent and invokes MCP search tool
3. **HTTP API**: MCP tool calls HTTP endpoint (e.g., `/api/search/observations`)
4. **SessionSearch**: Worker service queries FTS5 virtual table
5. **Formatting**: Results formatted and returned via MCP
6. **Return**: Claude presents formatted results to user

Uses 3-tier progressive disclosure: search → timeline → get_observations

## Session Lifecycle

<!-- afs:image id="session-lifecycle" key="session-lifecycle" desc="Session lifecycle diagram showing the complete flow from smart install pre-hook, session start, user prompt, tool execution to session end" -->

```
┌─────────────────────────────────────────────────────────────────┐
│ 0. Smart Install Pre-hook Triggered                            │
│    Check dependencies (cached), runs only on version change     │
│    Not a lifecycle hook - runs before context-hook starts      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 1. Session Start → Context Hook Triggered                      │
│    Start Bun worker if needed, inject context from previous    │
│    sessions (configurable number of observations)              │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 2. User Input Prompt → UserPromptSubmit Hook Triggered         │
│    Create session in database, save raw user prompt for FTS5   │
│    search                                                       │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 3. Claude Uses Tool → PostToolUse Hook Triggered               │
│    Capture tool execution details, queue for processing        │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 4. Claude Completes Response → Stop Hook Triggered             │
│    Generate session summary, update database                   │
└─────────────────────────────────────────────────────────────────┘
```

## Core Design Principles

1. **Progressive Disclosure**: Show index first, fetch details on demand
2. **Token Efficiency**: Minimize context consumption
3. **Autonomous Decision-making**: Agent controls retrieval
4. **Modularity**: Components are independent and replaceable
5. **Extensibility**: Support for plugins and extensions

## Next Steps

- [Architecture Evolution](/architecture/evolution) - Technical evolution from v3 to v5
- [Lifecycle Hooks](/architecture/hooks) - In-depth hook mechanism
- [Worker Service](/architecture/worker-service) - Worker implementation details
- [Database Design](/architecture/database) - Database schema and indexes
- [Search Architecture](/architecture/search) - Search system implementation