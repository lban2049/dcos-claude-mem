# Development Guide

A complete guide to building, testing, and contributing to Claude-Mem.

## Development Environment Setup

### Prerequisites

- Node.js 18.0.0 or higher
- Bun 1.0.0 or higher
- Git

### Clone the Repository

```bash
git clone https://github.com/thedotmack/claude-mem.git
cd claude-mem
```

### Install Dependencies

```bash
npm install
```

### Build the Project

```bash
npm run build
```

This will:
- Compile TypeScript to JavaScript
- Bundle hook scripts using esbuild
- Generate the `dist/` directory

## Project Structure

```
claude-mem/
├── src/                    # Source code
│   ├── hooks/              # Lifecycle hooks
│   ├── services/           # Worker services
│   ├── types/              # TypeScript types
│   └── utils/              # Utility functions
├── plugin/                 # Plugin files
│   ├── hooks/              # Hook configurations
│   ├── scripts/            # Worker scripts
│   └── ui/                 # Web viewer UI
├── tests/                  # Test files
├── docs/                   # Documentation
├── scripts/                # Build scripts
└── dist/                   # Compiled output
```

## Development Workflow

### 1. Build

```bash
npm run build
```

### 2. Sync to Plugin Marketplace

```bash
npm run sync-marketplace
```

This copies the built files to the Claude Code plugin directory.

### 3. Restart Worker

```bash
npm run worker:restart
```

### 4. View Logs

```bash
npm run worker:logs
```

Or monitor in real-time:

```bash
npm run worker:tail
```

## Testing

### Run All Tests

```bash
npm test
```

### Run Specific Tests

```bash
# SQLite tests
npm run test:sqlite

# Agent tests
npm run test:agents

# Search tests
npm run test:search

# Context tests
npm run test:context
```

### Writing Tests

Tests use the Node.js built-in test runner:

```typescript
import { test } from 'node:test';
import assert from 'node:assert';

test('should process observation', async () => {
  const result = await processObservation(data);
  assert.strictEqual(result.type, 'bugfix');
});
```

## Debugging

### Enable Debug Logs

In `settings.json`:

```json
{
  "log_level": "debug"
}
```

### Debug with VS Code

`.vscode/launch.json`:

```json
{
  "type": "node",
  "request": "launch",
  "name": "Debug Worker",
  "program": "${workspaceFolder}/plugin/scripts/worker-service.cjs",
  "args": ["start"]
}
```

### Debug Hooks

Add console.log to hook scripts, and logs will appear in the Claude Code output.

## Contributing Guidelines

### 1. Fork the Repository

Fork https://github.com/thedotmack/claude-mem on GitHub

### 2. Create a Feature Branch

```bash
git checkout -b feature/my-new-feature
```

### 3. Make Changes

- Write clear code
- Add tests
- Update documentation

### 4. Commit Changes

```bash
git add .
git commit -m "feat: add new feature"
```

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.

### 5. Push to Fork

```bash
git push origin feature/my-new-feature
```

### 6. Create a Pull Request

Create a Pull Request on GitHub with a detailed description of your changes.

## Code Style

### TypeScript

- Use ES2022 syntax
- Enable strict mode
- Use meaningful variable names
- Add JSDoc comments

### Formatting

The project uses prettier (if configured):

```bash
npm run format
```

## Release Process

### 1. Update Version

```bash
npm version patch  # or minor or major
```

### 2. Generate Changelog

```bash
npm run changelog:generate
```

### 3. Push Tags

```bash
git push && git push --tags
```

### 4. GitHub Release

Created automatically via GitHub Actions.

## Common Development Tasks

### Adding a New Hook

1. Create a new hook file in `src/hooks/`
2. Register it in `plugin/hooks/hooks.json`
3. Build and test

### Adding a New API Endpoint

1. Add route handler in `src/services/`
2. Register route in Express application
3. Add tests

### Adding a New Observation Type

1. Update type definitions in `src/types/`
2. Add type handling in processing logic
3. Update documentation

## Resources

- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk)
- [SQLite FTS5](https://www.sqlite.org/fts5.html)
- [Bun Documentation](https://bun.sh/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

## Next Steps

- [Architecture Overview](/architecture/overview) - Understand system design
- [Troubleshooting](/troubleshooting) - Resolve development issues
- [Configuration Reference](/configuration) - Configuration options