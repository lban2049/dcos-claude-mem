# 搜索架构

Claude-Mem 实现混合搜索系统，结合 FTS5 全文搜索和 Chroma 向量数据库的语义搜索。

## 搜索策略

### FTS5 全文搜索

**用途**：关键词和短语搜索

**优势**：
- 快速（毫秒级）
- 精确匹配
- 低内存占用
- 内置 SQLite

**示例**：
```sql
SELECT * FROM observations_fts
WHERE observations_fts MATCH 'authentication bug'
ORDER BY rank;
```

### Chroma 向量搜索（可选）

**用途**：语义相似度搜索

**优势**：
- 理解语义
- 跨语言搜索
- 模糊匹配
- 上下文感知

**示例**：
```python
results = collection.query(
    query_texts=["login problem"],
    n_results=10
)
```

## 混合搜索流程

<!-- afs:image id="hybrid-search" key="hybrid-search" desc="混合搜索流程图，展示 FTS5 关键词搜索和 Chroma 语义搜索的组合策略和结果合并" -->

```
用户查询
    ↓
├─ FTS5 搜索（关键词）
│      ↓
│  关键词结果
│      ↓
└─ Chroma 搜索（语义）
       ↓
   语义结果
       ↓
   合并 & 排序
       ↓
   返回Top-K
```

## 搜索类型

### 1. 观察搜索

在所有观察中搜索：

```typescript
search({
  query: "authentication bug",
  type: "bugfix",
  limit: 10
})
```

### 2. 时间线搜索

获取时间顺序上下文：

```typescript
timeline({
  anchor: 123,
  depth_before: 3,
  depth_after: 3
})
```

### 3. 文件搜索

按文件路径过滤：

```typescript
search({
  files: ["src/auth.ts"],
  limit: 5
})
```

### 4. 类型搜索

按观察类型过滤：

```typescript
search({
  type: "decision",
  limit: 10
})
```

## 排序和排名

### FTS5 排名

使用 BM25 算法：

```sql
ORDER BY rank
```

### 向量相似度

使用余弦相似度：

```python
cosine_similarity(query_vector, doc_vector)
```

### 混合排名

结合两种分数：

```typescript
final_score = 0.7 * fts5_score + 0.3 * vector_score
```

## 性能优化

1. **缓存**：缓存常见查询
2. **批量查询**：合并多个搜索请求
3. **索引优化**：定期 VACUUM 和 ANALYZE
4. **向量量化**：减少向量存储大小

## 搜索示例

### 示例 1：调试问题

```typescript
// 搜索相关问题
search({
  query: "timeout error",
  type: "bugfix",
  limit: 5
})

// 获取上下文
timeline({
  query: "timeout error",
  depth_before: 2,
  depth_after: 2
})
```

### 示例 2：功能回顾

```typescript
// 搜索功能实现
search({
  query: "user authentication",
  type: "feature",
  limit: 10
})

// 获取详情
get_observations({
  ids: [123, 124, 125]
})
```

## 下一步

- [MCP 搜索工具](/usage/search-tools) - 使用搜索功能
- [数据库设计](/architecture/database) - 数据存储结构
- [渐进式披露](/core-concepts/progressive-disclosure) - 搜索策略哲学
