# 検索アーキテクチャ

Claude-Mem は、FTS5 全文検索と Chroma ベクトルデータベースのセマンティック検索を組み合わせたハイブリッド検索システムを実装しています。

## 検索戦略

### FTS5 全文検索

**用途**：キーワードとフレーズ検索

**利点**：
- 高速（ミリ秒単位）
- 正確な一致
- 低メモリ使用量
- SQLite に組み込み

**例**：
```sql
SELECT * FROM observations_fts
WHERE observations_fts MATCH 'authentication bug'
ORDER BY rank;
```

### Chroma ベクトル検索（オプション）

**用途**：セマンティック類似度検索

**利点**：
- 意味を理解
- 言語横断検索
- あいまい一致
- コンテキスト認識

**例**：
```python
results = collection.query(
    query_texts=["login problem"],
    n_results=10
)
```

## ハイブリッド検索フロー

<!-- afs:image id="hybrid-search" key="hybrid-search" desc="混合搜索流程图，展示 FTS5 关键词搜索和 Chroma 语义搜索的组合策略和结果合并" -->

```
ユーザークエリ
    ↓
├─ FTS5 検索（キーワード）
│      ↓
│  キーワード結果
│      ↓
└─ Chroma 検索（セマンティック）
       ↓
   セマンティック結果
       ↓
   マージ & ソート
       ↓
   Top-K を返す
```

## 検索タイプ

### 1. オブザベーション検索

すべてのオブザベーションから検索：

```typescript
search({
  query: "authentication bug",
  type: "bugfix",
  limit: 10
})
```

### 2. タイムライン検索

時系列コンテキストを取得：

```typescript
timeline({
  anchor: 123,
  depth_before: 3,
  depth_after: 3
})
```

### 3. ファイル検索

ファイルパスでフィルタリング：

```typescript
search({
  files: ["src/auth.ts"],
  limit: 5
})
```

### 4. タイプ検索

オブザベーションタイプでフィルタリング：

```typescript
search({
  type: "decision",
  limit: 10
})
```

## ソートとランキング

### FTS5 ランキング

BM25 アルゴリズムを使用：

```sql
ORDER BY rank
```

### ベクトル類似度

コサイン類似度を使用：

```python
cosine_similarity(query_vector, doc_vector)
```

### ハイブリッドランキング

2 つのスコアを組み合わせ：

```typescript
final_score = 0.7 * fts5_score + 0.3 * vector_score
```

## パフォーマンス最適化

1. **キャッシング**：一般的なクエリをキャッシュ
2. **バッチクエリ**：複数の検索リクエストをマージ
3. **インデックス最適化**：定期的に VACUUM と ANALYZE を実行
4. **ベクトル量子化**：ベクトルストレージサイズを削減

## 検索例

### 例 1：デバッグ問題

```typescript
// 関連する問題を検索
search({
  query: "timeout error",
  type: "bugfix",
  limit: 5
})

// コンテキストを取得
timeline({
  query: "timeout error",
  depth_before: 2,
  depth_after: 2
})
```

### 例 2：機能レビュー

```typescript
// 機能実装を検索
search({
  query: "user authentication",
  type: "feature",
  limit: 10
})

// 詳細を取得
get_observations({
  ids: [123, 124, 125]
})
```

## 次のステップ

- [MCP 検索ツール](/usage/search-tools) - 検索機能の使用
- [データベース設計](/architecture/database) - データストレージ構造
- [プログレッシブディスクロージャ](/core-concepts/progressive-disclosure) - 検索戦略の哲学