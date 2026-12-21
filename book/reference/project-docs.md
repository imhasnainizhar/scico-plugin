---
description: Where Scico keeps what it decides - agent rules, docs, and business rules - and how the layers stay apart.
---

# Project docs: where Scico keeps what it decides

Scico keeps nothing in a private folder of its own. A project's decisions go where engineers already look:

| What | Where | Why there |
|---|---|---|
| Generic instructions for agents | `CLAUDE.md`, `AGENTS.md` at the root | short, read by every agent. Scico never edits them |
| How agents write code here | `.claude/rules/` or `.agent/rules/`, small `*.md` files | an agent loads only the file its job needs |
| Architecture, decisions, design system, engineering wiki | `docs/` | technical truth, committed with the code |
| Business rules | **outside the repo** (Google Docs, Notion, wherever the owners work), else `docs/rules/` | the owners edit them, not the engineers |

`docs/` is the engineering wiki. When the product is itself technical (a framework, a dev tool), `docs/` is also its product docs, because both need the same technical writing. Then keep business rules out of it (external), or keep `docs/rules/` out of the published site.

Business rules can live in `docs/rules/` when they have no other home. That suits a new, vibe-coded or early SaaS product. Captain asks once, during the talk, where yours live. If they are external, the ledger carries each rule's words and the link.

## The layers

| Layer | Answers | Where |
|---|---|---|
| **Business rules** | What must be true for the user? | outside the repo, else `docs/rules/` |
| **Design system** | How does it look and move? | `docs/design-system/` |
| **Architecture** | How does the system make that true? | `docs/architecture/` |
| **Decisions** | Why this way and not another? | `docs/decisions/` |

References run one way. The design system, architecture and decisions cite rule IDs. A rule never cites them. You can restyle the product or change a technology without touching a rule, and a changed rule shows up in every file that cites it.

```
docs/
  index.md
  architecture/    data-model.md, interface-contract.md, benchmarks.md
  decisions/       D-29-roles-per-workspace.md ...                          index.md
  design-system/   MASTER.md (tokens, motion)   pages/<page>.md   components/<name>.md   tokens.css
  rules/           only if business rules live here: members.md, billing.md, access.md, glossary.md, open-questions.md
  ...wiki pages: guides, runbooks, incidents
```

Each page file in `design-system/pages/` names the artifact or draft the design was chosen from, so the built screen can be checked against it.

## Writing the rules

These apply wherever the business rules live.


* Use domain words. A rule says what a person can see or do. Table, column, endpoint, API, SQL, JSON, HTTP, status code, database, middleware, JWT, UUID and framework names do not appear.
* Apply the support-person test. Someone using the product can confirm the rule without reading code.
* Keep numbers in the rule and mechanisms out of it. "10 invites per minute" is a rule. How it is limited is architecture.
* Keep one area per file and one rule per line. IDs are global and stable. `BR-12` stays `BR-12` when it moves between files.
* Split a file that grows past 300 lines.
* In the permission matrix (`access.md`), the roles are rows and the actions are columns. Every cell names the rule that grants or denies it. An empty cell is a failure.

## Decisions

One file per decision, named `D-<n>-<slug>.md`:

```
# D-29 Roles are per workspace
Status: active
Rules: BR-01, BR-02

Context, the choice, the alternatives rejected and why.
```

`Status` is `active` or `superseded by D-<n>`. A reversed decision is a new file. The old one stays and points forward.

## Keeping the layers clean

Nothing checks these by script now; the reviewers do. They flag a technical word in a business rule, a business rule that points at architecture or a decision, a duplicate rule ID, an area file over 300 lines, an architecture file that cites no rule, a decision without `Status:` or `Rules:`, and a citation of an unknown or retired rule.
