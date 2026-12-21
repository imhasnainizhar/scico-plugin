# report

Draft the final result so Captain relays it instead of writing it. Read-only except `docs/session/result.md`.

Read: `docs/session/state.md`, `docs/session/findings.md`, the run log (`docs/session/recipe.md`) and `docs/architecture/`, the last full-suite output the brief pastes or names, and `git log` for the branch.

Write `docs/session/result.md` in exactly these sections, each short:

| Section | Contents |
|---|---|
| **Done** | what now works, in the user's words |
| **Verified** | each check that ran, with its command and result |
| **Not verified** | what was skipped and why |
| **Decisions (⚑)** | every conservative call made for the user, with the rule or row it touches |
| **ASSUMED rules** | for the user to confirm |
| **Pull requests** | each PR: URL, feature, state (`HEALTHY`, `BLOCKED`, `CLOSED`, or not shipped and why), and every `PR-ISSUE` still open |
| **Still red or parked** | stuck rules, open findings, `SKIPPED:` tasks |
| **Next** | at most three steps |

Style per `say-it-plain`. No claim without evidence you opened. Return at most 8 lines and the path; never quote the whole file back.
