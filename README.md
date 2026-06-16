<h1 align="center">☕ coffee code</h1>

<p align="center"><strong>喝个下午茶 — AI copilot for collaborative test-case generation</strong></p>

<p align="center">
  <a href="README.zh.md">中文</a> | English
</p>

---

**coffee code** is a terminal-native AI assistant focused on **generating ready-to-use test cases under a test expert's review**. It reads and writes code, runs commands, manages Git, and keeps a deep understanding of your project across sessions through a persistent memory system while continuously improving itself.

> coffee code is built as a fork of [MiMoCode](https://github.com/XiaomiMiMo/MiMo-Code) (which is itself a fork of OpenCode). It keeps the upstream engine, memory, and self-improvement capabilities, and adds test-domain expertise on top. Upstream copyright: see [LICENSE](./LICENSE).

---

## Quick start

```bash
# Clone
git clone https://github.com/yyylll1024/coffee.git
cd coffee

# Install deps and run (dev mode)
bun install
bun run dev
```

On first launch, configure a model — **coffee does not lock you to any model / provider**:

- **Third-party API key** (Anthropic / OpenAI / OpenRouter / Gemini, etc.)
- **OpenAI-compatible endpoint** (self-hosted gateway / proxy)
- **Import from Claude Code** (existing auth)

> Model configuration fully reuses the underlying engine's provider / auth system — use `/connect` and `/models` in the TUI.

---

## Features

### Multiple agents

| Agent | Description |
|-------|-------------|
| **build** | Default. Full tool access, for development |
| **plan** | Read-only analysis mode, for exploration and design |
| **compose** | Orchestration mode for specs-driven and skill-driven workflows |

Press `Tab` to switch primary agents; subagents are spawned as needed.

### Persistent memory

Cross-session memory powered by SQLite FTS5 full-text search:

- **Project memory** (`MEMORY.md`) — persistent project knowledge, rules, decisions
- **Session checkpoint** (`checkpoint.md`) — structured state snapshots, auto-maintained
- **Notes** (`notes.md`) — scratch area
- **Task progress** (`tasks/<id>/progress.md`) — per-task log

Memory is auto-injected on session resume, so the agent doesn't relearn project context.

### Intelligent context management

- **Automatic checkpoints** — decides when to save state based on the context window
- **Context reconstruction** — rebuilds from checkpoint, memory, task progress, and recent messages when nearing the limit
- **Budgeted injection** — controls how much enters context, ranked by importance

### Task tracking

Tree-shaped tasks (T1, T1.1, T1.2…) integrated with checkpoints, so progress survives session resumes.

### Subagent system

The primary agent spawns subagents on demand that share context, run in parallel, with lifecycle tracking, cancellation, and background execution.

### Goal / stopping condition

`/goal` sets a stopping condition; an independent judge model evaluates whether it's truly met — preventing premature "optimistic stops".

### Compose mode

A structured specs-driven workflow with built-in skills for planning, execution, code review, TDD, debugging, verification, and merging.

### Dream & Distill (self-improvement)

- **`/dream`** — scans recent session traces, extracts durable knowledge into project memory, prunes stale entries
- **`/distill`** — finds repeated manual workflows and packages high-confidence ones into reusable skills / subagents / commands

---

## Configuration

Configure via `.mimocode/mimocode.json` in your project (or `~/.config/mimocode/mimocode.json` globally):

- Provider and model selection
- Agent permissions and custom agents
- Checkpoint and memory behavior
- MCP server connections
- Keybindings and themes

> Note: the internal config directory keeps the upstream name `.mimocode/` (internal paths are not renamed, to keep clean rebases onto upstream).

---

## Development

```bash
bun install              # install deps
bun run dev              # run in dev mode
bun turbo typecheck      # type check
```

---

## Relationship to upstream

coffee code is built as a fork of **MiMoCode**, keeping all of its core capabilities (multiple providers, TUI, LSP, MCP, plugins, persistent memory, intelligent context management, subagent orchestration, Compose, dream/distill); MiMoCode is itself a fork of [OpenCode](https://github.com/sst/opencode). We add **test-domain expertise** on top (domain-knowledge skills, collaborative test-case generation workflow, etc.).

Sync upstream updates:

```bash
git fetch upstream && git merge upstream/main
```

---

## License

Source code is open-sourced under the [MIT License](./LICENSE) (including upstream MiMoCode / OpenCode copyright). Use is also subject to the [Use Restrictions](./USE_RESTRICTIONS.md).
