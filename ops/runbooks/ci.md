# Runbook: Homebrew Tap Formula Verification (`Budna CI`)

## Scope & Preconditions
* **Bot**: `Budna CI` (rung: `investigate` — read-only, zero Vault secrets, runs on m3 (MacBook Pro)).
* **Auto-fix loop**: On `FAIL`, `Budna Fixer` fixes formula syntax/checksums on the branch and `RepeatStep` (max 3×) re-runs this runbook.

---

## Exact Commands

```sh
brew install --build-from-source budna-marketplace/tap/budna-mcp
brew test budna-marketplace/tap/budna-mcp
```

---

## Verdict
Report commit SHA, installed `budna-mcp --version`, `brew test` output, and final **`PASS`** or **`FAIL`**.
