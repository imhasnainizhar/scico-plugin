---
name: architect
description: Sketch types, signatures and module structure before code, then keep the implementation honest to the sketch. Use for non-trivial work.
---

# Architect

Design before you build. Trace every system the change touches: who owns each piece of state, who calls what, and what breaks if it moves.

Then sketch two different shapes for it: types, signatures and module boundaries, not code. Pick the shape where:

- each piece of state has one owner,
- each task has one way to do it,
- callers need to know the least.

If the same workaround keeps coming back, the shape is wrong. Redesign instead of patching.

When the design is large or contested, do not sketch alone. Run `arena-of-legends`.
