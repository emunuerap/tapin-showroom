---
name: verify
description: Build, run, and end-to-end verify the TapIn showroom like a visitor would — both routes, both perspectives, desktop and mobile, with visual checks.
---

# Verify — TapIn Showroom

Use this skill before reporting any change as done. This is a visual,
motion-heavy marketing site: a passing build with a broken animation or a
flashed intro is a failed verification.

## Start

```bash
npm ci            # clean install from the lockfile
npm run build     # tsc -b && vite build — must pass with no errors
npm run lint      # eslint . — must pass (or report pre-existing failures)
npm run dev       # dev server; Vite is pinned to host "localhost"
```

Note the dev URL Vite prints (default http://localhost:5173). For
production-build checks use `npm run preview` instead. No env vars or seed
data are required; the site is static with no backend.

## Exercise — all of these, every time

Desktop viewport (≥1280px wide):

1. `/` — intro sequence plays once, completes without a flash of unstyled or
   half-loaded content, and lands on the Guests view.
2. Guests view — scroll the full page: hero/manifesto, orbital constellation,
   kinetic resonance (press-and-hold charges to 100% and flips to the VIP
   state), every section animates in cleanly, no dead black gaps, no
   overlapping text.
3. Perspective switch — toggle Guests ↔ Venues in the floating navbar;
   Venues view renders the command center / floorplan / prediction sections;
   hover states on floorplan tables show their tooltips.
4. `/products` — loads directly (deep link, not only via in-app navigation),
   skips the intro, scroll reveals each product chapter, navigation back to
   `/` works, browser back/forward behaves.
5. Console — no errors, no duplicate-React warnings, no failed asset loads
   (GLB/GLTF/HDR included).

Mobile viewport (~390px wide):

6. `/` renders the mobile showroom (not a squeezed desktop layout), intro
   behaves, perspective switch is reachable and usable by touch.
7. `/products` scrolls smoothly; no horizontal overflow; tap targets work.
8. Custom cursor is disabled on touch; reduced-motion preferences are
   respected where the code supports them.

Edge cases that have bitten this project before:

- Intro loader flash on first paint (fixed May 2026 — keep it fixed).
- Duplicate React copies causing invalid-hook-call errors (vite.config.ts
  aliases React to a single copy — don't undo this without verifying).
- iCloud " 2.tsx" duplicate files breaking imports (boot-time fix in
  vite.config.ts — verify a clean `npm run dev` still starts).
- Nested smooth-scroll (Lenis) instances on `/products` — there must be
  exactly one.

## Visual check

Screenshot or eyeball, at minimum: hero (Guests), one Venues dashboard
section, Products opening, Products AI Core chapter — desktop and mobile.
Check against `docs/DESIGN.md`: obsidian background, silver text, yuzu
(`#CCFF00`) only for high-value actions/live signal, Instrument Serif italic
headings, JetBrains Mono micro-copy, thin `white/10` borders, glass panels.
Flag any amber in Products, purple/blue gradients, or generic SaaS-card look.

## Report

State what you actually ran and observed: commands and results, routes and
viewports exercised, interactions tested, screenshots taken, console state.
"Build passes" alone is not verified. List anything you could not check and
why.
