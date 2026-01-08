# 测试版功能

Claude-Mem 提供测试版渠道，包含实验性功能，如无尽模式（Endless Mode）。

## 测试版渠道

通过 Web 查看器在 http://localhost:37777 → 设置切换稳定版和测试版。

## 无尽模式（Endless Mode）

**状态**：实验性

**描述**：仿生记忆架构，用于扩展会话。无尽模式允许 Claude 在超长会话中保持连贯性。

### 工作原理

1. **分层记忆**：将记忆组织为多个层次
2. **选择性保留**：保留关键信息，丢弃冗余内容
3. **动态压缩**：根据上下文窗口使用情况自动压缩

### 激活无尽模式

```json
{
  "experimental": {
    "endless_mode": true
  }
}
```

### 适用场景

- 需要数小时的长时间开发会话
- 复杂的重构任务
- 深入的研究和分析

### 限制

- 可能增加延迟
- 仍在积极开发中
- API 可能会更改

## 其他实验性功能

### 多模式支持

在不同工作流之间切换（代码、邮件调查、休闲）：

```json
{
  "experimental": {
    "mode_system": true
  }
}
```

### 多语言模式

支持 28 种语言的记忆和摘要：

```json
{
  "experimental": {
    "multilingual": true,
    "language": "es"
  }
}
```

## 反馈和报告

如果您尝试测试版功能，请通过以下方式提供反馈：

- GitHub Issues: https://github.com/thedotmack/claude-mem/issues
- 在 Web 查看器中使用"反馈"按钮

## 版本切换

### 查看当前版本

```bash
npm run worker:status
```

### 切换到测试版

通过 Web 查看器界面或：

```bash
/plugin install claude-mem@beta
```

### 回退到稳定版

```bash
/plugin install claude-mem@stable
```

## 注意事项

⚠️ **警告**：测试版功能可能不稳定，可能会在没有通知的情况下更改或删除。

建议在非关键项目上测试测试版功能。

## 下一步

- [配置参考](/configuration) - 配置实验性功能
- [开发指南](/development) - 贡献测试版功能
- [故障排除](/troubleshooting) - 解决测试版问题
