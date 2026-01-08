# 架构设计

Claude-Mem 采用模块化架构，由生命周期钩子、Worker 服务、数据库和搜索系统组成。

<!-- afs:image id="architecture-overview" key="claude-mem-arch" desc="Claude-Mem 系统架构图，展示生命周期钩子、Worker 服务、SQLite 数据库、Chroma 向量数据库和 Web 查看器之间的关系和数据流" -->

## 核心组件

### 生命周期钩子

4 个生命周期钩子集成 Claude Code 的会话管理：

1. **SessionStart** - 会话开始时注入上下文
2. **UserPromptSubmit** - 保存用户提示
3. **PostToolUse** - 捕获工具使用观察
4. **Stop** - 会话结束时生成摘要

详见 [生命周期钩子](/architecture/hooks)。

### Worker 服务

HTTP API 服务在端口 37777 上运行，由 Bun 管理。提供：

- REST API 端点
- Web 查看器界面
- 观察处理和分类
- 会话摘要生成

详见 [Worker 服务](/architecture/worker-service)。

### SQLite 数据库

持久化存储使用 SQLite，支持：

- 会话、观察、摘要存储
- FTS5 全文搜索
- 高效索引和查询

详见 [数据库设计](/architecture/database)。

### Chroma 向量数据库

混合搜索系统结合：

- 语义搜索（向量嵌入）
- 关键词搜索（FTS5）
- 智能上下文检索

详见 [搜索架构](/architecture/search)。

## 数据流

<!-- afs:image id="data-flow-diagram" key="data-flow" desc="数据流图，展示从工具使用捕获、观察存储、处理提取、搜索索引到上下文注入的完整数据流程" -->

1. **捕获**：PostToolUse 钩子捕获工具使用
2. **存储**：观察存储到 SQLite 数据库
3. **处理**：Worker 服务提取语义信息
4. **索引**：更新 FTS5 和向量索引
5. **检索**：SessionStart 钩子查询并注入上下文

## 设计原则

- **渐进式披露**：首先展示索引，按需获取详情
- **Token 效率**：最小化上下文消耗
- **自主决策**：代理控制检索
- **模块化**：组件独立且可替换
- **可扩展性**：支持插件和扩展

## 下一步

- [系统概述](/architecture/overview) - 详细的组件说明
- [架构演进](/architecture/evolution) - 从 v3 到 v5 的演变
- [生命周期钩子](/architecture/hooks) - 钩子机制深入
- [Worker 服务](/architecture/worker-service) - Worker 实现细节
- [数据库设计](/architecture/database) - 数据库模式
- [搜索架构](/architecture/search) - 搜索系统实现
