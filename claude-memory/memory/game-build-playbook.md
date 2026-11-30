---
name: game-build-playbook
description: How to run a game project with the creator after the 2026-11-30 process audit; read GAME_BUILD_PLAYBOOK.md before starting or widening any game
metadata:
  node_type: memory
  type: feedback
  originSessionId: 24c3b7bf-f5d4-49d0-bd6c-0fe586374566
  modified: 2026-11-30T15:16:31.060Z
---

The creator asked for a process audit on 2026-11-30 after the RTS push: "I want this to be a more repeatable, higher quality, higher efficiency process going forward, so that the next time I have an idea I want to turn into a video game, we can do it faster, better, cheaper." Their complaints, in their words: "it didn't feel as fast and as effective as it could have been"; "the amount of times I left my computer running for hours on end, and I come back and it like less has happened than I expected"; "we've opened dozens of threads... maybe overkill"; "your game design decisions were like pretty poor... interfaces have been kind of flat and stale"; they want "wow moments" (rising tension resolved by the player's skill and planning) designed on purpose, and expert practice used rather than "naively building video games".

The audit and the playbook are in `GAME_BUILD_PLAYBOOK.md` at the root of the Games repo (written on branch claude/question-thread-4a510c). Its core, as I (Claude) concluded and proposed; the creator had not yet confirmed it when this was saved:

- Play before specifying: a practice ground in the creator's hands first, short notes after.
- Test the rules headless in text with scripted players; screenshots only for looks.
- One main session; at most three writers on separate files; no relay orchestrator, no idle scheduled check-ins.
- One page before code: fantasy, three pillars, the clock, three moments to retell, what is out, a look target.
- A feel and look pass in every stage.

**Why:** eight days produced 67,000 lines but also about 60 sessions, 400,000 words of documents and 1,270 tester screenshots, and the creator found the real magic problems in twenty minutes of play.

**How to apply:** read the playbook before starting a new game or a new phase of an existing one, and before starting more than one extra session. Related: [[rts-token-economy]], [[rts-batch-then-check]], [[rts-scenarios-for-the-creator]], [[rts-build-process]].
