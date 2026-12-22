---
name: scico-review
description: Review the current diff for bugs, security holes and broken project rules. Also the scico-reviewer rubric.
---

# Scico review

A finding without a failure scenario is an opinion. Ship only findings you can make fail: an input or state that leads to a wrong output, crash or exposure.

## Run directly

A person asked for this review (you are not the `scico-reviewer` agent):

1. Base: the one they name, else the default branch. Write `git diff <merge-base>` to `docs/session/review.diff` (untracked files too). Empty diff: say so and stop.
2. Spawn `scico:scico-reviewer` on it and relay its summary and report path. No agent tool: review it yourself with the rubric below and answer in chat.
3. Do not fix anything unless they ask.

## Gather

1. The diff your agent file names.
2. Each changed file in full, and the callers of every changed signature. Bugs live where the change meets unchanged code.
3. The rules: `CLAUDE.md` or `AGENTS.md` and the `.claude/rules/` or `.agent/rules/` files that apply (`security`, `errors-and-logging`, `ci-checks`), lint config, `rules/`, and active rows of `docs/ledger.md`.

## What to look for

| Area | Look for |
|---|---|
| Logic | off-by-one, inclusive versus exclusive, empty, null, zero, negative, overflow, float money, inverted conditions, early returns that skip cleanup, wrong default, time zones and DST |
| Async | missing `await`, races, check-then-act, a lock held across `.await`, unbounded parallelism, retries without backoff or idempotency |
| Contracts | changed signatures with stale callers, changed return shapes, removed exports, renamed JSON fields or enum values, changed error types |
| Injection | string-built SQL, shell with interpolation, `innerHTML` and `dangerouslySetInnerHTML`, path traversal |
| Access | a new route without an auth check, an ID from the request not scoped to the user, checks on the client only |
| Exposure | secrets in code, logs or URLs, SSRF, open redirects, unsafe deserialization, regex DoS, no rate limit on auth, CSRF on cookie routes |
| Rust | `unsafe` without a true `SAFETY` claim, `transmute`, unchecked FFI ownership |
| Data | one-step drop or rename, table locks, non-idempotent backfills, multi-write without a transaction, cascades that delete too much |
| Rules | each broken project or business rule, quoted with its location |
| Docs | a doc under `docs/` that cites a rule that does not exist or was retired; a business rule that cites architecture; a `docs/decisions/` folder or `D-<n>` file (decisions go into the architecture files) |
| Tests | changed behavior with no test, tests that cannot fail (asserting on mocks), snapshots accepted blindly |
| **Test gaming** (always `critical` in Scico) | code that branches on the test environment (`NODE_ENV === 'test'`, `cfg!(test)` outside tests), special cases matching fixture values, edits to runner config, ignore patterns, CI filters, `--passWithNoTests` or coverage thresholds by anyone, tests deleted or renamed in the diff |

## Severity and output

| Level | Means |
|---|---|
| `critical` | security exposure, data loss, wrong money |
| `bug` | wrong behavior a user will hit |
| `risk` | likely to break under load, concurrency or change |
| `pre-existing` | real, but not introduced here |
| `nit` | correct but worse; at most 3 |

```
[critical] src/pay/refund.ts:88 — refund not capped at the captured amount
  scenario: capture 50.00, refund 80.00 → provider call succeeds, ledger negative
  fix: reject when amount > captured - refunded (refund rule)
```

Most severe first, then **Questions** (anything you could not build a scenario for), then **Not checked**. Same bug in many places is one finding listing all locations. A diff over 1,500 lines: review by risk (auth, money, data, concurrency) and say what you skimmed. Skip generated code but review its generator input. Lockfile-only: check major bumps, new packages and install scripts. Unknown intent: state both readings. Never edit. Where the report goes is in your agent file.

## Vote

Only when the brief says `Vote: yes` (consensus mode: three independent voters). Judge the whole result against the rules, the ledger and the last full-suite report: does it do what the user asked, safely, without a `critical` or `bug` left? Write `VOTE: APPROVE` or `VOTE: REJECT` as the first line of your report, then one line of why, then the blockers. A blocker is a finding with a failure scenario, never a taste. Approve only when you would put your name on shipping it as it stands; list non-blocking `risk` and `nit` items below the vote. Never read another voter's file.
