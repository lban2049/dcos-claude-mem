# MCP 搜索工具

Claude-mem 通过 **4 个 MCP 工具**提供跨会话的持久记忆，这些工具遵循 token 高效的 **3 层工作流模式**。

## 概述

claude-mem 使用渐进式披露方法，而不是预先获取所有历史数据（昂贵）：

1. **Search** → 获取带 ID 的紧凑索引（每结果 ~50-100 token）
2. **Timeline** → 获取有趣结果周围的上下文
3. **Get Observations** → 仅为过滤的 ID 获取完整详情

这与传统 RAG 方法相比实现了 **约 10 倍的 token 节省**。

## 3 层工作流

### 第 1 层：Search（索引）

首先搜索以获取结果的轻量级索引：

```typescript
search(query="authentication bug", type="bugfix", limit=10)
```

**返回**：带 ID、标题、日期、类型的紧凑表格
**成本**：每结果 ~50-100 token
**目的**：在获取详情之前调查存在什么

### 第 2 层：Timeline（上下文）

获取特定观察周围的时间顺序上下文：

```typescript
timeline(anchor=<observation_id>, depth_before=3, depth_after=3)
```

或者一步搜索并获取时间线：

```typescript
timeline(query="authentication", depth_before=2, depth_after=2)
```

**返回**：显示之前/之后发生的事情的时间顺序视图
**成本**：可变，取决于深度
**目的**：理解叙述弧和上下文

### 第 3 层：Get Observations（详情）

仅为相关观察获取完整详情：

```typescript
get_observations(ids=[123, 456, 789])
```

**返回**：完整的观察详情（叙述、事实、文件、概念）
**成本**：每观察 ~500-1000 token
**目的**：深入了解特定的、已验证的项目

### 为什么有效

**传统方法**：
- 预先获取所有内容：20,000 token
- 相关性：~10%（实际有用的 2,000 token）
- 浪费：18,000 token 在不相关的上下文上

**3 层方法**：
- 搜索索引：1,000 token（10 个结果）
- 时间线上下文：500 token（围绕 2 个关键结果）
- 获取详情：1,500 token（3 个观察）
- **总计：3,000 token，100% 相关**

<!-- afs:image id="three-layer-workflow" key="three-layer-search" desc="三层搜索工作流程图，展示从搜索索引到时间线上下文再到完整详情的渐进式披露过程，并标注每层的 token 成本" -->

## 可用工具

### `__IMPORTANT` - 工作流文档

始终对 Claude 可见的工作流文档，解释 3 层模式和最佳实践。

### `search` - 搜索内存索引

使用全文查询搜索内存索引，按类型/日期/项目过滤。

**参数**：
- `query`：搜索查询（可选）
- `type`：观察类型（可选）
- `project`：项目名称（可选）
- `since`：起始日期（可选）
- `until`：结束日期（可选）
- `limit`：最大结果数（默认：10）

**示例**：
```typescript
search(query="authentication", type="bugfix", limit=5)
```

### `timeline` - 时间线上下文

获取特定观察或查询周围的时间顺序上下文。

**参数**：
- `anchor`：中心观察 ID（可选）
- `query`：搜索查询（可选，如果未提供 anchor）
- `depth_before`：之前的观察数（默认：3）
- `depth_after`：之后的观察数（默认：3）

**示例**：
```typescript
timeline(anchor=123, depth_before=2, depth_after=2)
timeline(query="database migration", depth_before=3, depth_after=3)
```

### `get_observations` - 获取观察详情

通过 ID 获取完整的观察详情（始终批量处理多个 ID）。

**参数**：
- `ids`：观察 ID 数组

**示例**：
```typescript
get_observations(ids=[123, 456])
```

## 使用示例

### 示例 1：调查 Bug 修复

```typescript
// 步骤 1：搜索索引
search(query="authentication bug", type="bugfix", limit=10)

// 步骤 2：查看索引，识别相关 ID（例如，#123、#456）

// 步骤 3：获取完整详情
get_observations(ids=[123, 456])
```

### 示例 2：理解功能实现

```typescript
// 步骤 1：搜索功能
search(query="user profile feature", type="feature", limit=5)

// 步骤 2：获取时间线上下文
timeline(anchor=789, depth_before=3, depth_after=1)

// 步骤 3：获取相关观察的详情
get_observations(ids=[788, 789, 790])
```

### 示例 3：查看最近工作

```typescript
// 步骤 1：搜索最近观察
search(limit=10)

// 步骤 2：查看索引并选择相关项目

// 步骤 3：获取详情
get_observations(ids=[1001, 1002])
```

## 最佳实践

1. **始终从 search 开始**：获取索引而不是盲目获取
2. **使用 timeline 获取上下文**：理解观察周围发生的事情
3. **批量获取详情**：一次获取多个观察以提高效率
4. **过滤然后获取**：不要获取所有详情，只获取相关的
5. **利用类型过滤**：使用类型（bugfix、feature、decision）缩小搜索范围

## 观察类型

- `decision` - 架构决策
- `bugfix` - 错误修复
- `feature` - 新功能实现
- `refactor` - 代码重构
- `discovery` - 学习或洞察
- `change` - 一般更改

## 下一步

- [Web 查看器](/usage/web-viewer) - 可视化浏览记忆流
- [渐进式披露](/core-concepts/progressive-disclosure) - 了解设计哲学
- [架构：搜索](/architecture/search) - 深入了解搜索实现
