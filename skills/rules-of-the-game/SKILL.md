---
name: rules-of-the-game
description: Write the rulebook for what is being built with the user, as numbered testable rules (BR, BH, NF). Tests and reviews check the build against it.
---

# Rules of the game

The rulebook is the contract between the user, Captain and the scico-agents: **a behavior that is not in it is not guaranteed.** Captain proposes, the user decides, reviewers check the build against it.

**Where it lives:** the user's own tool when the workflow attaches one (Google Docs, Notion, …); otherwise `rules/` at the repo root, one file per area (`members.md`, `billing.md`). Ask once; the ledger records the choice.

## Interview

3–5 questions at a time, each with a default the user accepts with "yes".

| Ask about | Questions |
|---|---|
| Players | who acts, with which roles, any override? |
| Pieces | which objects matter, their states, which moves between states are legal? |
| A clean play | what does success look like, step by step? |
| Fouls | what must never happen, even for an admin? |
| Limits | amounts, quotas, rates, sizes, deadlines, currencies |
| Replays | cancel, refund, retry, partial failure, dispute, expiry |
| The clock | whose time zone, and what happens exactly at the boundary? |
| Truth | which system is the truth for each fact; what if two disagree? |
| Scoreboard | what is logged, for how long |
| Quality bars | speed at what load, who must be able to use it, what stays secret. A number or a checkable standard, or leave it out |

## Writing a rule

```
## Orders
Actor: customer. When an order is SHIPPED, cancel is rejected; the customer may open a return instead.
After a declined card, the user sees "Card declined" and can retry without re-entering the address.
Applying a coupon responds in ≤ 300 ms at p95 with 50 concurrent users.
```

| Kind | Holds |
|---|---|
| `BR` | what must be true: actor, condition, observable outcome |
| `BH` | what a user or caller observes: screens, responses, messages, timings |
| `NF` | a quality bar with a number or checkable standard (WCAG 2.2 AA) |

- **Domain words only.** Someone who uses the product can confirm the rule without reading code. Tables, endpoints, status codes, JSON, libraries belong in `docs/architecture/`; a rule never cites them. A limit is a rule ("10 invites per minute"); its mechanism is not.
- **Testable, one behavior each.** An "and" usually means two rules. Fouls are the most valuable rules.
- **Retire, don't rewrite:** strike the old rule and point to its replacement. Numbers carry units and inclusivity.
- **Status tags** on the line: `ASSUMED <date>`, `OBSERVED`, `DEFERRED by <user> <date>`, `NEEDS-REVIEW`. An active or `ASSUMED` rule needs GREEN tests; `OBSERVED` and `NEEDS-REVIEW` block until confirmed or deferred; `DEFERRED` needs none.
- One area per file, split past 300 lines. `glossary.md` is binding: one word, one meaning.

## Always settle

- **Legal moves:** list every allowed transition per state machine; an unlisted move is a foul.
- **Money:** currency, rounding, order of fees, taxes, discounts.
- **Permissions:** a role × action matrix (`access.md`) from two roles up; a missing cell is denied.
- **Precedence** when two rules apply; **retries**: what a duplicate request does.

## When unclear

| Situation | Do |
|---|---|
| "Work like app X" | extract the specific behaviors as rules, confirm each |
| User cannot decide | propose the safest default, mark `ASSUMED` |
| Code exists, no rules | write rules from current behavior, mark `OBSERVED`, ask which are intended |
| Law or regulation | `NEEDS-REVIEW`; never invent legal requirements |
| Rule changes mid-build | update it, log in `recipe-pls`; an agent updates its code and tests |

Done when every behavior in scope has a rule, every state machine lists its moves, open questions are answered or assumed, and no rule contradicts another. Next: `data-of-the-game`.
