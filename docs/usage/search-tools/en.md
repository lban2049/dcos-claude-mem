# MCP Search Tools

Claude-mem provides persistent memory across sessions through **4 MCP tools** that follow a token-efficient **3-layer workflow pattern**.

## Overview

claude-mem uses a progressive disclosure approach instead of fetching all historical data upfront (expensive):

1. **Search** → Get compact index with IDs (~50-100 tokens per result)
2. **Timeline** → Get context around interesting results
3. **Get Observations** → Fetch full details only for filtered IDs

This achieves **approximately 10x token savings** compared to traditional RAG approaches.

## 3-Layer Workflow

### Layer 1: Search (Index)

First search to get a lightweight index of results:

```typescript
search(query="authentication bug", type="bugfix", limit=10)
```

**Returns**: Compact table with IDs, titles, dates, types
**Cost**: ~50-100 tokens per result
**Purpose**: Survey what exists before fetching details

### Layer 2: Timeline (Context)

Get chronological context around a specific observation:

```typescript
timeline(anchor=<observation_id>, depth_before=3, depth_after=3)
```

Or search and get timeline in one step:

```typescript
timeline(query="authentication", depth_before=2, depth_after=2)
```

**Returns**: Chronological view showing what happened before/after
**Cost**: Variable, depends on depth
**Purpose**: Understand narrative arc and context

### Layer 3: Get Observations (Details)

Fetch full details only for relevant observations:

```typescript
get_observations(ids=[123, 456, 789])
```

**Returns**: Complete observation details (narrative, facts, files, concepts)
**Cost**: ~500-1000 tokens per observation
**Purpose**: Deep dive into specific, validated items

### Why This Works

**Traditional Approach**:
- Fetch everything upfront: 20,000 tokens
- Relevance: ~10% (2,000 tokens actually useful)
- Waste: 18,000 tokens on irrelevant context

**3-Layer Approach**:
- Search index: 1,000 tokens (10 results)
- Timeline context: 500 tokens (around 2 key results)
- Get details: 1,500 tokens (3 observations)
- **Total: 3,000 tokens, 100% relevant**

<!-- afs:image id="three-layer-workflow" key="three-layer-search" desc="Diagram of the three-layer search workflow, showing progressive disclosure from search index to timeline context to full details, with token costs labeled for each layer" -->

## Available Tools

### `__IMPORTANT` - Workflow Documentation

Workflow documentation always visible to Claude, explaining the 3-layer pattern and best practices.

### `search` - Search Memory Index

Search the memory index using full-text query, filter by type/date/project.

**Parameters**:
- `query`: Search query (optional)
- `type`: Observation type (optional)
- `project`: Project name (optional)
- `since`: Start date (optional)
- `until`: End date (optional)
- `limit`: Maximum number of results (default: 10)

**Example**:
```typescript
search(query="authentication", type="bugfix", limit=5)
```

### `timeline` - Timeline Context

Get chronological context around a specific observation or query.

**Parameters**:
- `anchor`: Center observation ID (optional)
- `query`: Search query (optional, if anchor not provided)
- `depth_before`: Number of observations before (default: 3)
- `depth_after`: Number of observations after (default: 3)

**Example**:
```typescript
timeline(anchor=123, depth_before=2, depth_after=2)
timeline(query="database migration", depth_before=3, depth_after=3)
```

### `get_observations` - Get Observation Details

Fetch full observation details by ID (always batch multiple IDs).

**Parameters**:
- `ids`: Array of observation IDs

**Example**:
```typescript
get_observations(ids=[123, 456])
```

## Usage Examples

### Example 1: Investigating a Bug Fix

```typescript
// Step 1: Search index
search(query="authentication bug", type="bugfix", limit=10)

// Step 2: Review index, identify relevant IDs (e.g., #123, #456)

// Step 3: Get full details
get_observations(ids=[123, 456])
```

### Example 2: Understanding Feature Implementation

```typescript
// Step 1: Search for feature
search(query="user profile feature", type="feature", limit=5)

// Step 2: Get timeline context
timeline(anchor=789, depth_before=3, depth_after=1)

// Step 3: Get details for relevant observations
get_observations(ids=[788, 789, 790])
```

### Example 3: Reviewing Recent Work

```typescript
// Step 1: Search recent observations
search(limit=10)

// Step 2: Review index and select relevant items

// Step 3: Get details
get_observations(ids=[1001, 1002])
```

## Best Practices

1. **Always start with search**: Get the index instead of blindly fetching
2. **Use timeline for context**: Understand what happened around observations
3. **Batch fetch details**: Fetch multiple observations at once for efficiency
4. **Filter then fetch**: Don't fetch all details, only relevant ones
5. **Leverage type filtering**: Use types (bugfix, feature, decision) to narrow search

## Observation Types

- `decision` - Architectural decisions
- `bugfix` - Bug fixes
- `feature` - New feature implementations
- `refactor` - Code refactoring
- `discovery` - Learnings or insights
- `change` - General changes

## Next Steps

- [Web Viewer](/usage/web-viewer) - Visually browse memory streams
- [Progressive Disclosure](/core-concepts/progressive-disclosure) - Learn about the design philosophy
- [Architecture: Search](/architecture/search) - Deep dive into search implementation