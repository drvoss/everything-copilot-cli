---
name: the-security-guide
description: Security best practices for AI-assisted development with Copilot CLI
category: guide
---

# The Security Guide

> Security practices for AI-assisted development. Covers traditional application security and AI-specific concerns unique to working with Copilot CLI.

---

## Secret Management

**Rule #1: Never hardcode secrets.**

### Use Environment Variables

```powershell
# Set environment variables
$env:DATABASE_URL = "postgresql://user:pass@host:5432/db"
$env:API_KEY = "sk-..."

# In your code, always read from environment
# ❌ Bad
# const apiKey = "sk-1234567890abcdef";

# ✅ Good
# const apiKey = process.env.API_KEY;
```

### Use .env Files (Never Commit Them)

```bash
# .env
DATABASE_URL=postgresql://user:pass@host:5432/db
API_KEY=sk-1234567890abcdef
JWT_SECRET=your-256-bit-secret
```

```gitignore
# .gitignore — ALWAYS include these
.env
.env.local
.env.production
*.pem
*.key
```

### Secret Rotation

- Rotate secrets on a schedule (90 days minimum)
- Use a secret manager (GitHub Secrets, AWS Secrets Manager, Azure Key Vault)
- Never share secrets via chat, email, or commit messages

### When Working with Copilot CLI

- Copilot CLI never stores your secrets
- Avoid pasting secrets directly into the chat — use environment variable references
- Use the [Secret Detection skill](../skills/security/secret-detection/SKILL.md) to scan for leaked secrets

---

## Input Validation

Validate all user input at every boundary.

### SQL Injection Prevention

```typescript
// ❌ Vulnerable
const query = `SELECT * FROM users WHERE id = ${userId}`;

// ✅ Parameterized query
const query = `SELECT * FROM users WHERE id = $1`;
const result = await db.query(query, [userId]);
```

### XSS Prevention

```typescript
// ❌ Vulnerable
element.innerHTML = userInput;

// ✅ Safe
element.textContent = userInput;

// ✅ If HTML is needed, sanitize first
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userInput);
```

### CSRF Prevention

```typescript
// Reject state-changing requests that did not come from your own origin
// Mount it on cookie-authenticated routes, not on webhooks or token-authenticated APIs
app.use('/app', (req, res, next) => {
  if (['GET', 'HEAD', 'OPTIONS'].includes(req.method)) { next(); return; }
  const site = req.get('Sec-Fetch-Site');
  const allowed = site
    ? site === 'same-origin' || site === 'none'
    : req.get('Origin') === 'https://app.example.com';
  if (!allowed) { res.status(403).end(); return; }
  next();
});
```

The `csurf` package is archived. See the
[input-validation skill](../skills/security/input-validation/SKILL.md) for when a session-bound token is
needed instead.

### Command Injection Prevention

```typescript
// ❌ Vulnerable
exec(`git log --author="${userInput}"`);

// ✅ Use parameterized APIs
execFile('git', ['log', `--author=${userInput}`]);
```

### Ask Copilot CLI to Validate

```text
> Review all API endpoints for input validation vulnerabilities
> Check the user registration flow for injection risks
```

---

## Dependency Security

### Regular Audits

```powershell
# Node.js
npm audit
npm audit fix

# Python
pip install pip-audit && pip-audit
pip install --upgrade safety && safety check

# Go
go list -m all | nancy sleuth
```

### Supply Chain Attack Prevention

| Practice | How |
|---|---|
| Pin exact versions | Use `package-lock.json`, `requirements.txt` with `==` |
| Review new dependencies | Check download counts, maintenance activity, known issues |
| Use lockfiles | Always commit lockfiles to version control |
| Limit transitive deps | Prefer packages with fewer dependencies |
| Enable Dependabot | Auto-creates PRs for vulnerable dependencies |

### When Adding Dependencies with Copilot CLI

```text
# Ask Copilot to evaluate a dependency before adding it
> What are the security implications of adding the xyz package?
> Are there lighter alternatives to lodash for deep cloning?
```

---

## Authentication & Authorization

### JWT Best Practices

```typescript
import jwt from 'jsonwebtoken';

// ✅ Short expiration, strong algorithm
const token = jwt.sign(
  { userId: user.id, role: user.role },
  process.env.JWT_SECRET,
  {
    algorithm: 'HS256',
    expiresIn: '15m',       // Short-lived access tokens
    issuer: 'your-app',
    audience: 'your-api'
  }
);

// ✅ Always verify all claims
const decoded = jwt.verify(token, process.env.JWT_SECRET, {
  algorithms: ['HS256'],     // Prevent algorithm confusion
  issuer: 'your-app',
  audience: 'your-api'
});
```

### OAuth Implementation

- Always use PKCE for public clients (SPAs, mobile apps)
- Validate `state` parameter to prevent CSRF
- Store tokens securely (httpOnly cookies, not localStorage)
- Implement token refresh with rotation

### Session Management

- Set secure cookie flags: `httpOnly`, `secure`, `sameSite`
- Implement session timeout (idle and absolute)
- Invalidate sessions on password change
- Store session data server-side, never in cookies

---

## Error Handling

### Don't Leak Information

```typescript
// ❌ Leaks internal details
app.use((err, req, res, next) => {
  res.status(500).json({
    error: err.message,
    stack: err.stack,        // Never expose stack traces
    query: err.sql           // Never expose SQL queries
  });
});

// ✅ Safe error response
app.use((err, req, res, next) => {
  console.error(err);       // Log full error internally
  res.status(500).json({
    error: 'An internal error occurred',
    requestId: req.id        // Return correlation ID for debugging
  });
});
```

### Sanitize Error Messages

- Remove file paths, database names, and internal IPs from user-facing errors
- Use error codes instead of descriptive messages for API responses
- Log detailed errors server-side with structured logging
- Never include user credentials in log output

---

## AI-Specific Security

### Prompt Injection Risks

When using AI tools in production workflows:

| Risk | Mitigation |
|---|---|
| User input interpreted as instructions | Separate user data from system prompts |
| Malicious file content manipulating AI | Review AI actions on untrusted repositories |
| Exfiltration via tool calls | Use tool allowlisting and permission boundaries |

### Copilot CLI's Permission Model

Copilot CLI has built-in security boundaries:

- **Interactive mode**: How often it asks depends on the permission mode — the default mode asks
  before file edits and command execution that no rule or earlier approval covers, assisted
  permissions let a safety review approve requests it classifies as clearly safe, and allow-all
  grants tool, path, and URL permissions without individual prompts
- **Plan mode**: Shows full plan before executing — you review every change
- **Autopilot mode**: More autonomous but still respects tool permission boundaries
- **Tool allowlisting**: Configure which tools agents can use
- **Local sandbox** (all users since v1.0.93): an OS-level boundary on filesystem and network
  access for shell commands, local MCP servers, and repository/user/plugin command hooks

Tool permissions decide *whether* a call runs; the sandbox decides *what the process can reach*
when it does. Use both for unattended work:

- Turn the sandbox on per run with `--sandbox` (for example in `-p` automation) or per session
  with `/sandbox enable session`; inspect the effective grants with `/sandbox policy`.
- Sandboxed shells do **not** inherit an ambient `GITHUB_TOKEN` unless it is configured
  explicitly — scripts that silently relied on it will fail closed, which is the intended default.
  With `sandbox.auth.git`, sandboxed git gets a masked credential that the sandbox proxy swaps for
  the real one only at that HTTPS origin; hosts other than GitHub use your own git credential helper
  (v1.0.109 setting description).
- Host loopback (`localhost`) access is **on** by default, and so is outbound access, which
  includes private-network addresses. Since v1.0.106 the local network switch covers loopback
  only; private-network destinations follow the outbound setting and host rules, so restrict those
  in `/sandbox` when the task does not need them.
- Host rules accept IP addresses and CIDR ranges such as `10.0.0.0/8` or `fd00::/8` as well as
  host names (`copilot help config`, CLI 1.0.114). The two lists read names differently:
  `allowedHosts` needs the exact host name, or `*.example.com` for its subdomains, and a non-empty
  list blocks every host it does not match; in `blockedHosts` a plain domain also blocks all of its
  subdomains. Block rules win. When the sandbox proxy connects directly, a blocked address or range
  also blocks a host name that resolves into it, and an allowed one allows a host name only if every
  address it resolves to is allowed; a request forwarded to an upstream proxy is matched
  by name only, so that proxy has to enforce its own address limits.
- Helper processes have their own switches: `sandbox.sandboxMcpServers`,
  `sandbox.sandboxLspServers`, and `sandbox.sandboxExtensions` decide whether local (stdio) MCP
  servers, language servers, and extensions start inside the sandbox (extensions default to on).
  Remote (HTTP/SSE) MCP servers are never sandboxed, so treat their tools as outside the boundary.
- Under autopilot, any step that must escape the sandbox is denied, and a `preToolUse` hook that
  answers `"ask"` is denied too — there is no one to ask.
- Machine-wide policy hooks always run on the host, outside the sandbox; an enterprise policy can
  also enforce the sandbox so that `--no-sandbox` is overridden.
- Do not give an MCP server the name of a built-in permission type such as `shell` or `memory`.
  CLI 1.0.117 fixed a case where approving such a server's tools for the session or for a location
  also approved Copilot's own requests of that type. The approval still covers that server's
  tools, including after the session is resumed.

See [Local Sandbox and Settings](./copilot-exclusive-features.md#local-sandbox-and-settings) for
the command surface.

**Content exclusion is a guardrail, not a filesystem boundary.** When an organization excludes
files from Copilot, an agent in Copilot CLI, an IDE, or the Copilot app cannot read them through
Copilot tools, and identifiable file paths in commands and scripts are checked before they run —
but indirect file access might not be detected, and third-party MCP servers or clients are not
guaranteed to respect it. Keep real secrets out of reach with operating-system permissions or the
sandbox, not with an exclusion list.

### Safe AI-Assisted Development Practices

```text
# ✅ Review generated code before committing
> Show me a diff of all changes you made

# ✅ Use code-review agents on AI-generated code
> Review the changes for security vulnerabilities

# ✅ Run security scans after AI modifications
> Run npm audit and check for new vulnerabilities
```

- Never grant AI tools access to production environments
- Review all generated code, especially security-critical paths
- Use the [Security Scan skill](../skills/security/security-scan/SKILL.md) after significant changes

---

## GitHub Security Features

Leverage GitHub's built-in security tools alongside Copilot CLI:

### Dependabot

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
```

### Secret Scanning

- Enabled by default on public repositories
- Enable for private repos in repository settings
- Copilot CLI can check for secrets before you commit:

```text
> Scan all staged files for hardcoded secrets or API keys
```

### Code Scanning (CodeQL)

```yaml
# .github/workflows/codeql.yml
name: CodeQL Analysis
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: github/codeql-action/init@v4
      - uses: github/codeql-action/analyze@v4
```

A low or zero finding count is not proof that every source path was analyzed. For compiled
languages, autobuild or manual extraction covers only the code that was built, so unbuilt files and
disabled conditional-compilation branches are absent. Buildless extraction reaches unbuilt files
but still drops disabled branches and gives weaker data flow. Check the extraction mode before
treating a sparse result as clean, and broaden the build instead of switching analyzers.

### Using Copilot CLI with GitHub Security

```text
# Check Dependabot alerts
> Show me open Dependabot alerts for this repository

# Review security advisories
> Are any of our dependencies affected by recent CVEs?

# Inspect Actions workflow for security issues
> Review our CI/CD workflow for security best practices
```

---

## Security Review Checklist

### Pre-Commit Checklist

- [ ] No hardcoded secrets, tokens, or API keys
- [ ] All user inputs are validated and sanitized
- [ ] SQL queries use parameterized statements
- [ ] Error messages don't leak internal details
- [ ] New dependencies have been reviewed for security
- [ ] Authentication and authorization checks are in place

### Pre-Merge Checklist

- [ ] Code review completed (human or AI-assisted)
- [ ] Security scan passes (CodeQL, npm audit)
- [ ] No new high/critical vulnerabilities introduced
- [ ] CORS and CSP headers are properly configured
- [ ] Rate limiting is applied to public endpoints
- [ ] Tests cover security-critical paths

### Pre-Deploy Checklist

- [ ] Environment variables are set (not defaults)
- [ ] TLS/HTTPS is enforced
- [ ] Security headers are configured (HSTS, X-Frame-Options, etc.)
- [ ] Logging and monitoring are active
- [ ] Rollback plan is documented
- [ ] Incident response contacts are current

---

## Copilot CLI Security Advantages

Copilot CLI provides security features that enhance your development workflow:

| Feature | Security Benefit |
|---|---|
| **Permission dialogs** | Default mode waits for approval; assisted and allow-all prompt less |
| **Plan review** | Full visibility into planned changes before execution |
| **Tool allowlisting** | Restrict which tools agents can access |
| **Session SQL database** | Audit trail of all actions taken during a session |
| **Security-review agent** (`/security-review`) | Automated security-focused code review with high signal |
| **GitHub MCP integration** | Security alerts need the matching GitHub MCP toolset (`--add-github-mcp-toolset` or `--enable-all-github-mcp-tools`); the default subset has no security tools |
| **Multi-model support** | Use premium models for security-critical analysis |

### Recommended Security Workflow

```text
# 1. Implement feature (Autopilot mode with fast model)
/model gpt-5.3-codex
> Implement the password reset flow

# 2. Security review (security-review agent via /security-review)
/security-review Review the password reset implementation for security vulnerabilities

# 3. Run security scans
> Run npm audit and check for OWASP Top 10 issues

# 4. Final human review before merge
> Show me the complete diff for final review
```

---

> ⚠️ **Remember**: AI tools accelerate development but don't replace security judgment. Always review generated code, especially for authentication, authorization, data handling, and any code that processes user input.
