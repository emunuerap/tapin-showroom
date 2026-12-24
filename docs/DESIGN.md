# TapIn — Design Principles

> Drafted from `CHATGPT_HANDOFF.md` and
> `docs/products-universe-marketing-brief.md` during the Claude Code workflow
> rollout. Eduardo: correct anything that isn't true.

The bar is **Stripe / Apple / Awwwards tier** luxury. Every component should
feel like an expensive piece of physical hardware or a cutting-edge
luxury/military OS interface. Interactivity is mandatory: if a component
doesn't react physically to mouse or touch, it fails the standard.

## Palette

- **Obsidian** — core background and depth: `#050505`, `#0A0A0A`.
- **Silver / white** — text, structure, quiet UI. Muted text uses translucent
  white (`white/40`, `white/70`).
- **Yuzu** — neon lime `#CCFF00`, used sparingly and aggressively *only* for
  high-value actions, glowing success states, and live data nodes. Yuzu is
  signal, not decoration.
- **Never:** amber in Products, purple/blue gradients, generic neon
  cyberpunk, empty black cards, muddy holographic glows.

## Typography

- **Headings/elegance:** Instrument Serif, italicized heavily for the luxury
  feel.
- **Data/UI/micro-copy:** JetBrains Mono, uppercase, wide tracking
  (`tracking-widest` / `tracking-[0.2em]`).
- **Body:** clean sans-serif (Inter/system).

## Materials & layout

- Dark glassmorphism: `backdrop-blur-xl`, subtle inner shadows, ultra-thin
  borders (`border-white/10`), deep radial gradient glows.
- No dead black gaps between sections; an ambient layer sits behind
  everything.
- Floating dock navbar (fixed, top-center) with the Guests/Venues
  perspective switch.
- Generated assets are atmospheric layers, never the interface itself: real
  labels, buttons, and interactive states stay in React so the page remains
  sharp, accessible, and alive.

## Motion

- Framer Motion for interactive components, layout animation, and gestures;
  GSAP + ScrollTrigger for global scroll animation and pinning; Lenis for
  smooth scroll (exactly one instance, bridging all routes).
- Motion is physics-driven and tactile — press-and-hold, drag, charge-up,
  detonation — not generic sliders, dials, or abstract floating dots (all
  tried and thrown away).
- Scroll reveals connection, not just content. Text reveals feel editorial
  and intentional. Product mechanics animate as cause and effect.
- Respect touch and reduced-motion: custom cursor auto-disables on touch /
  reduced-motion; keep that behavior.

## Never do this

- Generic SaaS dashboards or flat feature cards.
- Decorative abstract effects that don't explain product value.
- Repeating the Guests/Venues chapter structure inside Products.
- Making each product feel like a separate mini-startup.
- Shipping a section that doesn't react to the visitor.
