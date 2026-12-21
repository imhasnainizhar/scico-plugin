---
name: technical-writing
description: "Technical-writing standard for docs, READMEs, RFCs, PR text and commit messages. Adapted from poteto's pstack."
---

# Technical writing

Write so a tired engineer understands on the first read.

## Words

- Cut every word that does no work. Use the short word: "use", not "utilize".
- Write the real symbol, file, flag or command name, not a description of it. No invented jargon; explain a named pattern once.
- Be specific: not "schema changes can cause issues" but "a column rename fails the build".
- Mix sentence lengths. Opinion belongs in explanation only; keep reference dry.
- Skip idioms, metaphors, Latin abbreviations, "please", and "simply", "easy", "quickly" in a procedure. Drop "etc.".

## Pick one mode (Diátaxis); never mix, split and link

- **Tutorial:** learn by doing. Every step shows a visible result; explanation gets one clause and a link.
- **How-to:** steps to a goal, named by the task. Assume competence. Allow forks.
- **Reference:** facts for lookup. Dry, complete, mirrors the thing described.
- **Explanation:** one bounded topic: decisions, history, constraints, alternatives.

## Sentences

- Address the reader as "you", present tense, active voice. Instructions are commands, condition first, common case first.
- One instruction per sentence; split past ~20 words (instructions) or ~25 (other). Put a warning before the step it guards.
- Keep "the" and "a". One word per meaning, one name per thing.
- Keep "only" and "not" next to what they change. Make every "it", "they", "this" point at one thing; never use "this" or "which" for a whole clause. Break up long noun strings.
- Periods, not semicolons or em dashes. No slashes or "(s)".
- Headings carry the point, sentence case, one h1, no skipped levels. Numbered lists for sequences, bullets otherwise, introduced by a full sentence, parallel items. Code in code font, UI elements in bold, serial commas. Link text says where the link goes.

## Project docs

Layers and folders follow `scico-mode`.

- **Business rules:** as `rules-of-the-game` says.
- **Architecture:** one file per concern or area. Each names the rules it serves; a file that serves no rule is dead or hides a missing rule. Describe the how in words, tables and signatures, never pasted source. Record why in the same file, with alternatives rejected.
- **Indexes:** `docs/index.md` lists each folder's files; Captain updates it by hand.

## Voice and repo

- Run `say-it-plain` on every doc this skill touches; it owns the AI-tell catalog.
- PR text and commit messages are writing too. A PR body is a briefing readable in under a minute: link swarm logs, SHAs and metrics, never paste them.
- Product UI strings are not documentation; use the product's copy guidelines.
- Indent code snippets with tabs. Write real paths. Make every count or tree claim true at the commit that lands it, with the command that regenerates it.
