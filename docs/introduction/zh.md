# Claude-Mem

**为 Claude Code 构建的持久化内存压缩系统**

Claude-Mem 通过自动捕获工具使用观察、生成语义摘要并使其可用于未来会话，无缝保留跨会话的上下文。这使 Claude 能够在会话结束或重新连接后仍保持对项目的知识连续性。

![Claude-Mem 预览](../../sources/claude-mem/docs/public/cm-preview.gif)

## 快速开始

在终端中启动新的 Claude Code 会话并输入以下命令：

```bash
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

重启 Claude Code。来自先前会话的上下文将自动出现在新会话中。

## 核心特性

- 🧠 **持久化内存** - 上下文跨会话保留
- 📁 **文件夹上下文** - 自动生成项目文件夹中的 `CLAUDE.md`，包含活动时间线
- 🌐 **多语言模式** - 支持 28 种语言（西班牙语、中文、法语、日语等）
- 🎭 **模式系统** - 在不同工作流之间切换（代码、邮件调查、休闲）
- 🔍 **MCP 搜索工具** - 使用自然语言查询项目历史
- 🌐 **Web 查看器界面** - 在 http://localhost:37777 实时可视化内存流
- 🔒 **隐私控制** - 使用 `<private>` 标签排除敏感内容的存储
- ⚙️ **上下文配置** - 精细控制注入的上下文内容
- 🤖 **自动操作** - 无需手动干预
- 📊 **FTS5 搜索** - 快速全文搜索观察记录
- 🔗 **引用** - 使用 ID 引用过去的观察

## 工作原理

<!-- afs:image id="workflow-diagram" key="claude-mem-workflow" desc="Claude-Mem 工作流程图，展示从会话开始、用户提示、工具执行、Worker 处理到会话结束的完整流程" -->

**数据流程：**

1. **会话开始** → 注入最近 10 个会话的上下文
2. **用户提示** → 创建会话，保存用户提示
3. **工具执行** → 捕获观察（读取、写入等操作）
4. **Worker 处理** → 通过 Claude Agent SDK 提取学习内容
5. **会话结束** → 生成摘要，准备下次会话使用

**核心组件：**

1. **4 个生命周期钩子** - SessionStart、UserPromptSubmit、PostToolUse、Stop
2. **智能安装** - 缓存依赖检查器（预钩子脚本）
3. **Worker 服务** - 在端口 37777 上的 HTTP API，由 Bun 管理
4. **SQLite 数据库** - 存储会话、观察、摘要，支持 FTS5 全文搜索
5. **MCP 搜索工具** - 使用自然语言查询历史上下文
6. **Web 查看器界面** - 通过 SSE 和无限滚动实时可视化

详见 [架构概述](/architecture/overview)。

## 系统要求

- **Node.js**: 18.0.0 或更高版本
- **Claude Code**: 支持插件的最新版本
- **Bun**: JavaScript 运行时和进程管理器（如缺失会自动安装）
- **SQLite 3**: 用于持久化存储（已内置）

## 最新变化

**v9.0.0 - 实时上下文：**
- **文件夹上下文文件**：自动在项目文件夹中生成 `CLAUDE.md`，包含活动时间线
- **Worktree 支持**：统一来自父仓库和 git worktrees 的上下文
- **可配置观察限制**：控制上下文中显示的观察数量
- **Windows 修复**：解决了 IPC 检测和钩子执行问题
- **设置自动创建**：首次运行时自动创建 `settings.json`
- **MCP 工具命名**：从"mem-search 技能"更新为"MCP 工具"术语

**v7.1.0 - Bun 迁移：**
- 使用原生 Bun 进程管理替代 PM2
- 从 better-sqlite3 切换到 bun:sqlite，实现更快的数据库访问
- 简化跨平台支持

**v7.0.0 - 上下文配置：**
- 11 个设置项，实现对上下文注入的精细控制
- 双标签隐私系统（`<private>` 标签）

## 下一步

- [快速开始](/quick-start) - 安装和首次使用指南
- [入门教程](/usage/getting-started) - 了解 Claude-Mem 如何自动工作
- [MCP 搜索工具](/usage/search-tools) - 查询项目历史记忆
- [架构概述](/architecture/overview) - 深入理解系统设计
