<p align="center">
  <img src="docs/images/copilot.svg" width="80" alt="Copilot CLI" />
</p>

<h1 align="center">everything-copilot-cli</h1>

<p align="center">
  <strong>面向 GitHub Copilot CLI 的 Copilot-first 指南与配置系统</strong><br/>
  Agents · Skills · Rules · 多AI协同编排
</p>

<p align="center">
  <a href="LICENSE"><img src="docs/images/badge-license.svg" alt="MIT License" /></a>
  <a href="#"><img src="docs/images/badge-copilot-cli-ready.svg" alt="Copilot CLI Ready" /></a>
  <a href="#"><img src="docs/images/badge-models.svg" alt="20+ Models" /></a>
  <a href="#"><img src="docs/images/badge-agents.svg" alt="8 Agents" /></a>
  <a href="#"><img src="docs/images/badge-skills.svg" alt="117 Skills" /></a>
  <a href="https://skills.sh/drvoss/everything-copilot-cli"><img src="https://skills.sh/b/drvoss/everything-copilot-cli" alt="skills.sh installs" /></a>
  <a href="#多ai协同编排-"><img src="docs/images/badge-multi-ai.svg" alt="Multi-AI Orchestrator" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.ja.md">日本語</a>
</p>

---

## 这是什么？

**everything-copilot-cli** 是一个用于在 GitHub 上运营 AI 辅助软件交付的 Copilot-first 操作套件。

这个仓库围绕三个理念构建：

- **GitHub 作为 system of record** —— Issue、PR、Actions 与代码搜索不是附属信息，而是一等输入
- **Copilot CLI 作为 orchestration hub** —— 将任务路由给合适的模型或 agent，并把结果重新汇入 GitHub 流程的协调层
- **模型选择是 routing，而不是 loyalty** —— 在 Copilot 内按任务选择 GPT、Claude、Gemini；当外部 specialist tool 更合适时，再编排 Codex CLI 之类的工具

因此，这个仓库提供的是一整套 agents、skills、rules、MCP 配置与 orchestration patterns：能 portable 的部分保持 portable，需要原生能力的部分则明确采用 Copilot-native 方式。

> 若想了解本仓库的 community patterns 如何协调 Claude Code、Codex CLI、Cursor CLI 与 Antigravity CLI（`agy`）等外部 specialist workers，请参见 [多AI协同编排](#多ai协同编排-)。

---

## 设计原则

| 原则 | 实际含义 |
|------|----------|
| **GitHub 作为 system of record** | 所有 workflow 都从 GitHub 开始并回到 GitHub。Issue 是任务输入，PR 是 agent 输出，Actions 是观测层。 |
| **Copilot CLI 作为 orchestration hub** | Copilot 不只是生成代码，而是协调 specialist。Claude 擅长深度推理，Codex 擅长快速生成，Cursor 擅长基于 IDE 共享上下文进行 repo-aware 编辑，Antigravity（`agy`）覆盖 multi-model / multimodal 分析；Copilot 负责路由与综合。 |
| **模型选择是 routing，不是 loyalty** | 没有一个单一模型能赢下所有任务。本仓库中的 skills 与 patterns 都围绕“把子任务路由给最合适的模型”来设计。 |
| **Portable core, Copilot-native layer** | 大多数 skills 都可运行在 agentskills.io 兼容 runtime 中。Copilot 专属能力被明确隔离在 `skills/copilot-exclusive/` 下，因此你始终知道哪些部分依赖原生 Copilot 能力。 |

---

## 为什么选择 Copilot CLI？

让 Copilot CLI 成为 multi-AI 开发 workflow 强力枢纽的，主要是三项能力：

**GitHub-native access** —— Copilot CLI 内置 GitHub MCP server。Issue、PR、Actions 日志与代码搜索都是结构化工具调用，不是抓取来的文本，也不需要额外的 GitHub 集成层。

**多模型路由** —— 在同一会话里，可以通过 `/model` 或按 agent 覆盖来切换 GPT、Claude、Gemini 等模型家族。架构任务用高阶推理模型，样板代码用快速模型，分诊用低成本模型。

**编排原语** —— Plan Mode、Autopilot、Fleet、Background Delegation 以及内置 SQLite session DB，提供了构建复杂 multi-agent workflow 的基础部件。当外部 specialist tool 更适合时，本仓库的 orchestration patterns 也说明了如何把任务委派给 Codex CLI、Claude Code、Cursor CLI 或 Antigravity CLI（`agy`），并把结果重新带回 GitHub。

<details>
<summary>完整能力参考（11 项）</summary>

| # | 优势 | 说明 |
|---|------|------|
| 1 | **GitHub-Native Integration** | Issue、PR、Actions、代码搜索——全部通过内置 MCP 完成，无需额外配置。 |
| 2 | **20+ Model Selection** | GPT-6.x、Claude Sonnet/Opus 5.5、Gemini 4 Hydrogen——可按任务选择最合适模型（用 `/model` 查看当前列表）。 |
| 3 | **IDE ↔ CLI Seamless Switching** | 在 VS Code、JetBrains 与终端中共享同一 Copilot 上下文。 |
| 4 | **Plan Mode** | 结构化文本规划——在编写任何代码前先生成分步实施计划。 |
| 5 | **Autopilot Mode** | 带护栏的自主任务执行。 |
| 6 | **Background Agents** | 通过 `&` 或 `/delegate` 委托云端 Copilot agents；可随时用 `/resume` 恢复。 |
| 7 | **Fleet Mode** | 并行 agent 执行——将工作同时分配给多个 agents。 |
| 8 | **Session SQL Database** | 内置每会话 SQLite，用于结构化数据、todo 跟踪与状态管理。 |
| 9 | **Cross-Session Memory** | 通过 `session_store` 检索并复用过往会话历史。 |
| 10 | **LSP First-Class Support** | 集成 Language Server Protocol，提供精准代码智能。 |
| 11 | **Multi-AI Orchestrator** | 以 Copilot 为元枢纽，编排 Claude Code、Codex、Cursor CLI 与 Antigravity（`agy`）。_(community pattern)_ |

</details>

---

## 快速开始

安装下面两个插件中的一个：

```bash
# 添加本仓库的 marketplace
copilot plugin marketplace add drvoss/everything-copilot-cli

# 安装完整集合（推荐）
copilot plugin install everything-copilot-cli@everything-copilot-cli

# 仅安装特定工作流
copilot plugin install copilot-native-workflows@everything-copilot-cli
```

请只选择其中一个。完整集合已经包含这 9 个特定工作流 skill，同时安装两者会造成名称重叠。插件只安装 skills；如果还要把 instructions、rules、contexts 和 agents 写入目标项目，请继续使用原有的 clone + setup 流程：

```bash
# 1. Install GitHub Copilot CLI
npm install -g @github/copilot

# 2. Clone this repository
git clone https://github.com/drvoss/everything-copilot-cli.git
cd everything-copilot-cli

# 3. 验证刚克隆的仓库
npm install && npm run setup

# 4. 将集合安装到你的项目中
npm run setup -- --target /path/to/your-project
```

第一条命令会快速验证 README 中的 clone + setup 流程。第二条命令也仍然在这个仓库根目录执行，并把这套集合安装到 `--target` 指定的项目路径中。

在第 4 步中，你可以选择以下安装配置：

| 配置 | 是否推荐 | 安装内容 |
|---|---|---|
| `minimal` | 适合轻量开始 | 只安装 `.github/copilot-instructions.md` |
| `recommended` | **是** | starter instructions、agents、skills、rules |
| `full` | 适合高级场景 | 安装全部内容，包括 contexts |
| `custom` | 需要精细控制时 | 带说明逐项选择每个组件 |

setup 会把项目 instructions 写入 `.github/copilot-instructions.md`，并把 custom agents 安装到 `.github/agents/`、project skills 安装到 `.github/skills/`、rules 安装到 `.github/copilot/rules/`。`full` 配置还会把 contexts 安装到 `.github/copilot/contexts/`。

这个仓库里的 `npm run setup` 仍然是一次性安装完整配置的最快方式：它会一起安装 instructions、rules、contexts、agents 和 skills。如果你只想单独添加或移除某一个 skill，可以使用 GitHub Copilot CLI v1.0.85+ 的 `copilot skill` 命令：

```bash
# 从本地文件把 skill 安装到这个仓库
copilot skill add --project ./skills/development/fix-build-errors/SKILL.md

# 从 URL 把 skill 安装到这个仓库
copilot skill add --project https://example.com/path/to/SKILL.md

# 把本地目录注册为 skill 来源（是注册，不是复制）
copilot skill add ./skills/development/fix-build-errors

# 按名称移除已安装的 skill
copilot skill remove fix-build-errors
```

如果你想把这个仓库的 instructions、rules、contexts、agents 和 skills 一起装好，请使用 `npm run setup`。
如果你只想通过 CLI 一次添加或移除一个 skill，请使用 `copilot skill add/remove`。传入文件或 URL 时会
**复制**到 `~/.copilot/skills/<name>/SKILL.md`，加上 `--project` 则复制到项目的 `.github/skills`；
传入目录时不会复制，而是**注册为 skill 来源**，因此 `--project` 不适用。旧形式
`copilot plugins install/remove --skill` 及其 `--scope` 参数已在 Copilot CLI v1.0.85 中退役。
自 v1.0.121 起，`copilot skill remove NAME` 也会删除 `copilot skill list` 中显示的项目 skill，
包括 `.agents/skills`、`.claude/skills` 和当前目录的 `.github/skills` 中的 skill。若多个来源有同名 skill，
删除前请先在 `copilot skill list` 中确认路径。
Copilot 还支持 marketplace 管理以及按资源启用或禁用；详情请参阅 [plugin 与 marketplace 生命周期指南](guides/copilot-exclusive-features.md#plugin-and-marketplace-lifecycle)。

随后打开终端，开始使用安装到项目中的 agent、skill 与规则：

```bash
# Start a session in your project directory
cd your-project
copilot
```

启动 `copilot` 后，可以用下面的方法快速确认安装是否被识别：

```text
- 启动横幅应显示项目 custom instruction，并且 project skills / agents 数量会增加。
- 运行 `/instructions` 时，应看到已安装的 project instructions。
- 运行 `/skills` 时，除了 built-in 项目，还应看到 project skills。
- 运行 `/agent` 时，应看到 `planner` 等 custom agents。
- 如果只看到 built-in skills、看不到 project agents，说明当前仓库里还没有成功识别这套集合。
```

```bash
# Use the planner agent (inside the session)
> Design a REST API for user management — use plan mode

# Run TDD workflow
> Add tests for the auth module using TDD

# Orchestrate multiple AIs
> Claude reasons architecture, Codex implements, Copilot reviews — delegate accordingly
```

> 详细说明请参见[快速入门指南](guides/the-quickstart-guide.md)。
> 如果你想直接复制粘贴完成一套入门实操，请参见 [Beginner Skills Tutorial](guides/the-beginner-skills-tutorial.zh.md)。

### 在 Claude Code 中使用这些技能

这些技能采用开放的 Agent Skills 格式，因此 Claude Code 也可以使用：

```bash
claude plugin marketplace add drvoss/everything-copilot-cli
claude plugin install everything-copilot-cli@everything-copilot-cli
```

我们在 Claude Code 2.1.311（Windows 11）上做了验证：当时的 109 个技能全部可以安装并运行，既支持 `/everything-copilot-cli:stack-detector` 这样的斜杠调用，也支持 Claude 自行选择技能的自动调用。插件中的技能名带有插件前缀，因此在 Claude Code 中同时安装完整集合与 `copilot-native-workflows` 不会冲突。

该装哪个插件：完整集合（`everything-copilot-cli`，117 个技能）或精简包（`copilot-native-workflows`，9 个技能），二选一即可。如果两个都装，让 Claude 自行选择时，同名技能会选用完整集合中的那一份。更新时运行 `claude plugin update everything-copilot-cli@everything-copilot-cli` 并重启 Claude Code；两个插件的版本都是 0.1.1。

有两点需要说明：

- **自定义智能体仍保持为 Copilot 专用。** Claude Code 插件只包含技能。这是格式差异，而不是质量差距：每个工具定义智能体所用的 frontmatter 各不相同。我们的智能体指定的是 Copilot CLI 的工具名（`view`、`grep`、`task`）和模型，而 Claude Code 要求使用自己的工具名（`Read`、`Grep`、`Agent`），并且不会启动工具列表无法解析的子智能体。

  与其维护两套逐渐分歧的副本，我们选择维护一套面向 Copilot CLI 的智能体，并在 Claude Code 插件中去掉它们，以免出现无法运行的智能体。欢迎贡献面向 Claude Code 的智能体集合。
- **部分技能是围绕 Copilot CLI 功能编写的。** `copilot-exclusive` 中的技能（Plan Mode、Autopilot、`/delegate`）以及少数 PowerShell 示例描述的是 Copilot CLI 的工作流。它们在 Claude Code 中也能加载，但这些部分在 Copilot CLI 中最有用。

### 在 Cursor 和 Antigravity 中使用这些技能

两个工具读取的都是同一种 Agent Skills 格式，可按喜好选择方式：

```bash
# Cursor Agent CLI 或 Antigravity CLI — 安装到项目的 .agents/skills
npx skills add drvoss/everything-copilot-cli --agent cursor
npx skills add drvoss/everything-copilot-cli --agent antigravity-cli

# Antigravity CLI — 从 GitHub 以原生插件方式安装
agy plugin install https://github.com/drvoss/everything-copilot-cli
```

我们在 Cursor Agent CLI 2026.10.22 和 Antigravity CLI 1.4.7（Windows 11）上做了验证：当时的 109 个技能全部被发现，`/conventional-branch` 这样的斜杠调用在两个工具中都能工作。Cursor 通过本地插件文件夹和 `npx skills` 路径测试。Cursor 也会读取我们的 `.claude-plugin/marketplace.json`：用 `cursor-agent plugin marketplace add drvoss/everything-copilot-cli` 注册并索引市场，然后在 Cursor 应用的 Customize → Plugins 中安装插件（CLI 没有插件安装命令）。

我们在应用中验证了安装：安装 `copilot-native-workflows` 后，技能会出现在 Customize → Skills 中，`cursor-agent -p "..." --mode=ask --trust` 无需 `--plugin-dir` 即可从插件缓存加载 `stack-detector`。8 个 Copilot 格式的代理不会被加载（Subagents 标签页为空）。在一次运行于远程环境（`/home/ubuntu/.cursor/skills-cursor`）的聊天中，该技能不可用，因此请使用本地 Agent 或 CLI。插件技能是否出现在 `/` 斜杠列表中尚未验证，请按名称请求。

市场注册会固定在添加时的提交上，`marketplace update` 只刷新索引时间。要获取更新的提交，请先运行 `cursor-agent plugin marketplace remove everything-copilot-cli`，再不带 `--git-ref` 重新运行 `marketplace add drvoss/everything-copilot-cli`。

该装哪个插件：市场中有完整集合（117 个技能）和精简包 `copilot-native-workflows`（9 个技能），安装其中一个即可。

需要了解：

- **智能体不会被加载。** 与 Claude Code 一样，这两个工具都不会识别 Copilot 格式的 8 个智能体；技能仍可正常安装和运行。
- **Antigravity 的无头模式默认拒绝 shell 命令。** 在 `agy -p` 下用自然语言请求（如"检测这个项目的技术栈"）时，使用 PowerShell 的技能需要命令权限，因此可能返回空响应。请使用斜杠调用或交互式运行，或自行授予权限。
- **`copilot-exclusive` 中的技能描述的是 Copilot CLI 功能。** 例如 `plan-mode-mastery` 讲的是仅 Copilot CLI 才有的 Plan Mode 和 SQL todo。

### 获取方式

| 渠道 | 命令或链接 | 状态 |
|---|---|---|
| Copilot CLI 市场 | `copilot plugin marketplace add drvoss/everything-copilot-cli` | 可用 |
| Claude Code 市场 | `claude plugin marketplace add drvoss/everything-copilot-cli` | 可用（仅技能） |
| Antigravity CLI | `agy plugin install https://github.com/drvoss/everything-copilot-cli` | 可用 |
| Cursor 市场 | `cursor-agent plugin marketplace add drvoss/everything-copilot-cli`，然后在 Customize → Plugins 中安装 | 注册和应用内安装已验证；本地应用和 CLI 可加载技能，代理不会加载 |
| skills.sh（`npx skills`） | [skills.sh/drvoss/everything-copilot-cli](https://skills.sh/drvoss/everything-copilot-cli) | 已收录；可安装到 Cursor、Antigravity 等 |
| GitHub Release | [v0.1.1](https://github.com/drvoss/everything-copilot-cli/releases/tag/v0.1.1) | 已发布；`v*` 标签受保护 |

尚未向 Claude 目录和 awesome-copilot 提交。

---

## 仓库结构

```text
everything-copilot-cli/
├── .github/plugin/                # Copilot CLI 市场清单
├── .claude-plugin/                # Claude Code 插件 + 市场清单
├── plugins/                       # 生成的精选包 (copilot-native-workflows)
├── agents/                        # Agent definitions (8 core agents)
│   ├── planner.md
│   ├── architect.md
│   ├── code-reviewer.md
│   ├── security-reviewer.md
│   ├── tdd-guide.md
│   ├── build-error-resolver.md
│   ├── doc-updater.md
│   └── refactor-cleaner.md
│
├── skills/                        # Reusable workflow skills (117 total)
│   ├── copilot-exclusive/         #   ★ Copilot-only skills (26)
│   ├── development/               #   Dev skills (30)
│   ├── documentation/             #   Doc skills (6)
│   ├── security/                  #   Security skills (13)
│   ├── testing/                   #   Test skills (7)
│   ├── workflow/                  #   Workflow skills (27)
│   ├── product/                   #   Product skills (5)
│   └── content/                   #   Content & GEO skills (3)
│
├── rules/                         # Coding rules & guidelines
│   ├── common/                    #   Universal rules (6)
│   ├── languages/                 #   Language-specific: TS, Python, Go, C#, Java, C++
│   └── frameworks/                #   Framework rules (8)
│
├── orchestration/                 # ★ Multi-AI Orchestration
│   ├── patterns/                  #   11 orchestration patterns
│   ├── configs/                   #   MCP bridge configs
│   ├── skills/                    #   Orchestration skills (9)
│   ├── templates/                 #   Reusable orchestrator templates
│   └── examples/                  #   Real-world examples (6)
│
├── guides/                        # 17 comprehensive guides
├── mcp-configs/                   # MCP server configurations (7 files; 6 configs + README)
├── examples/                      # Project-specific copilot-instructions
│   ├── nextjs-app/
│   ├── python-api/
│   ├── dotnet-webapp/
│   └── monorepo/
│
├── contexts/                      # Context presets
├── references/                    # Checklist & pattern references（根目录 + 子目录共 14 个文件）
│   ├── github-actions-efficiency/ #   Actions 效率审计参考
│   ├── github-codespaces-efficiency/ # Codespaces 优化指南
│   ├── security-scan/             #   按技术栈拆分的安全参考
│   ├── testing-patterns.md        # AAA structure, mocking, component/API/E2E patterns
│   ├── security-checklist.md      # OWASP Top 10, auth, input validation, security headers
│   ├── performance-checklist.md   # Core Web Vitals, frontend/backend optimization
│   ├── accessibility-checklist.md # WCAG 2.1 AA, keyboard nav, screen reader, forms
│   └── ecosystem-monitoring-playbook.md # 监控节奏、提示模板与 adopt/adapt/reject 输出约定
├── scripts/                       # Setup & migration tools
└── tests/                         # Test suite
```

---

## 核心组件

### 智能体（Agent）（8 个核心）

预配置的 agent 定义——每个都包含特定角色、system prompt 与工具集。它们按 Copilot CLI 的 agent 格式编写；Claude Code 插件为何只包含技能，请参见 [在 Claude Code 中使用这些技能](#在-claude-code-中使用这些技能)。

| Agent | 用途 |
|-------|------|
| **planner** | 将任务拆解为可执行的结构化计划，并跟踪依赖关系 |
| **architect** | 设计系统架构与组件边界 |
| **code-reviewer** | 审查代码中的缺陷、逻辑错误与安全问题 |
| **security-reviewer** | 聚焦安全审计，并进行 OWASP/CWE 分类 |
| **tdd-guide** | Test-Driven Development 工作流——red/green/refactor |
| **build-error-resolver** | 诊断并修复构建/编译错误 |
| **doc-updater** | 使文档与代码变更保持同步 |
| **refactor-cleaner** | 识别并执行安全的重构机会 |

### 技能（Skill）（共 117 个 · 8 个类别）

按类别组织的可复用工作流技能。全部遵循 [agentskills.io](https://agentskills.io) 规范。

<details>
<summary><strong>★ Copilot 专属技能（26）</strong></summary>

利用 GitHub Copilot CLI 独有能力的 skills：

| Skill | 说明 |
|-------|------|
| `context-prime` | 会话启动时加载项目上下文（README、文件树、提交记录、技术栈） |
| `session-management` | 使用内置 SQLite 进行 todo 跟踪与结构化状态管理 |
| `plan-mode-mastery` | 带审批流程的结构化文本规划 |
| `autopilot-patterns` | 带护栏的自主执行模式 |
| `background-agent` | 通过 `&` / `/delegate` 委托云端 agents |
| `fleet-parallel` | 使用 `/fleet` 进行并行 agent 执行 |
| `github-code-search` | 使用 GitHub 全局代码搜索查找真实实现示例，并将结果注入为上下文 |
| `github-pr-workflow` | PR 工作流 — 通过内置 GitHub MCP 读取，用 `/pr` 或 `gh` 创建和合并 |
| `github-issue-triage` | 批量 Issue 分类与分诊 |
| `github-codespaces-efficiency` | 审计 GitHub Codespaces 的启动时间、机器规格、prebuild 范围与成本，并在保留必要开发工具的前提下优化 |
| `actions-debugging` | 利用原生 Actions 访问能力调试 CI 失败 |
| `cross-session-memory` | 检索并恢复先前的会话上下文 |
| `copilot-memory` | 审查并整理 CLI、云代理与代码评审共享的仓库级 Copilot Memory |
| `knowledge-curator` | 将反复出现的经验沉淀为持久的项目指引 |
| `mcp-builder` | 构建新的 MCP server，并完成校验、热重载与端到端测试 |
| `multi-model-strategy` | 按任务选择合适模型 |
| `mcp-ecosystem` | 通过自定义 MCP server 扩展能力 |
| `ide-switching` | VS Code ↔ CLI 无缝上下文切换 |
| `scope-guard` | 将任务锁定在狭窄的可写范围内，并为高风险变更加上显式停止规则 |
| `team-planner` | 通过 SQL roster + `/fleet` 分发，组建专家 agent 团队 |
| `agentic-engineering` | 设计 15 分钟任务单元、eval-first 循环与显式 I/O 契约 |
| `stack-detector` | 扫描项目技术栈并推荐本集合中的相关 skills 与规则 |
| `task-intake-router` | 将传入任务路由到合适的模式、agent type、模型与委托路径 |
| `ecosystem-intake` | 将精选生态来源转成 adopt/adapt/reject 待办候选 |
| `sub-agent-sandboxing` | 为委托任务增加循环检测、熔断器与沙箱升级规则，在接受输出前先加上运行时护栏 |
| `token-cost-optimizer` | 在大型 Copilot 任务前主动压低模型、上下文与并行带来的计费压力 |

</details>

<details>
<summary><strong>开发技能（30）</strong></summary>

| Skill | 说明 |
|-------|------|
| `api-and-interface-design` | 在实现前先定义公开 API / CLI / webhook / SDK 的契约 |
| `design-reference-extraction` | 实测参考页面（从截图读取的值标为推定）并整理为设计令牌，用样张页面重新测量验证后再写入 DESIGN.md |
| `design-to-code` | 把 Figma 画板、截图或交付说明用现有 token 与组件实现为正式 UI，并在每个断点与设计稿对比 |
| `go-runtime-debugging` | 用 -race、goroutine 转储、pprof、trace 与 Delve 诊断 Go 的 panic、挂起、死锁、goroutine/内存泄漏与数据竞争 |
| `kubernetes-maintenance-preflight` | 在 drain Kubernetes 节点前做只读预检：Pod 分类、PodDisruptionBudget 允许值、其他节点上的就绪端点、记录 go/no-go |
| `tdd-workflow` | Red → Green → Refactor 循环 |
| `code-review` | 带严重级别的结构化评审 |
| `cpp-debugging` | 当 C++ 故障涉及对象生命周期、未定义行为、原生崩溃或仅在调试器中显现的状态时，先用符号、sanitizer 与平台原生调试器定位根因，再避免症状式修补 |
| `fix-github-issue` | 读取 Issue → 定位 bug → 修复 → 测试 → PR |
| `implement` | 将 PRD、规格或 Issue 通过五步循环（TDD → 类型检查 → 全量测试 → /review → commit）转化为已提交的代码 |
| `fix-build-errors` | 诊断并解决构建失败 |
| `improve-codebase-architecture` | 当代码库变得难以修改、测试或理解时，梳理架构摩擦点，并把一个更深的模块候选收敛为可执行的重构方向 |
| `performance-optimization` | 基于测量定位瓶颈，并验证性能优化是否真实生效 |
| `pr-multi-perspective-review` | 六视角 PR 评审：PM / Dev / QA / Security / DevOps / UX |
| `review` | 以固定 git 基准点为参照，从仓库规范与原始规格两个独立维度审查变更 |
| `receiving-code-review` | 对照代码库验证评审反馈，用技术论据反驳而非表演式附和 |
| `prototype` | 当设计问题仍然模糊时，快速构建只为回答一个问题的临时 logic/UI 原型，并预期后续删除或吸收 |
| `refactor-clean` | 安全地移除死代码并简化逻辑 |
| `diagnose` | 先构建最快的反馈回路，再给主要假设排序，并只添加能缩小搜索范围的定向观测 |
| `source-driven-development` | 先核对官方文档与 API，再开始实现的 source-first 开发方式 |
| `spec-driven-development` | 先写技术规范再编码——先定义接口、结构与边界 |
| `context-engineering` | 优化向 AI agent 传递信息——减少噪声、提升信号 |
| `deprecation-and-migration` | 通过三阶段流程安全移除旧 API 并迁移到新模式 |
| `skill-creator` | 根据工作流描述生成新的 SKILL.md 脚手架 |
| `systematic-debugging` | 采用 reproduce → isolate → hypothesize → verify 的四阶段调试流程 |
| `terraform-safe-workflow` | 安全修改 Terraform/OpenTofu：校验、审查保存的 plan、只 apply 该 plan、确认重新 plan 为空、用 moved/import 恢复 |
| `zoom-out` | 从局部代码细节上移一个抽象层级，梳理所属模块、调用方，并用项目术语重述系统作用 |

**组合技能**（当两种技术同时使用时启用）：

| Skill | 说明 |
|-------|------|
| `nextjs-prisma` | 面向 Next.js App Router + Prisma 项目的类型安全数据获取与 Server Actions |
| `react-vitest` | 面向 React + Vitest 项目的组件测试配置与模式 |
| `nestjs-prisma` | 面向 NestJS + Prisma 的 PrismaService 单例、仓储模式与单元测试 |

</details>

<details>
<summary><strong>文档技能（6）</strong></summary>

| Skill | 说明 |
|-------|------|
| `add-to-changelog` | Keep a Changelog 格式与 semver 版本同步 |
| `doc-update` | 在实现变更时同步更新文档 |
| `document-generate` | 为功能、模块或项目从源码新建 Diataxis 文档覆盖 |
| `api-documentation` | 从源码生成并维护 API 文档 |
| `code-tour` | 生成用于代码库入门的 VS Code CodeTour `.tour` 文件 |
| `architecture-decisions` | 以 Architecture Decision Records（ADR）记录难以逆转的技术决策 |

</details>

<details>
<summary><strong>安全技能（13）</strong></summary>

| Skill | 说明 |
|-------|------|
| `agent-owasp-check` | 按 OWASP Top 10 for Agentic Applications 审计 AI agent 系统 |
| `agent-governance` | 为 AI agent 系统加入策略控制、审批关卡、信任评分与 append-only 审计轨迹 |
| `agent-supply-chain` | 校验 agent 插件与 MCP bundle 的完整性清单，检测篡改并实施晋级关卡 |
| `container-hardening` | 加固 Dockerfile 与 OCI 镜像：按 digest 固定基础镜像、多阶段构建、非 root 运行、层中不留密钥、镜像扫描、最小权限启动验证 |
| `evaluate-repository` | 含 AI agent 治理维度的七维评分卡（1–10）与修复计划 |
| `gha-security-review` | 审查 GitHub Actions workflow 中的 pwn request、表达式注入、凭证提权等 CI/CD 攻击路径 |
| `security-scan` | OWASP Top 10 + 依赖审计 |
| `secret-detection` | 在源码与 git 历史中查找硬编码密钥 |
| `input-validation` | 防止注入攻击（SQL、XSS、CSRF） |
| `security-bounty-hunter` | 以漏洞赏金视角进行漏洞挖掘，并提供 PoC 步骤 |
| `pr-security-review` | 围绕认证、注入、密钥与 OWASP Top 10 的 PR 安全分析 |
| `threat-model-analyst` | 构建或更新包含信任边界、abuse case 与变更聚焦发现的 STRIDE-A 威胁模型 |
| `mcp-implementation-security-review` | 审查 MCP server/client 实现的源代码，检查认证、会话、限流、schema 校验与 SDK 使用问题，并给出带文件/行号引用的发现 |

</details>

<details>
<summary><strong>工作流技能（27）</strong></summary>

| Skill | 说明 |
|-------|------|
| `commit-workflow` | Conventional commits + emoji，以及原子化拆分指导 |
| `conventional-branch` | 在并行工作开始前，以 conventional 的类型/描述格式创建或校验 Git 分支名 |
| `doubt-driven-development` | 在非平凡决策落定前，用 fresh-context 对抗式审查先尝试证伪 |
| `incident-response` | 处理生产事故：定级与分工、单一时间线、先止损、定时通报、带责任人的无责复盘 |
| `release` | tag → GitHub Release → 发布（npm/PyPI/Docker） |
| `finishing-a-development-branch` | 验证测试并检测工作树状态，然后给出并执行 merge/PR/保留/丢弃选项 |
| `verification-before-completion` | 在宣称完成前，用最新命令输出证明任务确实完成 |
| `sprint-workflow` | 完整冲刺流程：Think → Plan → Build → Review → Test → Ship → Monitor |
| `deployment-canary` | 发布后 canary 检查、回滚阈值，以及 promote/hold 决策 |
| `security-audit` | OWASP Top 10 + STRIDE 威胁建模 |
| `sprint-retro` | 基于 git 指标的数据驱动复盘 |
| `cost-audit` | 审计 AI 推理 token 开销，并给出模型/prompt 优化建议 |
| `github-actions-efficiency` | 审计 GitHub Actions workflow 的 CI minutes、缓存、concurrency、触发范围与浪费执行 |
| `council` | 为高风险决策召集四方对抗式决策 council |
| `deep-research` | 系统化多源研究与结构化综合 |
| `grill-me` | 以一次一个问题的方式拷问方案，直到假设、依赖和风险都被说清 |
| `grill-with-docs` | 对照现有文档、术语和 ADR，在实现前拷问并校正方案 |
| `handoff` | 不重复已有 artifact，为下一个 session、agent 或机器生成可移植交接文档 |
| `implementation-review` | 将实现结果 diff 与原始任务说明逐项比对，并产出可直接执行的修正反馈 |
| `interview-me` | 在写计划、规格或代码前，先挖出用户真正想要的结果 |
| `llm-wiki` | 当研究或领域知识在不同会话里反复被重新整理时，使用补充性的 markdown wiki 累积合成知识，同时不替代 GitHub 或已提交的项目指引 |
| `outside-voice` | 在实现前、中、后分别以 challenge / consult / review 模式获取独立的第二意见 |
| `prompt-optimizer` | 把粗糙 prompt 重写成没有占位符、可直接发送的聊天 prompt |
| `to-issues` | 将计划、规范或 PRD 拆成可验证的薄垂直切片 issue |
| `triage` | 当单个 issue 需要结构化分诊时，完成分类、复现、补充信息请求，并把后续 brief 或关闭说明沉淀到 issue tracker 中 |
| `using-git-worktrees` | 无需重复克隆仓库即可为并行分支工作创建独立工作目录 |
| `wayfinder` | 当任务过大或过于模糊、无法在一个 session 内完成时，通过 breadth-first triage、明确的 Deferred 部分与实现前的 confirmation gate 构建以目标（destination）为中心的计划 |

</details>

<details>
<summary><strong>产品技能（5）</strong></summary>

| Skill | 说明 |
|-------|------|
| `create-prd` | 基于 JTBD 的 PRD 模板 |
| `feature-prioritization` | 影响 × 信心 × 成本矩阵 |
| `opportunity-solution-tree` | Teresa Torres 的 OST 框架 |
| `launch-strategy` | Alpha → Beta → GA 发布清单 |
| `product-capability` | 将需求转化为 SRS 风格 capability 规范，包含 AC 与可追踪性 |

</details>

<details>
<summary><strong>测试技能（7）</strong></summary>

| Skill | 说明 |
|-------|------|
| `fuzz-testing` | 用原生模糊测试器对解析器与解码器做覆盖率引导的模糊测试，限时运行 CI，并把崩溃最小化为回归测试 |
| `test-coverage` | 识别覆盖缺口并编写有针对性的测试 |
| `e2e-testing` | 为关键路径搭建 E2E 测试脚手架 |
| `eval-harness` | 构建带 SQL 跟踪测试用例的 LLM pipeline 评估套件 |
| `qa-review` | 从 QA 视角审查测试金字塔分布、测试质量、可靠性与 CI 缺陷报告 |
| `browser-devtools` | 在运行时验证前端行为——DOM 校验、网络检查、性能分析 |
| `ux-audit` | 用 Krug 风格可用性启发式检查界面，并输出带优先级的问题列表 |

</details>

<details>
<summary><strong>内容与营销技能（3）</strong></summary>

| Skill | 说明 |
|-------|------|
| `ai-visibility` | GEO 优化：llms.txt、AI 爬虫访问 |
| `content-strategy` | 关键词研究、主题集群、内容日历 |
| `seo` | 技术 SEO 审计：Core Web Vitals、结构化数据、抓取问题 |

</details>

### 规则

按范围组织的编码规则与指南：

- **通用规则** —— 通用最佳实践（错误处理、日志、命名规范）
- **语言特定规则** —— TypeScript、Python、Go、C#、Java、C++
- **框架特定规则** —— Next.js、React、Vue、Prisma、Playwright、NestJS、Cloudflare Workers、Vitest

### 编排

多AI协同编排系统（见下方[专门章节](#多ai协同编排-)）。

---

## 指南

| 指南 | 说明 |
|------|------|
| **Quick Start** | 5 分钟快速上手 |
| **Shortform Guide** | 面向日常使用的精简参考 |
| **Longform Guide** | 对全部功能的深入讲解 |
| **Security Guide** | 安全最佳实践与扫描方法 |
| **Copilot Exclusive Features** | 仅在 Copilot CLI 中提供的功能 |
| **Copilot vs Claude Code** | 比较两种工具的优势、取舍与协作方式 |
| **Migration from Claude Code** | 含概念映射的分步迁移路径 |
| **Migration from Gemini CLI** | 将 Gemini CLI 工作流迁移到 Antigravity CLI（`agy`） |
| **Native Hooks + GitHub Actions** | 用 Git Hooks / Actions / Prompt Guards 补充 Copilot 会话内 Hooks |
| **Orchestration Guide** | 多AI协同编排模式与配置 |
| **Skill Writing Best Practices** | 编写真正能触发的 trigger-first 描述 |
| **Skill Testing Guide** | 为 promptware 测试触发准确性与输出质量，并将 Promptfoo 作为可选的输出质量补充工具 |
| **QA Agent Guide** | 设计可通过跨边界比较捕捉真实缺陷的 QA agent |
| **Beginner Skills Tutorial (EN)** | 用复制粘贴实验感受普通 prompt 与 skill 引导的差异 |
| **Beginner Skills Tutorial (KO)** | 韩文版入门技能实操教程 |
| **Beginner Skills Tutorial (JA)** | 日文版入门技能实操教程 |
| **Beginner Skills Tutorial (ZH)** | 中文版入门技能实操教程 |

所有指南均位于 [`guides/`](guides/) 目录。

---

## 多AI协同编排 ★

> **两层能力 —— 需要明确区分。**
>
> **Copilot-native**：GitHub MCP、`/model` 切换、Plan Mode、Autopilot、Fleet、Background Agents 与 Session SQL database 都是 Copilot CLI 内建能力。
>
> **Community pattern**：与 Claude Code、Codex CLI、Cursor CLI 和 Antigravity CLI（`agy`）的跨工具协同，是本仓库记录的 shell/MCP/pipeline 工作流模式。它依赖外部 CLI 已安装，并不是 Copilot 的官方内置能力。

### 核心思路

没有任何单一 AI 在所有场景都最优。Claude 擅长推理，Codex 擅长快速实现，Cursor 擅长基于 repo 上下文的多文件编辑，Antigravity（`agy`）擅长 multi-model / multimodal 分析，而 Copilot 擅长 GitHub 集成。那如果你能在一个地方使用**它们全部**呢？

```text
┌─────────────────────────────────────────────────────────────────┐
│                       GitHub Copilot CLI                        │
│                    (Orchestrator / Meta-Hub)                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐ │
│  │Claude Code │  │ Codex CLI  │  │ Cursor CLI │  │Antigravity │ │
│  │   (推理)   │  │   (实现)   │  │(Repo 编辑) │  │(agy·multi- │ │
│  │            │  │            │  │            │  │model/vision│ │
│  └────────────┘  └────────────┘  └────────────┘  └────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5 种编排模式（模式 1–5：跨 AI）

| 模式 | 工作方式 | 适用场景 |
|------|----------|----------|
| **Shell Invocation** | Copilot 通过 shell 命令调用其他 CLI | 简单委派 |
| **MCP Bridge** | 通过 Model Context Protocol servers 连接 agents | 结构化工具共享 |
| **Message IPC** | 通过文件/管道进行进程间通信 | 实时协作 |
| **Pipeline** | 按顺序串联 agents——前一者输出成为后一者输入 | 多阶段工作流 |
| **Agent Council** | 多个 agents 共同讨论并投票决策 | 关键决策 |

### 另外 6 种模式（团队内编排，模式 6–11）

| 模式 | 工作方式 | 适用场景 |
|------|----------|----------|
| **Fan-Out Parallel** | 同时分发独立子任务 | 批处理操作 |
| **Producer-Reviewer** | 迭代式 produce→review 反馈循环 | 产物打磨 |
| **Hierarchical Delegation** | 嵌套式 orchestrator（root→domain→specialists） | 大型跨领域任务 |
| **Iterative Refinement** | 带可衡量退出标准的自纠正循环 | 对质量敏感的生成任务 |
| **Review Trio** | 面向非 PR 产物的三方评审（RFC、schema、architecture） | 发布前评审 |
| **Sub-Agent Sandboxing** | 用 worktree、范围与权限边界隔离被委派 agent | 高安全要求的委派 |

### 工具专长分工

编排生态中的每种 AI 工具都有明确专长。Copilot CLI 作为协调者将它们整合起来：

| AI 工具 | 专长 | 在工作流中的角色 |
|---------|------|------------------|
| **Copilot CLI** | GitHub 集成 · 多模型灵活性 · 编排 | 元枢纽 / 协调者 |
| **Claude Code** | 深度推理 · 大上下文分析 | 推理专家 |
| **Codex CLI** | 快速代码生成 · 样板代码 | 实现专家 |
| **Cursor CLI** | Repo-aware 多文件编辑 · IDE 共享上下文 · headless JSON/CI | Repo-aware 编辑器 |
| **Antigravity CLI (`agy`)** | Multi-model backend（Gemini 3.x / Claude / GPT-OSS）· multimodal · Google grounding · background subagents | Multi-model / multimodal specialist |

### 参考与验证过的框架

该编排系统参考了真实世界中的多 agent 框架：

- [microsoft/autogen](https://github.com/microsoft/autogen) — Microsoft AutoGen framework
- [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) — CrewAI role-based agents
- [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) — LangGraph state machines
- [geekan/MetaGPT](https://github.com/geekan/MetaGPT) — MetaGPT multi-agent SOP
- [openai/swarm](https://github.com/openai/swarm) — OpenAI Swarm patterns

> 实施细节请见完整的[编排指南](guides/the-orchestration-guide.md)。

---

## Copilot CLI 的独特之处

Copilot CLI 围绕你的 GitHub 工作流而构建。以下能力开箱即用：

| 能力 | 细节 |
|------|------|
| **GitHub-Native MCP** | Issue、PR、Actions 和代码搜索——零额外配置 |
| **20+ Model Selection** | 可按任务在 GPT-6.x、Claude Sonnet/Opus 5.5、Gemini 4 Hydrogen 间切换 |
| **IDE ↔ CLI Context Sharing** | 在 VS Code、JetBrains 与终端间无缝切换上下文 |
| **Plan Mode** | 在写代码前进行带审批流程的结构化文本规划 |
| **Autopilot Mode** | 带护栏的自主任务执行 |
| **Background Agents** | 通过 `&` / `/delegate` 委托云端 agents；用 `/resume` 恢复 |
| **Fleet Mode** | 并行 agent 执行——同时将任务分配给多个 agents |
| **Session SQL Database** | 每会话内置 SQLite，用于结构化状态与 todo 跟踪 |
| **Cross-Session Memory** | 通过 `session_store` 与 `/resume` 检索并复用过往会话历史 |
| **LSP Integration** | Language Server Protocol 提供精准、符号感知的代码智能 |
| **Multi-AI Orchestration** | 从单一枢纽协调 Claude Code、Codex、Cursor CLI 与 Antigravity（`agy`）_(community pattern)_ |

> 详见 [Copilot Exclusive Features guide](guides/copilot-exclusive-features.md) 以深入了解每项能力。

---

## 从其他工具迁移

从其他 AI 编码工具迁移而来？skill 格式几乎一致，因此迁移非常直接：

```text
CLAUDE.md rules        →  .github/copilot-instructions.md
.claude/commands/      →  .github/skills/
.claude/settings.json  →  mcp-configs/ & contexts/
Claude Code Hooks      →  Native Copilot Hooks + Git Hooks / GitHub Actions / Prompt Guards
```

迁移脚本可自动完成大部分工作：

```bash
node scripts/migrate-from-claude.js /path/to/your/project
```

> 请参阅完整的[迁移指南](guides/migration-from-claude-code.md)与[Hooks Guide](guides/hooks-to-github-actions.md)。

---

## 贡献指南

欢迎贡献！你可以这样参与：

1. **新增 agents** —— 在 `agents/` 中定义新的 agent 角色
2. **创建 skills** —— 在 `skills/` 中构建可复用工作流
3. **编写规则** —— 在 `rules/` 中添加编码指南
4. **分享编排模式** —— 向 `orchestration/` 贡献内容
5. **改进指南** —— 完善 `guides/` 文档
6. **补充示例** —— 在 `examples/` 展示真实场景配置

### 开发

```bash
# Install dependencies
npm install

# Validate configs
npm run validate

# Run tests
npm test

# Lint markdown
npm run lint:md
```

提交 PR 前，请先阅读现有指南并遵循既有模式。

---

## 许可证

[MIT](LICENSE) © Everything Copilot CLI Contributors

---

<p align="center">
  <sub>为 GitHub Copilot CLI 社区而构建</sub>
</p>

<p align="center">
  <sub>谨向 <a href="https://github.com/affaan-m/everything-claude-code">everything-claude-code</a> 与 <a href="https://github.com/hesreallyhim/awesome-claude-code">awesome-claude-code</a> 的先行工作致意</sub>
</p>
