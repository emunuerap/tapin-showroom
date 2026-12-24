# TapIn Showroom

The marketing showroom for **TapIn**, a connected hospitality protocol —
"invisible luxury": zero-friction recognition for guests, operational
intelligence for venues. Live at https://tapin-showroom.vercel.app

Two surfaces:

- **`/`** — the Guests/Venues showroom, with a perspective switch between
  the guest experience (Epicurean Genome, Gratitude Loop) and the venue
  command center (Sentient Floorplan, predictive yield).
- **`/products`** — the Products universe: one core intelligence and the
  surfaces orbiting it (Web SDK, Consumer App, Hospitality OS, Messaging,
  AI Core, Integrations & Payments).

## Stack

React + TypeScript + Vite · Tailwind CSS · Framer Motion · GSAP +
ScrollTrigger · Three.js (react-three-fiber) · Lenis · lucide-react.
Deployed on Vercel (`vercel.json`).

## Run it

```bash
npm ci            # install from the lockfile (Node 22, see .nvmrc)
npm run dev       # dev server on localhost
npm run build     # typecheck + production build
npm run lint      # eslint
npm run preview   # preview the production build
```

## Working in this repo

Start with `CLAUDE.md` — it defines how Claude (and humans) work here,
including the verification bar. Then:

- `docs/PRODUCT.md` — product principles and non-goals
- `docs/DESIGN.md` — the visual/motion system (obsidian, silver, yuzu)
- `docs/SECURITY.md` — threat model for this public static site
- `docs/ROUTINES.md` — weekly maintenance routines
- `docs/products-universe-marketing-brief.md` — narrative brief for `/products`
- `.claude/skills/verify/SKILL.md` — how to verify changes end-to-end

No change is done until it has been verified end-to-end in the browser,
desktop and mobile, on both routes.
