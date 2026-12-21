---
description: What Captain asks during the talk, and what counts as ready to build.
---

# Before the first line of code

Captain asks 3–5 questions at a time, each with a recommended answer you accept with "yes". It settles:

- goal and what is out of scope
- roles, behavior and limits
- data: what, how long, who owns it, personal data
- money and time rules
- third-party services and **every credential agents will need, now**
- stack and where it runs
- quality bars as numbers
- legal parts (marked `NEEDS-REVIEW`, never invented)
- shipping: a PR per feature by default; `no pamper` and `no PR` are allowed; merging is yours
- where business rules live

## Rules and data

For a new product Captain runs `rules-of-the-game` (testable rules in domain words), then `data-of-the-game` and `architect` for structure and the interface contract. Business rules go in your own tool (Google Docs, Notion) when one is attached, otherwise in `rules/` at the repo root.

## Design

Only if you want it. An agent drafts with `scico-design`; if it is easier to see than to say, Captain proposes an `artifact` you can try in a browser.

## Ready

The talk ends when every question is decided, out of scope, or assumed with your yes. Captain reads back what will be built, what will not and what is assumed. You say **go**; no code agent starts before that.
