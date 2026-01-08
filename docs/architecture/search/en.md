# Search Architecture

Claude-Mem implements a hybrid search system that combines FTS5 full-text search with semantic search from the Chroma vector database.

## Search Strategies

### FTS5 Full-Text Search

**Use Case**: Keyword and phrase search

**Advantages**:
- Fast (millisecond-level)
- Exact matching
- Low memory footprint
- Built into SQLite

**Example**:
```sql
SELECT * FROM observations_fts
WHERE observations_fts MATCH 'authentication bug'
ORDER BY rank;
```

### Chroma Vector Search (Optional)

**Use Case**: Semantic similarity search

**Advantages**:
- Understands semantics
- Cross-language search
- Fuzzy matching
- Context-aware

**Example**:
```python
results = collection.query(
    query_texts=["login problem"],
    n_results=10
)
```

## Hybrid Search Flow

<!-- afs:image id="hybrid-search" key="hybrid-search" desc="混合搜索流程图,展示 FTS5 关键词搜索和 Chroma 语义搜索的组合策略和结果合并" -->

```
User Query
    ↓
├─ FTS5 Search (Keywords)
│      ↓
│  Keyword Results
│      ↓
└─ Chroma Search (Semantic)
       ↓
   Semantic Results
       ↓
   Merge & Sort
       ↓
   Return Top-K
```

## Search Types

### 1. Observation Search

Search across all observations:

```typescript
search({
  query: "authentication bug",
  type: "bugfix",
  limit: 10
})
```

### 2. Timeline Search

Get chronological context:

```typescript
timeline({
  anchor: 123,
  depth_before: 3,
  depth_after: 3
})
```

### 3. File Search

Filter by file path:

```typescript
search({
  files: ["src/auth.ts"],
  limit: 5
})
```

### 4. Type Search

Filter by observation type:

```typescript
search({
  type: "decision",
  limit: 10
})
```

## Sorting and Ranking

### FTS5 Ranking

Uses BM25 algorithm:

```sql
ORDER BY rank
```

### Vector Similarity

Uses cosine similarity:

```python
cosine_similarity(query_vector, doc_vector)
```

### Hybrid Ranking

Combines both scores:

```typescript
final_score = 0.7 * fts5_score + 0.3 * vector_score
```

## Performance Optimization

1. **Caching**: Cache common queries
2. **Batch Queries**: Merge multiple search requests
3. **Index Optimization**: Regular VACUUM and ANALYZE
4. **Vector Quantization**: Reduce vector storage size

## Search Examples

### Example 1: Debugging Issues

```typescript
// Search for related issues
search({
  query: "timeout error",
  type: "bugfix",
  limit: 5
})

// Get context
timeline({
  query: "timeout error",
  depth_before: 2,
  depth_after: 2
})
```

### Example 2: Feature Review

```typescript
// Search for feature implementations
search({
  query: "user authentication",
  type: "feature",
  limit: 10
})

// Get details
get_observations({
  ids: [123, 124, 125]
})
```

## Next Steps

- [MCP Search Tools](/usage/search-tools) - Using search functionality
- [Database Design](/architecture/database) - Data storage structure
- [Progressive Disclosure](/core-concepts/progressive-disclosure) - Search strategy philosophy