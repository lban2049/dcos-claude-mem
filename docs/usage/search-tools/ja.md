# MCP 検索ツール

Claude-mem は **4つの MCP ツール**を通じてセッション間で永続的なメモリを提供し、これらのツールはトークン効率的な **3層ワークフローパターン**に従います。

## 概要

claude-mem は、すべての履歴データを事前に取得する(高コスト)のではなく、段階的開示アプローチを使用します:

1. **Search** → ID付きのコンパクトなインデックスを取得(結果あたり ~50-100トークン)
2. **Timeline** → 興味深い結果周辺のコンテキストを取得
3. **Get Observations** → フィルタリングされた ID に対してのみ完全な詳細を取得

これにより、従来の RAG アプローチと比較して **約10倍のトークン削減**を実現します。

## 3層ワークフロー

### 第1層: Search(インデックス)

まず検索を行い、結果の軽量インデックスを取得します:

```typescript
search(query="authentication bug", type="bugfix", limit=10)
```

**返り値**: ID、タイトル、日付、タイプを含むコンパクトなテーブル
**コスト**: 結果あたり ~50-100トークン
**目的**: 詳細を取得する前に何が存在するかを調査

### 第2層: Timeline(コンテキスト)

特定の観察の周辺の時系列コンテキストを取得します:

```typescript
timeline(anchor=<observation_id>, depth_before=3, depth_after=3)
```

または一度に検索とタイムライン取得を行います:

```typescript
timeline(query="authentication", depth_before=2, depth_after=2)
```

**返り値**: 前後に何が起きたかを示す時系列ビュー
**コスト**: 深度に応じて可変
**目的**: ナラティブアークとコンテキストを理解

### 第3層: Get Observations(詳細)

関連する観察に対してのみ完全な詳細を取得します:

```typescript
get_observations(ids=[123, 456, 789])
```

**返り値**: 完全な観察詳細(ナラティブ、事実、ファイル、概念)
**コスト**: 観察あたり ~500-1000トークン
**目的**: 特定の検証済み項目を深く理解

### なぜ効果的か

**従来のアプローチ**:
- すべてを事前に取得: 20,000トークン
- 関連性: ~10%(実際に有用なのは2,000トークン)
- 無駄: 18,000トークンが無関係なコンテキストに

**3層アプローチ**:
- 検索インデックス: 1,000トークン(10件の結果)
- タイムラインコンテキスト: 500トークン(2つの重要な結果周辺)
- 詳細取得: 1,500トークン(3つの観察)
- **合計: 3,000トークン、100%関連**

<!-- afs:image id="three-layer-workflow" key="three-layer-search" desc="三層搜索工作流程图，展示从搜索索引到时间线上下文再到完整详情的渐进式披露过程，并标注每层的 token 成本" -->

## 利用可能なツール

### `__IMPORTANT` - ワークフロードキュメント

常に Claude に表示されるワークフロードキュメントで、3層パターンとベストプラクティスを説明します。

### `search` - メモリインデックスを検索

全文クエリを使用してメモリインデックスを検索し、タイプ/日付/プロジェクトでフィルタリングします。

**パラメータ**:
- `query`: 検索クエリ(オプション)
- `type`: 観察タイプ(オプション)
- `project`: プロジェクト名(オプション)
- `since`: 開始日(オプション)
- `until`: 終了日(オプション)
- `limit`: 最大結果数(デフォルト: 10)

**例**:
```typescript
search(query="authentication", type="bugfix", limit=5)
```

### `timeline` - タイムラインコンテキスト

特定の観察またはクエリ周辺の時系列コンテキストを取得します。

**パラメータ**:
- `anchor`: 中心となる観察 ID(オプション)
- `query`: 検索クエリ(オプション、anchor が未指定の場合)
- `depth_before`: 前の観察数(デフォルト: 3)
- `depth_after`: 後の観察数(デフォルト: 3)

**例**:
```typescript
timeline(anchor=123, depth_before=2, depth_after=2)
timeline(query="database migration", depth_before=3, depth_after=3)
```

### `get_observations` - 観察詳細を取得

ID によって完全な観察詳細を取得します(常に複数の ID をバッチ処理)。

**パラメータ**:
- `ids`: 観察 ID の配列

**例**:
```typescript
get_observations(ids=[123, 456])
```

## 使用例

### 例1: バグ修正の調査

```typescript
// ステップ1: インデックスを検索
search(query="authentication bug", type="bugfix", limit=10)

// ステップ2: インデックスを確認し、関連する ID を特定(例: #123、#456)

// ステップ3: 完全な詳細を取得
get_observations(ids=[123, 456])
```

### 例2: 機能実装の理解

```typescript
// ステップ1: 機能を検索
search(query="user profile feature", type="feature", limit=5)

// ステップ2: タイムラインコンテキストを取得
timeline(anchor=789, depth_before=3, depth_after=1)

// ステップ3: 関連する観察の詳細を取得
get_observations(ids=[788, 789, 790])
```

### 例3: 最近の作業を確認

```typescript
// ステップ1: 最近の観察を検索
search(limit=10)

// ステップ2: インデックスを確認し、関連項目を選択

// ステップ3: 詳細を取得
get_observations(ids=[1001, 1002])
```

## ベストプラクティス

1. **常に search から開始**: 盲目的に取得するのではなく、インデックスを取得
2. **timeline を使用してコンテキストを取得**: 観察周辺で何が起きたかを理解
3. **詳細をバッチ取得**: 効率性を高めるため一度に複数の観察を取得
4. **フィルタリングしてから取得**: すべての詳細ではなく、関連するもののみを取得
5. **タイプフィルタを活用**: タイプ(bugfix、feature、decision)を使用して検索を絞り込む

## 観察タイプ

- `decision` - アーキテクチャ決定
- `bugfix` - バグ修正
- `feature` - 新機能実装
- `refactor` - コードリファクタリング
- `discovery` - 学習または洞察
- `change` - 一般的な変更

## 次のステップ

- [Web ビューア](/usage/web-viewer) - メモリストリームを視覚的にブラウズ
- [段階的開示](/core-concepts/progressive-disclosure) - 設計哲学を理解
- [アーキテクチャ: 検索](/architecture/search) - 検索実装を深く理解