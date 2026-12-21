---
description: Where Scico keeps rules, decisions and session notes in your project.
---

# Project files

| Where | Holds | Written by |
|---|---|---|
| your own tool, else `rules/` | business rules: what must be true for your users, in domain words | Captain, with `rules-of-the-game` |
| `docs/ledger.md` | everything you said, verbatim; append-only | Captain |
| `docs/architecture/` | how the system makes the rules true, and why this way (`data-of-the-game`, `architect`) | Captain |
| `docs/design-system/` | how it looks and moves (`scico-design`, `scico-motion`) | an agent, after your yes |
| `docs/index.md` | map of the above; restored after compaction | Captain |
| `docs/session/` | scratch for this run: state, run log, findings, reports, diffs, result. Gitignored | Captain and agents |
| `.claude/rules/`, `.agent/rules/` | how agents write code here, one topic per file | Captain, with your yes |
| `CLAUDE.md`, `AGENTS.md` | short generic instructions | you; Scico never edits them |

References run one way: architecture and design cite business rules; a rule never cites them.
