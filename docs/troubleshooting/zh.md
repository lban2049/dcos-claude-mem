# 故障排除

常见问题的诊断和解决方案。

## 常见问题

### Worker 服务未运行

**症状**：上下文未注入，搜索不工作

**诊断**：

```bash
npm run worker:status
```

**解决方案**：

```bash
# 启动 Worker
npm run worker:start

# 或重启
npm run worker:restart
```

### 钩子未触发

**症状**：观察未被捕获

**诊断**：

检查钩子配置：

```bash
cat plugin/hooks/hooks.json
```

**解决方案**：

1. 确保钩子文件存在于 `dist/hooks/`
2. 重新构建：`npm run build`
3. 同步到插件市场：`npm run sync-marketplace`

### 数据库锁定错误

**症状**：`database is locked` 错误

**诊断**：

```bash
# 检查是否有多个 Worker 实例
ps aux | grep worker-service
```

**解决方案**：

```bash
# 停止所有 Worker
npm run worker:stop

# 等待几秒
sleep 3

# 重新启动
npm run worker:start
```

### 上下文过时

**症状**：看到旧的上下文，而不是最新的

**诊断**：

检查最近的观察：

```bash
sqlite3 ~/.claude-mem/claude-mem.db "SELECT * FROM observations ORDER BY timestamp DESC LIMIT 5;"
```

**解决方案**：

1. 确保 Stop 钩子正常触发
2. 检查 Worker 日志：`npm run worker:logs`
3. 手动触发摘要生成（如果需要）

### Web 查看器无法访问

**症状**：http://localhost:37777 无法打开

**诊断**：

```bash
# 检查端口是否被占用
lsof -i :37777
```

**解决方案**：

1. 确保 Worker 正在运行
2. 检查防火墙设置
3. 尝试更改端口（在 `settings.json` 中）

### 高内存使用

**症状**：Worker 占用大量内存

**诊断**：

```bash
# 检查数据库大小
du -h ~/.claude-mem/claude-mem.db

# 检查进程内存
ps aux | grep worker-service
```

**解决方案**：

1. 清理旧数据：
   ```bash
   sqlite3 ~/.claude-mem/claude-mem.db "DELETE FROM observations WHERE timestamp < strftime('%s', 'now', '-30 days');"
   ```

2. VACUUM 数据库：
   ```bash
   sqlite3 ~/.claude-mem/claude-mem.db "VACUUM;"
   ```

3. 重启 Worker：
   ```bash
   npm run worker:restart
   ```

### 搜索不返回结果

**症状**：MCP 搜索工具返回空结果

**诊断**：

```bash
# 检查观察数量
sqlite3 ~/.claude-mem/claude-mem.db "SELECT COUNT(*) FROM observations;"

# 检查 FTS5 索引
sqlite3 ~/.claude-mem/claude-mem.db "SELECT COUNT(*) FROM observations_fts;"
```

**解决方案**：

1. 重建 FTS5 索引：
   ```bash
   sqlite3 ~/.claude-mem/claude-mem.db "INSERT INTO observations_fts(observations_fts) VALUES('rebuild');"
   ```

2. 验证搜索查询：确保查询语法正确

### Windows 特定问题

**症状**：钩子在 Windows 上失败

**诊断**：

检查日志文件：`%USERPROFILE%\.claude-mem\logs\`

**解决方案**：

1. 确保使用 Windows 兼容的路径
2. 使用 PowerShell 脚本而不是 Bash 脚本
3. 检查文件权限

## 调试工具

### 查看日志

```bash
# 最近 50 行
npm run worker:logs

# 实时监控
npm run worker:tail

# 特定日期
tail -f ~/.claude-mem/logs/worker-2025-01-08.log
```

### 检查数据库

```bash
# 打开数据库
sqlite3 ~/.claude-mem/claude-mem.db

# 查询会话
SELECT * FROM sessions ORDER BY started_at DESC LIMIT 10;

# 查询观察
SELECT * FROM observations ORDER BY timestamp DESC LIMIT 10;
```

### 测试钩子

手动触发钩子以测试：

```bash
# 测试上下文钩子
node dist/hooks/context-hook.js
```

## 报告 Bug

如果问题持续存在，使用自动 bug 报告工具：

```bash
cd ~/.claude/plugins/marketplaces/thedotmack
npm run bug-report
```

这将生成包含以下内容的综合报告：
- 系统信息
- Claude-Mem 版本
- Worker 状态
- 最近日志
- 数据库统计

在 GitHub 上提交报告：https://github.com/thedotmack/claude-mem/issues

## 获取帮助

- **GitHub Issues**: https://github.com/thedotmack/claude-mem/issues
- **文档**: https://docs.claude-mem.ai
- **Discord**: （如果可用）

## 下一步

- [配置参考](/configuration) - 调整设置
- [开发指南](/development) - 深入调试
- [架构概述](/architecture/overview) - 理解系统
