---
name: artifact
description: Pre-build only. Before committing to code, build a page the user can see and try in Chrome or any browser: an options panel, prototype, design canvas or data preview. A scico-agent builds it. Use when the ask is visual or ambiguous and one decision is open.
---

# Artifact

Show, then build. A two-minute prototype saves a two-day misunderstanding.

## Pre-build only

An artifact settles one open decision **before** the real code. It is never the deliverable, a status page or a demo of finished work. Use it when the open question is visual or about feel, the user has not decided it, and the answer changes what gets built. Skip it, in one line, when the ask is clear, the decision is already in `docs/architecture/` or the ledger, there is no visual or tunable side, or the build is underway. Once the values are recorded the artifact is done: do not update or ship it.

## A scico-agent builds it, always

Never build it in the main chat. Spawn a fresh `scico-agent` (`claude-sonnet-5-5`, high) with a brief: the decision, the kind, the values to expose, the content, where to publish, and what to return (link plus copied-values format). In a Scico session Captain sends it on the user's yes with the `prototype` scicobook task. Throwaway; the agent never ships or pushes.

## Pick the kind

| Question | Artifact |
|---|---|
| Which look or direction? | **Claude Design** canvas: claude-artifacts `guide`, intent `design` |
| Which value feels right? | **Options panel**: live preview plus sliders, toggles, swatches |
| Which of 2–4 layouts? | **Side-by-side variants** A/B/C |
| How should the flow feel? | **Clickable prototype**, fake data |
| Is the data shape right? | **Data preview**: table or chart |
| Does the animation feel right? | **Motion lab**: duration, easing, distance, stagger controls |
| Overall product feel? | **Dials panel** (below) |
| Whole design, several rounds? | **Design studio**: `scico-design` studio mode |

One decision per artifact; tryable beats pretty; the artifact prints the chosen values so the build uses exactly them.

## Build rules

- **One self-contained HTML file:** inline CSS and JS, no build, no network (no CDN, remote fonts or images). Works from `file://` and a published link; check 375px and 1280px.
- **Readable alone:** title, the question it answers, a "how to use" line; contrast and sizes per `scico-design`; keyboard-operable; honors reduced motion.
- Keep chosen values in `localStorage`, guarded for blocked storage.
- Real content lengths. Each control shows its value; a "copy values" button outputs CSS variables or JSON.
- At most 4 variants. Mobile and desktop previews when layout is the question. Use `scico-design` primitives.

## Dials panel

For the overall direction (inside a `scico-design` studio the inspector already has these): one live preview of a representative screen; **variance** 1–10, **motion** 1–10, **density** 1–10 and **motion personality** (Playful, Premium, Corporate, Energetic) moving spacing, type, radius, accent and motion live, plus a "replay motion" button. "Copy values" prints:

```
Dials: variance 4, motion 3, density 6
Motion personality: Corporate
```

## Publish

1. Publish with the session's artifact tools (private to the user). Without them, save the HTML and open it: `claude-in-chrome` when connected, else `xdg-open`/`open`/`start`, else give the absolute path.
2. Open it yourself first: renders at both widths, controls move the preview, "copy values" works, console clean. Report what you saw.
3. Give the link and one line on what to decide. If the user stepped away, PushNotification `Artifact ready: <title>. Pick a direction`.
4. Collect the choice (ask for pasted values if tweaked), build with exactly those, link the artifact in `recipe-pls`.

| Situation | Do |
|---|---|
| Options depend on each other | two controls on one preview, not a grid |
| User cannot decide | recommend one with a reason |
| Private data needed | realistic synthetic data only |
| No browser (headless) | absolute path plus screenshot; never claim it was seen |
| Asked to keep updating it | no; point to the recorded values |

Done when the user has made the decision, the values are recorded, and the artifact is not touched again.
