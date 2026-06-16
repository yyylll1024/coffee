<h1 align="center">☕ coffee code</h1>

<p align="center"><strong>喝个下午茶 —— AI 辅助测试用例协同生成助手</strong></p>

<p align="center">
  中文 | <a href="README.md">English</a>
</p>

---

**coffee code（「喝个下午茶」）** 是一个终端原生的 AI 助手，目标是**在测试专家把关下，协同生成可直接使用的测试用例**。它能读写代码、执行命令、管理 Git，并通过持久化记忆系统在多次会话间保持对项目的理解、持续自我进化。

> coffee code 基于 [MiMoCode](https://github.com/XiaomiMiMo/MiMo-Code) fork 构建（MiMoCode 又 fork 自 OpenCode），在其引擎、记忆与自学习能力之上，加入测试领域的专业能力。上游版权见 [LICENSE](./LICENSE)。

---

## 快速开始

```bash
# 克隆
git clone https://github.com/yyylll1024/coffee.git
cd coffee

# 安装依赖并运行（开发模式）
bun install
bun run dev
```

首次启动配置模型——**coffee 不限定模型 / 供应商**：

- **第三方 API key**（Anthropic / OpenAI / OpenRouter / Gemini 等）
- **OpenAI 兼容 endpoint**（自建网关 / 中转）
- **从 Claude Code 导入**已有认证

> 配模型方式完全沿用底层引擎的 provider / auth 体系，在 TUI 内用 `/connect`、`/models` 即可。

---

## 核心特性

### 多智能体

| 智能体 | 说明 |
|--------|------|
| **build** | 默认。完整工具权限，用于开发 |
| **plan** | 只读分析模式，适合代码探索和方案设计 |
| **compose** | 编排模式，适合 specs-driven 开发和 Skill 驱动流程 |

按 `Tab` 在主智能体间切换，子智能体由系统按需生成。

### 持久化记忆

基于 SQLite FTS5 全文搜索的跨会话记忆：

- **项目记忆** (`MEMORY.md`) — 跨会话持久的项目知识、规则、架构决策
- **会话检查点** (`checkpoint.md`) — 结构化状态快照，自动维护
- **笔记暂存** (`notes.md`) — 临时记录区
- **任务进展** (`tasks/<id>/progress.md`) — 逐任务日志

记忆在会话恢复时自动注入上下文，无需重新理解项目背景。

### 智能上下文管理

- **自动检查点** — 按模型上下文窗口自动决定何时保存会话状态
- **上下文重建** — 接近上限时，从 checkpoint、项目记忆、任务进展和近期消息重建上下文
- **预算化注入** — 用 token budget 控制注入量，按重要性排序

### 任务追踪

树状任务系统（T1, T1.1, T1.2…），与检查点联动，恢复会话时进度不丢。

### 子智能体系统

主智能体可按需生成子智能体，共享上下文并行工作，支持生命周期追踪、取消和后台执行。

### Goal / 停止条件

`/goal` 为会话设停止条件；agent 想停时由独立裁判模型判断条件是否真正满足，防止"乐观停止"。

### Compose 编排模式

结构化的 specs-driven 开发流程，内置规划、执行、代码审查、TDD、调试、验证、合并等技能。

### Dream & Distill（自我进化）

- **`/dream`** — 扫描近期会话轨迹，提取持久知识到项目记忆，清理过时条目
- **`/distill`** — 发现重复的手动工作流，将高置信度候选打包成可复用的 skill / subagent / command

---

## 配置

通过项目目录下的 `.mimocode/mimocode.json`（或全局 `~/.config/mimocode/mimocode.json`）配置：

- Provider 和模型选择
- Agent 权限和自定义 Agent
- 检查点和记忆行为
- MCP 服务器连接
- 快捷键和主题

> 说明：内部配置目录沿用上游的 `.mimocode/`（为保持可同步上游更新，未重命名内部路径）。

---

## 开发

```bash
bun install              # 安装依赖
bun run dev              # 开发模式运行
bun turbo typecheck      # 类型检查
```

---

## 与上游的关系

coffee code 基于 **MiMoCode** fork 构建，保留其全部核心能力（多 Provider、TUI、LSP、MCP、插件、持久化记忆、智能上下文管理、子智能体编排、Compose、dream/distill）；MiMoCode 又 fork 自 [OpenCode](https://github.com/sst/opencode)。我们在此之上加入**测试领域的专业能力**（领域知识 skill、用例协同生成工作流等）。

同步上游更新：

```bash
git fetch upstream && git merge upstream/main
```

---

## 许可证

源代码基于 [MIT 许可证](./LICENSE) 开源（含上游 MiMoCode / OpenCode 版权）。使用还需遵守 [使用限制](./USE_RESTRICTIONS.md)。
