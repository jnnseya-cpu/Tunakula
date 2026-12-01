# Security Policy

We take the security of Tunakula — and of the customers, restaurants and riders who rely on it — seriously.
No system is ever perfectly secure, so we build in layers, scan continuously, and want to hear about problems
quickly.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.** Instead, report it privately:

- Preferred: open a **GitHub private vulnerability report** (Security → *Report a vulnerability*) on this
  repository, or
- Email **security@tunakula.com** with the details.

Include, where you can:
- what you found and the potential impact,
- clear steps (or a proof of concept) to reproduce it,
- any affected endpoint, page, app or version.

We aim to acknowledge a report within **3 business days** and to keep you updated as we investigate and fix it.
Please give us a reasonable window to remediate before any public disclosure, and avoid accessing or modifying
other people's data, degrading the service, or running automated attacks against production while testing.

Acting in good faith under this policy, we will not pursue or support legal action against you.

## What is in scope

- The API (`backend/`), the web storefront and admin console (`frontend/`), and the customer / restaurant /
  rider apps (`apps/`).
- Authentication, tenant (country) isolation, payment and wallet flows, and access control.

Out of scope: denial-of-service / volumetric attacks, social engineering, and reports that require a
compromised device or a physically present attacker.

## How we reduce and contain risk

See `launch-audit/security-posture.md` for the defense-in-depth layers (per-country row-level security,
append-only double-entry money ledger, phone-OTP auth with abuse caps, request idempotency, secrets never
returned to clients) and the automated scanning that guards every change (CI gates, CodeQL, dependency audit,
secret scanning). We treat "no single mistake becomes a breach" as the goal — not an impossible promise of
perfection.
