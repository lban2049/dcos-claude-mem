# Core Concepts

Understand the key concepts and design philosophy of Claude-Mem to help you better use and optimize context management for AI agents.

## Main Concepts

### Persistent Memory

The core functionality of Claude-Mem is to provide cross-session persistent memory for Claude Code. After each session ends, the system will:
- Capture tool usage observations
- Generate semantic summaries
- Store information in a SQLite database
- Automatically inject relevant context at the start of the next session

This enables Claude to maintain knowledge continuity of the project even after a session ends or reconnects.

### Context Engineering

Context engineering is one of the core design philosophies of Claude-Mem. It focuses on how to curate and maintain the optimal set of tokens for AI agents to maximize the likelihood of desired outcomes.

**Core Principle**: Find the minimal high-signal token set that maximizes desired outcomes.

See [Context Engineering](/core-concepts/context-engineering) for details.

### Progressive Disclosure

Progressive disclosure is Claude-Mem's context bootstrapping strategy philosophy. It draws from human cognitive patterns: we don't memorize all information at once, but rather progressively load relevant context as needed.

**Key Features**:
- Maintain lightweight identifiers (file paths, queries, links)
- Dynamically load data at runtime
- Avoid context pollution
- Leverage metadata (filenames, folder structure, timestamps)
- Agent progressively discovers context

See [Progressive Disclosure](/core-concepts/progressive-disclosure) for details.

### Lifecycle Hooks

Claude-Mem uses 4 lifecycle hooks to integrate with Claude Code's session management:

1. **SessionStart** - Inject context when a session starts
2. **UserPromptSubmit** - Save user prompts
3. **PostToolUse** - Capture tool usage observations
4. **Stop** - Generate summaries when a session ends

These hooks integrate seamlessly into Claude Code's workflow without manual intervention.

See [Lifecycle Hooks](/architecture/hooks) for details.

## Next Steps

- [Context Engineering](/core-concepts/context-engineering) - Deep dive into the core principles of AI agent context optimization
- [Progressive Disclosure](/core-concepts/progressive-disclosure) - Learn about Claude-Mem's context bootstrapping strategy philosophy
- [Architecture Overview](/architecture/overview) - Understand system components and data flow