---
name: retry-before-blaming-the-machine
description: "when a check fails overnight, rerun it and try a smaller case before reporting the machine as the blocker"
metadata:
  node_type: memory
  type: feedback
  originSessionId: fd09d901-63bf-4dae-9745-7644b34a5243
  modified: 2026-12-12T22:31:25.564Z
---

On 2026-12-12 I reported "the GPU is stuck, Godot can't draw" after one failed lineup run. Godot worked fine; the failure came while it imported nine new models. The creator woke to an unchecked game and said they wished I had fixed it while they were away.

**Why:** an unattended night is wasted if a blocker is declared on one failure; the creator expects problems fixed, not reported.

**How to apply:** before calling something an environment blocker, rerun the same check once, then try the smallest case that exercises it (a plain screen, one model). Only report it blocked after both fail. Related: [[rts-keep-working-after-an-interrupt]], [[scifi-rts-project]].
