<p align="center">
  🇺🇸 <a href="./README.md">English</a> | 🇨🇳 简体中文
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
  一份精心整理的 <a href="https://github.com/tinyhumansai/openhuman">OpenHuman</a> 资源、工具、集成、教程与社区项目清单——属于你的个人 AI 超级智能。私密、简洁、极其强大。
</p>

---

## 目录

- [官方资源](#官方资源)
- [快速上手](#快速上手)
- [核心特性](#核心特性)
- [技能与集成](#技能与集成)
- [开发与贡献](#开发与贡献)
- [社区](#社区)
- [生态与互补工具](#生态与互补工具)
- [文章与教程](#文章与教程)
- [新闻与媒体报道](#新闻与媒体报道)
- [视频与媒体](#视频与媒体)
- [同类与相关项目](#同类与相关项目)
- [相关 Awesome 列表](#相关-awesome-列表)

---

## 官方资源

*由 OpenHuman 团队维护的一切。*

- [OpenHuman](https://github.com/tinyhumansai/openhuman) — 主仓库。基于 Tauri + React + Rust 构建的桌面 AI 框架。
- [OpenHuman 官网](https://tinyhumans.ai/openhuman) — 官方网站，提供下载（DMG、EXE、AppImage）和 Web 聊天入口。
- [OpenHuman 文档](https://tinyhumans.gitbook.io/openhuman/) — GitBook 文档，涵盖功能、架构和开发指南。
- [OpenHuman Skills](https://github.com/tinyhumansai/openhuman-skills) — 官方技能注册中心：通过 TypeScript 包为智能体扩展工具、集成和后台行为。
- [安装脚本（macOS/Linux）](https://raw.githubusercontent.com/tinyhumansai/openhuman/main/scripts/install.sh) — 一行 Shell 命令安装。
- [安装脚本（Windows）](https://raw.githubusercontent.com/tinyhumansai/openhuman/main/scripts/install.ps1) — 一行 PowerShell 命令安装。

## 快速上手

*从零到可用智能体的最快路径。*

- [快速入门指南](https://tinyhumans.gitbook.io/openhuman/overview/getting-started) — 官方入门引导。
- [下载页面](https://tinyhumans.ai/openhuman) — macOS、Windows、Linux 桌面构建版本。
- [从源码构建](https://tinyhumans.gitbook.io/openhuman/developing/getting-set-up) — 从源码构建完整技术栈（Rust + Node.js + Tauri）。

## 核心特性

*OpenHuman 的独特之处。每条链接指向更详细的文档。*

- [实时吉祥物](https://tinyhumans.gitbook.io/openhuman/features/mascot) — 会说话、能感知环境、记住你、通过潜意识循环在后台持续思考的桌面吉祥物。
  - [会议智能体](https://tinyhumans.gitbook.io/openhuman/features/mascot/meeting-agents) — 以真实参与者身份加入 Google Meet，拥有面孔、语音和上下文。
- [记忆树 + Obsidian Wiki](https://tinyhumans.gitbook.io/openhuman/features/obsidian-wiki) — 基于你数据构建的本地优先知识库。内容压缩至不超过 3k token，存储在 SQLite 中，并以 `.md` 文件形式镜像到兼容 Obsidian 的仓库中。
  - [记忆树](https://tinyhumans.gitbook.io/openhuman/features/obsidian-wiki/memory-tree) — 对你所有已连接服务的数据进行评分并折叠为层级化摘要树。
  - [agentmemory 后端](https://tinyhumans.gitbook.io/openhuman/features/obsidian-wiki/agentmemory-backend) — 可选的外部记忆后端，兼容 Claude Code、Cursor、Codex、OpenCode。
  - [自动拉取](https://tinyhumans.gitbook.io/openhuman/features/obsidian-wiki/auto-fetch) — 每 20 分钟从每个已连接集成拉取最新数据到记忆中。
- [118+ 第三方集成](https://tinyhumans.gitbook.io/openhuman/features/integrations) — 一键 OAuth 接入 Gmail、Notion、GitHub、Slack、Stripe、Calendar、Drive、Linear、Jira 及 110+ 更多服务。
  - [触发器](https://tinyhumans.gitbook.io/openhuman/features/integrations/triggers) — 来自已连接服务的实时事件，可自动触发智能体操作。
- [智能 Token 压缩（TokenJuice）](https://tinyhumans.gitbook.io/openhuman/features/token-compression) — 每次工具调用、抓取和邮件在触达任何 LLM 之前都经过压缩层处理。最多可降低 80% 的成本和延迟。
- [自动模型路由](https://tinyhumans.gitbook.io/openhuman/features/model-routing) — 在一个订阅下将每个任务分派到合适的 LLM（推理型、快速型或视觉型）。
  - [通过 Ollama 使用本地 AI](https://tinyhumans.gitbook.io/openhuman/features/model-routing/local-ai) — 可选通过 Ollama 在本地设备上运行模型。
- [原生工具](https://tinyhumans.gitbook.io/openhuman/features/native-tools) — 完整的工具集，开箱即用：无需插件、无需 API 密钥、无需 MCP 服务器。
  - [网络搜索](https://tinyhumans.gitbook.io/openhuman/features/native-tools/web-search) — 实时网络搜索。
  - [网页抓取](https://tinyhumans.gitbook.io/openhuman/features/native-tools/web-scraper) — 从任意 URL 提取干净文本。
  - [编码工具](https://tinyhumans.gitbook.io/openhuman/features/native-tools/coder) — 读取、写入、编辑、补丁、glob、grep、git、lint、test。
  - [浏览器与计算机控制](https://tinyhumans.gitbook.io/openhuman/features/native-tools/browser-and-computer) — 打开 URL、截图、点击、输入、鼠标控制。
  - [定时与调度](https://tinyhumans.gitbook.io/openhuman/features/native-tools/cron) — 循环任务、一次性提醒、定时智能体运行。
  - [语音](https://tinyhumans.gitbook.io/openhuman/features/native-tools/voice) — 语音转文字、文字转语音（ElevenLabs）、带口型同步的实时 Google Meet 智能体。
  - [记忆工具](https://tinyhumans.gitbook.io/openhuman/features/native-tools/memory-tools) — 在记忆树中回忆、存储、遗忘和搜索。
  - [智能体协调](https://tinyhumans.gitbook.io/openhuman/features/native-tools/agent-coordination) — 派生子智能体、委派技能、制定计划、询问用户。
  - [系统与实用工具](https://tinyhumans.gitbook.io/openhuman/features/native-tools/system-and-utilities) — Shell、Node.js、SQL、时间、通知、LSP。
- [潜意识循环](https://tinyhumans.gitbook.io/openhuman/features/subconscious) — 即使你停止输入，智能体仍在后台持续思考、同步和行动。
- [隐私与安全](https://tinyhumans.gitbook.io/openhuman/features/privacy-and-security) — 工作流数据保留在设备上、本地加密、始终属于你。
- [云端部署](https://tinyhumans.gitbook.io/openhuman/features/cloud-deploy) — 在云虚拟机上运行 OpenHuman，从任何地方连接。

## 技能与集成

*扩展智能体并接入你的技术栈。*

- [技能概览](https://github.com/tinyhumansai/openhuman-skills) — 沙箱化 QuickJS 运行时、桥接 API（SQLite、HTTP、状态、定时、文件系统、通知）和完整 SDK。
- [技能规范](https://github.com/tinyhumansai/openhuman-skills/blob/main/docs/SKILL_SPEC.md) — 开发清单、文件布局和集成约定。
- [内置技能](https://github.com/tinyhumansai/openhuman-skills/tree/main/src/core) — Notion 集成、Gmail 集成和 `server-ping` 参考技能。
- [消息渠道](https://tinyhumans.gitbook.io/openhuman/features/integrations#messaging-channels) — Telegram（主力，80+ 操作）、Discord 和 Web 聊天。
- [集成目录](https://tinyhumans.gitbook.io/openhuman/features/integrations) — 118+ 可连接服务的完整列表。

## 开发与贡献

*构建、扩展和贡献 OpenHuman 本身。*

- [贡献指南](https://github.com/tinyhumansai/openhuman/blob/main/CONTRIBUTING.md) — Fork、构建、验证并提交 PR。
- [初学者贡献指南](https://github.com/tinyhumansai/openhuman/blob/main/CONTRIBUTING-BEGINNERS.md) — 从安装工具到提交第一个 PR 的逐步指引。
- [架构概览](https://tinyhumans.gitbook.io/openhuman/developing/architecture) — 系统级架构：智能体框架、前端和 Tauri 壳。
  - [智能体框架](https://tinyhumans.gitbook.io/openhuman/developing/architecture/agent-harness) — 管理模型、工具、记忆和调度的 Rust 核心。
  - [前端](https://tinyhumans.gitbook.io/openhuman/developing/architecture/frontend) — `app/src/` 中的 React + TypeScript UI。
  - [Tauri 壳](https://tinyhumans.gitbook.io/openhuman/developing/architecture/tauri-shell) — 包含 CEF、通知和原生插件的桌面封装。
- [构建 Rust 核心](https://tinyhumans.gitbook.io/openhuman/developing/building-rust-core) — 编译、测试和分析 Rust 后端。
- [测试策略](https://tinyhumans.gitbook.io/openhuman/developing/testing-strategy) — 单元测试、集成测试和端到端测试约定。
- [端到端测试](https://tinyhumans.gitbook.io/openhuman/developing/e2e-testing) — 基于 Docker 的端到端测试套件。
- [发布策略](https://tinyhumans.gitbook.io/openhuman/developing/release-policy) — 版本管理、发布渠道和发布节奏。
- [智能体可观测性](https://tinyhumans.gitbook.io/openhuman/developing/agent-observability) — 追踪、指标和智能体行为调试。
- [行为准则](https://github.com/tinyhumansai/openhuman/blob/main/CODE_OF_CONDUCT.md)
- [安全政策](https://github.com/tinyhumansai/openhuman/blob/main/SECURITY.md)

## 社区

*与 OpenHuman 社区和团队建立联系。*

- [Discord](https://discord.tinyhumans.ai/) — 与团队和社区交流，获取帮助，分享想法。
- [Reddit](https://www.reddit.com/r/tinyhumansai/) — r/tinyhumansai — 讨论、公告和展示。
- [X / Twitter](https://x.com/tinyhumansai) — @tinyhumansai — 官方更新。
- [作者 X 账号](https://x.com/senamakel) — @senamakel — 关注作者。
- [GitHub Issues](https://github.com/tinyhumansai/openhuman/issues) — Bug 报告和功能请求。
- [GitHub Discussions](https://github.com/tinyhumansai/openhuman/discussions) — 更深入的社区讨论。
- [贡献者奖励](https://github.com/tinyhumansai/openhuman/blob/main/docs/CONTRIBUTOR-REWARDS.md) — 贡献者可获得免费周边和专属 Discord 访问权限。

## 生态与互补工具

*与 OpenHuman 良好配合的工具和平台。*

- [Composio](https://composio.dev) — 为 OpenHuman 118+ OAuth 连接提供支撑的集成代理层。
- [agentmemory](https://github.com/rohitg00/agentmemory) — 兼容多个编码智能体的持久化外部记忆存储。OpenHuman 内置了可选后端支持。
- [Ollama](https://ollama.com) — 在本地设备上运行 LLM。OpenHuman 支持通过 Ollama 进行可选的本地 AI 工作负载。
- [Obsidian](https://obsidian.md) — 记忆树将 `.md` 文件写入兼容 Obsidian 的仓库。在 Obsidian 中打开、浏览和编辑智能体的知识图谱。
- [ElevenLabs](https://elevenlabs.io) — 为 OpenHuman 提供自然语音合成和吉祥物口型同步的文字转语音引擎。
- [Tauri](https://tauri.app) — OpenHuman 所基于的 Rust 桌面框架。
- [QuickJS](https://bellard.org/quickjs/) — 托管 OpenHuman 技能的沙箱化 JavaScript 运行时。

## 文章与教程

*社区和官方内容。*

- [Karpathy 的 LLM 知识库](https://x.com/karpathy/status/2039805659525644595) — 启发 OpenHuman 记忆树的 Obsidian-wiki 工作流。*(Andrej Karpathy)*
- [OpenHuman GitBook](https://tinyhumans.gitbook.io/openhuman/) — 覆盖功能、架构与开发的官方文档门户。
- [GitHub 2.3k Star，OpenHuman 一个开源的超级智能体助手](https://zhuanlan.zhihu.com/p/2037697139778836269) — 深度解析 OpenHuman 如何构建关于你的持久知识模型，从工具到伙伴。*(知乎)*
- [OpenHuman 速读：开源个人 AI Agent 的桌面化路线](https://www.knightli.com/2026/05/15/openhuman-open-source-personal-ai-agent/) — 桌面化 agent 架构与路线图概览。*(knightli.com)*
- [OpenHuman 入门指南：比 OpenClaw 更易用的开源 AI 助手](https://openclawapi.org/blog/2026-05-17-openhuman-getting-started) — 与 OpenClaw 的对比及 OpenHuman UI 优先设计的导览。*(openclawapi.org)*
- [OpenHuman 开源项目详解：个人 AI 助手架构与核心技术拆解](https://blog.csdn.net/2502_91558627/article/details/161039764) — 记忆管理、上下文理解、工具调用、模型调度等关键技术的详细拆解。*(CSDN)*
- [OpenHuman：一个让你在几分钟内拥有 AI 超级智能的开源项目](https://www.cnblogs.com/itech/p/20046824) — 解释 Auto-fetch 和记忆树如何消除冷启动问题。*(博客园)*
- [OpenHuman：你的个人AI超智能体，私有、简单、极其强大](https://txtmix.com/posts/tech/openhuman-personal-ai-superintelligence/) — 118+ 集成、记忆树、Obsidian Wiki 和 TokenJuice 全面概览。*(txtmix.com)*
- [OpenHuman 深度技术解析：从安装到记忆树与智能体架构](https://www.cnblogs.com/chemanlau/p/20017653) — 从安装到记忆树和智能体架构的全面导览。*(博客园)*
- [OpenHuman - 开源桌面端 AI 助手，能主动感知工作上下文](https://ai-bot.cn/openhuman/) — 功能概览与上下文感知桌面 AI 助手介绍。*(AI工具集)*
- [OpenHuman - 你的个人AI超级智能](https://www.aitoolnet.com/zh/openhuman) — 工具目录条目，涵盖持久化智能层与潜意识系统。*(Aitoolnet)*
- [探索 OpenHuman：聚焦隐私与简洁的开源个人 AI 超级智能](https://aitoolly.com/zh/ai-news/article/2026-05-16-openhuman-exploring-the-new-open-source-personal-ai-superintelligence-focused-on-privacy-and-simplic) — 聚焦隐私优先设计理念与简洁性的概览。*(aitoolly.com)*

*有文章或教程要添加？提交 PR。*

## 视频与媒体

*演示、演讲和导览。*

- [Product Hunt 发布](https://www.producthunt.com/products/openhuman) — Product Hunt 上的 OpenHuman，含社区评论与问答。
- [Trendshift](https://trendshift.io/repositories/23680) — 追踪 OpenHuman 在 GitHub Trending 上的历史和 Star 增长。

*有视频或演讲要添加？提交 PR。*

## 新闻与媒体报道

*媒体与新闻报道。*

- [OpenHuman刷屏硅谷，开源、免费、能接100多个应用](https://news.qq.com/rain/a/20260518A0733P00) — 腾讯新闻报道 OpenHuman 的病毒式增长。*(腾讯新闻)*
- [颠覆 AI 助手！这款登顶 GitHub 的开源 Agent，普通人直接封神](https://news.qq.com/rain/a/20260515A0375G00) — 腾讯新闻报道 OpenHuman 登顶 GitHub Trending 榜首。*(腾讯新闻)*
- [虾、马之后，人类登场！这个霸榜GitHub项目火了](https://tech.ifeng.com/c/8tCd2wIw4iy) — 凤凰网科技对 OpenHuman 现象的报道。*(凤凰网科技)*

## 同类与相关项目

*其他智能体框架和个人 AI 项目。产品持续演进——请以各厂商最新情况为准。*

- [Claude Cowork](https://claude.ai) — Anthropic 的桌面智能体，具备代码和工具能力。
- [OpenClaw](https://github.com/openclaw/openclaw) — 开源终端优先的智能体框架（MIT）。
- [Hermes Agent](https://github.com/hermes/hermes) — 通过观察你工作流进行自学习的智能体（MIT）。
- [Open Interpreter](https://github.com/OpenInterpreter/open-interpreter) — 用自然语言控制你计算机的能力。
- [Cline](https://github.com/cline/cline) — VS Code 中的自主编码智能体。
- [Aider](https://github.com/paul-gauthier/aider) — 终端中的 AI 结对编程。

## 相关 Awesome 列表

- [Awesome Tauri](https://github.com/tauri-apps/awesome-tauri) — Tauri 应用、插件和资源的精选列表。
- [Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps) — LLM 驱动的应用与智能体。
- [Awesome AI Agents](https://github.com/e2b-dev/awesome-ai-agents) — AI 智能体项目与框架。

---

## 贡献

欢迎贡献。提交 PR 前请阅读[贡献指南](CONTRIBUTING.md)。

---

## 许可证

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

在法律允许的范围内，本列表的维护者已放弃对本作品的全部著作权及相关或邻接权利。