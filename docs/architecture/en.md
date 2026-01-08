# Architecture Design

Claude-Mem adopts a modular architecture composed of lifecycle hooks, Worker service, database, and search system.

<!-- afs:image id="architecture-overview" key="claude-mem-arch" desc="Claude-Mem system architecture diagram showing the relationships and data flow between lifecycle hooks, Worker service, SQLite database, Chroma vector database, and Web viewer" -->

## Core Components

### Lifecycle Hooks

4 lifecycle hooks integrate with Claude Code's session management:

1. **SessionStart** - Inject context when session starts
2. **UserPromptSubmit** - Save user prompts
3. **PostToolUse** - Capture tool use observations
4. **Stop** - Generate summary when session ends

See [Lifecycle Hooks](/architecture/hooks) for details.

### Worker Service

HTTP API service runs on port 37777, managed by Bun. Provides:

- REST API endpoints
- Web viewer interface
- Observation processing and classification
- Session summary generation

See [Worker Service](/architecture/worker-service) for details.

### SQLite Database

Persistent storage using SQLite, supporting:

- Session, observation, and summary storage
- FTS5 full-text search
- Efficient indexing and querying

See [Database Design](/architecture/database) for details.

### Chroma Vector Database

Hybrid search system combining:

- Semantic search (vector embeddings)
- Keyword search (FTS5)
- Intelligent context retrieval

See [Search Architecture](/architecture/search) for details.

## Data Flow

<!-- afs:image id="data-flow-diagram" key="data-flow" desc="Data flow diagram showing the complete data flow from tool use capture, observation storage, processing extraction, search indexing to context injection" -->

1. **Capture**: PostToolUse hook captures tool usage
2. **Store**: Observations stored in SQLite database
3. **Process**: Worker service extracts semantic information
4. **Index**: Update FTS5 and vector indexes
5. **Retrieve**: SessionStart hook queries and injects context

## Design Principles

- **Progressive Disclosure**: Show index first, fetch details on demand
- **Token Efficiency**: Minimize context consumption
- **Autonomous Decision**: Agent controls retrieval
- **Modularity**: Components are independent and replaceable
- **Extensibility**: Support for plugins and extensions

## Next Steps

- [System Overview](/architecture/overview) - Detailed component descriptions
- [Architecture Evolution](/architecture/evolution) - Evolution from v3 to v5
- [Lifecycle Hooks](/architecture/hooks) - In-depth hook mechanisms
- [Worker Service](/architecture/worker-service) - Worker implementation details
- [Database Design](/architecture/database) - Database schema
- [Search Architecture](/architecture/search) - Search system implementation