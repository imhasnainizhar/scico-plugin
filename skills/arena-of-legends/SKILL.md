---
name: arena-of-legends
description: Settle a contested design. Fan out parallel scico-agents on the same prompt and context, scico-review each solution end to end, and pick the best one. Use from architect when a design is large or contested.
---

# Arena of legends

For a design that is large or contested, one sketch is a guess. Run the same job several times, judge the results by one fixed yardstick, and keep the best. The caller (Captain, or the user's main chat) runs the arena; the contestants never spawn agents.

## Run it when

| Trigger | Do |
|---|---|
| `architect` finds a large or contested design | Run it; tell the user "Running the arena with N contestants." |
| The user asks ("arena this", "race it") | Run it, in any mode |
| The design is small, or the rules already settle it | Do not run it; sketch it with `architect` |

## Steps

1. **Contest.** Write the prompt once: the goal, the rules, the references to `docs/` and code, the constraints, and the return shape. Fix the yardstick **before** spawning: what makes one solution beat another (rules satisfied, measured numbers, how many places a caller must know and proof that it works). Every contestant gets this same prompt and the same context, word for word.
2. **Fan out.** Spawn 2–5 fresh scico-agents in one message, in the background. Each builds its own complete solution in its own `docs/session/arena/<n>/` folder and touches nothing else. No contestant sees another's work. Use `claude-opus-*-high` or `claude-sonnet-*-high` by the task's complexity; opus is not for every task.
3. **Review each end to end.** When all return, run the full review on every solution on its own: the affected tests and `run-checks`, then `scico-reviewer` on that solution's folder. Judge each solution through the surface a user touches, not from its report.
4. **Choose.** Score every solution against the yardstick from step 1, criterion by criterion, using the review findings: open `critical`, `bug` and `blocker` findings disqualify it. Keep the highest score and say why it beat the others. Never mix halves of two solutions.
5. **Verify the winner.** Treat the chosen solution like any other output: run `scico-do-it-works` on it. If it finds a problem the arena missed, a wrong prompt or yardstick sends you back to step 1, and a missed review finding sends you back to step 3 for every solution. Do not patch the winner to hide it.
6. **Land it.** Write the winning design into the architecture docs (`docs/architecture/`), with the rejected solutions and why. Build the winner as a normal slice and delete `docs/session/arena/`.

## Cases

| Situation | Do |
|---|---|
| A contestant crashes or returns nothing | Drop it; continue with the rest, or re-run once if fewer than 3 remain |
| Every solution fails review | The approach space is wrong: `reframe` or `first-principal` first |
| Two solutions tie on the yardstick | Take the one callers need to know least about; if still tied, the smaller diff |
| Verification of the winner fails | Step 5: fix the prompt or yardstick and re-run, or re-review every solution; never patch the winner quietly |
| The yardstick turns out to be wrong | Stop, fix it, re-score the same solutions; never re-spawn to fit a favorite |
| Agent limit hit | Run in waves of the same prompt, then score all together |

Never change the prompt between contestants, pick before every review has finished, or put secrets in the prompt.
