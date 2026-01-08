# 生命周期钩子

Claude-Mem 使用 4 个生命周期钩子无缝集成 Claude Code 的会话管理。

## 钩子概述

### 1. SessionStart

**触发时机**：会话开始时

**功能**：
- 启动 Worker 服务（如需要）
- 从数据库查询最近观察
- 格式化并注入上下文到 Claude
- 显示渐进式披露索引

**输出示例**：
```markdown
### 最近观察

| ID | 时间 | T | 标题 | Token |
|----|------|---|-------|--------|
| #123 | 2:00 PM | 🔴 | Hook 超时问题 | ~150 |
| #124 | 2:05 PM | 🟡 | 修复 Worker 启动 | ~200 |
```

### 2. UserPromptSubmit

**触发时机**：用户提交提示时

**功能**：
- 在数据库中创建新会话
- 保存用户原始提示
- 记录会话元数据（时间戳、项目）

### 3. PostToolUse

**触发时机**：Claude 使用工具后

**功能**：
- 捕获工具名称和参数
- 捕获工具输出
- 过滤 `<private>` 标签内容
- 将观察排队处理

**捕获的工具**：
- Read, Write, Edit
- Bash, Glob, Grep
- 所有 Claude Code 工具

### 4. Stop

**触发时机**：Claude 完成响应时

**功能**：
- 生成会话摘要
- 提取关键学习和决策
- 更新数据库
- 准备下次会话使用

## 钩子实现

所有钩子都是 TypeScript 脚本，编译为 JavaScript 并由 esbuild 打包。

### 数据流

<!-- afs:image id="hooks-data-flow" key="hooks-flow" desc="钩子数据流图，展示从 Claude Code 到钩子脚本、数据库、Worker 服务的数据流向" -->

```
Claude Code
    ↓ (stdin/stdout)
钩子脚本
    ↓ (SQL)
SQLite 数据库
    ↓ (HTTP)
Worker 服务
    ↓ (Claude Agent SDK)
AI 处理
    ↓ (SQL)
数据库更新
```

## 钩子配置

钩子在 `plugin/hooks/hooks.json` 中配置：

```json
{
  "hooks": [
    {
      "name": "SessionStart",
      "script": "dist/hooks/context-hook.js"
    },
    {
      "name": "UserPromptSubmit",
      "script": "dist/hooks/user-prompt-hook.js"
    },
    {
      "name": "PostToolUse",
      "script": "dist/hooks/post-tool-use-hook.js"
    },
    {
      "name": "Stop",
      "script": "dist/hooks/stop-hook.js"
    }
  ]
}
```

## 最佳实践

1. **最小化钩子执行时间**：快速响应，避免阻塞
2. **错误处理**：优雅失败，不影响 Claude Code
3. **日志记录**：详细日志用于调试
4. **数据库锁**：正确处理并发访问

## 下一步

- [Worker 服务](/architecture/worker-service) - 了解后台处理
- [数据库设计](/architecture/database) - 数据存储结构
- [系统概述](/architecture/overview) - 完整架构视图
