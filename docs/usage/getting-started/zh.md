# 入门教程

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

### 处理的内容

Worker 服务处理工具观察并提取：

- **Title** - 发生事件的简要描述
- **Subtitle** - 附加上下文
- **Narrative** - 详细解释
- **Facts** - 作为要点的关键学习
- **Concepts** - 相关标签和类别
- **Type** - 分类（decision、bugfix、feature 等）
- **Files** - 读取或修改了哪些文件

### 会话摘要

当 Claude 完成响应（触发 Stop 钩子）时，会自动生成摘要，包括：

- **Request** - 您的请求
- **Investigated** - Claude 探索的内容
- **Learned** - 关键发现和洞察
- **Completed** - 完成的内容
- **Next Steps** - 下一步要做什么

### 上下文注入

当您启动新的 Claude Code 会话时，SessionStart 钩子会：

1. 查询数据库以获取项目中的最近观察（默认：50）
2. 检索最近的会话摘要以获取上下文
3. 在带有会话标记的时间线中显示观察
4. **仅当摘要在最后一次观察之后生成时**才显示完整的摘要详情（Investigated、Learned、Completed、Next Steps）
5. 将格式化的上下文注入 Claude 的初始上下文

**摘要显示逻辑：**

最近摘要的完整详情**仅当**摘要在最近观察之后生成时才出现在上下文显示的末尾。这确保您在摘要代表项目的最新状态时看到摘要详情，但在最后一次摘要之后捕获了新观察时不会看到。

例如：
- ✅ **显示摘要**：最后观察时间 2:00 PM，摘要生成时间 2:05 PM → 摘要详情出现
- ❌ **隐藏摘要**：摘要生成时间 2:00 PM，新观察时间 2:05 PM → 摘要详情隐藏（过时）

这可以防止在捕获了新工作但尚未总结时显示陈旧的摘要。

这意味着 Claude "记住"了先前会话中发生的事情！

## 手动命令（可选）

### Worker 管理

v4.0+ 在首次会话时自动启动 worker。以下手动命令是可选的。

```bash
# 启动 worker 服务（可选 - 自动启动）
npm run worker:start

# 停止 worker 服务
npm run worker:stop

# 重启 worker 服务
npm run worker:restart

# 查看 worker 日志
npm run worker:logs

# 检查 worker 状态
npm run worker:status
```

## 工作原理

### 生命周期钩子

Claude-Mem 使用 4 个生命周期钩子来集成 Claude Code：

1. **SessionStart** - 注入上下文
2. **UserPromptSubmit** - 保存用户提示
3. **PostToolUse** - 捕获观察
4. **Stop** - 生成摘要

这些钩子在 Claude Code 的正常工作流程中自动触发。

### Worker 服务

Worker 服务在后台运行，处理：

- 观察提取和分类
- 会话摘要生成
- 数据库存储和索引
- Web 查看器 API

### 数据存储

所有数据存储在 `~/.claude-mem/` 中：
- 数据库：`claude-mem.db`（SQLite）
- 日志：`logs/worker-YYYY-MM-DD.log`
- 设置：`settings.json`

## 下一步

- [MCP 搜索工具](/usage/search-tools) - 查询项目历史
- [Web 查看器](/usage/web-viewer) - 可视化浏览记忆流
- [上下文配置](/usage/context-configuration) - 自定义行为
- [架构概述](/architecture/overview) - 深入了解系统设计
