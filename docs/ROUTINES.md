# Routines — Weekly Maintenance

Scheduled Claude routines for this repo, per the Boris Cherny workflow:
maintenance happens without Eduardo remembering to ask. Each routine is an
outcome-level prompt; Claude chooses the method, verifies with the `verify`
skill, and delivers a PR or a short report — never silent changes to `main`.

Eduardo creates/approves these via Claude Projects or Tag in Slack. Suggested
cadence: weekly, staggered so PRs don't land all at once.

## 1. Dead-code sweep

```text
Weekly: delete dead code in tapin-showroom — unused files, components,
exports, and dependencies. Prove nothing references what you remove, verify
end-to-end with the verify skill, and open one PR with the removals and the
evidence. Be exhaustive.
```

## 2. Crash / fuzz hunt

```text
Weekly: try to break the showroom. Exercise every interactive component,
route, and viewport; fuzz inputs and rapid interactions (perspective
switching, press-and-hold, scroll extremes, resize mid-animation).
Reproduce anything you find, fix root causes, verify, open PRs. Report what
you covered.
```

## 3. Experiment / flag cleanup

```text
Weekly: find shipped experiments, feature flags, and abandoned variants in
the codebase. Inline the winners, delete the losers, verify behavior is
unchanged end-to-end, and open a PR.
```

## 4. CI + bundle budgets

```text
Weekly: profile CI duration and the production bundle. Keep p90 CI time and
bundle size within the budgets in CLAUDE.md (baseline them if not yet set).
Make the highest-impact fix, verify, and report before/after numbers.
Pin any "latest" dependency ranges to their locked versions.
```

## 5. Docs freshness

```text
Weekly: bring README, CLAUDE.md, and docs/ back in sync with the code.
Flag any principle in docs/PRODUCT.md, docs/DESIGN.md, or docs/SECURITY.md
that the code now contradicts instead of silently rewriting the principle.
Open a PR with the doc updates.
```

## 6. Dependency & security audit

```text
Weekly: audit dependencies for known vulnerabilities and stale majors.
Update what's safe, verify end-to-end, open a PR summarizing risk and
changes. Never add new third-party scripts without flagging them.
```
