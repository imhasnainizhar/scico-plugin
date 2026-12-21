---
description: Scico is a Claude Code plugin that builds software with a team of agents led by one Captain.
---

# Introduction

Scico is a plugin for [Claude Code](https://claude.com/claude-code). Type `/scico-mode` and your main chat becomes **Captain**: it talks to you, plans, hands every task to scico-agents and runs the reviewers at the end. Captain writes no code.

```bash
npx @thehasnainizhar/scico-plugin
```

The installer adds Python 3 if it is missing, because Scico's hooks need it.

## The cycle

1. **Talk.** You and Captain settle the task list, rules, data and, if you want, design. You say "go".
2. **Build.** scico-agents write the code and its tests, in parallel when slices are independent.
3. **Test.** One cached run of the suite. Red goes back to Build.
4. **Review.** Three read-only reviewers read one diff. Fixes go out in one shot.
5. **Ship.** One pull request per feature, kept healthy until CI and reviews are clean. You merge.
6. **Done.** One result: what works, what was verified, the PRs, every assumption.

After "go" Captain interrupts you only for an emergency.

## Read next

- [Scico mode](guides/scico-mode.md): the session, step by step
- [Before the first line of code](guides/before-the-first-line.md): what Captain asks in the talk
- [Ship and pamper](guides/ship-and-pamper.md): pull requests
- Reference: [Agents](reference/agents.md), [Skills](reference/skills.md), [ScicoBook](reference/scicobook.md), [Project files](reference/project-docs.md)
