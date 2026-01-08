# Troubleshooting

Diagnosis and solutions for common issues.

## Common Issues

### Worker Service Not Running

**Symptoms**: Context not injected, search not working

**Diagnosis**:

```bash
npm run worker:status
```

**Solution**:

```bash
# Start Worker
npm run worker:start

# Or restart
npm run worker:restart
```

### Hooks Not Triggering

**Symptoms**: Observations not being captured

**Diagnosis**:

Check hook configuration:

```bash
cat plugin/hooks/hooks.json
```

**Solution**:

1. Ensure hook files exist in `dist/hooks/`
2. Rebuild: `npm run build`
3. Sync to plugin marketplace: `npm run sync-marketplace`

### Database Lock Error

**Symptoms**: `database is locked` error

**Diagnosis**:

```bash
# Check for multiple Worker instances
ps aux | grep worker-service
```

**Solution**:

```bash
# Stop all Workers
npm run worker:stop

# Wait a few seconds
sleep 3

# Restart
npm run worker:start
```

### Stale Context

**Symptoms**: Seeing old context instead of latest

**Diagnosis**:

Check recent observations:

```bash
sqlite3 ~/.claude-mem/claude-mem.db "SELECT * FROM observations ORDER BY timestamp DESC LIMIT 5;"
```

**Solution**:

1. Ensure Stop hook is triggering properly
2. Check Worker logs: `npm run worker:logs`
3. Manually trigger summary generation (if needed)

### Web Viewer Inaccessible

**Symptoms**: http://localhost:37777 won't open

**Diagnosis**:

```bash
# Check if port is in use
lsof -i :37777
```

**Solution**:

1. Ensure Worker is running
2. Check firewall settings
3. Try changing the port (in `settings.json`)

### High Memory Usage

**Symptoms**: Worker consuming excessive memory

**Diagnosis**:

```bash
# Check database size
du -h ~/.claude-mem/claude-mem.db

# Check process memory
ps aux | grep worker-service
```

**Solution**:

1. Clean old data:
   ```bash
   sqlite3 ~/.claude-mem/claude-mem.db "DELETE FROM observations WHERE timestamp < strftime('%s', 'now', '-30 days');"
   ```

2. VACUUM database:
   ```bash
   sqlite3 ~/.claude-mem/claude-mem.db "VACUUM;"
   ```

3. Restart Worker:
   ```bash
   npm run worker:restart
   ```

### Search Returns No Results

**Symptoms**: MCP search tool returns empty results

**Diagnosis**:

```bash
# Check observation count
sqlite3 ~/.claude-mem/claude-mem.db "SELECT COUNT(*) FROM observations;"

# Check FTS5 index
sqlite3 ~/.claude-mem/claude-mem.db "SELECT COUNT(*) FROM observations_fts;"
```

**Solution**:

1. Rebuild FTS5 index:
   ```bash
   sqlite3 ~/.claude-mem/claude-mem.db "INSERT INTO observations_fts(observations_fts) VALUES('rebuild');"
   ```

2. Verify search query: Ensure query syntax is correct

### Windows-Specific Issues

**Symptoms**: Hooks fail on Windows

**Diagnosis**:

Check log files: `%USERPROFILE%\.claude-mem\logs\`

**Solution**:

1. Ensure using Windows-compatible paths
2. Use PowerShell scripts instead of Bash scripts
3. Check file permissions

## Debugging Tools

### View Logs

```bash
# Last 50 lines
npm run worker:logs

# Real-time monitoring
npm run worker:tail

# Specific date
tail -f ~/.claude-mem/logs/worker-2025-01-08.log
```

### Inspect Database

```bash
# Open database
sqlite3 ~/.claude-mem/claude-mem.db

# Query sessions
SELECT * FROM sessions ORDER BY started_at DESC LIMIT 10;

# Query observations
SELECT * FROM observations ORDER BY timestamp DESC LIMIT 10;
```

### Test Hooks

Manually trigger hooks to test:

```bash
# Test context hook
node dist/hooks/context-hook.js
```

## Reporting Bugs

If issues persist, use the automated bug report tool:

```bash
cd ~/.claude/plugins/marketplaces/thedotmack
npm run bug-report
```

This will generate a comprehensive report containing:
- System information
- Claude-Mem version
- Worker status
- Recent logs
- Database statistics

Submit the report on GitHub: https://github.com/thedotmack/claude-mem/issues

## Getting Help

- **GitHub Issues**: https://github.com/thedotmack/claude-mem/issues
- **Documentation**: https://docs.claude-mem.ai
- **Discord**: (if available)

## Next Steps

- [Configuration Reference](/configuration) - Adjust settings
- [Development Guide](/development) - Deep debugging
- [Architecture Overview](/architecture/overview) - Understand the system