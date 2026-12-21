---
name: scico-do-it-works
description: Prove it works before saying done. Check the real artifact on the surface a user touches, not a proxy, a self-report or "it compiles". Use before any report of success.
---

# Do it, then prove it works

"Done" is a claim. Back it with the real thing: run the feature, read the actual value, inspect the diff. A scico-agent's word about its own work does not count; an independent `run-checks` run does.

## What does not count

| Proxy | Why it proves nothing |
|---|---|
| "It compiles" or "the linter is quiet" | the code can be wrong and still build |
| A unit test that passes | shows a branch behaves, not that the bug is gone or the feature works |
| Your own `echo`, a truncated `| tail -1`, cached output | not the real state or exit code |
| A file's mtime, a log line you wrote | says something ran, not what it did |
| A check on the wrong surface | a unit test for a UI bug, the dev server for a production-only bug |

"Inconclusive" or wrong-surface is **not a pass**. Flag it in the report.

## The check

1. **Pick the surface a user touches.** An API: call it. A CLI: run it. A page: drive it. A migration: read the rows. A refactor: the same inputs give the same outputs.
2. **Read the real state and the exit code** before you report success (merged, pushed, started, fixed). Do not read them through a command that hides them.
3. **Predict, then observe.** Red is a colour, not a measurement: a failing check proves the instrument only when the failure is the disagreement you predicted. Quote the diff (`expected 40, got 0`), never the assertion line (`assert x == y`).
4. **When a check fails, suspect the observation first**: wrong file, stale cache, wrong environment. Then the system.
5. **Script it when you can.** A deterministic script that reruns the comparison beats a one-time look. Keep its output in the report; commit it only when the trail must be auditable.
6. **Prove the process too.** A correct result can rest on a broken process: a fact taken from a paste instead of the record, a constraint honored by chance. For each fact you relied on, name the record it came from.

## Per task

| Task | The proof |
|---|---|
| Bug fix | the original repro now passes, and fails again with the fix reverted (`tdd`). Same surface as the report |
| Feature or slice | the rule's behavior observed through its public interface, then its affected tests |
| Refactor | a characterization test or equivalence check written **before** the first move, green before and after |
| Migration | row counts and sample reads before and after |
| UI | the screen driven, not the component's tests |
| CI or deploy fix | the real pipeline run, not a local imitation |
| A chosen or synthesized design (`arena-of-legends`) | treat it like any other output: verify the winner on the surface a user touches. This checks that it works; it does not rank it |

## When the check finds a problem the earlier stages missed

Name the cause; do not paper over it. Either the framing was wrong (the prompt, the yardstick or the rules): fix it and re-run from the start. Or an earlier stage caught it and you missed it (a reviewer's finding, a contestant's fix): go back to that stage. Never patch the result quietly to make the check pass.

## Report

`Verified: <command or action> → <real output, trimmed>`. Name what you did not verify and why. No output, no "verified".

Done when the proof comes from the real artifact and each claim in the report points at output you can show.
