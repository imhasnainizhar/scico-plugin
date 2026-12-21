# bug-fix

**Reproduce before you touch code, on the surface the bug was reported on.**

1. Write down the symptom, expected result, and the smallest reproduction (command, input, test). Cannot reproduce in two tries → `SKIPPED: not reproducible`, with the evidence you gathered.
2. Is there a test for it already? Run it: it must fail. If none exists and the bug exposes an uncovered case of a rule, report `EDGE:` and stop; Captain routes it through the rules.
3. Write **one** regression test (`tdd`) that fails for the reported reason. If a test would need heavy harness or mocks, use a repro script instead.
4. Find the cause (`interrogate` if it is not obvious after one read). Fix the cause, not the symptom.
5. Rerun the repro on that same surface: now passes (`scico-do-it-works`: a unit test shows branch behavior, not that the bug is gone; "inconclusive" is not a pass). Revert the fix mentally or actually: it fails again.
6. Run the affected tests. Report: repro command, the failure it printed (the content, not the assertion line), after output, root cause in one sentence.

Never widen the fix beyond the cause. Never delete the repro.
