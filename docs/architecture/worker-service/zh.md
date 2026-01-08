# Worker 服务

Worker 服务是 Claude-Mem 的后台处理引擎，提供 HTTP API、观察处理和会话摘要生成。

## 核心功能

### HTTP API

Worker 服务在端口 37777 上运行，提供：

- REST API 端点（10 个搜索端点）
- Web 查看器界面
- SSE 实时更新
- MCP 工具集成

### 观察处理

处理工具使用观察：

1. 从数据库读取原始观察
2. 通过 Claude Agent SDK 处理
3. 提取标题、叙述、事实、概念
4. 分类观察类型
5. 更新数据库

### 会话摘要

生成会话摘要：

1. 聚合会话中的所有观察
2. 提取请求、调查、学习、完成
3. 识别下一步行动
4. 存储摘要供未来使用

## 技术实现

### Bun 进程管理

- 使用原生 Bun 替代 PM2
- PID 文件：`~/.claude-mem/.worker.pid`
- 端口文件：`~/.claude-mem/.worker.port`
- 自动重启和健康检查

### Express.js 服务器

```typescript
const app = express();
app.listen(37777);
```

路由：
- `/api/observations` - 观察查询
- `/api/sessions` - 会话查询
- `/api/search/*` - 搜索端点
- `/` - Web 查看器

### Claude Agent SDK

使用 `@anthropic-ai/claude-agent-sdk` 处理 AI 任务：

```typescript
const response = await agent.process({
  prompt: extractionPrompt,
  context: observation
});
```

## API 端点

### 搜索端点

- `POST /api/search/observations` - 搜索观察
- `POST /api/search/sessions` - 搜索会话
- `POST /api/search/timeline` - 时间线查询
- `POST /api/search/files` - 按文件搜索

### 数据端点

- `GET /api/observations` - 获取观察列表
- `GET /api/observation/:id` - 获取单个观察
- `GET /api/sessions` - 获取会话列表
- `GET /api/session/:id` - 获取会话详情

## Worker 管理

### 启动

```bash
npm run worker:start
```

或自动启动（SessionStart 钩子）

### 停止

```bash
npm run worker:stop
```

### 重启

```bash
npm run worker:restart
```

### 状态

```bash
npm run worker:status
```

## 日志

日志存储在 `~/.claude-mem/logs/`：

```
worker-2025-01-08.log
```

查看日志：

```bash
npm run worker:logs
```

实时监控：

```bash
npm run worker:tail
```

## 下一步

- [数据库设计](/architecture/database) - 了解数据存储
- [搜索架构](/architecture/search) - 搜索实现细节
- [系统概述](/architecture/overview) - 完整架构视图
