---
description: Scico mode in detail - the team, the cycle step by step, and where decisions and rules are kept.
---

# Scico mode

Scico mode is the way of working this plugin gives Claude: a team of agents that agree on rules first, build with tests, review, and only then call the work done. The [Introduction](../README.md) shows the short version. This page explains all of it.

## Start and stop

| You do | What happens |
|---|---|
| `/scico-mode <what you want>` | Starts the full cycle, beginning with a few questions about your rules |
| ask Claude for "Scico mode" | Same thing |
| `stop scico` | Turns the mode off. Your notes and folders stay |

The main chat then **becomes Captain**. You keep talking to it the way you always do.

## The team

Each agent has one job. Reviewers only read.

| | Captain | scico-agent | Reviewers |
|---|---|---|---|
| Rules and notes | **writes** | reads | reads |
| Production code | no | **writes** | reads |
| Tests | no | **writes** | reads |

* **Captain leads, it doesn't execute.** A main agent that also writes code or runs tests fills its memory with files, diffs and test output, and its decisions get worse. Captain holds goals, rules and reports. scico-agents, the task executors, write the code and run the tests.
* **Captain leads and delegates batches.** It writes no code and reads none. Scripts, test runs, builds, git work and any several-command job go whole to one scico-agent, which returns a short report; searches go to `explorer`. One or two small commands Captain runs itself, because a whole agent would cost more. No hook enforces this: it is the first rule of the `scico-mode` skill. Every turn re-reads everything in Captain's context, so each line of output kept out of it is saved on every turn after.
* **Existing tests need Captain's yes.** A scico-agent never edits a test file that already existed. It lists every needed change (`TEST-CHANGE`, plus any other file, signature or dependency it needs) in one report, and Captain decides them together.
* **One shot, cheap models.** Once the job is clear, Captain spawns every independent agent in one turn, and hands over bundles of work (all the checks, the git reads and the commit are one scico-agent), never one agent per small call. Work is cut into small slices (about 10 turns each), never one giant task; a long opus job is split so only its complex core stays on opus, and an agent that finds its task too big stops and reports `SPLIT:`. Agents run on sonnet; `explorer` on haiku. Opus is only for really complex work (concurrency, auth, money, crypto, unsafe code, live-data migrations) and the brief must say `COMPLEX: <why>`. Captain runs on the model **you** pick; Scico never changes it.
* **Bug-targeted tests, cached.** A test exists only if it names the bug it catches; there is no quota and no cap, and a bug found later gets one failing regression test before its fix. The full suite uses the runner's cache and only the tests that depend on what changed.

## The cycle, step by step

### 1. Talk

Captain asks short rounds of questions, each with a recommended answer, until nothing is unclear (see [Before the first line of code](before-the-first-line.md)). Together you decide the **task list** for the session. When the work is new, Captain works out the business rules and the data model with you. If you want UI or design work, a scico-agent drafts it with the design skills, starting from your existing design system or the app's current look. Captain may offer a clickable artifact so you can compare options. Your pick is saved in `docs/design-system/`.

Anything you say that constrains the work counts as a rule, including preferences ("use pnpm") and corrections ("trials are 14 days, not 30"). Captain turns your answers into numbered rules:

| Prefix | Means | Example |
|---|---|---|
| `BR-01` | **B**usiness **R**ule: what must be true | A coupon can be used once per customer |
| `BH-01` | **B**e**h**avior: what a user sees or can do | An expired coupon shows "This code has expired" |
| `NF-01` | **N**on-**f**unctional bar: speed, size, limits | Checkout responds in under 300 ms |

Captain reads back what will be built, what will not, and what is assumed. You say go.

### 2. Build

scico-agents write the code and its tests, each following a fixed [ScicoBook](../reference/scicobook.md) job. A scico-agent first adds empty stubs from the interface contract (the function names and errors Captain wrote down). Captain decides the order: pieces that depend on another wait for it, and independent pieces (different files, no dependency) run in parallel. Each scico-agent runs only the tests of its own rules. A test is written only for a named bug, seen failing first when that is cheap, and checks behavior, never the code's shape. If a rule turns out wrong or incomplete, the scico-agent reports it and Captain asks you.

### 3. Test

A scico-agent runs the project's full test suite and the docs check. Anything red goes back to step 2. A piece of work that still fails after one retry is parked and reported to you at the end.

### 4. Review

`scico-reviewer` looks for bugs and security problems; `scico-quality-reviewer` judges maintainability (say "skip quality review" to skip it); `gray-hunter` reads the code comments and decides which should go. All read one shared diff in the same turn. If UI was built, Captain also spawns a fresh scico-agent (never the one that built it) to check the screens against the chosen design.

Accepted findings are fixed in one batch, each bug with one failing regression test first. Then only the changed part is reviewed again, and the full suite runs again (back to step 3). When review catches a mistake an agent made, Captain can start one scico-agent to make that mistake impossible to repeat, with a type, lint rule, CI check or hook.

### 5. Ship

When everything is green, Captain splits the work by feature. A scico-agent per feature commits it, opens a pull request, and then **stays on that PR** to fix CI failures, answer review comments and resolve conflicts, until it is healthy. Anything it cannot settle comes back to Captain. You can say "no pamper" or "no PR" at the start. See [Ship and pamper](ship-and-pamper.md).

### 6. Done

You get one result: what works, what was verified and what was not, the pull requests and their state, every decision Captain made on its own (marked ⚑), and anything parked.

{% hint style="success" %}
**Merging is always yours.** Scico opens and tends pull requests, but never merges one and never pushes to your main or any protected branch.
{% endhint %}

At any time, a **new or changed rule goes back to step 2** for that rule only. A scico-agent updates its code and tests, never Captain.

## Where decisions are kept

Long conversations are where rules get lost: when Claude compacts a chat into a summary, something said once forty messages ago is what gets dropped. So Scico writes everything down, in four places.

| Where | What it holds | Written by |
|---|---|---|
| `.scico/rules.md` (the **ledger**) | Every rule, preference and constraint you state, word for word, the moment you say it | Captain |
| `docs/` | Architecture, decisions, the design system and the engineering wiki | Captain |
| Business rules: outside the repo, else `docs/rules/` | What must be true for your users | Captain |
| `CLAUDE.md`, `AGENTS.md`, `.claude/rules/` or `.agent/rules/` | How agents write code here | you; Captain adds rule files with your yes |

```
you say it ──► ledger (your exact words) ──► where it belongs (precise and testable)
```

Briefs between agents only carry **pointers** to these files ("read `docs/architecture/data-model.md`"), never a retelling, so nothing is distorted along the way.

### Business rules

Captain asks once where yours live. Google Docs, Notion or wherever your owners work is the default when you have one: the ledger then holds each rule's words and its link. If there is no other home (a new product, a vibe-coded start, an early SaaS), they go in `docs/rules/`. If `docs/` is published as your product docs, keep `docs/rules/` out of the site.

Rules are written in plain domain words. The other layers point at rule IDs. A rule never points back at them, so a restyle or a technology change never touches a rule. More in [Project docs](../reference/project-docs.md).

### The `docs/` folder

Committed to your repo so it outlives the chat, and read by humans as the engineering wiki.

| Path | Holds |
|---|---|
| `index.md` | A map of the folder |
| `architecture/` | `data-model.md`, `interface-contract.md`, `benchmarks.md`. Each file says which rules it serves |
| `decisions/` | One file per decision (`D-29-roles-per-workspace.md`) with its status, the rules it affects and the alternatives rejected |
| `design-system/` | `MASTER.md` (tokens and the motion language), one file per page (with the artifact it was chosen from), shared component specs |
| `rules/` | Only if business rules live here: one file per area, `access.md`, `glossary.md`, `open-questions.md` |

Captain keeps the indexes. Each decision is written the moment it is made, and each file has a revision number that goes up on every edit, so any agent knows when to re-read it.

### Agent rules

`CLAUDE.md` and `AGENTS.md` at the root stay short and generic, and Scico never edits them. How code is written here (style, architecture, CI checks, testing, security) sits in small files in `.claude/rules/` or `.agent/rules/`, so each agent reads only what its job needs. Each rule is one line with what enforces it:

```
R-ci-01  `pnpm lint && pnpm test` must pass before any commit.   enforced by: CI
```

| Your project has | Scico does |
|---|---|
| a `CLAUDE.md` or `AGENTS.md`, or a rules folder | follows it, and adds a file only with your yes |
| none of them | suggests `.claude/rules/` **once**, and builds it from your lint and CI config only if you say yes |

## How tests are kept honest

Scico copies Lauren Tan's pstack here: no sealing, no test owner, no hook watching test files. The scico-agent that builds a slice writes its tests, and the rule text is the truth, never the code.

* **Bug-targeted.** A test exists only if it names a real bug that no other test catches. Red first when the path is cheap; otherwise the closest real check, with a line saying why there is no test.
* **Behavior, not implementation.** Break the behavior and the test fails; change the internals and it still passes.
* **No gaming.** Skipping, loosening, snapshot-updating a test or making code detect it is under test is a `critical` finding for the reviewers.

Reviewers only report, all reading one shared diff; Captain coordinates every fix through scico-agents. While building, only the tests of the rules in play run; the full suite runs after the build and after each round of review fixes.

## Good to know

**Long sessions.** At a good stopping point Captain saves the cycle's progress. Run `/compact`, and hooks restore the mode, your whole ledger and the `docs/` index, so Captain carries on instead of restarting the questions.

**Skipping steps.** Pure styling, docs or config changes can skip step 1. That is Captain's call, and it is flagged. Anything that changes what a user sees or can do, or a speed bar, is never skipped. Step 8 is skipped when the suite is not green, or when you said "no PR".

**UI and design.** For screens and visuals, Scico has design skills that ask about your goal and taste, show a few options, then build. See the project [README](https://github.com/imhasnainizhar/scico-plugin#readme).

**Tokens.** Every agent is fresh and short-lived, and starts at high effort: on sonnet 5.5, except explorer, which starts on haiku 5.5. Captain uses opus 5.5 at medium only for risky work or one retry after a failure, and runs mechanical ScicoBook jobs (merging reviews, drafting the result, writing stubs) on haiku 5.5. After a compaction only the active ledger rows are restored. Skill descriptions are short, and skills load only when a step needs them. While building and fixing, only the affected tests run; the suite runs once, never whole again. Reviewers share one diff, and a re-review reads only what changed. A failed job is retried once, then parked and reported. To compact the context at about 300k tokens, run `npx @thehasnainizhar/scico-plugin compact`.

**Notifications.** If you use Remote Control you hear about: the final result (including any stuck rule), and escalating CI or deploy failures. Never routine progress.
