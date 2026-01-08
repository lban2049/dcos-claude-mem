# Cursor 集成

在 Cursor 编辑器中使用 Claude-Mem，享受持久化记忆功能。

## 概述

Claude-Mem 可以与 Cursor 编辑器集成，提供跨会话的持久记忆。Cursor 钩子与 Claude Code 钩子类似，但针对 Cursor 的工作流进行了优化。

## 安装

### 自动安装

```bash
cd ~/.claude/plugins/marketplaces/thedotmack
npm run cursor:install
```

这将自动：
- 复制钩子脚本到 Cursor 配置目录
- 配置 Cursor 使用 claude-mem 钩子
- 启动 Worker 服务

### 手动安装

1. 复制 `cursor-hooks/` 目录到 `~/.cursor/hooks/`
2. 配置 Cursor 设置以使用钩子
3. 启动 Worker 服务

## 钩子脚本

Cursor 集成提供以下钩子：

- **session-init.sh** - 会话初始化
- **user-message.sh** - 用户消息处理
- **save-observation.sh** - 保存观察
- **session-summary.sh** - 会话摘要
- **context-inject.sh** - 上下文注入
- **save-file-edit.sh** - 文件编辑保存

## 功能特点

- 自动捕获 Cursor 中的工具使用
- 跨 Cursor 会话的持久记忆
- 与 Claude Code 共享数据库（可选）
- Web 查看器支持

## 配置

在 `~/.claude-mem/settings.json` 中配置 Cursor 集成：

```json
{
  "cursor": {
    "enabled": true,
    "hooks_dir": "~/.cursor/hooks",
    "share_database": true
  }
}
```

## 使用

安装后，Cursor 会自动使用 claude-mem 钩子。无需手动干预。

## 卸载

```bash
npm run cursor:uninstall
```

## 检查状态

```bash
npm run cursor:status
```

## 故障排除

### 钩子未触发

检查钩子文件是否可执行：

```bash
chmod +x ~/.cursor/hooks/*.sh
```

### Worker 未运行

启动 Worker 服务：

```bash
npm run worker:start
```

## 下一步

- [快速开始](/quick-start) - 基本安装
- [配置参考](/configuration) - 配置选项
- [故障排除](/troubleshooting) - 常见问题
