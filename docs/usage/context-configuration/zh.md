# 上下文配置

通过 11 个配置设置项精细控制上下文注入行为。

## 配置文件位置

设置存储在 `~/.claude-mem/settings.json` 中（首次运行时自动创建默认设置）。

## 上下文注入设置

### 观察限制

```json
{
  "context": {
    "max_observations": 50
  }
}
```

控制在会话开始时注入的最大观察数量。

### 会话历史深度

```json
{
  "context": {
    "session_history_depth": 10
  }
}
```

控制加载多少个最近会话的摘要。

### 摘要显示

```json
{
  "context": {
    "show_summary_details": true
  }
}
```

控制是否显示会话摘要的完整详情。

## 完整配置示例

```json
{
  "ai_model": "claude-3-5-sonnet-20241022",
  "worker_port": 37777,
  "data_dir": "~/.claude-mem",
  "log_level": "info",
  "context": {
    "max_observations": 50,
    "session_history_depth": 10,
    "show_summary_details": true,
    "observation_types": ["decision", "bugfix", "feature", "discovery"],
    "group_by_file": true,
    "show_token_counts": true
  }
}
```

## 可用设置

- `ai_model` - 用于处理的 AI 模型
- `worker_port` - Worker 服务端口（默认：37777）
- `data_dir` - 数据存储目录
- `log_level` - 日志级别（debug、info、warn、error）
- `context.max_observations` - 最大观察数量
- `context.session_history_depth` - 会话历史深度
- `context.show_summary_details` - 显示摘要详情
- `context.observation_types` - 要包含的观察类型
- `context.group_by_file` - 按文件分组观察
- `context.show_token_counts` - 显示 token 计数

## 下一步

- [配置参考](/configuration) - 完整配置文档
- [渐进式披露](/core-concepts/progressive-disclosure) - 理解上下文策略
