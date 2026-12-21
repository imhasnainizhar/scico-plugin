---
name: maintain-verification-skill
description: Periodic pass that keeps the project's verify skill honest: parallel source readers per journey, one live run of every journey, at most one PR of corrections that were run. Fixes drift without hiding real app bugs.
---

# Maintain a verification skill

A verify skill that lies is worse than none. The unit of rigor is the journey: cover each one from source and run each one live, without ruling on every line. Never bend the skill to hide a broken app.

## Outcomes

Pick one and say which:

- **clean:** every journey got source and live coverage; nothing worth shipping. No branch, no PR.
- **changed:** one PR ships corrections that were run, plus up to two new journeys.
- **blocked:** coverage could not finish, or a correction could not ship safely. Say exactly what blocked it.

## Edit scope

Edit only the verify skill's own folder (its `SKILL.md`, journey files and scripts it owns). Never edit product code in this pass. A behavior the skill describes that the app no longer has is either drift (fix the skill) or an app bug (report it).

## Pass

1. **Find the target.** The `verify-*` skill in the project. Several: ask which. None: stop and point at `create-verification-skill`.
2. **Source wave.** One read-only agent per journey, in parallel. Each explains from source how that flow works, flags likely drift with file citations, and returns one short recipe to run it live. They never drive the app and never edit files.
3. **Reconcile.** Merge overlapping recipes. Spot-check the cited drift. Look at recent changes for user-facing flows the skill is missing, and name a source path before calling one missing.
4. **Live run.** Required even when the source looks clean. Run top to bottom in a fresh shell, PASS or FAIL per step, every journey at least once. Keep three rules the whole pass: check the app is healthy before the first drive and after any failed drive, evidence captured so far survives every cleanup, and nothing a drive started outlives it. A journey that cannot be reached is `unreachable` only with the concrete prerequisite and the route you tried.
5. **Triage every FAIL** (table below). Re-run every fix before it ships.
6. **Ship or stop.** Changed: one PR; re-read every changed file first. Clean or blocked: no PR; report the outcome and the coverage honestly.

## Triage every FAIL

| Symptom | It is | Do |
|---|---|---|
| command not found, script renamed, port or URL moved, label changed with the same behavior, flow redesigned | **drift** | take the correct step from current code, run it, confirm it passes |
| a flow the harness cannot drive | **gap in the skill** | fix the skill and run it |
| 500, crash, wrong data, behavior against a business rule | **app bug** | report with a repro and the rule it breaks; leave the skill alone, keep it out of the PR |
| passes sometimes | flaky | run 3×, then document it or fix the wait; never retry silently |
| DB down, no Docker | environment | report the prerequisite |

Cannot tell drift from bug: treat it as a bug and ask. A false bug report is cheaper than a hidden one. Drift and a bug in one journey: fix the drift, report the bug, and the journey stays red until the app is fixed. A removed flow removes its journey, naming the change that removed it. Keep short run notes (journeys covered, unreachable prerequisites, drift found, outcome) in a scratch place; do not commit them.

## PR body

```
Why: verify-<app> drifted: N steps failing from skill drift.
Changes: journey "checkout": "Pay" → "Place order" (UI copy change)
App bugs found, not fixed here: POST /refunds 500 on amount=0 (refund rule), repro: …
Verified: full run PASS, every journey covered
```

Done when every journey was read from source and run live, every FAIL is classified, corrections were run, bugs are reported and not masked, and the outcome is stated.
