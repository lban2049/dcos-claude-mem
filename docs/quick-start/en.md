# Quick Start

## Quick Installation

Install Claude-Mem directly from the plugin marketplace:

```bash
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

That's it! The plugin will automatically:
- Download pre-built binaries (no compilation needed)
- Install all dependencies (including SQLite binaries)
- Configure hooks for session lifecycle management
- Automatically start the Worker service on first session

Start a new Claude Code session and you'll see context from previous sessions load automatically.

## System Requirements

- **Node.js**: 18.0.0 or higher
- **Claude Code**: Latest version with plugin support
- **Bun**: JavaScript runtime and process manager (automatically installed if missing)
- **SQLite 3**: For persistent storage (built-in)

## Advanced Installation

For development or testing, you can clone and build from source:

### Clone and Build

```bash
# Clone the repository
git clone https://github.com/thedotmack/claude-mem.git
cd claude-mem

# Install dependencies
npm install

# Build hooks and Worker service
npm run build

# Worker service will start automatically on first Claude Code session
# Or start manually:
npm run worker:start

# Verify Worker is running
npm run worker:status
```

### Post-Installation Verification

#### 1. Automatic Dependency Installation

Dependencies are installed automatically during plugin installation. The SessionStart hook also ensures dependencies are up-to-date at the start of each session (this process is fast and idempotent). Cross-platform support for Windows, macOS, and Linux.

#### 2. Verify Plugin Installation

Check if hooks are configured in Claude Code:
```bash
cat plugin/hooks/hooks.json
```

#### 3. Data Directory Location

Data is stored in `~/.claude-mem/`:
- Database: `~/.claude-mem/claude-mem.db`
- PID file: `~/.claude-mem/.worker.pid`
- Port file: `~/.claude-mem/.worker.port`
- Logs: `~/.claude-mem/logs/worker-YYYY-MM-DD.log`
- Settings: `~/.claude-mem/settings.json`

Override with environment variable:
```bash
export CLAUDE_MEM_DATA_DIR=/custom/path
```

#### 4. View Worker Logs

```bash
npm run worker:logs
```

#### 5. Test Context Retrieval

```bash
npm run test:context
```

## Upgrading

Updates through the plugin marketplace are automatic. Major changes in recent versions:

**v7.1.0**: Native Bun process management replaces PM2. Automatic migration on first hook trigger.

**v7.0.0+**: 11 configuration settings, dual-tag privacy system.

**v5.4.0+**: Skill-based search replaces MCP tools, saving approximately 2,250 tokens per session.

See [CHANGELOG](https://github.com/thedotmack/claude-mem/blob/main/CHANGELOG.md) for complete version history.

## Next Steps

- [Getting Started Guide](/usage/getting-started) - Learn how Claude-Mem works automatically
- [MCP Search Tools](/usage/search-tools) - Query project history memory
- [Configuration Reference](/configuration) - Customize Claude-Mem behavior
- [Architecture Overview](/architecture/overview) - Understand system design