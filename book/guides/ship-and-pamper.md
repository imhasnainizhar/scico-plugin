---
description: How finished work becomes pull requests and stays healthy until you merge.
---

# Ship and pamper

Shipping starts only when the suite is green and no `critical`, `bug` or `blocker` finding is open. Say `no PR` to skip it.

1. Captain splits the work by feature: one branch `scico/<slug>` per feature. Files shared across features mean one PR, or stacked PRs.
2. One scico-agent per PR runs `open-pr`, then `pamper-pr` (`open-pr` alone for `no pamper`). It stays on the PR through CI, reviews and conflicts.
3. It reports one of:

| Report | Captain does |
|---|---|
| `HEALTHY` | nothing; done |
| `PR-ISSUE: review` | decides like a finding; a fresh agent applies it or replies with the reason |
| `PR-ISSUE: decision`, or a rule changes | updates the rule, then the PR |
| `PR-ISSUE: conflict` | runs `merge-sync`, then `pamper-pr` |
| `PR-ISSUE: ci` not ours | tells you in the result |
| `BLOCKED`, `SKIPPED` | one retry, then parks it |

Scico never merges or pushes to the base or a protected branch unless you ask.
