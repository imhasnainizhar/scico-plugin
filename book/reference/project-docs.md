---
description: The Scico Layout Method - how Scico keeps business rules, the design system, implementation and decisions apart, and the script that generates the indexes and checks the layers.
---

# Project docs: the Scico Layout Method

A Scico project keeps everything it has decided in a `scico/` folder. Four kinds of writing live there, each in its own place, because each answers a different question for a different reader.

| Layer | Answers | Folder |
|---|---|---|
| **Business rules** | What must be true for the user? | `scico/business/` |
| **Design system** | How does it look and move? | `scico/design-system/` |
| **Implementation** | How does the system make that true? | `scico/implementation/` |
| **Decisions** | Why this way and not another? | `scico/decisions/` |

References run one way. The design system, implementation and decisions cite rule IDs. A rule never cites them. You can restyle the product or change a technology without touching a rule, and a changed rule shows up in every file that cites it.

```
scico/
  index.md  glossary.md  scope-and-constraints.md  open-questions.md
  business/        members.md, billing.md ...   access.md (who can do what)   index.md
  design-system/   MASTER.md (tokens, motion)   pages/<page>.md   components/<name>.md   tokens.css
  implementation/  data-model.md, interface-contract.md, benchmarks.md
  decisions/       D-29-roles-per-workspace.md ...                             index.md
```

Each page file in `design-system/pages/` names the artifact or draft the design was chosen from, so the built screen can be checked against it.

## Writing the rules

* Use domain words. A rule says what a person can see or do. Table, column, endpoint, API, SQL, JSON, HTTP, status code, database, middleware, JWT, UUID and framework names do not appear.
* Apply the support-person test. Someone using the product can confirm the rule without reading code.
* Keep numbers in the rule and mechanisms out of it. "10 invites per minute" is a rule. How it is limited is implementation.
* Keep one area per file and one rule per line. IDs are global and stable. `BR-12` stays `BR-12` when it moves between files.
* Split a file that grows past 300 lines.
* In `access.md`, the roles are rows and the actions are columns. Every cell names the rule that grants or denies it. An empty cell is a failure.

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

Nothing checks these by script now; the reviewers do. They flag a technical word in a business rule, a business file that points at implementation or a decision, a duplicate rule ID, an area file over 300 lines, an implementation file that cites no rule, a decision without `Status:` or `Rules:`, and a citation of an unknown or retired rule. If your product is itself technical, Captain notes its domain words as allowed during the talk.
