---
name: no-test-windows
description: Never open game windows for checks while the creator is at the computer; run Godot --headless. Windows steal focus from their typing.
metadata:
  node_type: memory
  type: feedback
  originSessionId: fd09d901-63bf-4dae-9745-7644b34a5243
  modified: 2026-12-13T07:36:36.344Z
---

Run game checks without a window: `godot.sh ... --headless` (the self-test passes there; Main gives the headless screen a 1600x900 size). Screenshot runs, lineups and benches open a window that grabs focus and kicks the creator out of whatever they are typing; they were furious after it happened seven times in one message (2026-12-13). Their keystrokes also land in the test window and make the self-test fail at random.

**Why:** every windowed Godot run steals focus on macOS, even off screen; the creator works on the same Mac while sessions run.

**How to apply:** default to --headless for self-tests and anything checked in text (headless.sh, --record-sound with --audio-driver Dummy). Only open a window (screenshots, lineups, bench, play.sh) when the creator asks to see something or has said they're away, and batch those into as few runs as possible. Related: [[browser-checks-silent]], [[scifi-rts-project]].
