---
name: rts-project
description: "Everything for the RTS (Hearth) lives in Games/Hearth since 2026-12-12: game/ is the repo (github Jjpwner89/RTS), play/ what the creator plays, labs/, archive/; read Hearth/README.md and game/DESIGN_NOTES.md first"
metadata:
  node_type: memory
  type: project
  originSessionId: 4181bbe4-3b02-4212-8922-467accb77c48
  modified: 2026-11-18T20:04:26.021Z
---

Started 2026-11-18. Since 2026-12-12 everything for this game sits in one folder, `/Users/dpuser/Documents/Claude/Games/Hearth/`, mapped by its `README.md`. The creator asked for this ("get everything for hearth into one folder... how am i supposed to navigate it"):
- `Hearth/game`: the git repo (remote `https://github.com/Jjpwner89/RTS`, branch `main`). Goals and decisions live in its `DESIGN_NOTES.md`, so read that first and edit it, not memory.
- `Hearth/play/site`: what the creator plays at :8792 (`Hearth/play` is a link to the real folder, `~/.rts-serve`). Never move the real files into Documents: the app's preview server is blocked there by macOS even though a Bash test passes (it broke the game on 2026-12-14).
- `Hearth/labs`: Codex's economy labs.
- `Hearth/archive`: `old-checkout-nov20` (the old `Games/RTS`, with uncommitted art and the git data for Codex's branch folders), `codex-branches/`, `codex-studies/`.

**Why:** the user wants their own game in the Total War / Crusader Kings / Stellaris vein, kept apart from Breachline, and wants to find its files themselves. Earlier sessions scattered it over `Games/RTS`, `Games/RTS-*`, `Games/hearth-*`, `~/.rts-serve` and `~/rts-work` (92 GB of clones, which the creator deleted on 2026-12-12).

**How to apply:**
- Never create folders for this game outside `Hearth/`. Session clones go in `Hearth/work/<name>`, and you delete them when the work is pushed.
- Worktree sessions of the Breachline repo can't use Write or Edit under `Games/` (a hook guards the base checkout). Use the shell for files in `Hearth/`, or start RTS sessions with `Hearth/game` as their folder.
- Never pull, merge or commit in `Hearth/archive/old-checkout-nov20` (the creator's rule from 2026-11-20 for the old `Games/RTS`).
- The version the creator plays (build 80c5a05) is the branch `codex/raider-interception`, not `main`; main lacks its town walls code. Backed up on GitHub 2026-12-14. Settle which is the real line before building on `main`.
- The game is already online at https://jjpwner89.github.io/RTS/ (branch `gh-pages`, Dec 3, published during the Codex week). It lacks the road interception work. Updating it is publishing, so ask first.
- The setting may become Breachline's world; the user will decide later. See [[breachline-project]].
