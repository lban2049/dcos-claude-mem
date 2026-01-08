# Web 查看器

Claude-Mem 提供一个 Web 查看器界面，可在 http://localhost:37777 实时可视化和浏览记忆流。

## 功能概览

### 实时记忆流

- 实时 SSE（服务器发送事件）更新
- 无限滚动浏览历史观察
- 按项目、类型、日期过滤
- 搜索观察和会话

### 观察详情

查看每个观察的完整详情：
- 标题和副标题
- 详细叙述
- 关键事实
- 相关概念和标签
- 修改的文件列表
- 时间戳和类型

### 会话摘要

浏览会话摘要，包括：
- 用户请求
- 调查的内容
- 学到的内容
- 完成的工作
- 下一步计划

### 设置管理

通过 Web 界面管理 Claude-Mem 设置：
- AI 模型选择
- Worker 端口配置
- 数据目录路径
- 日志级别
- 上下文注入设置

## 访问 Web 查看器

Web 查看器在 Worker 服务启动时自动可用：

```
http://localhost:37777
```

默认端口是 37777。可以在 `~/.claude-mem/settings.json` 中配置。

## API 端点

Web 查看器还提供 REST API 端点：

- `GET /api/observations` - 获取观察列表
- `GET /api/observation/:id` - 获取单个观察
- `GET /api/sessions` - 获取会话列表
- `GET /api/session/:id` - 获取会话详情
- `GET /api/search` - 搜索观察

## 下一步

- [上下文配置](/usage/context-configuration) - 自定义上下文注入行为
- [架构：Worker 服务](/architecture/worker-service) - 了解 Worker 服务实现
