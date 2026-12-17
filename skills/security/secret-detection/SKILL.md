---
name: secret-detection
license: MIT
description: Use when you suspect API keys, tokens, or passwords are hardcoded in source code or committed to git history — scans and guides safe removal without breaking existing integrations.
metadata:
  category: security
  agent_type: general-purpose
---

# Secret Detection

## When to Use

- Auditing a codebase for accidentally committed credentials
- Before open-sourcing a private repository
- After a developer reports a potential secret leak
- As part of a regular security review cadence
- Setting up pre-commit hooks for secret prevention

## Prerequisites

- Access to the repository source code and git history
- Ability to rotate compromised credentials
- Access to a secrets manager or environment variable configuration

## Workflow

### 1. Scan Source Code for Secret Patterns

Print locations only, never the matched text. Whatever a scan prints is copied into the session
transcript and the CI log, so a real key would leak a second time. Run this from the repository root:

```powershell
$patterns = [ordered]@{
  'AWS access key'    = 'AKIA[0-9A-Z]{16}'
  'GitHub token'      = 'gh[pousr]_[A-Za-z0-9]{36}|github_pat_[A-Za-z0-9_]{82}'
  'Private key'       = 'BEGIN [A-Z ]*PRIVATE KEY'
  'Connection string' = '(mongodb(\+srv)?|postgres(ql)?|mysql)://[^/:@ ]*:[^@ ]+@'
  'Assigned secret'   = '(api[_-]?key|secret|signing[_-]?key|password|token)[^[:alnum:]]{1,5}[[:alnum:]_/+=-]{12,}'
}

foreach ($scope in '--untracked', '--cached') {
  $where = if ($scope -eq '--cached') { 'staged' } else { 'worktree' }
  foreach ($name in $patterns.Keys) {
    # Key formats are case-sensitive; variable names and URLs are not
    $flags = if ($name -in 'Connection string', 'Assigned secret') { '-naiE' } else { '-naE' }
    $hits = git --no-pager grep --no-color $flags $scope -e $patterns[$name]
    if ($LASTEXITCODE -gt 1) { throw "scan NOT run: $name ($scope)" }
    $hits | ForEach-Object { "[$where] $name  $(($_ -split ':', 3)[0, 1] -join ':')" }
  }
}
```

`--untracked` reads the working tree, including new files that are not ignored; `--cached` reads the
index, which is what the next commit ships even if the file was cleaned up afterwards. For a `[staged]`
line that looks clean on disk, read the staged version with `git show :PATH`. Exit code 1 means
no match. Anything higher means the scan did not run, and that is never a clean result. Open each
location to judge it, and expect false positives from the last pattern. Ignored files such as a local
`.env` are not scanned.

### 2. Check for Secret Files

```powershell
# Find committed secret files
git --no-pager ls-files | Select-String "\.pem$|\.key$|\.p12$|\.pfx$|id_rsa|\.env$"

# Check .gitignore covers sensitive patterns
Get-Content .gitignore 2>$null | Select-String "\.env|\.pem|\.key|secret"
```

### 3. Scan Git History

Secrets removed from code may still exist in git history:

```powershell
# Commits that added or removed a match: names only, no patch text
git --no-pager log --all --oneline --name-only -G "AKIA[0-9A-Z]{16}"
git --no-pager log --all --oneline --name-only -i -G "api[_-]?key"

# A dedicated scanner covers many more formats; --redact keeps the values out of the output
gitleaks git --redact .
```

### 4. Remediate Found Secrets

**Step 1: Rotate the credential immediately**
Any secret found in source code should be considered compromised.

Revoking a key that services still use causes an outage, so rotate in this order when the
provider allows two valid credentials at once:

1. List every consumer of the credential (services, CI secrets, scheduled jobs, other teams)
2. Issue the new credential and store it in the secret manager; do not paste it into chat or tickets
3. Switch each consumer to the new credential and confirm a successful authenticated call from each
4. Revoke the old credential at the provider, not only in your configuration
5. Prove the revocation: a request with the old credential is now refused (for example `401`), and
   requests with the new one still succeed
6. Check the provider's audit log for use of the old credential between exposure and revocation

An exposed credential is already compromised, so the overlap exists only to move consumers, not to
keep the old key as a fallback. Keep the overlap as short as the switch takes; if a consumer fails,
fix it forward with the new credential rather than pointing it back at the exposed one. Rolling back
to the old credential is acceptable only in a routine rotation where nothing was exposed. If the key
is being actively abused, revoke it now. If the provider allows only one valid credential, the
service owner and whoever leads the incident decide — from the key's permissions, how widely it was
exposed, and the cost of downtime — between immediate revocation, reducing the key's permissions
first, or a short planned cutover, and record that decision.

**Step 2: Replace with environment variables**

```typescript
// BEFORE — hardcoded secret
const apiKey = 'sk-abc123def456';

// AFTER — environment variable
const apiKey = process.env.API_KEY;
if (!apiKey) throw new Error('API_KEY environment variable is required');
```

**Step 3: Add to .env.example (without values)**

```bash
# .env.example
API_KEY=
DATABASE_URL=
JWT_SECRET=
```

**Step 4: Update .gitignore**

```powershell
# Ensure .env is ignored
echo ".env" >> .gitignore
echo ".env.local" >> .gitignore
echo "*.pem" >> .gitignore
echo "*.key" >> .gitignore
```

### 5. Prevent Future Leaks

```powershell
# Add a pre-commit check (example with grep)
# Create a simple pre-commit hook
```

```bash
#!/bin/sh
# .git/hooks/pre-commit
# --text: without it, files git treats as binary (a NUL byte, a -diff attribute) show only
# "Binary files differ" and a token inside them passes unchecked. UTF-16 text still will not
# match these ASCII patterns, so keep a dedicated scanner (gitleaks, trufflehog) in CI too.
# Only added lines (+) are checked, so a commit that removes a leaked key is not blocked.
if git diff --cached --no-color --no-ext-diff --text | grep -a '^+' | grep -qaE \
  'AKIA[0-9A-Z]{16}|gh[pousr]_[A-Za-z0-9]{36}|github_pat_[A-Za-z0-9_]{82}|BEGIN [A-Z ]*PRIVATE KEY'; then
  echo "ERROR: Potential secret detected in staged changes. Aborting commit."
  exit 1
fi
```

## Examples

### Prove the Scan Works

A pattern that never matches looks exactly like a clean repository. Before trusting a clean result, plant
a fake key and confirm it is reported:

```powershell
"k=AKIA$('A' * 16)" | Set-Content scan-probe.txt
# run the step 1 scan: it must list "[worktree] AWS access key  scan-probe.txt:1"
Remove-Item scan-probe.txt
```

### Migrating Secrets to Environment Variables

```powershell
# 1. Find all hardcoded values
#    Use the step 1 scan; it reports locations without printing the values

# 2. For each finding, edit the file to use process.env
# 3. Add the variable to .env.example
# 4. Add the actual value to your deployment's environment config
```

## Tips

- **Rotate first, clean up second** — assume any committed secret is already compromised
- Use `explore` agent to trace how a secret is used before replacing it with env vars
- Common false positives: test fixtures, example configs, documentation — but always verify
- For removing secrets from git history, consider `git filter-repo` (destructive, requires coordination)
- Add secret scanning to your CI pipeline so this check runs automatically
- Store secrets in a dedicated manager (Vault, AWS SSM, GitHub Secrets) — not in `.env` files on servers
