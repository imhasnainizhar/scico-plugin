---
description: Scico is a Claude Code plugin that builds software with a team of agents, and only calls it done when it passes tests its authors didn't write.
---

# Introduction

## What is Scico?

Scico is a plugin for [Claude Code](https://claude.com/claude-code). It gives Claude a way of working called **Scico mode**.

Normally one Claude does everything: it decides what to build, writes the code and checks its own work. That is how mistakes slip through, because the same mind that wrote the code is also the one saying "looks fine".

In Scico mode the work is split between a small **team of agents**, and no one marks their own homework:

1. You and the team first agree on **business rules**, written down in plain words.
2. One agent writes **tests** from those rules.
3. Other agents write the **code**.
4. The code is only "done" when it passes tests its authors didn't write.

Hooks (small scripts that run automatically) stop the scico-agents from editing, skipping or weakening the tests, so "tests pass" actually means something.

{% hint style="info" %}
Never used any of this before? That's fine. You only talk to one agent (Captain) in plain language. The rest happens behind it.
{% endhint %}

## Install

You need [Claude Code](https://claude.com/claude-code) and Node.js. Then run one command:

```bash
npx @thehasnainizhar/scico-plugin
```

It adds the Scico plugin to Claude Code. Scico's hooks need Python 3, so if Python is missing the installer installs it for you (on macOS it sets up Homebrew first if needed). If that isn't possible, it stops and tells you to install Python first.

Then open Claude Code in your project and start Scico mode:

```
/scico-mode build a coupon feature for checkout
```

To remove it later: `npx @thehasnainizhar/scico-plugin --uninstall`.

## How the workflow goes

```
      You
       │  say what you want
       ▼
    Captain ────────────────────────────  the agent you talk to
       │
  1. TALK        You and Captain settle the tasks, rules, data and design
       ▼
  2. BUILD       scico-agents write the code and its tests  ◄──┐
       ▼                                                       │
  3. TEST        Run every test ── some fail ──────────────────┤
       ▼ all pass                                              │
  4. REVIEW      Reviewers list problems; fixes ───────────────┘ (then the full suite again)
       ▼
  5. SHIP        Each finished feature becomes a pull request
       ▼
     DONE        one result for you
```

If you add or change a rule at any time, that rule goes back to step 2 so its code and tests match.

### What happens in each step

| Step | What happens | Who does it |
|---|---|---|
| **1. Talk** | Captain asks short rounds of questions with sensible defaults until nothing is unclear: the task list, the rules, the data, and design if you want it. Every decision is written down. You say go. | You and **Captain** |
| **2. Build** | scico-agents write the code and its tests: each test names a real bug it catches, and is seen failing first when that is cheap. Independent pieces are built at the same time. | **scico-agents** |
| **3. Test** | A scico-agent runs the whole suite. Anything failing goes back to step 2. | **scico-agent** |
| **4. Review** | Reviewers look for bugs, security problems, messy code and code comments. Accepted findings are fixed, the changed part is reviewed again, and the full suite runs again. | **reviewers**, **gray-hunter**, **scico-agents** |
| **5. Ship** | Each finished feature becomes a pull request that a scico-agent looks after. | **scico-agent** |
| **Done** | One result: what works, what was checked, what was assumed. | Captain |

### The agents

| Agent | In one line |
|---|---|
| **Captain** | The one you talk to. Decides, plans and keeps the notes. Never writes production code, so its attention stays on decisions. |
| **scico-agent** | The task executors. Captain leads and hands each one a task: writing code, running the tests, fixing findings. Several can run at once. |
| **scico-reviewer** | Reads the code for bugs, security problems and broken rules. Read-only. |
| **gray-hunter** | Checks code comments and flags the ones that should go. Read-only. |
| **scico-quality-reviewer** | Judges how clean and maintainable the code is. Optional: tell Captain to skip it. Read-only. |
| **explorer** | Searches the codebase and the web, and returns a short answer. Read-only. |

## Where next

* [Scico mode](guides/scico-mode.md): the full cycle in detail, plus where decisions and rules are kept (`docs/`, business rules, agent rules).
* [Ship and pamper](guides/ship-and-pamper.md): the last phase, where each finished feature becomes a pull request that a scico-agent looks after.
* [Agents](reference/agents.md), [Skills](reference/skills.md) and [ScicoBook](reference/scicobook.md): every agent, skill and ScicoBook job in plain words.
