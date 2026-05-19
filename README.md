<p align="center">
  🇺🇸 English | 🇨🇳 <a href="./README.zh-CN.md">简体中文</a>
</p>

<h1 align="center">Awesome OpenHuman</h1>

<p align="center">
  <a href="https://awesome.re">
    <img src="https://awesome.re/badge.svg" alt="Awesome">
  </a>
  <a href="https://github.com/tinyhumansai/openhuman">
    <img src="https://img.shields.io/github/stars/tinyhumansai/openhuman?style=social" alt="GitHub Stars">
  </a>
</p>

<p align="center">
  A curated list of awesome resources, tools, integrations, tutorials, and community projects for <a href="https://github.com/tinyhumansai/openhuman">OpenHuman</a> — your personal AI super intelligence. Private, simple, and extremely powerful.
</p>

---

## Contents

- [Official Resources](#official-resources)
- [Getting Started](#getting-started)
- [Core Features](#core-features)
- [Skills & Integrations](#skills--integrations)
- [Development & Contribution](#development--contribution)
- [Community](#community)
- [Ecosystem & Complementary Tools](#ecosystem--complementary-tools)
- [Articles & Tutorials](#articles--tutorials)
- [News & Media Coverage](#news--media-coverage)
- [Videos & Media](#videos--media)
- [Similar & Related Projects](#similar--related-projects)
- [Related Awesome Lists](#related-awesome-lists)

---

## Official Resources

*Everything maintained by the OpenHuman team.*

- [OpenHuman](https://github.com/tinyhumansai/openhuman) — The main repository. Desktop AI harness built with Tauri + React + Rust.
- [OpenHuman Website](https://tinyhumans.ai/openhuman) — Official website with downloads (DMG, EXE, AppImage) and the web chat.
- [OpenHuman Documentation](https://tinyhumans.gitbook.io/openhuman/) — GitBook docs covering features, architecture, and development.
- [OpenHuman Skills](https://github.com/tinyhumansai/openhuman-skills) — Canonical skills registry: TypeScript packages that extend the agent with tools, integrations, and background behavior.
- [Install Script (macOS/Linux)](https://raw.githubusercontent.com/tinyhumansai/openhuman/main/scripts/install.sh) — One-line shell installer.
- [Install Script (Windows)](https://raw.githubusercontent.com/tinyhumansai/openhuman/main/scripts/install.ps1) — One-line PowerShell installer.

## Getting Started

*Quick paths from zero to a working agent.*

- [Getting Started Guide](https://tinyhumans.gitbook.io/openhuman/overview/getting-started) — Official onboarding walkthrough.
- [Download Page](https://tinyhumans.ai/openhuman) — Desktop builds for macOS, Windows, and Linux.
- [Install from Source](https://tinyhumans.gitbook.io/openhuman/developing/getting-set-up) — Build the full stack from source (Rust + Node.js + Tauri).

## Core Features

*What makes OpenHuman different. Each bullet links to deeper docs.*

- [Realtime Mascot](https://tinyhumans.gitbook.io/openhuman/features/mascot) — A desktop mascot that speaks, reacts to its surroundings, remembers you, and thinks in the background via the Subconscious Loop.
  - [Meeting Agents](https://tinyhumans.gitbook.io/openhuman/features/mascot/meeting-agents) — Join Google Meet as a real participant with face, voice, and context.
- [Memory Tree + Obsidian Wiki](https://tinyhumans.gitbook.io/openhuman/features/obsidian-wiki) — Local-first knowledge base built from your data. Chunks compressed to ≤3k tokens, stored in SQLite, and mirrored as `.md` files in an Obsidian-compatible vault.
  - [Memory Tree](https://tinyhumans.gitbook.io/openhuman/features/obsidian-wiki/memory-tree) — Hierarchical summary trees that score and fold data from all your connected services.
  - [agentmemory Backend](https://tinyhumans.gitbook.io/openhuman/features/obsidian-wiki/agentmemory-backend) — Optional external memory backend compatible with Claude Code, Cursor, Codex, and OpenCode.
  - [Auto-fetch](https://tinyhumans.gitbook.io/openhuman/features/obsidian-wiki/auto-fetch) — 20-minute sync loop that pulls fresh data from every connected integration into memory.
- [118+ Third-party Integrations](https://tinyhumans.gitbook.io/openhuman/features/integrations) — One-click OAuth into Gmail, Notion, GitHub, Slack, Stripe, Calendar, Drive, Linear, Jira, and 110+ more.
  - [Triggers](https://tinyhumans.gitbook.io/openhuman/features/integrations/triggers) — Live events from connected services that fire agent actions automatically.
- [Smart Token Compression (TokenJuice)](https://tinyhumans.gitbook.io/openhuman/features/token-compression) — Every tool call, scrape, and email passes through a compression layer before hitting any LLM. Cuts cost and latency by up to 80%.
- [Automatic Model Routing](https://tinyhumans.gitbook.io/openhuman/features/model-routing) — Routes each task to the right LLM (reasoning, fast, or vision) under one subscription.
  - [Local AI via Ollama](https://tinyhumans.gitbook.io/openhuman/features/model-routing/local-ai) — Optional on-device workloads with Ollama.
- [Native Tools](https://tinyhumans.gitbook.io/openhuman/features/native-tools) — The full toolbelt, shipped in the box: no plugins, no API keys, no MCP servers.
  - [Web Search](https://tinyhumans.gitbook.io/openhuman/features/native-tools/web-search) — Live web search.
  - [Web Scraper](https://tinyhumans.gitbook.io/openhuman/features/native-tools/web-scraper) — Pull clean text from any URL.
  - [Coder](https://tinyhumans.gitbook.io/openhuman/features/native-tools/coder) — Read, write, edit, patch, glob, grep, git, lint, test.
  - [Browser & Computer Control](https://tinyhumans.gitbook.io/openhuman/features/native-tools/browser-and-computer) — Open URLs, screenshot, click, type, mouse control.
  - [Cron & Scheduling](https://tinyhumans.gitbook.io/openhuman/features/native-tools/cron) — Recurring jobs, reminders, scheduled agent runs.
  - [Voice](https://tinyhumans.gitbook.io/openhuman/features/native-tools/voice) — Speech-to-text, text-to-speech (ElevenLabs), live Google Meet agent with lip-sync.
  - [Memory Tools](https://tinyhumans.gitbook.io/openhuman/features/native-tools/memory-tools) — Recall, store, forget, and search the Memory Tree.
  - [Agent Coordination](https://tinyhumans.gitbook.io/openhuman/features/native-tools/agent-coordination) — Spawn subagents, delegate to skills, plan, ask the user.
  - [System & Utilities](https://tinyhumans.gitbook.io/openhuman/features/native-tools/system-and-utilities) — Shell, Node.js, SQL, time, notifications, LSP.
- [Subconscious Loop](https://tinyhumans.gitbook.io/openhuman/features/subconscious) — Background ticks that let the agent think, sync, and act even when you've stopped typing.
- [Privacy & Security](https://tinyhumans.gitbook.io/openhuman/features/privacy-and-security) — Workflow data stays on-device, encrypted locally, treated as yours.
- [Cloud Deploy](https://tinyhumans.gitbook.io/openhuman/features/cloud-deploy) — Run OpenHuman on a cloud VM and connect from anywhere.

## Skills & Integrations

*Extend the agent with skills and connect your stack.*

- [Skills Overview](https://github.com/tinyhumansai/openhuman-skills) — Sandboxed QuickJS runtime, bridge APIs (SQLite, HTTP, state, cron, files, notifications), and the full SDK.
- [Skill Specification](https://github.com/tinyhumansai/openhuman-skills/blob/main/docs/SKILL_SPEC.md) — Authoring checklist, file layout, and integration conventions.
- [Built-in Skills](https://github.com/tinyhumansai/openhuman-skills/tree/main/src/core) — Notion integration, Gmail integration, and the `server-ping` reference skill.
- [Messaging Channels](https://tinyhumans.gitbook.io/openhuman/features/integrations#messaging-channels) — Telegram (primary, 80+ actions), Discord, and Web chat.
- [Integration Catalog](https://tinyhumans.gitbook.io/openhuman/features/integrations) — The full list of 118+ connectable services.

## Development & Contribution

*Build, extend, and contribute to OpenHuman itself.*

- [Contributing Guide](https://github.com/tinyhumansai/openhuman/blob/main/CONTRIBUTING.md) — Fork, build, validate, and open a PR.
- [Contributing for Beginners](https://github.com/tinyhumansai/openhuman/blob/main/CONTRIBUTING-BEGINNERS.md) — Step-by-step from installing tools to your first PR.
- [Architecture Overview](https://tinyhumans.gitbook.io/openhuman/developing/architecture) — System-level architecture: Agent Harness, Frontend, and Tauri Shell.
  - [Agent Harness](https://tinyhumans.gitbook.io/openhuman/developing/architecture/agent-harness) — The Rust core that manages models, tools, memory, and scheduling.
  - [Frontend](https://tinyhumans.gitbook.io/openhuman/developing/architecture/frontend) — React + TypeScript UI in `app/src/`.
  - [Tauri Shell](https://tinyhumans.gitbook.io/openhuman/developing/architecture/tauri-shell) — Desktop wrapper with CEF, notifications, and native plugins.
- [Building the Rust Core](https://tinyhumans.gitbook.io/openhuman/developing/building-rust-core) — Compile, test, and profile the Rust backend.
- [Testing Strategy](https://tinyhumans.gitbook.io/openhuman/developing/testing-strategy) — Unit, integration, and E2E test conventions.
- [E2E Testing](https://tinyhumans.gitbook.io/openhuman/developing/e2e-testing) — Docker-based end-to-end test suite.
- [Release Policy](https://tinyhumans.gitbook.io/openhuman/developing/release-policy) — Versioning, channels, and release cadence.
- [Agent Observability](https://tinyhumans.gitbook.io/openhuman/developing/agent-observability) — Tracing, metrics, and debugging agent behavior.
- [Code of Conduct](https://github.com/tinyhumansai/openhuman/blob/main/CODE_OF_CONDUCT.md)
- [Security Policy](https://github.com/tinyhumansai/openhuman/blob/main/SECURITY.md)

## Community

*Connect with the OpenHuman community and team.*

- [Discord](https://discord.tinyhumans.ai/) — Chat with the team and community, get help, share ideas.
- [Reddit](https://www.reddit.com/r/tinyhumansai/) — r/tinyhumansai — discussions, announcements, and showcases.
- [X / Twitter](https://x.com/tinyhumansai) — @tinyhumansai — official updates.
- [Creator on X](https://x.com/senamakel) — @senamakel — follow the creator.
- [GitHub Issues](https://github.com/tinyhumansai/openhuman/issues) — Bug reports and feature requests.
- [GitHub Discussions](https://github.com/tinyhumansai/openhuman/discussions) — Longer-form community conversations.
- [Contributor Rewards](https://github.com/tinyhumansai/openhuman/blob/main/docs/CONTRIBUTOR-REWARDS.md) — Free merch and special Discord access for contributors.

## Ecosystem & Complementary Tools

*Tools and platforms that work well with OpenHuman.*

- [Composio](https://composio.dev) — The integration proxy layer that powers OpenHuman's 118+ OAuth connections.
- [agentmemory](https://github.com/rohitg00/agentmemory) — Durable external memory store compatible with multiple coding agents. OpenHuman ships an optional backend for it.
- [Ollama](https://ollama.com) — Run local LLMs on-device. OpenHuman supports Ollama for optional local AI workloads.
- [Obsidian](https://obsidian.md) — The Memory Tree writes `.md` files into an Obsidian-compatible vault. Open, browse, and edit your agent's knowledge graph in Obsidian.
- [ElevenLabs](https://elevenlabs.io) — Powers OpenHuman's text-to-speech output with natural voice synthesis and mascot lip-sync.
- [Tauri](https://tauri.app) — The Rust-based desktop framework OpenHuman is built on.
- [QuickJS](https://bellard.org/quickjs/) — The sandboxed JavaScript runtime that hosts OpenHuman skills.

## Articles & Tutorials

*Community and official content.*

- [Karpathy's LLM Knowledgebase](https://x.com/karpathy/status/2039805659525644595) — The Obsidian-wiki workflow that inspired OpenHuman's Memory Tree. *(Andrej Karpathy)*
- [OpenHuman GitBook](https://tinyhumans.gitbook.io/openhuman/) — The official documentation portal covering features, architecture, and development.
- [OpenHuman: From Tool to Companion](https://zhuanlan.zhihu.com/p/2037697139778836269) — Deep dive into how OpenHuman builds a persistent knowledge model about you. *(zhihu.com, 简体中文)*
- [OpenHuman Quick Read](https://www.knightli.com/2026/05/15/openhuman-open-source-personal-ai-agent/) — Overview of OpenHuman's desktop-first agent architecture and roadmap. *(knightli.com, 简体中文)*
- [Getting Started with OpenHuman](https://openclawapi.org/blog/2026-05-17-openhuman-getting-started) — Comparison with OpenClaw and a walkthrough of OpenHuman's UI-first design. *(openclawapi.org, 简体中文)*
- [OpenHuman Architecture Deep Dive](https://blog.csdn.net/2502_91558627/article/details/161039764) — Technical breakdown of memory management, context understanding, tool calling, and model routing. *(CSDN, 简体中文)*
- [OpenHuman: AI Superintelligence in Minutes](https://www.cnblogs.com/itech/p/20046824) — Explains how Auto-fetch and Memory Trees eliminate the cold-start problem. *(cnblogs.com, 简体中文)*
- [OpenHuman Personal AI Superintelligence](https://txtmix.com/posts/tech/openhuman-personal-ai-superintelligence/) — Overview of 118+ integrations, Memory Tree, Obsidian Wiki, and TokenJuice. *(txtmix.com, 简体中文)*
- [OpenHuman Technical Deep Dive](https://www.cnblogs.com/chemanlau/p/20017653) — From installation to Memory Tree and agent architecture, a comprehensive walkthrough. *(cnblogs.com, 简体中文)*
- [OpenHuman on AI Toolset](https://ai-bot.cn/openhuman/) — Feature overview and context-aware desktop AI assistant introduction. *(ai-bot.cn, 简体中文)*
- [OpenHuman on Aitoolnet](https://www.aitoolnet.com/zh/openhuman) — Tool directory entry covering the persistent intelligence layer and subconscious system. *(aitoolnet.com, 简体中文)*
- [Exploring OpenHuman](https://aitoolly.com/zh/ai-news/article/2026-05-16-openhuman-exploring-the-new-open-source-personal-ai-superintelligence-focused-on-privacy-and-simplic) — Overview focused on privacy-first design and simplicity. *(aitoolly.com, 简体中文)*

*Have an article or tutorial to add? Open a PR.*

## Videos & Media

*Demos, talks, and walkthroughs.*

- [Product Hunt Launch](https://www.producthunt.com/products/openhuman) — OpenHuman on Product Hunt with community reviews and Q&A.
- [Trendshift](https://trendshift.io/repositories/23680) — Track OpenHuman's GitHub trending history and star growth.

*Have a video or talk to add? Open a PR.*

## News & Media Coverage

*Press and media mentions.*

- [OpenHuman Takes Silicon Valley by Storm](https://news.qq.com/rain/a/20260518A0733P00) — Tencent News coverage of OpenHuman's viral growth. *(腾讯新闻, 简体中文)*
- [Disrupting AI Assistants: The Open-Source Agent That Topped GitHub](https://news.qq.com/rain/a/20260515A0375G00) — Tencent News on OpenHuman reaching #1 on GitHub Trending. *(腾讯新闻, 简体中文)*
- [After Lobster and Horse, Human Arrives: The GitHub-Charting Open-Source Project](https://tech.ifeng.com/c/8tCd2wIw4iy) — Ifeng Tech coverage of the OpenHuman phenomenon. *(凤凰网科技, 简体中文)*

## Similar & Related Projects

*Other agent harnesses and personal AI projects. Products evolve — verify against each vendor.*

- [Claude Cowork](https://claude.ai) — Anthropic's desktop agent with code and tool capabilities.
- [OpenClaw](https://github.com/openclaw/openclaw) — Open-source terminal-first agent harness (MIT).
- [Hermes Agent](https://github.com/hermes/hermes) — Self-learning agent that observes your workflow (MIT).
- [Open Interpreter](https://github.com/OpenInterpreter/open-interpreter) — Natural language interface for your computer's capabilities.
- [Cline](https://github.com/cline/cline) — Autonomous coding agent for VS Code.
- [Aider](https://github.com/paul-gauthier/aider) — AI pair programming in your terminal.

## Related Awesome Lists

- [Awesome Tauri](https://github.com/tauri-apps/awesome-tauri) — Curated list of Tauri apps, plugins, and resources.
- [Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps) — LLM-powered applications and agents.
- [Awesome AI Agents](https://github.com/e2b-dev/awesome-ai-agents) — AI agent projects and frameworks.

---

## Contributing

Contributions welcome. Read the [contribution guidelines](CONTRIBUTING.md) before opening a PR.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the maintainers of this list have waived all copyright and related or neighboring rights to this work.