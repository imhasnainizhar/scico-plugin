---
description: What happens in a Scico session, from /scico-mode to the final result.
---

# Scico mode

Type `/scico-mode`. Captain replies "Scico is on. I'm Captain." and starts the talk. Say "stop scico" to end it; your files stay.

## Captain's rules

- Captain leads and writes no code. Any batch (scripts, test runs, builds, git, web) goes whole to one scico-agent or one `explorer` question, and Captain reads a short report.
- Every agent is spawned fresh for one job and ends with it. Memory is in files, so compaction cannot lose it.
- Independent agents are spawned in one turn, and slices are small (about 10 turns each).

## Tests

- The scico-agent that builds a slice writes its tests. A test exists for a named bug, red first when cheap, and checks behavior, not implementation.
- An agent never edits a test file that existed before its task. It reports every change it needs and Captain decides them together.
- A bug found in review gets one regression test, red before the fix.
- "Done" means an independent `run-checks` agent saw it pass on the surface a user touches.

## Your words are kept

Every rule, preference or correction you state goes, verbatim, into the **ledger** (`docs/ledger.md`) before Captain replies. Changes are new rows; the old row is marked superseded. After compaction a hook restores the mode, the ledger and `docs/index.md`.

## Review

`scico-reviewer`, `gray-hunter` and (unless you skip it) `scico-quality-reviewer` read one diff in the same turn. A `triage` agent merges their reports into `docs/session/findings.md`. Captain accepts or rejects each finding, and fix agents apply the accepted ones in one shot.

## Consensus mode

Say `/scico-mode consensus` (or accept it in the talk). After review is clean, three fresh `scico-reviewer` agents vote on the whole result, each alone and without seeing the others. Two approvals ship it. Any `critical` one voter raises is reproduced before Captain decides it. A reject sends the blockers through triage and fixes, then three new voters vote once more; a second reject parks the work and the result says why.

## After the go

Captain pushes a notification starting `EMERGENCY:` only for a leaked secret, spending or data loss beyond the go, leaving scope, or every slice parked. Anything else is decided, logged with a flag in the run log, and listed in the result. An unclear rule becomes `ASSUMED`.
