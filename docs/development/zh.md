# 开发指南

构建、测试和贡献 Claude-Mem 的完整指南。

## 开发环境设置

### 前置要求

- Node.js 18.0.0 或更高版本
- Bun 1.0.0 或更高版本
- Git

### 克隆仓库

```bash
git clone https://github.com/thedotmack/claude-mem.git
cd claude-mem
```

### 安装依赖

```bash
npm install
```

### 构建项目

```bash
npm run build
```

这将：
- 编译 TypeScript 到 JavaScript
- 使用 esbuild 打包钩子脚本
- 生成 `dist/` 目录

## 项目结构

```
claude-mem/
├── src/                    # 源代码
│   ├── hooks/              # 生命周期钩子
│   ├── services/           # Worker 服务
│   ├── types/              # TypeScript 类型
│   └── utils/              # 工具函数
├── plugin/                 # 插件文件
│   ├── hooks/              # 钩子配置
│   ├── scripts/            # Worker 脚本
│   └── ui/                 # Web 查看器 UI
├── tests/                  # 测试文件
├── docs/                   # 文档
├── scripts/                # 构建脚本
└── dist/                   # 编译输出
```

## 开发工作流

### 1. 构建

```bash
npm run build
```

### 2. 同步到插件市场

```bash
npm run sync-marketplace
```

这会将构建的文件复制到 Claude Code 插件目录。

### 3. 重启 Worker

```bash
npm run worker:restart
```

### 4. 查看日志

```bash
npm run worker:logs
```

或实时监控：

```bash
npm run worker:tail
```

## 测试

### 运行所有测试

```bash
npm test
```

### 运行特定测试

```bash
# SQLite 测试
npm run test:sqlite

# 代理测试
npm run test:agents

# 搜索测试
npm run test:search

# 上下文测试
npm run test:context
```

### 编写测试

测试使用 Node.js 内置测试运行器：

```typescript
import { test } from 'node:test';
import assert from 'node:assert';

test('should process observation', async () => {
  const result = await processObservation(data);
  assert.strictEqual(result.type, 'bugfix');
});
```

## 调试

### 启用调试日志

在 `settings.json` 中：

```json
{
  "log_level": "debug"
}
```

### 使用 VS Code 调试

`.vscode/launch.json`：

```json
{
  "type": "node",
  "request": "launch",
  "name": "Debug Worker",
  "program": "${workspaceFolder}/plugin/scripts/worker-service.cjs",
  "args": ["start"]
}
```

### 调试钩子

添加 console.log 到钩子脚本，日志会出现在 Claude Code 输出中。

## 贡献指南

### 1. Fork 仓库

在 GitHub 上 Fork https://github.com/thedotmack/claude-mem

### 2. 创建功能分支

```bash
git checkout -b feature/my-new-feature
```

### 3. 进行更改

- 编写清晰的代码
- 添加测试
- 更新文档

### 4. 提交更改

```bash
git add .
git commit -m "feat: add new feature"
```

遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范。

### 5. 推送到 Fork

```bash
git push origin feature/my-new-feature
```

### 6. 创建 Pull Request

在 GitHub 上创建 Pull Request，详细描述您的更改。

## 代码风格

### TypeScript

- 使用 ES2022 语法
- 启用严格模式
- 使用有意义的变量名
- 添加 JSDoc 注释

### 格式化

项目使用 prettier（如果配置）：

```bash
npm run format
```

## 发布流程

### 1. 更新版本

```bash
npm version patch  # 或 minor 或 major
```

### 2. 生成 Changelog

```bash
npm run changelog:generate
```

### 3. 推送标签

```bash
git push && git push --tags
```

### 4. GitHub Release

自动通过 GitHub Actions 创建。

## 常见开发任务

### 添加新钩子

1. 在 `src/hooks/` 创建新钩子文件
2. 在 `plugin/hooks/hooks.json` 注册
3. 构建并测试

### 添加新 API 端点

1. 在 `src/services/` 添加路由处理器
2. 在 Express 应用中注册路由
3. 添加测试

### 添加新观察类型

1. 在 `src/types/` 更新类型定义
2. 在处理逻辑中添加类型处理
3. 更新文档

## 资源

- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk)
- [SQLite FTS5](https://www.sqlite.org/fts5.html)
- [Bun 文档](https://bun.sh/docs)
- [TypeScript 手册](https://www.typescriptlang.org/docs/)

## 下一步

- [架构概述](/architecture/overview) - 理解系统设计
- [故障排除](/troubleshooting) - 解决开发问题
- [配置参考](/configuration) - 配置选项
