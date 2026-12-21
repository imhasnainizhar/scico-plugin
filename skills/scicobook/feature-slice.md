# feature-slice

1. Read the brief's rules, the contract entries (`IF-xx`) and the stubs you own.
2. Write the slice's tests under `tdd`: one per realistic bug no other test catches, behavioral (`scico-no-peeking-under-the-hood`), red first when the path is cheap, quoting the failure's content. No cheap test → the closest real check, with a `verify:` line saying why.
3. Implement the smallest code that makes one rule work at a time. Each unit compiles, and its tests run, before the next.
4. Prove it on the surface a user touches (`scico-do-it-works`), not only through your own tests.
5. Run the lint and CI checks the coding rules list, on your files.
6. `scrub-the-diff` on your change. Report `Verified:` with real output.

Stop when: every listed rule's tests pass. Skip when: a rule is ambiguous or two rules contradict (`EDGE:` / `SKIPPED:`).
