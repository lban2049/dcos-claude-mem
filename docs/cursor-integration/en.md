# Cursor Integration

Use Claude-Mem in Cursor editor with persistent memory functionality.

## Overview

Claude-Mem can integrate with Cursor editor to provide persistent memory across sessions. Cursor hooks are similar to Claude Code hooks but optimized for Cursor's workflow.

## Installation

### Automatic Installation

```bash
cd ~/.claude/plugins/marketplaces/thedotmack
npm run cursor:install
```

This will automatically:
- Copy hook scripts to Cursor configuration directory
- Configure Cursor to use claude-mem hooks
- Start Worker service

### Manual Installation

1. Copy the `cursor-hooks/` directory to `~/.cursor/hooks/`
2. Configure Cursor settings to use hooks
3. Start Worker service

## Hook Scripts

Cursor integration provides the following hooks:

- **session-init.sh** - Session initialization
- **user-message.sh** - User message processing
- **save-observation.sh** - Save observation
- **session-summary.sh** - Session summary
- **context-inject.sh** - Context injection
- **save-file-edit.sh** - File edit save

## Features

- Automatically capture tool usage in Cursor
- Persistent memory across Cursor sessions
- Share database with Claude Code (optional)
- Web viewer support

## Configuration

Configure Cursor integration in `~/.claude-mem/settings.json`:

```json
{
  "cursor": {
    "enabled": true,
    "hooks_dir": "~/.cursor/hooks",
    "share_database": true
  }
}
```

## Usage

After installation, Cursor will automatically use claude-mem hooks. No manual intervention required.

## Uninstallation

```bash
npm run cursor:uninstall
```

## Check Status

```bash
npm run cursor:status
```

## Troubleshooting

### Hooks Not Triggering

Check if hook files are executable:

```bash
chmod +x ~/.cursor/hooks/*.sh
```

### Worker Not Running

Start Worker service:

```bash
npm run worker:start
```

## Next Steps

- [Quick Start](/quick-start) - Basic installation
- [Configuration Reference](/configuration) - Configuration options
- [Troubleshooting](/troubleshooting) - Common issues