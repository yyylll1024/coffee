<h1 align="center">☕ coffee code</h1>

<p align="center"><strong>喝个下午茶 — AI copilot for collaborative test-case generation</strong></p>

<p align="center">
  <a href="https://github.com/yyylll1024/coffee">GitHub</a>
</p>

---

**coffee code** is a terminal-native AI assistant focused on generating ready-to-use test cases under a test expert's review. It reads and writes code, runs commands, manages Git, and keeps a deep understanding of your project across sessions through a persistent memory system while continuously improving itself.

> Built as a fork of [MiMoCode](https://github.com/XiaomiMiMo/MiMo-Code) (itself a fork of OpenCode); adds test-domain expertise on top. Upstream copyright: see LICENSE.

---

## Quick Start

```bash
git clone https://github.com/yyylll1024/coffee.git
cd coffee
bun install
bun run dev
```

On first launch, configure a model — **coffee does not lock you to any model / provider**: third-party API key (Anthropic / OpenAI / OpenRouter / Gemini…), any OpenAI-compatible endpoint, or import from Claude Code. Use `/connect` and `/models` in the TUI.

---

## Features

- **Multiple agents** — `build` (full access), `plan` (read-only), `compose` (specs-driven orchestration); `Tab` to switch, subagents on demand
- **Persistent memory** — cross-session memory (SQLite FTS5): project memory, session checkpoints, notes, task progress; auto-injected on resume
- **Intelligent context management** — automatic checkpoints, context reconstruction, budgeted injection by importance
- **Task tracking** — tree-shaped tasks integrated with checkpoints
- **Subagent system** — parallel subagents with lifecycle tracking and background execution
- **Goal / stop condition** — `/goal` with an independent judge model to prevent premature stops
- **Compose mode** — built-in skills for planning, execution, code review, TDD, debugging, verification, merging
- **Dream & Distill** — `/dream` consolidates durable knowledge into memory; `/distill` packages repeated workflows into reusable skills / subagents / commands

---

## Configuration

Configure via `.mimocode/mimocode.json` (project) or `~/.config/mimocode/mimocode.json` (global): provider/model, agent permissions, checkpoint/memory behavior, MCP servers, keybindings, themes.

> The internal config directory keeps the upstream name `.mimocode/` (internal paths not renamed, for clean rebases onto upstream).

---

## License

[MIT License](https://github.com/yyylll1024/coffee/blob/main/LICENSE) (including upstream MiMoCode / OpenCode copyright). Use is also subject to the [Use Restrictions](https://github.com/yyylll1024/coffee/blob/main/USE_RESTRICTIONS.md).
