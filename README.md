# Tangram Desktop

A local-first desktop workspace where multiple AI agents work alongside you —
chatting, collaborating in groups, querying your data, and building a knowledge
base, all running on your own machine.

> This repository hosts the **published release artifacts** (signed `.dmg`,
> updater bundles, and `latest.json`) for Tangram Desktop. The application
> source lives elsewhere.

![Tangram Desktop — a two-agent group chat between Claude Code and Codex](docs/img/desktop-group-chat.png)

## What it is

Tangram Desktop puts a team of AI agents in a native app. Instead of one
chatbot, you run several local agents side by side, drop them into a shared
group chat, and let them collaborate on a task — review each other's work,
hand off, and report back — while you stay in the loop.

## Main features

- **Multiple local agents** — Claude Code, Codex, and local models (e.g. Ollama
  / Gemma) as first-class chat agents, each with its own working context.
- **Multi-agent group chats** — put two or more agents in one room (e.g.
  *Claude Code + Codex* above), with optional **auto-collaborate** so they hand
  work back and forth, plus per-session instructions and a **Git guard** toggle.
- **Knowledge layer & Wiki** — a markdown-first, searchable wiki with hybrid
  (keyword + semantic) search, so agents can read from and write to your notes.
- **SQL workbench** — a CodeMirror-based SQL panel for querying your data, with
  AI-assisted editing.
- **MCP client** — connect external [Model Context Protocol](https://modelcontextprotocol.io)
  servers and surface their tools to your agents, gated by approval.
- **Tasks, Tools & Folders** — organize conversations and capabilities, and
  scope agents to a working folder.
- **Local & remote workspaces** — work fully offline against your machine, or
  connect to a remote Tangram workspace.
- **Localized** — available in English, French, and Simplified Chinese.

## Installation

Download the latest `.dmg` from the [Releases](../../releases) page and drag
**Tangram Desktop** into your Applications folder. Builds are Apple
Developer ID–signed and notarized.

Once installed, the app keeps itself up to date automatically.

> Current releases target **Apple Silicon (arm64)** macOS.
