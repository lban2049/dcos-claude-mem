# Architectural Evolution

Claude-Mem has undergone several significant architectural transformations from v3 to the current version, with each iteration focused on improving efficiency, reliability, and maintainability.

## v3.0 - Initial Architecture

**Key Features**:
- Basic lifecycle hooks
- PM2 process management
- better-sqlite3 database driver
- Traditional RAG approach (preload all context)

**Issues**:
- High token consumption (~35,000 tokens per session)
- Severe context pollution
- PM2 cross-platform issues

## v5.0 - Progressive Disclosure

**Major Changes**:
- Introduced progressive disclosure pattern
- MCP search tools replace preloading
- 3-tier workflow (index → timeline → details)

**Results**:
- 97.4% reduction in token consumption (from 35,000 to 920)
- Context relevance improved to 100%
- Better user experience

<!-- afs:image id="v3-vs-v5-comparison" key="v3-v5-compare" desc="v3 and v5 architecture comparison diagram, showing token consumption and relevance differences between traditional RAG and progressive disclosure" -->

## v7.0 - Context Configuration

**New Features**:
- 11 configuration settings
- Dual-tag privacy system
- Fine-grained control over context injection

**Improvements**:
- User-customizable behavior
- Better privacy protection
- Flexible observation filtering

## v7.1 - Bun Migration

**Technical Migration**:
- Migrated from PM2 to native Bun process management
- Switched from better-sqlite3 to bun:sqlite
- Simplified dependencies and cross-platform support

**Benefits**:
- Faster database access
- Simpler deployment
- Better Windows support

## v9.0 - Real-time Context

**New Features**:
- Folder context files (CLAUDE.md)
- Worktree support
- Configurable observation limits
- Windows fixes

**Improvements**:
- Auto-generated project context
- Unified worktree memory
- Better cross-platform stability

## Design Evolution

### Token Efficiency Evolution

| Version | Method | Tokens / Session | Relevance |
|---------|-----------------|-----------------|------------|
| v3.0 | Traditional RAG | 35,000 | 6% |
| v5.0 | Progressive Disclosure | 920 | 100% |
| v7.0 | Configuration Optimization | 500-1,500 | 100% |

### Architecture Complexity

- **v3.0**: Monolithic architecture, tightly coupled
- **v5.0**: Modular, introduced MCP tool layer
- **v7.0**: Configurable, plugin-based design
- **v9.0**: Multi-project support, enhanced extensibility

## Next Steps

- [Progressive Disclosure](/core-concepts/progressive-disclosure) - Learn about v5.0's core innovation
- [System Overview](/architecture/overview) - Current architecture details
- [Lifecycle Hooks](/architecture/hooks) - Hook mechanism evolution