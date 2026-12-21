# refactor

Behavior stays; shape changes.

- [ ] Pin the behavior first: trace what the code promises, then use an existing affected test, or write one characterization test (or an equivalence check on the same inputs) for the contract that has none. Green **before** you start (if red, stop: not a refactor)
- [ ] One structural move per step: extract, inline, rename, split, move
- [ ] Affected tests after each step; red → revert that step
- [ ] No existing test edited (a needed change is a `TEST-CHANGE` in your report), no signature other files call changed without Captain's approval
- [ ] No new feature, no bug fix riding along; note bugs you see under `Open`
- [ ] Files stay under 1,000 lines; nothing gets a new abstraction used once
- [ ] Final (`scico-do-it-works`): the same inputs give the same outputs, affected tests green, lint clean, diff smaller or simpler than before

Report the moves made and the before/after shape in two lines.
