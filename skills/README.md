# Skills Catalog

A Copilot-first skill system with a portable core and a Copilot-exclusive orchestration layer.

Skills are organized in two tiers:

- **Portable core** — standard [agentskills.io](https://agentskills.io) skills that work in Copilot CLI, Claude Code, Codex CLI, Hermes Agent, and any compatible runtime
- **Copilot-exclusive layer** — skills that use Copilot CLI's native GitHub MCP, Fleet mode, Background Delegation, and model routing — capabilities that depend on native Copilot features

Each skill is a subdirectory containing a `SKILL.md` file and can be installed directly into any compatible AI coding tool.

## Cross-Platform Compatibility (agentskills.io)

All skills in this repository follow the **[agentskills.io](https://agentskills.io)** open standard — the same spec used by Claude Code, Hermes Agent, Cursor, and Codex CLI.

### What this means

- **Portable**: Skills written here can be used in Claude Code, Hermes, and other agentskills.io-compatible runtimes with minimal adaptation
- **Standard format**: The `SKILL.md` subdirectory layout (`skills/<category>/<skill-name>/SKILL.md`) is the canonical agentskills.io path
- **Install from GitHub**: Install a skill from this repository into another agentskills.io-compatible runtime:

  ```bash
  # Antigravity CLI (agy) — agy 1.5.32 has no `skills` subcommand (see `agy --help`);
  # copy the skill directory manually, as for Claude Code below.
  # Official successor to the retired standalone Gemini CLI.

  # Claude Code (manual copy — claude does not have a shell-level skills install command)
  # Copy the skill directory to your project's .claude/skills/ or user-level ~/.claude/skills/
  cp -r skills/workflow/commit-workflow ~/.claude/skills/workflow/
  ```

### Cross-runtime compatibility table

| Runtime | Compatible | Notes |
|---------|:----------:|-------|
| GitHub Copilot CLI | ✅ | Native — all features available |
| Claude Code | ✅ | Skills portable; agent_type mapping differs |
| Codex CLI | ✅ | Skills work; no fleet/background equivalent |
| Hermes Agent | ✅ | Full agentskills.io spec support |
| Cursor | ⚠️ | Skill content reusable; different invocation model |
| Antigravity (`agy`) | ⚠️ | Skill content reusable; verify install command support with `agy --help` |

### Installing many skills in Copilot CLI

Copilot CLI gives the skill list a limited share of the prompt. Since v1.0.123 it warns when skill
information is shortened or left out because it exceeds that share, and points to
`SKILL_CHAR_BUDGET` for adjusting the limit. If you see that warning after installing this whole
collection, remove or disable the skills you do not use before raising the limit.

### Key differences when using in Claude Code

- Replace `/fleet` with `Agent` tool calls
- `background-agent` skill maps to `&` background subprocess
- `sql` tool state maps to `~/.claude/state.json` or custom memory files
- Copilot-exclusive skills (`skills/copilot-exclusive/`) require adaptation

## Installing Skills

> **Installation destination is not runtime discovery.** A third-party installer such as `ctx7`
> may copy files to a "universal" destination, but that convention can differ from the paths a CLI
> scans natively. Confirm loading with the target CLI. Antigravity sources currently disagree
> between `.agent/skills` and `.agents/skills`, so treat that singular/plural path as unconfirmed
> for Antigravity rather than as a portable rule. Copilot CLI does natively discover
> `.agents/skills/` as described below.

### GitHub Copilot CLI

Copilot CLI discovers skills from these locations in priority order:

1. `.github/skills/` in the project
2. `.agents/skills/` in the project (alternative project location)
3. `.claude/skills/` in the project (Claude-compatible location)
4. `.github/skills/` in parent directories (for monorepos)
5. `~/.copilot/skills/` for personal skills
6. `~/.agents/skills/` for personal skills shared across agents
7. Plugin directories
8. Additional directories — comma-separated paths in `COPILOT_SKILLS_DIRS`, and directories
   registered with `copilot skill add <directory>`
9. `.github/skills/` under any directory added with `--add-dir`, `/add-dir`, or the SDK's
   `additionalDirectories`. This is a trust decision: those skills run with the same trust as
   project skills
10. Skills built into the CLI
11. Organization or enterprise skills projected through the AHP relay and fetched when invoked

Copy each skill directory beneath the chosen location, for example
`.github/skills/<skill-name>/SKILL.md` or `~/.copilot/skills/<skill-name>/SKILL.md`.

### Codex CLI

```bash
# Project-level
# Copy to: .agents/skills/<skill-name>/SKILL.md

# User-level
# Copy to: ~/.codex/skills/<skill-name>/SKILL.md
```

### Antigravity CLI (agy)

```bash
# agy 1.5.32 has no `skills` subcommand (see `agy --help`) — copy the skill directory manually.
```

---

## Skill Architecture (Three-Layer Model)

Skills in this repository fall into three functional layers, based on the harness research:

| Layer | Role | Examples in this repo |
|-------|------|-----------------------|
| **Orchestrator** | Coordinates teams, manages workflow, handles errors and synthesis | `team-planner`, `fleet-parallel`, `orchestration/skills/*` |
| **Agent-Extending** | Adds domain expertise to an agent — loaded when the agent needs specialized knowledge | Most `development/`, `security/`, `testing/`, `documentation/` skills |
| **External** | Integrates external services and tools beyond the built-in CLI toolset | `mcp-ecosystem`, `ai-visibility`, `github-pr-workflow` |

**Why this matters:** When composing workflows, load Orchestrator skills into the
coordinating agent and Agent-Extending skills into specialist sub-agents.
External skills can live in either layer depending on context.

---

## Orchestration Hub

Some of this repository's strongest multi-AI capabilities live outside `skills/` in the
dedicated orchestration layer.

| If you want to... | Start here |
|-------------------|------------|
| Delegate work to external AI tools | [`orchestration/skills/`](../orchestration/skills/) |
| Learn the core cross-AI patterns | [`orchestration/README.md`](../orchestration/README.md) |
| Fan out work across independent agents | [`fleet-parallel`](copilot-exclusive/fleet-parallel/SKILL.md) |
| Coordinate a specialist team from Copilot CLI | [`team-planner`](copilot-exclusive/team-planner/SKILL.md) |

---

## Skill Categories

### 🔵 Copilot-Exclusive (`copilot-exclusive/`)

Skills that use features specific to GitHub Copilot CLI — background agents,
fleet mode, plan mode, and GitHub integration.

| Skill | Description |
|-------|-------------|
| [`actions-debugging`](copilot-exclusive/actions-debugging/SKILL.md) | Use when a GitHub Actions workflow fails — diagnose the run log, identify the root cause, and apply a targeted fix |
| [`agentic-engineering`](copilot-exclusive/agentic-engineering/SKILL.md) | Use when designing or decomposing a task for agent execution — applies 15-minute task units, eval-first loops, and explicit input/output contracts |
| [`autopilot-patterns`](copilot-exclusive/autopilot-patterns/SKILL.md) | Use when you're ready to let Copilot execute a multi-step plan autonomously — configures guardrails and handles plan-to-autopilot transitions |
| [`background-agent`](copilot-exclusive/background-agent/SKILL.md) | Use when a task is too long to block the current session — delegates to a cloud background agent via `&` or `/delegate` and returns the result on GitHub |
| [`context-prime`](copilot-exclusive/context-prime/SKILL.md) | Invoke when starting a session (or resuming after a break) on a repo before making changes, to load live project context |
| [`cross-session-memory`](copilot-exclusive/cross-session-memory/SKILL.md) | Use when you need to recover prior context, decisions, or artifacts across sessions — search history and resume with the right state |
| [`copilot-memory`](copilot-exclusive/copilot-memory/SKILL.md) | Use when you need to understand, review, or curate GitHub Copilot's repository-level memory across CLI, cloud agent, and code review |
| [`fleet-parallel`](copilot-exclusive/fleet-parallel/SKILL.md) | Use when you need to run the same task across many files or contexts in parallel — triggers /fleet mode for batch operations |
| [`github-code-search`](copilot-exclusive/github-code-search/SKILL.md) | Use when you need real-world implementation examples or cross-repository context — search GitHub's global code index and reuse the results as grounded context |
| [`github-issue-triage`](copilot-exclusive/github-issue-triage/SKILL.md) | Use when you have a backlog of unorganized GitHub Issues — bulk-labels and prioritizes at scale, and proposes assignees |
| [`github-codespaces-efficiency`](copilot-exclusive/github-codespaces-efficiency/SKILL.md) | Use when optimizing GitHub Codespaces — faster startup, lower spend, slimmer devcontainers, right-sized machines, and tighter prebuild scope |
| [`github-pr-workflow`](copilot-exclusive/github-pr-workflow/SKILL.md) | Use when creating, updating, or managing a PR — reads PRs and reviews through Copilot's built-in GitHub MCP, and opens or merges them with `/pr` or `gh` |
| [`ide-switching`](copilot-exclusive/ide-switching/SKILL.md) | Use when moving between VS Code and Copilot CLI — transfers context so you don't lose state when switching environments |
| [`knowledge-curator`](copilot-exclusive/knowledge-curator/SKILL.md) | Use when recurring project lessons should be promoted from session context into durable instructions, docs, or decision records |
| [`mcp-builder`](copilot-exclusive/mcp-builder/SKILL.md) | Use when you need to build a new MCP server — plan, implement, validate, reload, and test it end to end |
| [`mcp-ecosystem`](copilot-exclusive/mcp-ecosystem/SKILL.md) | Use when built-in tools don't cover a service you need — add a custom MCP server to extend Copilot CLI's capabilities |
| [`multi-model-strategy`](copilot-exclusive/multi-model-strategy/SKILL.md) | Use when choosing which model to use for a task — routes to the best model based on task type and cost trade-offs |
| [`plan-mode-mastery`](copilot-exclusive/plan-mode-mastery/SKILL.md) | Use when you want structured, approval-gated planning before execution — switches to Plan Mode for complex multi-step tasks |
| [`scope-guard`](copilot-exclusive/scope-guard/SKILL.md) | Use when a task must stay inside a narrow writable boundary or when risky commands need an explicit stop rule |
| [`session-management`](copilot-exclusive/session-management/SKILL.md) | Use when a task spans multiple steps or sessions and needs structured state tracking via the built-in SQLite session database |
| [`stack-detector`](copilot-exclusive/stack-detector/SKILL.md) | Scan the project tech stack (package.json, config files, lockfiles) and recommend the most relevant skills and rules from this collection |
| [`task-intake-router`](copilot-exclusive/task-intake-router/SKILL.md) | Use when a request arrives and the right execution path is unclear — routes work to the correct mode, agent type, model tier, and delegation pattern before implementation starts |
| [`ecosystem-intake`](copilot-exclusive/ecosystem-intake/SKILL.md) | Use when evaluating an external repository, tool, or framework for adoption — applies the Adopt/Adapt/Reject filter and produces a structured intake report |
| [`team-planner`](copilot-exclusive/team-planner/SKILL.md) | Use when a task is too large or multi-domain for a single agent — assemble a specialist team with SQL tracking and /fleet dispatch |
| [`sub-agent-sandboxing`](copilot-exclusive/sub-agent-sandboxing/SKILL.md) | Use when delegated work needs runtime guardrails — constrain sub-agents with loop detection, circuit breakers, and escalating sandbox levels before accepting their output |
| [`token-cost-optimizer`](copilot-exclusive/token-cost-optimizer/SKILL.md) | Use before a large Copilot task when model choice, context size, or parallelism could drive up billed usage |

### 🛠 Development (`development/`)

Core software development skills applicable to any project.

| Skill | Description |
|-------|-------------|
| [`api-and-interface-design`](development/api-and-interface-design/SKILL.md) | Define public APIs, CLIs, webhooks, or SDK contracts first so compatibility and validation stay intentional |
| [`code-review`](development/code-review/SKILL.md) | Structured code review for quality and correctness |
| [`context-engineering`](development/context-engineering/SKILL.md) | Optimize information delivery to AI agents — minimize noise, maximize signal |
| [`cpp-debugging`](development/cpp-debugging/SKILL.md) | Use when a C++ failure involves memory lifetime, undefined behavior, native crashes, or debugger-only state — debug with symbols, sanitizers, and platform-native debuggers before patching symptoms |
| [`deprecation-and-migration`](development/deprecation-and-migration/SKILL.md) | Safely remove old APIs and migrate to new patterns with a 3-phase process |
| [`design-reference-extraction`](development/design-reference-extraction/SKILL.md) | Use when the UI should follow a reference page or screenshot — measure its colors, fonts, type scale, spacing, radii, and states (screenshot values are marked inferred), name them as tokens, build a token-only specimen, re-measure it against the reference, then write DESIGN.md |
| [`design-to-code`](development/design-to-code/SKILL.md) | Use when a design (Figma frame, screenshot, or handoff) must become production UI — map it to existing tokens and components, implement only that scope, and compare at every breakpoint |
| [`fix-build-errors`](development/fix-build-errors/SKILL.md) | Diagnose and fix build failures fast |
| [`fix-github-issue`](development/fix-github-issue/SKILL.md) | Resolve a GitHub Issue end-to-end: read → locate → fix → test → PR |
| [`go-runtime-debugging`](development/go-runtime-debugging/SKILL.md) | Use when a Go program panics, hangs, deadlocks, leaks goroutines or memory, or reports a data race — reproduce it, then diagnose with -race, goroutine dumps, pprof, traces, and Delve |
| [`implement`](development/implement/SKILL.md) | Turn a PRD, spec, or set of issues into committed code via a five-step TDD → validate → review → commit loop |
| [`improve-codebase-architecture`](development/improve-codebase-architecture/SKILL.md) | Use when a codebase feels hard to change, test, or navigate — surface architectural friction and walk one deeper-module candidate into a concrete refactoring direction |
| [`kubernetes-maintenance-preflight`](development/kubernetes-maintenance-preflight/SKILL.md) | Use before draining, cordoning, or upgrading a Kubernetes node — snapshot its pods read-only, classify what drain skips, refuses, or destroys, check PodDisruptionBudget allowances and ready endpoints elsewhere, and record a go or no-go |
| [`performance-optimization`](development/performance-optimization/SKILL.md) | Measure first, isolate bottlenecks, and prove that a performance change actually helps |
| [`pr-multi-perspective-review`](development/pr-multi-perspective-review/SKILL.md) | Review PRs from 6 lenses: PM / Dev / QA / Security / DevOps / UX |
| [`review`](development/review/SKILL.md) | Compare changes against a pinned git reference on two separate axes: repository standards and originating spec |
| [`receiving-code-review`](development/receiving-code-review/SKILL.md) | Use when acting on review feedback — verify each item against the codebase and push back with technical reasoning instead of performative agreement |
| [`prototype`](development/prototype/SKILL.md) | Use when a design question is still fuzzy — build a throwaway logic or UI prototype that answers one question fast and is meant to be deleted or absorbed |
| [`refactor-clean`](development/refactor-clean/SKILL.md) | Remove dead code and simplify complex logic |
| [`diagnose`](development/diagnose/SKILL.md) | Use when a bug or performance issue is still fuzzy — build the fastest feedback loop first, rank hypotheses, and instrument only what narrows the search |
| [`skill-creator`](development/skill-creator/SKILL.md) | Describe a workflow and get a properly structured SKILL.md scaffolded in minutes |
| [`source-driven-development`](development/source-driven-development/SKILL.md) | Verify framework and library APIs against current official docs before implementing |
| [`spec-driven-development`](development/spec-driven-development/SKILL.md) | Write a technical spec before coding — defines interface, structure, and boundaries first |
| [`systematic-debugging`](development/systematic-debugging/SKILL.md) | 4-phase root cause analysis (reproduce → isolate → hypothesize → verify) before fixing |
| [`tdd-workflow`](development/tdd-workflow/SKILL.md) | Test-driven development with red-green-refactor cycles |
| [`terraform-safe-workflow`](development/terraform-safe-workflow/SKILL.md) | Use when changing Terraform or OpenTofu code, modules, providers, or state — validate, save and review the plan, apply only that plan, confirm an empty re-plan, and recover with moved, import, or state versions |
| [`zoom-out`](development/zoom-out/SKILL.md) | Use when you are lost in local code details — step one abstraction level up, map the owning modules and callers, and restate the system in project vocabulary |

**Combo Skills** (activate when two technologies are used together):

| Skill | Description |
|-------|-------------|
| [`nextjs-prisma`](development/nextjs-prisma/SKILL.md) | Type-safe data fetching and Server Actions for Next.js App Router + Prisma projects |
| [`react-vitest`](development/react-vitest/SKILL.md) | Component testing setup and patterns for React + Vitest projects |
| [`nestjs-prisma`](development/nestjs-prisma/SKILL.md) | PrismaService singleton, repository pattern, and unit testing for NestJS + Prisma |

### 📝 Documentation (`documentation/`)

Skills for keeping docs accurate and up-to-date.

| Skill | Description |
|-------|-------------|
| [`add-to-changelog`](documentation/add-to-changelog/SKILL.md) | Add versioned entries to CHANGELOG.md (Keep a Changelog format) |
| [`api-documentation`](documentation/api-documentation/SKILL.md) | Generate and maintain API documentation |
| [`architecture-decisions`](documentation/architecture-decisions/SKILL.md) | Document hard-to-reverse technical decisions as Architecture Decision Records (ADRs) |
| [`code-tour`](documentation/code-tour/SKILL.md) | Use when a user asks for a code tour, onboarding walkthrough, architecture tour, or PR tour — creates persona-targeted `.tour` files with real file and line anchors |
| [`doc-update`](documentation/doc-update/SKILL.md) | Sync documentation when implementation changes |
| [`document-generate`](documentation/document-generate/SKILL.md) | Use when engineering context must become a durable long-form technical document — generate a repo-grounded draft from real code, configs, and workflow evidence |

### 🔒 Security (`security/`)

Skills for identifying and fixing security issues.

| Skill | Description |
|-------|-------------|
| [`agent-owasp-check`](security/agent-owasp-check/SKILL.md) | Audit an AI agent system against the OWASP Top 10 for Agentic Applications |
| [`agent-governance`](security/agent-governance/SKILL.md) | Add policy controls, approval gates, trust scoring, and append-only audit trails to agent systems |
| [`agent-supply-chain`](security/agent-supply-chain/SKILL.md) | Verify integrity manifests, detect tampering, and enforce promotion gates for agent plugins and MCP bundles |
| [`container-hardening`](security/container-hardening/SKILL.md) | Use when writing, reviewing, or releasing a Dockerfile or OCI image — pin the base by digest, build multi-stage, run non-root with dropped capabilities, keep secrets out of layers, scan, and smoke-test under those limits |
| [`evaluate-repository`](security/evaluate-repository/SKILL.md) | Score a repository 1-10 across 7 dimensions, including AI agent governance |
| [`gha-security-review`](security/gha-security-review/SKILL.md) | Review GitHub Actions workflows for exploitable CI/CD attack paths such as pwn requests, expression injection, and credential escalation |
| [`input-validation`](security/input-validation/SKILL.md) | Validate and sanitize all user-supplied inputs |
| [`mcp-implementation-security-review`](security/mcp-implementation-security-review/SKILL.md) | Use when reviewing the source code of an MCP server or client implementation for auth, session, rate-limit, schema-validation, and SDK-usage vulnerabilities, with file/line-cited findings |
| [`pr-security-review`](security/pr-security-review/SKILL.md) | Review a pull request for security vulnerabilities — auth, injection, secrets, and OWASP Top 10 before merging |
| [`secret-detection`](security/secret-detection/SKILL.md) | Find and remove hardcoded secrets |
| [`security-bounty-hunter`](security/security-bounty-hunter/SKILL.md) | Use when the goal is practical vulnerability discovery for responsible disclosure or bounty submission — focuses on remotely reachable, exploitable issues |
| [`security-scan`](security/security-scan/SKILL.md) | Run a security scan across the codebase |
| [`threat-model-analyst`](security/threat-model-analyst/SKILL.md) | Build or update a STRIDE-A threat model with trust boundaries, abuse cases, and change-focused findings |

### 🧪 Testing (`testing/`)

Skills for improving test coverage and quality.

| Skill | Description |
|-------|-------------|
| [`fuzz-testing`](testing/fuzz-testing/SKILL.md) | Use when code parses or decodes untrusted input — write a coverage-guided fuzz target with the native fuzzer, seed a corpus, run bounded CI jobs, and turn each crash into a minimized regression test |
| [`test-coverage`](testing/test-coverage/SKILL.md) | Analyze and improve test coverage |
| [`e2e-testing`](testing/e2e-testing/SKILL.md) | Write and run end-to-end tests |
| [`eval-harness`](testing/eval-harness/SKILL.md) | Use when you need to evaluate an LLM pipeline or AI feature systematically — sets up test cases, scoring rubrics, and pass/fail tracking |
| [`qa-review`](testing/qa-review/SKILL.md) | Use when a feature, PR, or release needs a QA-oriented review — checks test pyramid balance, test quality, reliability, and CI reporting gaps |
| [`browser-devtools`](testing/browser-devtools/SKILL.md) | Verify frontend behavior at runtime — DOM validation, network inspection, performance profiling |
| [`ux-audit`](testing/ux-audit/SKILL.md) | Use when a page or component needs a structured UX audit — quick scan (6 Krug checks) or deep audit (15-dimension Jobs/Ive framework) with prioritized findings |

### 🔄 Workflow (`workflow/`)

End-to-end development workflow skills — from planning to shipping.

| Skill | Description |
|-------|-------------|
| [`commit-workflow`](workflow/commit-workflow/SKILL.md) | Conventional commit messages with emoji, atomic splits, and pre-commit checks |
| [`conventional-branch`](workflow/conventional-branch/SKILL.md) | Use when creating or validating a Git branch name — keeps type/description slugs consistent before work begins |
| [`cost-audit`](workflow/cost-audit/SKILL.md) | Use when AI inference costs are growing unexpectedly or when comparing model choices by cost/quality ratio — produces an actionable cost reduction plan |
| [`github-actions-efficiency`](workflow/github-actions-efficiency/SKILL.md) | Use when auditing GitHub Actions workflows for efficiency — reduce CI minutes, tighten trigger scope, fix caching and concurrency, and rank the highest-value improvements |
| [`council`](workflow/council/SKILL.md) | Use when a decision has multiple credible paths and no obvious winner — convene a four-voice council (Architect, Skeptic, Pragmatist, Critic) for adversarial deliberation |
| [`deep-research`](workflow/deep-research/SKILL.md) | Use when a question requires comprehensive evidence gathering from multiple sources, systematic synthesis, and traceable citations |
| [`doubt-driven-development`](workflow/doubt-driven-development/SKILL.md) | Use when a decision has hardened prematurely — run a one-question fresh-context adversarial review to surface blind spots before it stands |
| [`grill-me`](workflow/grill-me/SKILL.md) | Use when a plan still has hidden assumptions — run a one-question-at-a-time grilling session until dependencies, risks, and decisions are explicit before implementation starts |
| [`grill-with-docs`](workflow/grill-with-docs/SKILL.md) | Use when a plan must be stress-tested against the codebase's existing language and decisions — grill it against current docs, glossary terms, and ADRs before implementation begins |
| [`handoff`](workflow/handoff/SKILL.md) | Use when context must survive a session end, agent swap, or machine switch — produce a compact, self-contained handoff document without duplicating existing artifacts |
| [`implementation-review`](workflow/implementation-review/SKILL.md) | Use after a delegated implementation pass lands — compare the delivered diff against the original task spec and produce an actionable follow-up review |
| [`incident-response`](workflow/incident-response/SKILL.md) | Use when production users are affected — declare severity and roles, keep one timeline, mitigate before diagnosing, post status on a cadence, and close with a blameless review |
| [`interview-me`](workflow/interview-me/SKILL.md) | Use when starting a new task and the goal is still fuzzy — run a structured discovery interview before writing a plan, spec, or code |
| [`llm-wiki`](workflow/llm-wiki/SKILL.md) | Use when research or domain knowledge keeps getting rediscovered across sessions — build a supplementary markdown wiki that compounds synthesized knowledge without replacing GitHub or committed project guidance |
| [`deployment-canary`](workflow/deployment-canary/SKILL.md) | Use when a release needs staged rollout checks, rollback thresholds, and explicit promote/hold decisions |
| [`outside-voice`](workflow/outside-voice/SKILL.md) | Use when you need an independent second opinion before, during, or after implementation — run challenge, consult, or review mode in a direct builder-to-builder voice |
| [`prompt-optimizer`](workflow/prompt-optimizer/SKILL.md) | Use when a rough prompt idea must become a finished, copy-pasteable prompt for a chat-based LLM — rewrites it with no placeholders and no instruction bleed |
| [`release`](workflow/release/SKILL.md) | Cut a versioned release: tag → GitHub Release → publish (npm/PyPI/Docker) |
| [`finishing-a-development-branch`](workflow/finishing-a-development-branch/SKILL.md) | Use when implementation is complete and tests pass but the branch itself is unresolved — verify tests, detect worktree state, then present merge/PR/keep/discard options and execute cleanup |
| [`verification-before-completion`](workflow/verification-before-completion/SKILL.md) | Prove a task is done with fresh command output before claiming success |
| [`sprint-workflow`](workflow/sprint-workflow/SKILL.md) | Full sprint: Think → Plan → Build → Review → Test → Ship |
| [`security-audit`](workflow/security-audit/SKILL.md) | OWASP Top 10 + STRIDE threat modeling audit |
| [`sprint-retro`](workflow/sprint-retro/SKILL.md) | Data-driven retrospectives using `/chronicle` and git metrics |
| [`to-issues`](workflow/to-issues/SKILL.md) | Use when a plan, spec, or PRD must become an actionable backlog — break it into thin dependency-aware issues that each deliver a verifiable vertical slice |
| [`triage`](workflow/triage/SKILL.md) | Use when a single issue needs structured triage — classify it, reproduce if needed, request missing information, and leave a durable brief or close-out note in the tracker |
| [`using-git-worktrees`](workflow/using-git-worktrees/SKILL.md) | Create isolated working directories for parallel branch work without cloning the repo repeatedly |
| [`wayfinder`](workflow/wayfinder/SKILL.md) | Use when a task is too large or ambiguous to finish in one session — build a destination-centric plan with breadth-first triage, an explicit Deferred section, and a confirmation gate before implementation starts |

### 📦 Product (`product/`)

Product management and strategy skills.

| Skill | Description |
|-------|-------------|
| [`create-prd`](product/create-prd/SKILL.md) | Generate a structured PRD grounded in Jobs-to-be-Done thinking |
| [`feature-prioritization`](product/feature-prioritization/SKILL.md) | Impact × Confidence × Effort matrix with SQL tracking |
| [`launch-strategy`](product/launch-strategy/SKILL.md) | Product launch checklist: alpha → beta → GA |
| [`opportunity-solution-tree`](product/opportunity-solution-tree/SKILL.md) | Teresa Torres' OST framework: outcome → opportunity → solution → experiment |
| [`product-capability`](product/product-capability/SKILL.md) | Use when engineering needs testable, implementable technical requirements — capability spec with acceptance criteria, task breakdown, and traceability |

### 📣 Content & Marketing (`content/`)

> **Extended skills (non-development tasks)** — useful for marketers, content teams, and product growth roles in addition to developers. Classified separately from core development skills.

| Skill | Description |
|-------|-------------|
| [`ai-visibility`](content/ai-visibility/SKILL.md) | GEO optimization: llms.txt, AI crawler access, citation optimization |
| [`content-strategy`](content/content-strategy/SKILL.md) | Keyword research, topic clusters, and content calendar planning |
| [`seo`](content/seo/SKILL.md) | Use when the user wants better search visibility, SEO remediation, schema markup, or Core Web Vitals improvements — distinct from ai-visibility (GEO) |

---

## Skill Format

All skills follow the [agentskills.io](https://agentskills.io) spec:

```text
skills/
└── <category>/
    └── <skill-name>/
        └── SKILL.md      ← required filename
```

`SKILL.md` frontmatter:

```yaml
---
name: skill-name
description: What the skill does (shown in skill pickers)
metadata:
  category: <category>
---
```

Valid categories:
`development`, `testing`, `security`, `documentation`, `copilot-exclusive`,
`workflow`, `product`, `content`

If you add a new category, update the shared allowlist in
`scripts/skill-metadata.js` and then update the catalog/docs in the same change.

---

## Contributing

1. Create a directory: `skills/<category>/<your-skill>/`
2. Add `SKILL.md` with required frontmatter (`name`, `description`, `metadata.category`)
3. Follow the pattern of existing skills for content structure
4. Add to this README's catalog table
5. Run `npm run validate && npm run check:plugins && npm run lint:skills && npm run lint:plugins && npm run lint:md && npm test` (the same gates as CI) before submitting a PR
