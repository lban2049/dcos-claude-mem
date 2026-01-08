# 使用指南

Claude-Mem 旨在自动工作，无需手动干预。本指南将帮助您了解如何充分利用其功能。

## 自动运行

Claude-Mem 一旦安装就会自动工作。无需手动干预！

### 完整周期

1. **启动 Claude Code** - 最近 10 个会话的上下文自动出现
2. **正常工作** - 每个工具执行都被捕获
3. **Claude 完成响应** - Stop 钩子自动生成并保存摘要
4. **下次会话** - 先前的工作出现在上下文中

### 捕获的内容

每次 Claude 使用工具时，claude-mem 都会捕获它：

- **Read** - 文件读取和内容访问
- **Write** - 新文件创建
- **Edit** - 文件修改
- **Bash** - 命令执行
- **Glob** - 文件模式搜索
- **Grep** - 内容搜索
- 以及所有其他 Claude Code 工具

## 主要功能

### 入门教程

了解 Claude-Mem 如何在后台自动工作，包括会话生命周期、观察捕获和上下文注入机制。

详见 [入门教程](/usage/getting-started)。

### MCP 搜索工具

使用自然语言查询项目历史记忆。Claude-Mem 提供 4 个 MCP 工具，遵循 token 高效的 3 层工作流模式。

详见 [MCP 搜索工具](/usage/search-tools)。

### Web 查看器

在 http://localhost:37777 实时可视化和浏览记忆流。Web 查看器提供：
- 实时记忆流
- 观察详情查看
- 会话摘要浏览
- 设置管理界面

详见 [Web 查看器](/usage/web-viewer)。

### 隐私控制

使用 `<private>` 标签保护敏感信息。Claude-Mem 提供双标签隐私系统，确保敏感内容不会被存储。

详见 [隐私控制](/usage/privacy-controls)。

### 上下文配置

通过 11 个配置设置项精细控制上下文注入行为。自定义观察限制、会话历史深度、摘要显示等。

详见 [上下文配置](/usage/context-configuration)。

### 多项目管理

Claude-Mem 自动识别和管理多个项目的记忆。每个项目的上下文保持独立，避免混淆。

详见 [多项目管理](/usage/multi-project)。

## 下一步

- [入门教程](/usage/getting-started) - 深入了解自动运行机制
- [MCP 搜索工具](/usage/search-tools) - 学习如何查询历史记忆
- [配置参考](/configuration) - 自定义 Claude-Mem 行为
