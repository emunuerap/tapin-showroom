# TapIn Showroom — Claude Operating Rules

This repo is the TapIn Protocol showroom: a React + TypeScript + Vite site
(Tailwind, Framer Motion, GSAP, Three.js) deployed on Vercel. It has two
surfaces: the Guests/Venues showroom at `/` and the Products universe at
`/products`.

These rules implement Boris Cherny's Claude Code workflow (Dec 2026) for this
project. Read them before making changes.

## Read first

- `docs/PRODUCT.md` — what TapIn is, principles, non-goals
- `docs/DESIGN.md` — visual/motion system; the aesthetic bar is strict
- `docs/SECURITY.md` — threat model for a public marketing site
- `docs/products-universe-marketing-brief.md` — narrative brief for `/products`
- `CHATGPT_HANDOFF.md` — historical context (may be stale; code wins)

Check decisions against the principles docs. If a request conflicts with
them, flag the conflict instead of silently violating a principle.

## How work happens here

1. **Projects + cloud by default.** Work runs in Claude Projects / cloud
   sessions, not a pile of local checkouts. Local sessions are only for
   inherently local tasks. Keep the repo cloud-runnable: a fresh environment
   must be able to install, build, lint, and verify with no laptop-only files.
2. **Auto mode on.** Don't ask permission for routine tool calls. If auto mode
   blocks something wrongly, fix it via `/permissions`. Hard floor that always
   needs Eduardo's explicit approval: production deploys, deleting data,
   credentials/secrets, spending money, force-pushing, merging to `main`.
3. **Outcome-level prompts.** Eduardo briefs outcomes; Claude chooses method,
   decomposition, and subagent use. Escalate product/architecture decisions,
   not implementation details. Don't hard-code specialized cheap-agent
   pipelines — let Claude decide delegation.
4. **Defaults are tuned; trust them.** Medium effort for almost everything;
   raise effort deliberately for complex visual work (this site's 3D/motion
   work is exactly that case). Don't hand-tune compaction or similar
   settings. Re-check defaults when a new model lands.
5. **Ask for the bigger version.** A small task that is one instance of a
   class (one flaky check, one slow section, one visual bug) should be fixed
   as a class, plus the guard that keeps it fixed — unless Eduardo says
   otherwise. Log too-hard asks in `docs/RETRY-LATER.md` and retry after
   major model releases.
6. **Context-gap loop.** When a wrong call came from missing context, name
   the missing context in your report and propose the permanent fix (MCP,
   doc, or a note here). Connected context for this project should include
   GitHub and Vercel; add analytics/error tracking when they exist.

## Verification is not optional

No task is "done" until verified end-to-end with the `verify` skill
(`.claude/skills/verify/SKILL.md`): build, lint, run the site, click through
both `/` (Guests and Venues views, desktop and mobile) and `/products`, and
check visuals. Report what you actually exercised and observed — "build
passes" alone is not verified. This is a visual product; screenshot-level
checks matter as much as type checks.

Commands:

```bash
npm ci            # install (lockfile is the source of truth)
npm run dev       # Vite dev server (host: localhost)
npm run build     # tsc -b && vite build
npm run lint      # eslint .
npm run preview   # preview the production build
```

There is currently **no test suite**; verification is build + lint + manual
end-to-end exercise via the `verify` skill until tests exist.

## Code review, stewarding, approvals

- Every PR gets automated review (in CI or `/code-review <effort>` in
  session; medium for substantive changes, low for trivial ones).
- Review against `docs/PRODUCT.md`, `docs/DESIGN.md`, and `docs/SECURITY.md`,
  not generic style nitpicks.
- Claude-authored PRs are stewarded by Claude: fix failing checks, address
  review comments, push updates until landable. Escalate real disagreements.
- Eduardo approves merges to `main` until he sets a different policy in
  writing here. Routine maintenance PRs (see `docs/ROUTINES.md`) still need
  his merge approval for now.

## Optimization budgets

Measure before claiming improvement; report before/after with evidence from
the `verify` skill. Never trade correctness, security, or the design bar for
a metric without flagging the trade-off.

Targets to baseline on first measurement, then maintain via routines:

- CI duration (p90): baseline TBD — set target after first CI runs
- Production bundle: record total + largest chunk sizes on each routine run;
  flag growth, especially Three.js / GSAP weight on first load
- First-load experience: intro must not flash or block; `/products` must not
  regress the showroom route's load

Known reproducibility debt: several dependencies in `package.json` are
unpinned (`"latest"`). The lockfile currently pins reality; a routine should
pin the ranges to the locked versions so cloud installs are deterministic.

## Explanatory artifacts

For complex systems or changes (new scenes, routing changes, motion systems),
produce an interactive artifact or short video walkthrough alongside the PR:
what it does, key decisions, trade-offs. Attach it to the PR so review is a
whiteboard conversation, not a cold diff read.

## Routines

Weekly maintenance routines are defined in `docs/ROUTINES.md` (dead code,
crash/fuzz hunt, experiment cleanup, CI + bundle budgets, docs freshness).
Each run delivers a PR or a short report — never silent changes to `main`.
