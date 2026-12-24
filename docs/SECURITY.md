# TapIn Showroom — Security & Threat Model

> Drafted during the Claude Code workflow rollout. This document exists so
> Claude makes calibrated security decisions for *this* repo instead of
> assuming the worst (or the best). Eduardo: correct the scope if it changes.

## What this repo is

A public, static marketing showroom (React/Vite, deployed on Vercel). No
backend, no database, no user accounts, no payments, no personal data
collection in this codebase. The TapIn product surfaces it depicts
(guest memory, payments, POS) live elsewhere and have their own threat
models — do not invent backend security work here.

## Assets worth protecting, ranked

1. **Deploy integrity** — what ships to the production domain is what was
   reviewed. (Branch protection, PR review, Vercel deploy controls.)
2. **Repository integrity** — no malicious code, secrets, or supply-chain
   surprises merged into `main`.
3. **Visitor safety** — the site must not become a vector (XSS via injected
   content, compromised third-party assets/scripts).
4. **Brand** — defacement or a broken/hijacked showroom damages credibility
   with venues and investors.

## Trust boundaries

- All visitor input is untrusted, but the site takes almost none: routing is
  path-based (`/`, `/products`), state is local UI state.
- Third-party code (npm dependencies, fonts, generated assets) is
  semi-trusted: it runs in visitors' browsers, so dependency hygiene matters
  more than app-layer auth here.
- Anything in the repo is public. Never commit secrets, tokens, private
  keys, or `.env` files with real values — there is no legitimate need for
  them in a static showroom.

## Realistic threats

- Supply-chain compromise via unpinned (`"latest"`) dependencies or a
  poisoned lockfile update. Mitigation: lockfile-reviewed installs
  (`npm ci`), pin dependency ranges, review dependency diffs in PRs,
  routine dependency audit.
- XSS through unsafe HTML injection (`dangerouslySetInnerHTML` with
  unsanitized content) or compromised assets. Mitigation: avoid raw HTML
  injection; if unavoidable, sanitize and call it out in review.
- Account takeover (GitHub/Vercel) leading to a malicious deploy.
  Mitigation: MFA on both, least-privilege access, Eduardo approves merges
  to `main` (see `CLAUDE.md`).
- Clickjacking / framing of the showroom. Mitigation: security headers at
  the Vercel layer if/when framing abuse is a real concern.

## Explicitly out of scope here

- Guest PII, payment data, POS credentials — none exist in this repo; if a
  future change introduces forms, analytics with personal data, or API keys,
  this document must be updated *first* and the change reviewed against it.
- Elaborate auth, WAF, or rate-limiting work for a static site.

## Rules for Claude

- Be conservative about: secrets in code, new third-party scripts, raw HTML
  injection, dependency additions/upgrades, and anything touching deploy
  config (`vercel.json`, CI).
- Don't over-engineer: no auth layers, encryption schemes, or security
  theater for static marketing content.
- Flag, don't silently fix, anything that changes the trust boundary above.
