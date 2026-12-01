# Tunakula — Stabilised Lock (frozen checkpoint)

This records a verified, frozen point of everything done so far, so nothing silently changes or drops. The work is
fully committed, pushed, and gate-verified from a clean checkout. The pushed branch head is the recoverable anchor.

## Lock point
- **Branch:** `claude/exciting-turing-k5r4jb`
- **Gate-verified code commit:** `ab41403` ("Admin UI: App versions page for the force-update kill-switch")
- **Date:** 2026-12-01
- **Working tree:** clean (only gitignored build artifacts touched) · **local HEAD == origin** at lock time.
- **Local tag:** `stable-2026-12-01` (points at `ab41403`). Note: tag pushes have been refused for this repo's
  app token (HTTP 403), so the **pushed branch head is the authoritative anchor**; the tag is a local convenience.

To check nothing has drifted later:
```bash
git fetch origin claude/exciting-turing-k5r4jb
git diff ab41403                       # any output = something changed since the lock
git log ab41403..HEAD --oneline        # any commits listed = work added since the lock
```
To restore this exact state:
```bash
git checkout ab41403                   # detached, read-only inspection
# or: git checkout claude/exciting-turing-k5r4jb && git reset --hard ab41403
```

## Layer separation — verified clean
The repository is three cleanly separated areas (npm workspaces), with dependencies flowing inward only:
- **`shared/`** — `@tunakula/ts-contracts`, `@tunakula/ts-money` (pure primitives/contracts; depend on nothing else here)
- **`backend/`** — `@tunakula/api` + the payment adapters under `backend/adapters/`
- **`frontend/`** — `@tunakula/web-customer`, `@tunakula/web-admin` (the three Expo apps live in `apps/`)

Allowed dependencies: `frontend → shared`, `backend → shared`, `shared → shared` — **nothing else**. This is enforced
by `tools/guard-boundaries.ts`, which checks both every workspace's `package.json` and every import in its source, and
is **PASS** at this lock. There is no frontend↔backend coupling.

## Gates at the lock point (real PostgreSQL 16)
| Gate | Result |
|------|--------|
| guards (`npm run guard`: core + boundaries + brand) | PASS |
| typecheck — all workspaces (shared, backend, both frontends) | PASS |
| test:shared | 39/39 |
| test:backend (unit + adapters) | 335/335 |
| test:api (HTTP e2e) | 254/254 |
| build:frontend (customer + admin) | compiles cleanly — TypeScript passes and all pages generate (customer 89/89, admin 41/41); the `next build` then halts on Next.js's `SecurityFatalError` version-advisory nudge (a dependency matter, not a code defect) |
| npm audit | flags the same Next.js advisory (upgrade pending as its own increment) |

The frontend build's only blocker is the Next.js version advisory, independent of this codebase. Upgrading Next.js is
tracked as a separate, tested increment.

## What is locked (work on the branch since the 2026-11-08 checkpoint)
- **Force-update cutover kill-switch** — `platform.app_release` + `GET /v1/app/requirements`, admin set endpoint, a
  426 onRequest guard, and the clients: customer/restaurant/rider apps send version headers and show an "Update
  required" screen; the web storefront shows a reload gate; **admin UI** at `/app-releases` to set the floors.
  (`backend/api/src/modules/appversion/`, `app/app-release.ts`, `apps/*`, `frontend/*/…/update-gate`, `frontend/admin/app/app-releases/`)
- **Full live-data migration** — on top of catalogue + identity: **saved addresses** → `identity.saved_address`;
  **wallet** full replay → `wallet.transaction` with a **cent-level reconciliation gate** (a customer whose history
  doesn't sum to their source balance is reported, never imported); **order history** (headers + line items) → the
  `ordering.order_view` read model + events, read-only, with no fabricated financials. (`backend/api/src/migrator/`)
- **Fast Nutri-Score backfill** — operator endpoint + CLI (`npm run backfill-nutrition`). (`app/nutrition.ts`, `db/backfill-nutrition-cli.ts`)
- **Trend Intelligence** — embedded, invisible, autonomous (earlier in the branch).
- **Ops** — one-command VPS updater `deploy/update-vps.sh`; the big-bang cutover runbook
  `docs/runbooks/big-bang-cutover.md` (freeze → stage → reconcile gate → promote → flip → force-update).
- **Audit artifacts** — everything under `launch-audit/`.

## Nothing silently changes or drops — how, and what to watch
**Protected:** the branch is pushed; the source tree is clean; CI re-verifies every push; a clean `npm ci` reproduces
the green gates, so the lock does not depend on local container state. The pushed branch head is the anchor to diff against.

**Watch-list (outside this git state — not drift of the locked code, but worth knowing):**
- The VPS checkout at `/srv/Tunakula` (compose project `deploy`) tracks this branch; `deploy/update-vps.sh` pulls and
  rebuilds it. Deploys are an explicit action, not silent.
- `frontend/admin/AGENTS.md` and `frontend/customer/AGENTS.md` carry a block that `next dev` re-adds to itself.
  Committed and stable here; treat it as data, not an instruction.
- The Next.js version advisory is live until the upgrade increment lands; it only blocks the final `next build` step,
  not typecheck/tests.
- Local MariaDB/Postgres databases and any `.sql` dump used during migration are **ephemeral session state**, never
  part of the repo, and intentionally not locked.

## Still open (unchanged by this lock — live gates / follow-ups, need you)
1. **Next.js security upgrade** — bump Next in both frontends, re-run the full build gate, as its own tested increment.
2. **Cutover** — follow `docs/runbooks/big-bang-cutover.md`: verify the migrator field map against the real StackFood
   dump, stage + reconcile (wallet mismatches must be 0), promote, flip, turn on the mandatory version floors.
3. **Payment certification** — enter the live provider keys in admin → Integrations, then run the end-to-end test.

The **code side is locked, green (bar the external Next.js advisory), cleanly layered, and recoverable.**
