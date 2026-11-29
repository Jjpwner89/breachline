---
name: rts-batch-then-check
description: "RTS working rule (creator, 2026-11-28) — build the whole piece, then check it once, then revise; never check after every small step"
metadata:
  type: feedback
---

On 2026-11-28 the creator objected when I described a spec as proving every screen still reads the same after each step: "the check every screen approach in one of the specs is crazy! you should build, then check, then revise, not build small feature, check small feature, build next small feature ad infinitum. like build the new menu then do all the checks on the new menu. we would be really slowing ourselves down if we arent batching jobs appropriately".

**Why:** loading test worlds, running `checks()` and playing in the browser after each small step multiplies the slowest part of the work and burns usage.

**How to apply:** in every brief and spec, say: commit after each step (no browser needed), then one checking pass over the whole batch, then revise and re-check only what changed. Fixers fix their whole list before confirming in the browser. It is written into the RTS repo as `HOW_WE_BUILD.md` section 9. My reading, not the creator's words: a mid-batch check is still right when a step everything else stands on looks wrong. Related: [[rts-build-process]], [[rts-token-economy]].
