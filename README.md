<p align="center">
  <img src="docs/banner.svg" alt="Scico: an intelligent team of agents in Scico Mode" width="100%">
</p>

Scico is a Claude Code plugin that runs a team of agents. A Captain leads: it talks to you, plans, hands out every task and, at the end, orchestrates the reviewers. scico-agents, the task executors, write the code and its tests. Captain delegates batches instead of running them.

## Where it comes from

Scico starts from [pstack](THIRD-PARTY-NOTICES.md), Lauren Tan's (poteto) skill collection for coding agents. pstack gets a lot right: small, sharp skills, fresh subagents, proof over claims. Scico keeps that taste, including its way of testing (bug-targeted tests, no quota, no sealing), and adds one thing: **a Captain that only leads**. The first rule of Scico mode tells the main chat to hand every batch of scripts, tests and shell work to a fresh scico-agent (one or two small commands it may run itself), and every result is checked by reviewers who only read.

The rest is what reliable automation needs: every agent spawned fresh for one job, decisions saved in files so compaction cannot lose them, only the affected tests while building and the full suite after the build and after each round of review fixes, and one conversation at the start and one result at the end.

Credit for the skills Scico adapted is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Long-form docs: [book/](book/README.md).

## Install

```bash
npx @thehasnainizhar/scico-plugin
```

Then type `/scico-mode` in a Claude Code session. The installer installs Python 3 if it is missing (Scico's hooks need it); by hand, check `python3 --version` or install with `xcode-select --install` (macOS), `winget install -e --id Python.Python.3.13` (Windows), `sudo apt install -y python3` (Debian, Ubuntu) or `sudo dnf install -y python3` (Fedora).

To compact the context at about 300k tokens instead of the default, run `npx @thehasnainizhar/scico-plugin compact` (it writes one `env` entry to your user settings and prints it).

## The agents

Scico has 6 agents

| Agent | Role |  Default Model |
|---|---|---|
| **Captain** | Your main chat: talks to you, plans, files decisions in `docs/` and business rules where you keep them, orchestrates. Writes no production code. | your session |
| **scico-agent** | The task executors. Each takes a brief and one **scicobook** task (23 fixed jobs, listed in [ScicoBook](book/reference/scicobook.md)). Code and its tests, test runs, big tooling and git jobs, merging reviews and drafting the result go here. | sonnet 5.5, high |
| **explorer** | Every search and every finding. Read-only. | haiku 5.5, high |
| **scico-reviewer** | Bugs, security problems and broken rules. Read-only. | sonnet 5.5, high |
| **gray-hunter** | Code comments: decides which should go. Read-only. | sonnet 5.5, high |
| **scico-quality-reviewer** | Maintainability audit. Optional, read-only. | sonnet 5.5, high |

The three reviewers read one shared diff, have no shell, write their full report to `docs/session/reports/` and return ≤10 lines.

Every agent is spawned fresh for one job and ends with it. Every agent starts at high effort on sonnet 5.5, except explorer, which starts on haiku 5.5. Captain uses **opus 5.5 at medium effort** for one spawn only for risky work or a single retry after a failure, and runs mechanical jobs (`triage`, `report`, `stub-contract`, a conflict-free `merge-sync`) on haiku 5.5. The rules are in [scico-mode](skills/scico-mode/SKILL.md).

## How it works

```
you ──► /scico-mode ──► Captain

 1 TALK     you and Captain settle the task list, rules, data and (if you want) design; you say go
 2 BUILD    scico-agents write the code and its tests (in parallel when slices are independent)
 3 TEST     a run-checks agent runs the full suite; RED goes back to 2
 4 REVIEW   scico-reviewer, gray-hunter (+ quality reviewer, optional) read one diff; fixes, a re-review of what changed, then 3 again
   (consensus mode: three scico-reviewers vote on the whole result; 2 of 3 to ship)
 5 SHIP     a PR per feature, then its scico-agent pampers it: fixes CI, answers reviews, merges the base in
 6 DONE     one result: what works, what was verified, the PRs, every assumption

A new or changed rule, at any time, goes back to 2 for that rule only.
```

**Tests that matter.** Scico copies Lauren Tan's bug-targeted testing (see [tdd](skills/tdd/SKILL.md)), and proves every result on the real surface ([scico-do-it-works](skills/scico-do-it-works/SKILL.md)): the scico-agent building a slice writes its tests, each only if it names a real bug that no other test catches, red first when the path is cheap, with no quota and no cap. Tests are behavioral, never about the code's shape ([scico-no-peeking-under-the-hood](skills/scico-no-peeking-under-the-hood/SKILL.md)). A bug found in review or CI gets one failing regression test first, then the fix. A rule with no cheap test gets a `verify:` check.

**Decisions that survive.** `docs/ledger.md` holds every rule you state, verbatim, written before Captain replies. `docs/` holds the precise version (architecture and why it was chosen, design system), and your business rules live where you keep them, outside the repo or in `rules/`. Hooks put the mode, the ledger and the index back after compaction.

## ScicoBook

ScicoBook is a fixed list of 23 written-down jobs for the scico-agents: `feature-slice`, `feature`, `bug-fix`, `refactor`, `hit-the-target`, `review-fix`, `guard`, `stub-contract`, `merge-sync`, `migration`, `ci-cd`, `build-artifact`, `incident`, `forensics`, `prototype`, `planning`, `evaluation`, `triage`, `report`, `design-review`, `run-checks`, `open-pr` and `pamper-pr`. Captain names one in the brief (`Scicobook: bug-fix`) and a scico-agent follows its steps. You never call them. They keep Captain's own load small, because all the real work (including big tooling and git jobs) happens in scico-agents, and a job that needs a human ends with `SKIPPED` and a reason instead of a guess. Each job is one short file in [skills/scicobook/](skills/scicobook/SKILL.md); the full page is [book/reference/scicobook.md](book/reference/scicobook.md).

## Skills

Sorted by importance, most important first. Descriptions are short so they cost little on every prompt; the body loads only when the skill is used. **\*** marks internal skills, preloaded into agents and never called.

| # | Skill | What it does |
|---|---|---|
| 1 | `scico-mode` | The whole workflow in one file: talk, build, test, review, ship, done |
| 2 | `scico-swarm` | Parallel scico-agents on independent slices; automatic in Scico mode |
| 3 | `rules-of-the-game` | The rulebook with you: testable business rules (BR), behaviors (BH) and quality bars (NF) |
| 4 | `data-of-the-game` | Entities, constraints, indexes and safe migrations from the rulebook |
| 5 | `architect` | Two shapes, one pick, signatures before code |
| 6 | `tdd` | Bug-targeted tests: name the bug, red first, smallest fix (after Lauren Tan) |
| 7 | `scico-no-peeking-under-the-hood` | Test behavior, not implementation |
| 8 | `scico-do-it-works` | Prove it works on the real artifact, not a proxy, before saying done |
| 9 | `fix-merge-conflicts` | Resolve by intent, hunt semantic conflicts, prove with tests |
| 10 | `sharpen` | Make a task deeper, then rewrite the prompt |
| 11 | `figure-it-out` | Make something work when no hint or documentation exists |
| 12 | `interrogate` | Reproduce a bug, then debug it through the review agents |
| 13 | `make-it-impossible` | On demand: guard a mistake an agent made with types, compiler, lint or hooks |
| 14 | `reframe` | Teach the expert words for what you are building |
| 15 | `first-principal` | Rebuild from fundamentals; keep a convention only where it pays |
| 16 | `recall` | Find what was already decided before deciding again |
| 17 | `scico-design` | One UI skill: method (goal, taste, directions), flows, saved tokens, studio mode |
| 18 | `scico-motion` | Motion personality, then each animation |
| 19 | `design-to-code` | Build a finished design faithfully, with proof |
| 20 | `artifact` | Pre-build only: tryable options and prototypes that open in any browser, built by a scico-agent |
| 21 | `scrub-the-diff` | Strip AI clutter from a code diff without changing behavior |
| 22 | `say-it-plain` | Rewrite machine-sounding prose into plain, specific text |
| 23 | `technical-writing` | Docs, READMEs, RFCs, PR text and commit messages; keeps business rules and architecture in different places |
| 24 | `recipe-pls` | Append-only run log with evidence and review flags; design decisions also go into `docs/architecture/` |
| 25 | `make-pr-baby-like` | Easy-to-review pull requests |
| 26 | `what-did-we-done` | A short status update of what shipped |
| 27 | `reflect` | Turn misses into guards or skill edits |
| 28 | `scico-fix-devops-in-midnight` | CI and deploy triage by severity, safe fixes, incident report |
| 29 | `create-verification-skill` | Generate a project skill that proves the app runs |
| 30 | `maintain-verification-skill` | Keep that skill true without hiding app bugs |
| 31 | `typescript-bestie` | Strict types, unions, boundary validation (loads only for `.ts`/`.tsx`) |
| 32 | `rust-bestie` | Rust standards plus rust-analyzer navigation and diagnostics (loads only for `.rs`) |
| 33 | `scicobook` | \* The 23 fixed jobs scico-agents run: `feature-slice`, `feature`, `bug-fix`, `refactor`, `hit-the-target`, `review-fix`, `guard`, `stub-contract`, `merge-sync`, `migration`, `ci-cd`, `build-artifact`, `incident`, `forensics`, `prototype`, `planning`, `evaluation`, `triage`, `report`, `design-review`, `run-checks`, `open-pr`, `pamper-pr` |
| 34 | `scico-agent` | \* A scico-agent's boundary (Captain's task executor) |
| 35 | `scico-secure-context-from-monster` | \* Keeping the context lean |
| 36 | `scico-review` | Review a diff for bugs and security; also the reviewer's rubric |
| 37 | `scico-quality-review` | Review a diff for maintainability; also the reviewer's rubric |
| 38 | `gray-hunter` | \* Rubric for the comment hunter |
| 39 | `arena-of-legends` | Contested design: same prompt to parallel scico-agents, each solution reviewed end to end, best one chosen |

## Hooks

- **`SessionStart`** (`scico_mode.py session-start`): after a start, resume or compaction, puts the mode, the ledger and the `docs/` index back
- **`UserPromptSubmit`, `PostToolUse` (Bash)** (`scico_mode.py prompt`, `watch`): remembers Scico mode per session and reminds Captain to ledger every rule

More: [hooks/README.md](hooks/README.md).

## Layout

```
.claude-plugin/   plugin.json, marketplace.json
agents/           5 agent files (6 agents with Captain)
skills/<name>/    SKILL.md (+ references/ for some; scicobook holds its task files beside SKILL.md)
hooks/            hooks.json and scripts
scripts/          scico_mode.py and its unit tests (python3 -m unittest scripts/test_scico_mode.py)
```
