# Beta Features

Claude-Mem provides a beta channel containing experimental features such as Endless Mode.

## Beta Channel

Toggle between stable and beta versions via the Web Viewer at http://localhost:37777 → Settings.

## Endless Mode

**Status**: Experimental

**Description**: A biomimetic memory architecture for extended conversations. Endless Mode allows Claude to maintain coherence across very long sessions.

### How It Works

1. **Hierarchical Memory**: Organizes memory into multiple layers
2. **Selective Retention**: Keeps key information, discards redundant content
3. **Dynamic Compression**: Automatically compresses based on context window usage

### Activating Endless Mode

```json
{
  "experimental": {
    "endless_mode": true
  }
}
```

### Use Cases

- Long development sessions spanning multiple hours
- Complex refactoring tasks
- In-depth research and analysis

### Limitations

- May increase latency
- Still under active development
- API may change

## Other Experimental Features

### Multi-Mode Support

Switch between different workflows (code, email research, casual):

```json
{
  "experimental": {
    "mode_system": true
  }
}
```

### Multilingual Mode

Support for memory and summarization in 28 languages:

```json
{
  "experimental": {
    "multilingual": true,
    "language": "es"
  }
}
```

## Feedback and Reporting

If you try beta features, please provide feedback via:

- GitHub Issues: https://github.com/thedotmack/claude-mem/issues
- Use the "Feedback" button in the Web Viewer

## Version Switching

### View Current Version

```bash
npm run worker:status
```

### Switch to Beta

Via the Web Viewer interface or:

```bash
/plugin install claude-mem@beta
```

### Roll Back to Stable

```bash
/plugin install claude-mem@stable
```

## Cautions

⚠️ **Warning**: Beta features may be unstable and may be changed or removed without notice.

It is recommended to test beta features on non-critical projects.

## Next Steps

- [Configuration Reference](/configuration) - Configure experimental features
- [Development Guide](/development) - Contribute beta features
- [Troubleshooting](/troubleshooting) - Resolve beta issues