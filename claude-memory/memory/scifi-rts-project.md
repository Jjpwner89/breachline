---
name: scifi-rts-project
description: The new sci-fi squad RTS (started 2026-12-12) lives in Games/sci-fi rts as its own git repo; read its CLAUDE.md and ONE_PAGE.md first
metadata:
  type: project
---

Started 2026-12-12 from the creator's ideation doc ("Sci-fi RTS ideation session"): a serious, Dune-toned squad RTS where elite squads are steered by hand and massed divisions take broad orders; depth goes into combat, not economy. It follows Hearth and Host, whose combat felt sterile and battles ended too fast. The creator asked for "a new subfolder called sci-fi rts".

**Where:** `/Users/dpuser/Documents/Claude/Games/sci-fi rts`, its own git repo (no GitHub remote yet), ignored by the Breachline repo via `.git/info/exclude`. Worktree sessions can't edit the main Games checkout (a hook blocks it), so clone it into the worktree and `git push origin HEAD:main`; the folder has `receive.denyCurrentBranch updateInstead`.

**State (2026-12-12, end of day one):** ONE_PAGE.md, DECISIONS.md (the creator's rulings), RESEARCH.md, ENGINE_TEST.md, and combat toy 1.1. **Engine: Godot 4** ("Yes, go Godot", 2026-12-12). Rules in `godot/sim/` (GDScript), view `godot/view/main.gd`, text tests `godot/tools/headless.sh`, controls check `--selftest`; the creator plays with `godot/play.sh`. The Three.js toy is frozen in `archive/browser-toy/`. GDScript runs the rules ~13x slower than JS, so past ~1,000 soldiers the rules move to C# (ask before installing the .NET build and SDK). Blender is installed. Next: faction design with the creator, then the first skirmish loop.

**Sonniss (2026-12-12):** the creator wants the bundles. downloads.sonniss.com sits behind a Cloudflare bot check (never get around it); the 2026 Google Drive mirrors hit "quota exceeded"; the 2024 bundle has only that site and a torrent, and this Mac has no torrent client or Homebrew. So the creator downloads in their own browser, or Claude drives their Chrome if they ask.

**How to apply:** read the project's CLAUDE.md before working; follow [[game-build-playbook]] (play before specs, headless text tests, one main session). Run Godot only through `godot/tools/godot.sh` (a script error hangs it forever). The browser pane can't serve from Documents: rsync to the scratchpad and serve the copy. Related: [[rts-project]].
