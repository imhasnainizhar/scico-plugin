# Hooks

`hooks.json` is loaded automatically. Current hooks:

| Event | Script | Does |
|---|---|---|
| `SessionStart` (first), `UserPromptSubmit`, `PostToolUse` (Bash) | `../scripts/scico_mode.py session-start`, `prompt`, `watch` | Mode memory. A prompt starting with `/scico-mode` (or Captain's `scico_mode.py on`, recorded by `watch` for the main chat only) marks the session on in `docs/session/mode.json`, creates `docs/ledger.md` if missing, and `stop scico` marks it off. While on, every prompt gets a one-line reminder (you are Captain, record any rule in the ledger first). After compaction or resume of an on-session, `session-start` prints the mode banner, the ledger (up to 200 lines) and `docs/index.md` (up to 40 lines) when it exists. A new session of the project is told the mode was on before, never switched on. Entries older than 30 days are pruned. Never blocks: on error it exits 1 |

## Limits

Nothing blocks Captain. Delegation is the first rule of the `scico-mode` skill, and tests are not guarded by hooks. Scico follows pstack here: the scico-agent that builds a slice writes its tests (`tdd`) and never edits a test file that already existed without Captain's approval, and an independent `run-checks` agent and the reviewers check them.
