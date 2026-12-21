---
name: tdd
description: Bug-targeted tests. Write only the tests that catch a real bug, red for the right reason, smallest green. Use when writing or planning tests.
---

# TDD

A test exists because a specific bug could happen, or did. Make that bug executable before you change production code, then write the smallest code that passes. The approach is Lauren Tan's (poteto): pstack `tdd` and noodle `testing`, adapted here. Credit: [THIRD-PARTY-NOTICES](../../THIRD-PARTY-NOTICES.md).

## The loop

1. **Name the bug.** What is broken, or what could realistically break? One line: the behavior wanted, the behavior seen or feared, the smallest way to see it.
2. **Choose the narrowest check.** Prefer an existing test of that code path. Write a new one only when it would catch a bug no existing test catches. Never write a test just to have one.
3. **Red.** Write the smallest focused test. It encodes the intended behavior, not the current implementation. Run it and quote the failure's content, not the assertion line: an exception, an empty result and the predicted mismatch all print red, and only the last proves the test measures the bug. A failure on an import or compile error proves nothing. If it fails or passes for an unrelated reason, fix the test first.
4. **Green.** Smallest production change that passes and keeps nearby contracts. Run the affected tests.
5. **Refactor** on green only; rerun after each step.
6. Report the failing-before evidence and the passing-after run.

## Which tests are worth writing

There is no minimum and no maximum. Ask of each test: *what real bug would this catch that no other test catches?* No answer, no test. Every test names that bug.

- **A bug fix** (a finding, a failing CI check, a user report): one regression test that fails before the fix and passes after. This always has a test, unless the next section applies.
- **A rule** (`BR`, `BH`, `NF`): the realistic ways it could be broken, from the sweep below, each one a test only if it is cheap and no other test already catches it. A table-driven test covers several cases of one bug. A rule with no real bug risk can have no test; give it a `verify:` line instead.
- **Config, docs, styling, rename, type-only or generated-code change:** none. The existing suite is the check.
- **Internals of a slice:** only what the public behavior tests cannot reach.

Never test: getters and setters, constants, framework or library behavior, what the type checker already proves, private helpers by name, log lines, a pass-through wrapper, the same case with other literals, a mock, or the code's own shape. A bad test mostly tests mocks, mirrors the implementation, depends on timing or global state, or would be deleted right after proving the fix.

**When a test is impractical.** It would need broad harness setup, brittle mocks, slow end-to-end infrastructure, production-only state, a vague reproduction or large fixture churn. Do not skip silently: say why, then use the closest real check (a script, a repro command, a type check, a lint rule, a browser run, a snapshot, a focused integration check) and tag it `verify:`.

## Finding the bugs: the sweep

A fixed list for finding bug risks, not a quota. For each rule, find the rows that apply and keep only the risks that are likely and not already caught.

| Look at | Bugs to look for |
|---|---|
| Numbers and limits | off by one at a limit; 0, 1, max, max+1; negative; inclusive versus exclusive as the rule words it |
| Collections and text | empty, one, many; duplicates; order; whitespace, case, Unicode, very long |
| Missing and malformed | absent, null, wrong type or format, unknown fields |
| States | an allowed transition that fails; an unlisted transition that works; the same transition twice |
| Time | exactly at a deadline; one unit either side; the rule's time zone; DST; leap day; clock skew |
| Money | rounding at half a unit; currency mismatch; fee, tax, discount order; totals going negative |
| Permissions | a role that can do what it should not, especially "forbidden even for admin"; someone else's object |
| Repeats and races | a retried request; two actors at once; a request after the object changed |
| Failures | a dependency failing, timing out, slow; partial failure and what it leaves behind |
| Precedence | two rules that both apply: the wrong one wins |

A question the rules cannot answer ("what happens at exactly midnight?") is a **rule gap**, not a test to guess.

## Test design

- Name the behavior: `rejects_refund_above_captured_amount`.
- Arrange, Act, Assert; one Act. Deterministic (fake clock, seeded random, no network), fast, independent.
- Specific matchers over boolean asserts, so failures read.
- Doubles: a fake for your own boundary; a stub for slow or external answers; a mock only when the call *is* the behavior (an email sent). Never mock the unit under test.
- Legacy code: pin current behavior first. UI: accessible queries, not CSS classes. Parsers and math: add round-trip or invariant properties.
- A test that passes at once is suspect: break the code on purpose to see it bite. Flaky is never green. Hard to test means extract pure logic from I/O.

## In a Scico cycle

The scico-agent building a slice writes that slice's tests, as pstack does: red first when the path is cheap, a closest real check (`verify:`) when it is not. No one seals or owns the tests; the rule is the truth. Name the bug in the test's name or a one-line comment (`// BR-04: a refund above the captured amount is accepted`). A `verify:` line names the check and why no test. Rust: assert on the returned `Result` or value, never `#[should_panic]`, which a `todo!()` stub passes. A case that changes what a rule promises is never tested on the spot: report it as `EDGE:` (`scico-agent` skill).

**A bug found in review or CI.** The `review-fix` scico-agent writes the one failing regression test, shows its failure, makes the smallest fix, then reruns that test and its neighbors. A finding that is not a bug (style, naming) gets no test.

Never change a test to match a wrong implementation, and never weaken an assertion unless the expected behavior truly changed and the reason is written down.

Done when every test caught a named bug and was seen failing first (or says why not), every sweep row that applies was used or reported as a gap, and the affected tests pass.
