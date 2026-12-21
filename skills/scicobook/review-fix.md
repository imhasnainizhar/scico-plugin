# review-fix

Apply the accepted findings from the brief, as one batch.

| Finding | Location | Fix | Verified by |
|---|---|---|---|
| F-n | file:line | one-line change | command |

Rules for the table:
1. Only findings the brief marks `accepted`. A rejected or undecided one is not yours.
2. A `critical`/`bug` fix needs a failing repro first (`bug-fix` steps 1–5).
3. A `critical` or `bug` finding: write one failing regression test first (`tdd`), then fix. A finding that says an existing test is wrong: `TEST-CHANGE` in your report, do not edit it.
4. A finding that exposes an uncovered case → `EDGE:`, no fix.
5. Do all fixes, then run the affected tests once.
6. In `docs/session/findings.md`, set each finding you fixed to `fixed` and put the verifying command in its `decided` cell. Change no other row.

Report the table with the Verified column filled in.
