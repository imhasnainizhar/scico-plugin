---
name: scico-motion
description: Motion for UI: the product's motion personality, then each animation (easing, duration, springs, stagger, diagnosis of janky or floaty motion). Use whenever an animation or transition is added, tuned or fixed.
---

# Motion

Motion explains change. Every animation does a job, and the user decides how much motion the product wants.

## Principles

1. **Ask before animating.** Goal and appetite first. If `docs/design-system/MASTER.md` has a motion section, it is the brief.
2. **Intent, narrative, craft, in that order:** what should the user feel, what changes from where to where, then curves and timing.
3. **Purpose or nothing:** cause and effect, orientation, feedback, or attention.
4. **Rank layers:** primary (the one change to follow), secondary (related reactions), ambient (background life). Ambient never competes with primary.
5. **Propose 2–4 ideas**, each tied to a moment in the UI, never the catalog.
6. **Animate transform and opacity.** Anything else needs a reason and a profile.
7. **Honor `prefers-reduced-motion`:** every effect has a fallback.

## Part 1: direction (once per product)

One motion language: personality, easing family, base timing, stagger rhythm, ranked key moments. If `MASTER.md` has a Motion section, use it and skip to the interview. Otherwise, or when screens feel inconsistent, run `references/direction.md` and save the result through `scico-design`. Default without an opinion: Corporate for product UI, Playful for illustration-led products (say so).

## Part 2: each animation

Ask only what is unknown:

| Round | Ask |
|---|---|
| Goal | feedback, delight, storytelling, focus, premium feel; app UI or marketing site |
| Appetite | **Subtle** (fades, small slides), **Expressive** (springs, stagger, shared elements) or **Cinematic** (parallax, scroll stories, 3D). Dial 1–3, 4–7, 8–10. Default: Subtle for apps, Cinematic for launches |
| Specifics | only what the level makes relevant: scroll stories, 3D, drag, feel, low-end phones |
| Proposal | 2–4 picks from `references/catalog.md`: where, layer, why, duration and curve by token, tech, reduced-motion fallback. Prototype the riskiest first |

Prototype in Claude Design (claude-artifacts `guide`, intent `design`) or a tryable `artifact` with sliders.

## Tokens (source of truth; change values only here)

| Token | Value | Use |
|---|---|---|
| `duration-micro` | 100–150ms | press, toggle, hover |
| `duration-base` | 200–300ms | menus, tooltips, cards |
| `duration-emphasis` | 400–500ms | page transitions, modals |
| `duration-cinematic` | 600–1000ms | hero moments, launches (never in app flows) |
| `ease-enter` | `cubic-bezier(0.16, 1, 0.3, 1)` | arriving |
| `ease-exit` | `cubic-bezier(0.7, 0, 0.84, 0)` | leaving |
| `ease-move` | `cubic-bezier(0.65, 0, 0.35, 1)` | A to B on screen |
| `ease-pop` | `cubic-bezier(0.34, 1.56, 0.64, 1)` | playful overshoot |
| `spring-snappy` / `-smooth` / `-bouncy` | stiffness 400 / 200 / 300, damping 30 / 26 / 15 | gestures, interruptible motion |

Curve shapes and library equivalents: `references/easing-curves.md`. Twelve principles: `references/twelve-principles.md`.

## Timing

- Scale with distance: small moves take the low end of a band, full-screen moves the high end. Tablets ~30% longer, watches ~30% shorter.
- Exits are 20–30% faster than entrances.
- Stagger: lists 40–80ms per item, grids 20–40ms, the group done within 600–800ms.
- 1/3 rule: nothing travels more than a third of the screen, and no more than a third of elements move at once.
- Anticipation only for playful personalities; let secondary parts settle 50–100ms after the primary.
- Springs for anything a finger drives or that can be interrupted; durations for scripted transitions. Never both on one element.
- After an emphasis move, hold still at least as long as the move took.

## Diagnosis

| Feels | Because | Fix |
|---|---|---|
| Stiff | linear curve; all at once | `ease-enter`/`ease-exit`; stagger; follow-through |
| Floaty | too long for the distance | drop one band; snappier curve |
| Cheap | overshoot everywhere | `ease-pop` for playful moments only; one wow per view |
| Mechanical | same timing everywhere | rank layers; vary by distance |
| Janky | animating layout; heavy blur | transform and opacity; profile |
| Disorienting | travels too far, from nowhere | 1/3 rule; enter from the trigger |
| Nauseating | large parallax or zoom | smaller range; reduced-motion path |

## Build rules

- Interruptible: a new input retargets, never queues. Gesture motion uses springs.
- One focal motion at a time. `will-change` only during the animation. Profile on a throttled CPU; target 60fps.
- Scroll effects use scroll timelines or IntersectionObserver, never layout in scroll handlers.
- Reduced motion: replace movement with opacity or instant changes; disable parallax, autoplay, 3D. Never flash more than 3 times per second.
- Reorders: FLIP with keys. SPA routes: View Transitions API, crossfade fallback. Heavy 3D on mobile: static or 2D fallback. Motion that hides latency pairs with real progress.

Done when each animation has a purpose and layer, uses the tokens, is interruptible, has a reduced-motion fallback and runs smoothly on the slowest target device.
