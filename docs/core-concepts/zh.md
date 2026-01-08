# 核心概念

理解 Claude-Mem 的关键概念和设计理念，帮助您更好地使用和优化 AI 代理的上下文管理。

## 主要概念

### 持久化内存

Claude-Mem 的核心功能是为 Claude Code 提供跨会话的持久化内存。每次会话结束后，系统会：
- 捕获工具使用观察
- 生成语义摘要
- 将信息存储在 SQLite 数据库中
- 在下次会话开始时自动注入相关上下文

这使 Claude 能够在会话结束或重新连接后仍保持对项目的知识连续性。

### 上下文工程

上下文工程是 Claude-Mem 的核心设计理念之一。它关注如何为 AI 代理策划和维护最优的 token 集合，以最大化期望结果的可能性。

**核心原则**：找到能够最大化期望结果的最小高信号 token 集合。

详见 [上下文工程](/core-concepts/context-engineering)。

### 渐进式披露

渐进式披露是 Claude-Mem 的上下文启动策略哲学。它借鉴了人类认知模式：我们不会一次性记住所有信息，而是根据需要逐步加载相关上下文。

**关键特点**：
- 维护轻量级标识符（文件路径、查询、链接）
- 在运行时动态加载数据
- 避免上下文污染
- 利用元数据（文件名、文件夹结构、时间戳）
- 代理逐步发现上下文

详见 [渐进式披露](/core-concepts/progressive-disclosure)。

### 生命周期钩子

Claude-Mem 使用 4 个生命周期钩子来集成 Claude Code 的会话管理：

1. **SessionStart** - 会话开始时注入上下文
2. **UserPromptSubmit** - 保存用户提示
3. **PostToolUse** - 捕获工具使用观察
4. **Stop** - 会话结束时生成摘要

这些钩子无缝集成到 Claude Code 的工作流程中，无需手动干预。

详见 [生命周期钩子](/architecture/hooks)。

## 下一步

- [上下文工程](/core-concepts/context-engineering) - 深入理解 AI 代理上下文优化的核心原则
- [渐进式披露](/core-concepts/progressive-disclosure) - 了解 Claude-Mem 的上下文启动策略哲学
- [架构概述](/architecture/overview) - 理解系统组件和数据流
