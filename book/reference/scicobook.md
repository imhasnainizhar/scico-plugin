---
description: The 23 fixed jobs Captain hands to scico-agents.
---

# ScicoBook

Fixed, written-down jobs. Captain names one in the brief (`Scicobook: bug-fix`); a scico-agent follows its steps in order. You never call them. A step that needs a human ends the job with `SKIPPED: <reason> | <done> | <decision needed>`, never a guess.

| Job | Use for |
|---|---|
| `feature-slice` | one slice and its tests |
| `feature` | a small feature with no new business rule |
| `bug-fix` | a defect with a known symptom, reproduction first |
| `hit-the-target` | reach a number: speed, size, score, coverage |
| `refactor` | change structure, keep behavior |
| `review-fix` | apply accepted review findings |
| `guard` | make a mistake class fail in CI or another check |
| `stub-contract` | `NotImplemented` stubs from the contract |
| `merge-sync` | sync with upstream, resolve conflicts |
| `migration` | schema or data migration |
| `ci-cd` | write or repair pipelines |
| `build-artifact` | build, package, release |
| `incident` | red CI, failed deploy, broken production |
| `forensics` | what happened and who or what caused it |
| `prototype` | answer one question with a throwaway spike |
| `planning` | turn an approved goal into slices, order, risks |
| `evaluation` | score candidates against fixed criteria |
| `triage` | merge reviewer reports into `docs/session/findings.md` |
| `report` | draft the final result |
| `design-review` | check built UI against the chosen design |
| `run-checks` | run tests, the suite or coverage; write the review diff |
| `open-pr` | commits and a pull request for one feature |
| `pamper-pr` | stay on a PR until CI, reviews and conflicts are clean |

Jobs that write notes put them in `docs/session/`, never in your code. Each job is one short file in `skills/scicobook/`.
