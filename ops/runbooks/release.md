# Runbook: Guarded Homebrew Tap Formula Release (`Budna Dist`)

## Scope & Preconditions
* **Bot**: `Budna Dist` (rung: **`draft`** — mandatory human space-admin approval gate; hosted on m3 (MacBook Pro)).
* **Vault Secrets Allowed**: Distribution-only (`budna-github-release-token`).
* **Required input**: Target formula (`budna-mcp`), `RELEASE_TAG` (`vX.Y.Z`), and verified release tarball SHA-256 from the published GitHub Release.

---

## Phase 1: Formula Update & Local Verification (No Remote Push Yet)

1. Update the formula URL and SHA-256 to match the published release artifact (never guess checksums).
2. Run **every check** in `ops/runbooks/ci.md`:
   ```sh
   brew install --build-from-source budna-marketplace/tap/budna-mcp
   brew test budna-marketplace/tap/budna-mcp
   ```

---

## Phase 2: Mandatory Human Space-Admin Approval Gate (`draft` Rung)

**STOP BEFORE PUSHING TO THE PUBLIC TAP.**

```sh
peerbot draft act "Publish homebrew-tap budna-mcp ${RELEASE_TAG}" \
  --why "Formula checksum verified against published release artifact; brew install & brew test passed"
```

Wait for `[Draft … approved]` from a Budna space admin (Marcus, Lukas, or Rasmus).

---

## Phase 3: Publish & Verify (Only After Approval)

1. Push the verified formula commit to `main` (and GitHub mirror via `--with budna-github-release-token`).
2. Independently verify `brew update && brew info budna-marketplace/tap/budna-mcp` shows `${RELEASE_TAG}`, post the receipt to `#releases`, and report **`PASS`**.
