# Tunakula — Security Posture

**No system is impenetrable.** A real security posture is not a promise that an attacker can never get in; it is a
set of independent layers arranged so that one mistake, one stolen credential, or one bad dependency does **not**
become a breach — plus continuous scanning so problems are found and fixed fast. This page is the honest inventory
of those layers and of what they do *not* cover.

## Layers that are in the code today

**Tenant isolation (per country).** Every tenant table is `FORCE ROW LEVEL SECURITY` with a policy keyed to
`platform.current_country()`, and the application connects as a role with **`NOBYPASSRLS`** (even the migration
owner is non-superuser). A query that forgets the country filter returns nothing rather than another market's data —
isolation is enforced by Postgres, not by remembering to add a `WHERE`.

**Money integrity.** The ledger is append-only, double-entry, and the **database itself refuses an unbalanced
journal** (a per-currency check trigger) and refuses updates/deletes (append-only triggers). The customer wallet is
a signed, append-only ledger with a non-negative `balance_after` check. Money is integer minor units end to end; a
guard (`tools/guard-core.ts`) fails the build on a float in a money path. A bug can be wrong, but it cannot silently
unbalance the books.

**Authentication & abuse limits.** Sign-in is phone + OTP. There is a per-phone cap and an independent per-IP cap on
code requests (denial-of-wallet / SMS-pumping defense), plus an opt-in per-IP request rate limit. Sessions are
bearer tokens verified on every request.

**Request idempotency.** Mutating calls require an `Idempotency-Key`; a replay returns the stored response instead
of acting twice — so a retried order or payment never double-charges, including under an attacker's replay.

**Least exposure of secrets.** Integration credentials are stored server-side and **never returned to any client** —
the admin panel shows only whether a key is set. Personal data is not sent to external services. The CORS allowlist
and the `x-country` contract bound what a browser can do.

**Tamper-evident history.** Order events and the audit log are append-only (DB triggers forbid update/delete), so
the record of what happened cannot be quietly rewritten.

**Controlled change & cutover.** The app-version gate (`platform.app_release`) lets ops force clients off an old,
vulnerable build. Deploys are explicit, not ambient.

## Automated scanning on every change (the "find and fix fast" half)

| Guard | What it catches | Where |
|---|---|---|
| Boundary + core guards | cross-layer coupling, floats in money, market logic in core | `npm run guard` (CI) |
| Typecheck + full test suite | regressions, broken invariants, RLS/ledger behaviour | CI (`ci.yml`), real Postgres |
| **CodeQL (security-extended)** | injection, auth, unsafe patterns (static analysis) | `codeql.yml`, per-PR + weekly |
| **Dependency audit** | known-vulnerable packages | `ci.yml` per-PR gate + daily `security.yml` issue |
| **Secret scanning (gitleaks)** | credentials committed to the repo | `security.yml`, per-PR + history |
| **Dependabot** | outdated/vulnerable deps, with optional CI-gated patch auto-merge | `dependabot.yml` + auto-merge workflow |

## What these layers do NOT cover (be honest about the edges)

- **Operational secrets and infrastructure.** Code scanning can't protect a leaked production key, a weak VPS
  password, or an unpatched host. Rotate keys, use the secret manager, keep the server patched.
- **Volumetric DoS.** Per-instance rate limits are a baseline; absorbing a real flood needs an edge/CDN layer.
- **Supply-chain risk.** A compromised dependency can pass CI. That is exactly why dependency auto-merge is
  conservative (patch-only) and off by default — review matters.
- **Social engineering and phishing.** No amount of code hardens a person tricked into giving up a code or token.
- **The humans with access.** Admin accounts are powerful; scope roles tightly and review the audit log.

## Keeping it strong over time

1. Keep CI required on the protected branch (every box above must pass to merge).
2. Triage the automated vulnerability issue promptly; apply Dependabot PRs.
3. Rotate credentials on a schedule and after any suspected exposure.
4. Re-run a focused security review (`/security-review`) before major releases.
5. When a researcher reports something (`SECURITY.md`), fix, add a regression test, and credit them.

The goal, stated plainly: make a breach require many independent failures at once, detect problems in hours not
months, and contain the blast radius when something does go wrong.
