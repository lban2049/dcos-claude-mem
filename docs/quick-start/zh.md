# 快速开始

## 快速安装

直接从插件市场安装 Claude-Mem：

```bash
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

就这样！插件将自动：
- 下载预构建的二进制文件（无需编译）
- 安装所有依赖项（包括 SQLite 二进制文件）
- 为会话生命周期管理配置钩子
- 在首次会话时自动启动 Worker 服务

启动新的 Claude Code 会话，您将看到来自先前会话的上下文自动加载。

## 系统要求

- **Node.js**: 18.0.0 或更高版本
- **Claude Code**: 支持插件的最新版本
- **Bun**: JavaScript 运行时和进程管理器（如缺失会自动安装）
- **SQLite 3**: 用于持久化存储（已内置）

## 高级安装

对于开发或测试，您可以从源代码克隆和构建：

### 克隆和构建

```bash
# 克隆仓库
git clone https://github.com/thedotmack/claude-mem.git
cd claude-mem

# 安装依赖
npm install

# 构建钩子和 Worker 服务
npm run build

# Worker 服务将在首次 Claude Code 会话时自动启动
# 或者手动启动：
npm run worker:start

# 验证 Worker 是否正在运行
npm run worker:status
```

### 安装后验证

#### 1. 自动依赖安装

依赖项在插件安装期间自动安装。SessionStart 钩子还确保每次会话开始时依赖项是最新的（这个过程很快且是幂等的）。支持 Windows、macOS 和 Linux 跨平台。

#### 2. 验证插件安装

检查 Claude Code 中是否配置了钩子：
```bash
cat plugin/hooks/hooks.json
```

#### 3. 数据目录位置

数据存储在 `~/.claude-mem/` 中：
- 数据库：`~/.claude-mem/claude-mem.db`
- PID 文件：`~/.claude-mem/.worker.pid`
- 端口文件：`~/.claude-mem/.worker.port`
- 日志：`~/.claude-mem/logs/worker-YYYY-MM-DD.log`
- 设置：`~/.claude-mem/settings.json`

使用环境变量覆盖：
```bash
export CLAUDE_MEM_DATA_DIR=/custom/path
```

#### 4. 查看 Worker 日志

```bash
npm run worker:logs
```

#### 5. 测试上下文检索

```bash
npm run test:context
```

## 升级

通过插件市场更新时会自动升级。近期版本的主要变化：

**v7.1.0**: 使用原生 Bun 进程管理替代 PM2。首次触发钩子时会自动迁移。

**v7.0.0+**: 11 个配置设置项，双标签隐私系统。

**v5.4.0+**: 基于技能的搜索替代 MCP 工具，每个会话节省约 2,250 个 token。

完整版本历史请参见 [CHANGELOG](https://github.com/thedotmack/claude-mem/blob/main/CHANGELOG.md)。

## 下一步

- [入门教程](/usage/getting-started) - 了解 Claude-Mem 如何自动工作
- [MCP 搜索工具](/usage/search-tools) - 查询项目历史记忆
- [配置参考](/configuration) - 自定义 Claude-Mem 行为
- [架构概述](/architecture/overview) - 理解系统设计
