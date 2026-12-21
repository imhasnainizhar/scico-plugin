---
name: create-verification-skill
description: Generate a project skill that drives the app like a user, so behavior is proven by running it.
---

# Create a verification skill

Output: `.claude/skills/verify-<app>/SKILL.md` in the user's project. **Every line in it has been run.** A step you did not execute does not ship, each step ends in something visible (text, exit code, response body, DB row), and reset is part of the skill.

## 1. Discover (then start the app; if it fails, fix or document the prerequisite)

| Find | Look in |
|---|---|
| app type, start command, ports, env | `package.json`, `Cargo.toml`, `Dockerfile`, Makefile, compose, `.env.example`, README |
| ready signal | health endpoint, log line, open port |
| seed and test data | seed scripts, fixtures, example-config test accounts |
| core flows | business rules, routes, CLI subcommands, README examples |
| external dependencies | local fakes or sandboxes for each |

## 2. Drive it the way its user would

| App | Drive with | Assert |
|---|---|---|
| Web UI | a browser tool: navigate, click by accessible name | visible text, never CSS |
| CLI | shell | exit code, stdout and stderr |
| HTTP or gRPC | `curl -sS -w '%{http_code}'`, `grpcurl`, `jq` | status and body fields |
| Worker or queue | enqueue a job | the side effect (row, file, call into a fake) |
| Library | a tiny script on the public API | its output |

## 3. Write the skill in this shape

```
---
name: verify-<app>
description: Start <app> and prove its core flows work by driving it like a user.
---
Prerequisites (tools, versions, env var names only) · Start (command, poll for ready with a timeout)
Reset · Journeys (3–6: steps → expected observable result, rules covered, one file or section per journey) · Stop
Cleanup · Known issues · Last run (date)
```

Use test credentials from the project's seed or example config only; never real accounts or secret values. Take ports from config. Paid external APIs use the provider's test mode or a local fake, and the skill says which. Poll for readiness: `for i in $(seq 30); do curl -fs localhost:3000/health && break; sleep 1; done`.

## 4. Prove it

From a fresh shell run it top to bottom as written: start, reset, every journey, capture evidence, stop. A step that fails is fixed, and each failed attempt is cleaned up so it strands no process or port. After cleanup, check that the evidence still exists where the skill names it; a cleanup that eats the proof fails this step. Then write the date under Last run. A skill that was never run is a draft, not a deliverable.

If you proved it in a stand-in for the real target (a container for a VM, a local stack for a remote one), list every setup step the stand-in did that the target will not. Those stay unverified until a run on the real target covers them.

| Situation | Do |
|---|---|
| Needs cloud resources | local emulators, else a shared staging target and mark journeys `remote` |
| Start takes minutes | run in the background and document the time |
| SSO only | a dev-only login if the project allows, else ask |
| Mobile or desktop app | simulator or emulator CLI plus screenshots; document device and OS |
| Monorepo | one skill per app plus one for the cross-app journey |

Cleanup kills only what the run started, never by process name, and never removes the evidence. Any script the skill ships is executable and its invocation is shown in the skill. Done when an agent with no context can follow it and verify the core flows in one pass. A scico-agent builds it.
