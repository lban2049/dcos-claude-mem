# 配置参考

全面的环境变量、设置文件和配置选项说明。

## 设置文件

配置存储在 `~/.claude-mem/settings.json`（首次运行时自动创建默认设置）。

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
    "show_token_counts": true,
    "include_user_prompts": true,
    "timeline_format": "chronological"
  }
}
```

## 配置选项

### AI 模型

```json
{
  "ai_model": "claude-3-5-sonnet-20241022"
}
```

支持的模型：
- `claude-3-5-sonnet-20241022`（推荐）
- `claude-3-opus-20240229`
- `claude-3-haiku-20240307`

### Worker 服务

```json
{
  "worker_port": 37777
}
```

Worker 服务监听端口。更改后需要重启 Worker。

### 数据目录

```json
{
  "data_dir": "~/.claude-mem"
}
```

数据库、日志和设置的存储位置。

### 日志级别

```json
{
  "log_level": "info"
}
```

可选值：
- `debug` - 详细调试信息
- `info` - 一般信息（推荐）
- `warn` - 警告信息
- `error` - 仅错误

### 上下文配置

#### 最大观察数

```json
{
  "context": {
    "max_observations": 50
  }
}
```

会话开始时注入的最大观察数量（默认：50）。

#### 会话历史深度

```json
{
  "context": {
    "session_history_depth": 10
  }
}
```

加载多少个最近会话的摘要（默认：10）。

#### 显示摘要详情

```json
{
  "context": {
    "show_summary_details": true
  }
}
```

是否显示会话摘要的完整详情（默认：true）。

#### 观察类型过滤

```json
{
  "context": {
    "observation_types": ["decision", "bugfix", "feature"]
  }
}
```

仅包含指定类型的观察。省略则包含所有类型。

#### 按文件分组

```json
{
  "context": {
    "group_by_file": true
  }
}
```

在上下文中按文件分组观察（默认：true）。

#### 显示 Token 计数

```json
{
  "context": {
    "show_token_counts": true
  }
}
```

在索引中显示每个观察的 token 计数（默认：true）。

## 环境变量

### CLAUDE_MEM_DATA_DIR

覆盖数据目录位置：

```bash
export CLAUDE_MEM_DATA_DIR=/custom/path
```

### ANTHROPIC_API_KEY

API 密钥用于 Claude Agent SDK：

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

## 配置最佳实践

1. **从默认开始**：使用默认设置，根据需要调整
2. **逐步调整**：一次更改一个设置，观察效果
3. **备份配置**：保存有效的配置组合
4. **监控影响**：注意 token 使用和性能变化

## 常见配置场景

### 场景 1：最小 Token 使用

```json
{
  "context": {
    "max_observations": 20,
    "session_history_depth": 3,
    "show_summary_details": false
  }
}
```

### 场景 2：最大上下文

```json
{
  "context": {
    "max_observations": 100,
    "session_history_depth": 20,
    "show_summary_details": true
  }
}
```

### 场景 3：仅关键观察

```json
{
  "context": {
    "observation_types": ["decision", "gotcha", "trade-off"],
    "max_observations": 30
  }
}
```

## 下一步

- [上下文配置](/usage/context-configuration) - 配置使用指南
- [渐进式披露](/core-concepts/progressive-disclosure) - 理解上下文策略
