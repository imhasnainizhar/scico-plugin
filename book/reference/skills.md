---
description: Every Scico skill in one line. Internal skills are loaded by agents and never called.
---

# Skills

| Group | Skills |
|---|---|
| Workflow | `scico-mode`, `scico-swarm`, `arena-of-legends` |
| Rules and structure | `rules-of-the-game`, `data-of-the-game`, `architect` |
| Tests and proof | `tdd`, `scico-no-peeking-under-the-hood`, `scico-do-it-works` |
| Thinking | `sharpen`, `reframe`, `first-principal`, `figure-it-out`, `interrogate`, `recall`, `reflect` |
| Review | `scico-review`, `scico-quality-review` |
| Guards and merges | `make-it-impossible`, `fix-merge-conflicts`, `scico-fix-devops-in-midnight` |
| Design | `scico-design`, `scico-motion`, `design-to-code`, `artifact` |
| Writing and diffs | `technical-writing`, `say-it-plain`, `scrub-the-diff`, `make-pr-baby-like`, `recipe-pls`, `what-did-we-done` |
| Verification | `create-verification-skill`, `maintain-verification-skill` |
| Language | `typescript-bestie` (`.ts`, `.tsx`), `rust-bestie` (`.rs`) |
| Internal | `scicobook`, `scico-agent`, `scico-secure-context-from-monster`, `gray-hunter` |

Each skill is one folder in `skills/` with a `SKILL.md`; the body loads only when the skill is used.
