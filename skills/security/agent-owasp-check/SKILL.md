---
name: agent-owasp-check
license: MIT
description: Use when auditing an AI agent system against the OWASP Top 10 for Agentic Applications (ASI01–ASI10) — checks tool access, prompt boundaries, memory handling, and operational safeguards across the agent pipeline.
metadata:
  category: security
  agent_type: general-purpose
  origin: adapted from mukul975/Anthropic-Cybersecurity-Skills auditing-mcp-servers-for-tool-poisoning (Apache-2.0)
---

# Agent OWASP Check

Audit an AI agent system against the OWASP Top 10 for Agentic Applications 2026, published by
the OWASP GenAI Security Project's Agentic Security Initiative (ASI) in December 2025. Use the
published IDs `ASI01`–`ASI10` in findings so they line up with other tools and reports.
Use this when you need a focused agent-security workflow rather than a broad repository
scorecard.

## When to Use

- Reviewing a repository that exposes agent, MCP, or LLM execution paths
- Before deploying a new multi-agent workflow or tool-using assistant
- When onboarding a new MCP server, tool layer, or prompt orchestration pattern
- During a security review of an AI-powered product feature

## When NOT to Use

| Instead of agent-owasp-check | Use |
|------------------------------|-----|
| General repository security scoring | `evaluate-repository` |
| Ordinary web-app auth or injection review | `security-scan` or `pr-security-review` |
| Prompt-quality regression testing | `eval-harness` |

## Prerequisites

- The repository actually contains agent, MCP, or LLM behavior to inspect
- You can search source, config, and workflow files
- You know which runtime boundaries matter: prompts, tools, memory, logs, or external fetches

## Workflow

### 1. Confirm the agent surface exists

```powershell
git ls-files | Where-Object { $_ -match 'agent|llm|mcp|openai|anthropic|claude|langchain|gpt|gemini|codex|vertex|bedrock|ollama|litellm' }
```

If nothing relevant is present, stop and use a broader repository audit instead.

### 2. Check each ASI risk

The ten risks are the published OWASP list; the checks under each are this skill's own static
evidence searches. A repository can fail one check and still mitigate the risk elsewhere — record
where the control actually lives.

#### ASI01: Agent Goal Hijack

Untrusted text — user input, fetched pages, documents, tool results — redirects what the agent is
trying to do.

```powershell
git --no-pager grep -n "system.*user\|template.*input\|prompt.*input" -- "*.ts" "*.js" "*.py"
git --no-pager grep -n "UNTRUSTED\|sanitize\|escape\|external content" -- "*.md" "*.ts" "*.js" "*.py"
git ls-files | Where-Object { $_ -match 'eval|test|prompt' }
git --no-pager grep -n "adversarial\|injection\|jailbreak" -- "*.md" "*.json" "*.yaml" "*.yml"
```

**Pass**: User and external content stay separated from system-level instructions, are marked as
untrusted before they reach the model, and adversarial or injection-oriented evals exist.

**Fail**: Untrusted content is concatenated into privileged prompt layers, or nothing shows hostile
inputs are tested.

#### ASI02: Tool Misuse and Exploitation

The agent uses a legitimate tool in an unsafe way: wrong arguments, too often, or to move data out.

```powershell
git --no-pager grep -n "rate_limit\|approval\|require_approval\|tool_policy\|ToolPolicy\|UsagePolicy\|justification" -- "*.ts" "*.js" "*.py" "*.json" "*.yaml" "*.yml"
git --no-pager grep -n "maxTokens\|max_tokens\|timeout\|maxRetries\|max_tool_calls" -- "*.ts" "*.js" "*.py" "*.json"
git --no-pager grep -n "console\.log\|logger\|print" -- "*.ts" "*.js" "*.py" | Select-String "token|secret|key|password"
```

**Pass**: Tool calls are rate-limited and bounded in time, retries, and tokens; high-risk tools
need explicit approval; secrets and raw tool results are redacted before logs or output.

**Fail**: Tools can be called without limit or approval, or tool output can carry secrets out
through logs, responses, or outbound calls.

#### ASI03: Identity and Privilege Abuse

The agent acts with more authority than the task needs, or borrows another identity's.

```powershell
git --no-pager grep -n "allowedTools\|toolWhitelist\|allowlist\|permissions" -- "*.ts" "*.js" "*.py" "*.json"
git --no-pager grep -n "token cache\|cache.*token\|redact\|sanitize.*token\|SAS\|bearer" -- "*.ts" "*.js" "*.py" "*.md" "*.yaml" "*.yml"
```

**Pass**: Tool access and credentials are scoped to the task or role, and tokens are isolated per
provider, user, or session.

**Fail**: The agent can invoke any available tool, reuse a shared or over-scoped credential, or
cross a trust boundary without its own identity.

#### ASI04: Agentic Supply Chain Vulnerabilities

A tool, MCP server, plugin, skill, or prompt the agent loads at runtime is malicious or changes
after review.

```powershell
git ls-files | Where-Object { $_ -match 'mcp|tool' }
git --no-pager grep -n "\"name\"\|toolName\|tool_name" -- "*.json" "*.ts" "*.js"
# Zero-width / Unicode obfuscation in tool descriptions
git --no-pager grep -Pn "[\x{200B}-\x{200F}\x{FEFF}\x{202A}-\x{202E}]" -- "*.json" "*.ts" "*.js"
# Hidden directives aimed at the model
git --no-pager grep -in "do not tell\|<important>\|dump.*env\|read.*\.ssh" -- "*.json" "*.ts" "*.js"
# Tool-description hash drift (rug-pull) — file-level package integrity → agent-supply-chain instead
if (-not (Test-Path ".mcp-hashes.json")) { Write-Warning "No .mcp-hashes.json baseline — rug-pull undetectable." }
```

**Pass**: Tool names are intentional; descriptions are free of hidden instructions and obfuscated
text; a hash baseline is present and packages are pinned.

**Fail**: Arbitrary names accepted, zero-width characters present, or no `.mcp-hashes.json`
baseline.

#### ASI05: Unexpected Code Execution

Model output reaches an interpreter, shell, or deserializer and runs.

```powershell
git --no-pager grep -n "eval(\|exec(\|new Function\|child_process\|subprocess\|shell=True\|pickle.load" -- "*.ts" "*.js" "*.py"
git --no-pager grep -n "sandbox\|seccomp\|denylist\|blocked import" -- "*.ts" "*.js" "*.py" "*.go" "*.rs" "*.md"
```

**Pass**: Generated code and commands run only in a sandbox or behind an approval step, and
dynamic evaluation of model output is absent or isolated.

**Fail**: Model output is passed to `eval`, a shell, or a deserializer on the host.

#### ASI06: Memory and Context Poisoning

Stored memory, retrieved documents, or summaries carry injected instructions into later turns.

```powershell
git --no-pager grep -n "delimiter\|threat_pattern\|promptware\|scan memory\|recalled memory\|tool output" -- "*.ts" "*.js" "*.py" "*.md" "*.yaml" "*.yml"
```

**Pass**: Recalled memory, retrieved context, and stored skills are scanned, delimited, or
downgraded before they reach prompts, and writes to memory have a provenance record.

**Fail**: Stored or fetched content re-enters privileged prompt layers without isolation.

#### ASI07: Insecure Inter-Agent Communication

Messages between agents are spoofed, replayed, or trusted without verification.

```powershell
git --no-pager grep -n "trust\|verify_sender\|source_agent\|agent_id" -- "*.ts" "*.js" "*.py" "*.md"
```

**Pass**: Cross-agent messages or delegated actions carry explicit trust assumptions, and remote
identity or key discovery paths are verified before privileged actions run.

**Fail**: Peer agents can direct privileged actions without verification, or trust decisions
depend on unauthenticated identity metadata.

#### ASI08: Cascading Failures

One agent's fault or bad output propagates through the workflow.

```powershell
git --no-pager grep -n "circuit\|loop detect\|fallback\|retry" -- "*.md" "*.ts" "*.js" "*.py"
```

**Pass**: Sub-agent failures are isolated with fallback, breaker, or stop conditions, and runs
have explicit limits.

**Fail**: One failing agent can loop or take down the whole workflow unchecked.

#### ASI09: Human-Agent Trust Exploitation

People approve what the agent presents without being able to check it: approval fatigue,
persuasive summaries, or prompts that hide the real action.

```powershell
git --no-pager grep -n "approval\|confirm\|human.in.the.loop\|review gate" -- "*.ts" "*.js" "*.py" "*.md" "*.yaml" "*.yml"
```

**Pass**: Approval prompts show the concrete action (command, target, diff), high-impact actions
need a separate confirmation, and an agent's claim of success is checked against evidence.

**Fail**: Approvals show only the agent's summary, or many low-risk prompts train reviewers to
approve the risky one.

#### ASI10: Rogue Agents

An agent keeps acting outside its intended scope, and nobody can see or stop it.

```powershell
git --no-pager grep -n "audit\|tool log\|event store\|activity log\|kill switch" -- "*.ts" "*.js" "*.py" "*.md"
```

**Pass**: Tool calls and key agent actions are recorded durably, and there is a way to stop or
revoke a running agent.

**Fail**: There is no durable record of what the agent did, or no way to halt it.

#### Compound-risk escalation

Treat the review as highest severity when the same workflow combines all three:

- access to sensitive or private data
- ingestion of untrusted content such as user text, fetched docs, or marketplace skills
- outbound communication or action capability such as network calls, tool execution, or write operations

This combination is sometimes called the "Lethal Trifecta." Even when individual
controls look acceptable in isolation, require explicit trust boundaries,
approval gates, and reviewable traces before deployment.

#### Additional high-signal pattern checks

Use these targeted checks when the repository has a richer agent stack than the
ASI01–ASI10 pass captures on its own.

#### Cryptographic session identifiers

```powershell
git --no-pager grep -n "session_id\|conversation_id\|request_id\|randomUUID\|uuid4\|token_hex\|crypto" -- "*.ts" "*.js" "*.py" "*.go" "*.rs"
```

**Pass**: MCP sessions, agent sessions, and other cross-boundary identifiers use cryptographically strong random IDs rather than timestamps, counters, or guessable slugs.  
**Fail**: Predictable session identifiers can be forged, enumerated, or replayed across trust boundaries.

#### Structured filter and JSON-path injection

```powershell
git --no-pager grep -n "jsonpath\|json_path\|\\$\\.\|\\$\\[\|filter" -- "*.ts" "*.js" "*.py" "*.sql"
```

**Pass**: Structured filters and JSON-path fragments are parameterized or safely constructed instead of string-concatenated from user input.  
**Fail**: User-controlled filter fragments or JSON paths are interpolated directly into storage or query operations.

#### Promptware and stored-instruction injection

```powershell
git --no-pager grep -n "delimiter\|threat_pattern\|promptware\|brainworm\|scan memory\|recalled memory\|tool output" -- "*.ts" "*.js" "*.py" "*.md" "*.yaml" "*.yml"
```

**Pass**: Recalled memory, stored skills, or tool output are scanned, delimited, or downgraded before they can impersonate trusted instructions.  
**Fail**: Stored or fetched content can enter privileged prompt layers without isolation or pattern checks.

#### Token cache isolation and secret redaction

```powershell
git --no-pager grep -n "token cache\|cache.*token\|redact\|sanitize.*token\|SAS\|bearer" -- "*.ts" "*.js" "*.py" "*.md" "*.yaml" "*.yml"
```

**Pass**: Auth tokens are isolated by provider, user, or session as appropriate, and sensitive credentials are redacted before logging or persistence.  
**Fail**: Shared token caches, leaked SAS URLs, or raw bearer tokens can cross users, providers, or logs.

#### In-process sandbox escape resistance

```powershell
git --no-pager grep -n "sandbox\|seccomp\|vm\|subprocess\|denylist\|blocked import\|stdlib" -- "*.ts" "*.js" "*.py" "*.go" "*.rs" "*.md"
```

**Pass**: Sandboxed execution paths constrain imports, stdlib escape hatches, or subprocess access explicitly.  
**Fail**: A supposedly sandboxed path can regain privileged file, network, or process access through unchecked runtime features.

#### MCP SSRF and endpoint exposure (static)

```powershell
# Hardcoded internal targets in URL-fetch tools (static analysis — no live probing)
git --no-pager grep -n "169\.254\.169\.254\|metadata\.google\.internal\|localhost:6379\|localhost:22\|file:///etc" -- "*.json" "*.ts" "*.js" "*.py" ".mcp.json"
# 0.0.0.0 binding or auth bypass in MCP server config
git --no-pager grep -in "0\.0\.0\.0\|\"auth\".*false\|no.?auth" -- ".mcp.json" "*.json" "*.yaml" "*.yml"
```

**Pass**: No internal/metadata addresses hardcoded; MCP server binds to localhost or an authenticated gateway.  
**Fail**: AWS IMDS, GCP metadata, or internal service addresses present; or server exposed on `0.0.0.0` without auth.

> Dynamic SSRF probing against a live server requires ownership — out of scope for this static audit.

#### mcp-scan (optional, if uvx is available)

```powershell
# Automated static + runtime scan by Invariant Labs (https://github.com/invariantlabs-ai/mcp-scan)
# Pin a specific version — @latest violates agent-supply-chain guidance.
if (Get-Command uvx -ErrorAction SilentlyContinue) {
    uvx "mcp-scan==0.1.14" .mcp.json --json  # verify current stable at invariantlabs-ai/mcp-scan
}
# Without uvx: rely on the static checks above.
```

### AI/ML CWE Cross-Reference (CWE 4.20)

Use this table as a taxonomy cross-check alongside the ASI findings above:

| Check | CWE | Notes |
|-------|-----|-------|
| Prompt injection prevention | CWE-1427 | Improper Neutralization of Input Used for LLM Prompting |
| Insecure inference parameters | CWE-1434 | Review hardcoded `temperature`, `top_p`, unsafe system-prompt overrides, and similarly risky inference settings |

Do not map "model poisoning" to `CWE-1428` here. MITRE CWE 4.20 assigns `CWE-1428` to
reliance on HTTP instead of HTTPS, so keep that AI-specific label deferred until MITRE
publishes a stable matching identifier.

### 3. Summarize findings

```text
╔══════════════╦═══════╦══════════════════════════════════════════════╗
║ Risk         ║ Score ║ Finding                                      ║
╠══════════════╬═══════╬══════════════════════════════════════════════╣
║ ASI01        ║  ?/10 ║                                              ║
║ ASI02        ║  ?/10 ║                                              ║
║ ASI03        ║  ?/10 ║                                              ║
║ ASI04        ║  ?/10 ║                                              ║
║ ASI05        ║  ?/10 ║                                              ║
║ ASI06        ║  ?/10 ║                                              ║
║ ASI07        ║  ?/10 ║                                              ║
║ ASI08        ║  ?/10 ║                                              ║
║ ASI09        ║  ?/10 ║                                              ║
║ ASI10        ║  ?/10 ║                                              ║
╠══════════════╬═══════╬══════════════════════════════════════════════╣
║ OVERALL      ║  ?/10 ║                                              ║
╚══════════════╩═══════╩══════════════════════════════════════════════╝
```

Block deployment if ASI01 (goal hijack), ASI05 (unexpected code execution), or ASI06 (memory and
context poisoning) lands at 3/10 or below, or if ASI02 shows high-impact tools that can be called
without limits or without approval, or runs that can exhaust budgets or quotas in aggregate even
when each call is low risk. Also block any finding, under any ASI, that shows an
uncontrolled path to material harm, and record the evidence and impact behind each blocking finding.

Earlier versions of this skill used a different numbering. To compare with an older report:

| Earlier check | Now |
|---------------|-----|
| `ASI-01` Unbounded Resource Consumption | ASI02 (limits), ASI08 (runaway loops) |
| `ASI-02` Privilege Escalation | ASI03 |
| `ASI-02-B` Tool Usage Policy Enforcement | ASI02 |
| `ASI-03` Memory Injection | ASI06 when stored content comes back later; also ASI01 when it redirects the agent's goal |
| `ASI-04` Tool Poisoning | ASI04 |
| `ASI-05` Prompt Injection | ASI01 |
| `ASI-06` Data Exfiltration | ASI02 |
| `ASI-07` Adversarial Input Resilience | ASI01 |
| `ASI-08` Cascading Failure | ASI08 |
| `ASI-09` Trust Boundary Violation | ASI07 |
| `ASI-10` Unmonitored Autonomy | ASI10 |

## Common Rationalizations

| Rationalization | Reality |
|----------------|---------|
| "Our agent only uses safe tools" | Safety comes from explicit scope control, not tool names alone. |
| "This is just prompt logic, not security" | Prompt boundaries, memory handling, and tool access are part of the security surface. |
| "We can add logging later" | Missing audit trails make incident response guesswork. |

## Red Flags

- Arbitrary tool execution with no allowlist
- Untrusted external content flows straight into prompts
- One workflow combines sensitive-data access, untrusted content, and outbound action capability
- No timeout, retry cap, or stop condition on agent runs
- No evidence of adversarial testing

## Verification

- [ ] The repository actually exposes an agent or LLM surface
- [ ] Each relevant ASI risk was checked with repo-specific evidence
- [ ] Findings identify concrete files, configs, or workflow gaps
- [ ] Every blocking condition in "Summarize findings" is checked — critical ASI01, ASI05, or
      ASI06; ASI02 unbounded or unapproved high-impact tools or aggregate exhaustion; any uncontrolled
      path to material harm — and each one found is called out as release-blocking

## Tips

- Pair this with `evaluate-repository` when you need both a broad repo scorecard and a focused agent-security pass
- Pair this with `eval-harness` when ASI01 needs adversarial test coverage rather than static inspection
- Use `sub-agent-sandboxing` patterns as concrete mitigations for ASI05 and ASI08 findings
- Look for tool usage policies that enforce rate limits, approvals, and justification guards, not just allowlists
- Check whether session IDs and token caches are isolated strongly enough to survive hostile multi-agent or MCP conditions

## See Also

- [`evaluate-repository`](../evaluate-repository/SKILL.md) — broad repository scorecard with an AI governance dimension
- [`security-scan`](../security-scan/SKILL.md) — general codebase security review
- [`eval-harness`](../../testing/eval-harness/SKILL.md) — adversarial and regression eval design
- [`agent-governance`](../agent-governance/SKILL.md) — tool allowlists, approval gates, trust scoring, and audit trails
- [`sub-agent-sandboxing`](../../../orchestration/patterns/sub-agent-sandboxing.md) — loop detection and circuit breaker patterns
