# Usage Guide

Claude-Mem is designed to work automatically without manual intervention. This guide will help you understand how to make the most of its features.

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

## Key Features

### Getting Started Tutorial

Learn how Claude-Mem works automatically in the background, including session lifecycle, observation capture, and context injection mechanisms.

See [Getting Started Tutorial](/usage/getting-started) for details.

### MCP Search Tools

Query project history memory using natural language. Claude-Mem provides 4 MCP tools that follow a token-efficient 3-tier workflow pattern.

See [MCP Search Tools](/usage/search-tools) for details.

### Web Viewer

Visualize and browse the memory stream in real-time at http://localhost:37777. The Web Viewer provides:
- Real-time memory stream
- Observation detail viewing
- Session summary browsing
- Settings management interface

See [Web Viewer](/usage/web-viewer) for details.

### Privacy Controls

Protect sensitive information using `<private>` tags. Claude-Mem provides a dual-tag privacy system ensuring sensitive content is not stored.

See [Privacy Controls](/usage/privacy-controls) for details.

### Context Configuration

Fine-tune context injection behavior through 11 configuration settings. Customize observation limits, session history depth, summary display, and more.

See [Context Configuration](/usage/context-configuration) for details.

### Multi-Project Management

Claude-Mem automatically recognizes and manages memory for multiple projects. Each project's context remains independent, avoiding confusion.

See [Multi-Project Management](/usage/multi-project) for details.

## Next Steps

- [Getting Started Tutorial](/usage/getting-started) - Deep dive into automatic operation mechanisms
- [MCP Search Tools](/usage/search-tools) - Learn how to query historical memory
- [Configuration Reference](/configuration) - Customize Claude-Mem behavior