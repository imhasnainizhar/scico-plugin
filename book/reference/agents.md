---
description: The six agents in Scico, Captain included.
---

# Agents

| Agent | Job | Writes files |
|---|---|---|
| **Captain** | your main chat in Scico mode: talks, plans, writes `docs/`, keeps the ledger, delegates everything else | notes only |
| `scico-agent` | runs one task from [ScicoBook](scicobook.md): code and tests, test runs, fixes, git, CI, artifacts, PRs. Never asks you; never merges | yes |
| `scico-reviewer` | bugs, security problems and broken rules in the diff | its report only |
| `scico-quality-reviewer` | structure, size, naming and AI slop; optional | its report only |
| `gray-hunter` | a verdict for every code comment: `KILL`, `ENCODE`, `RESHAPE`, `HOLD` or `SPARE` | its report only |
| `explorer` | every code search, read and web question; returns a short answer | no |

Agents start on sonnet 5.5 at high effort; `explorer` on haiku 5.5. Captain may use opus 5.5 at medium for really complex work, and haiku 5.5 for mechanical jobs (`run-checks`, `triage`, `report`, `stub-contract`, a conflict-free `merge-sync`). The three reviewers read one shared diff, have no shell and return at most 10 lines.
