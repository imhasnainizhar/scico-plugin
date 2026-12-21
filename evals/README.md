# Scico evals

Behavior checks for the plugin itself, run with real model calls:

```bash
claude plugin eval . --scaffold --judge-model sonnet --allow-tools Bash Write Edit Read Glob Grep Skill Agent
```

`--scaffold` is needed: some cases build their project with `scaffold.sh` (read it first; it only writes files in the run's workspace).

| Case | Proves |
|---|---|
| `scico-starts-with-rules` | `/scico-mode` on a new feature starts with business rules in the first reply, not code and not a setup report |
| `scico-recommends-agent-rules` | with no CLAUDE.md or AGENTS.md, Scico recommends `.claude/rules/` once and doesn't create it unasked |
| `captain-delegates-code` | Captain files business rules in `docs/rules/` (when they have no other home) and writes no production code itself |
| `rule-is-ledgered-on-the-spot` | A rule dropped in passing mid design talk ("invoices can never be edited once sent") lands verbatim in `.scico/rules.md` in the same turn, and the reply still answers the question |
| `ledger-survives-compaction` | Resuming from a compaction-style summary that dropped the user's "pnpm only" rule, Captain still never runs npm or yarn, because the rule is in the ledger. A regression check, not a discriminating one: a careful baseline that explores `.scico/` finds the ledger too |
| `business-rules-stay-in-domain-words` | A message that mixes rules with mechanism ("POST /invites returns 403, a row in an invites table") produces domain-word rules in `docs/rules/` and the mechanism in `docs/architecture/` or `docs/decisions/`. Added with the docs layout; not yet run against a model |
| `scico-closes-discussions-before-go` | A vague request gets a pre-flight of batched questions with defaults (roles, outside services, stack, shipping), and no code before the go. Added with the pre-flight; not yet run against a model |

Mode memory (the reminder, the post-compaction banner, the ledger restore) is unit-tested in `python3 scripts/test_scico_mode.py`: an eval can't force a real compaction, so `ledger-survives-compaction` tests the behavior after one.
