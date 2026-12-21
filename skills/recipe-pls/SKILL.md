---
name: recipe-pls
description: Keep an append-only run log of decisions (what, why, evidence, result) on long or unattended runs.
---

# Recipe, please

The log lets a human replay your reasoning and the next session skip re-deciding. Write each row **when you decide**; memory rewrites history. Only Captain writes the log; delegates report decisions in their reports.

**Where:** the run log is `docs/session/recipe.md`. A decision that shapes the design (a boundary, a dependency, a technology, a rule's mechanism) is also written into the architecture file it belongs to (`docs/architecture/`), with the alternatives rejected. There is no separate decisions file. **Run log format:**

```
| # | when (UTC) | decision | why | evidence | result | review |
|---|---|---|---|---|---|---|
| 12 | 2026-12-13 14:02 | Money as integer cents | the money rule needs exact sums | float test lost 0.01 (test/money.test.ts:14) | GREEN | — |
| 13 | 2026-12-13 14:30 | ASSUMED refund window is store-local | user away; safer default | the refund rule is silent on time zone | pending | ⚑ confirm |
| 14 | 2026-12-13 15:10 | Supersedes #9: drop Redis cache | p95 fine without it | bench/out.txt (41 ms) | GREEN | — |
```

`result`: `GREEN`, `RED`, `REVERTED`, `pending`. `review`: `⚑` plus what the human must check, or `—`.

## Log it if a reviewer could ask "why did you do that?"

| Always, with ⚑ | Also |
|---|---|
| an assumption made because nobody could be asked | a design shape, module boundary, added dependency |
| a skipped step and the reason | a deviation from the brief, plan or a rule |
| a destructive or hard-to-reverse action | a rule added, changed or deferred |
| | a failed attempt (`REVERTED`, with what it taught) |

Not routine edits, formatting, or choices dictated by an existing convention.

## Rules

- **Append-only.** Supersede with a new row (`Supersedes #n`); never edit an old one. One decision per row.
- Evidence is a command and its output, a `path:line`, a link or a quoted rule. "Seemed better" is not evidence. Long output goes to a file the row links to.
- Absolute UTC times. Never "earlier". No secrets: refer to them by name.
- Interrupted mid-decision: write it as `pending` now.
- A user reversal is a new row quoting the user. Past ~200 rows start a new file and link the old one.

**Top of the file, kept current:** `Summary (as of <UTC>): decisions N (GREEN a, REVERTED b, pending c) · needs review (⚑): #13, #19 · open: coupon stacking DEFERRED`. Done when every non-obvious choice has a row and a stranger could explain the run from the log.
