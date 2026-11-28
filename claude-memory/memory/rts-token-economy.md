---
name: rts-token-economy
description: "The creator is on a Pro plan (with credits) — run routine RTS sessions on Sonnet, restart bloated sessions fresh, message only at batch end"
metadata:
  node_type: memory
  type: feedback
  originSessionId: ef6fad51-ab65-46d9-9d31-d37b489e718c
  modified: 2026-11-21T07:03:17.599Z
---

On 2026-11-21 about 15 Opus RTS sessions with 300K+ contexts used 15% of the 5-hour limit in about 8 minutes. The creator said to be more dynamic with model choice: run several sessions on Sonnet and flip one to Opus only if it is really failing. Restart bloated sessions fresh, and stay aware of the token economy. The goals stay the same. Usage credits are on. On 2026-11-21 at about 10:10 EST the creator turned extra usage back on ("you got some extra usage too boss"): be efficient, but do not starve the work.

**Why:** every tool call re-reads a session's whole context, so many big sessions plus chatty cross-session messages burn the plan fast.

**How to apply:**
- Use Sonnet for QC, playtesting, asset scouting and fix-and-polish builders. Keep Opus for the Manager, design-heavy work and hard code (rendering, animation, battles).
- When a session passes about 250K context, have it write a short handoff note and clear itself, then resume it from the note.
- Sessions message only at batch end or when blocked. The Manager sends a digest every 1–2 hours. No acknowledgement-only messages.
- Take screenshots at scale 0.5 or zoomed to a region.
- Don't relay every small update to the creator; batch them.
- Check usage with get_usage.

Current orchestrator state: `/Users/dpuser/Documents/Claude/Games/.claude/worktrees/question-thread-4a510c/ORCHESTRATOR_HANDOFF.md`. Related: [[rts-orchestrator]], [[rts-north-star]].


**Fable push (creator, 2026-11-28):** the creator switched the RTS orchestrator seat to Fable, for ideation and then implementation, so Fable does the heavy thinking and uses most of their usage. Sonnet for routine sessions still stands: "sonnet for routine sessions is fine! i just don't want like 50 opus sessions to eat all my usage." Never fan out a swarm of big-model sessions. The brief is FABLE_BRIEF.md in the question-thread worktree.
The creator added the same day: "you can use opus devs too if you need, but pref sonnet so that we are economical with usage." So Sonnet is the default for build and scout sessions, and Opus is for a build that really needs it.

**Measured on 2026-11-28 (the creator's numbers):** 13 sessions at once (4 Fable builders, 2 Fable reviewers, 7 Sonnet) used about 35% of a 5-hour window in about 15 minutes and hit the limit, stopping every session mid-work. The creator called that "11/10" and asked for "6 or 7 out of 10" for the rest of that window, then "4 or 5" after the next reset: "it is maximum effectiveness time… get the most out of these 5 hours… make sure my fable usage goes to good projects."
**How to apply:**
- At most three or four sessions at a time; start the next wave when one lands.
- Fable is for the orchestrator's own design and review, and at most one small Fable helper (a design critic). Builders are Sonnet with exact specs, including the taste-heavy builds: the orchestrator reviews their tuning.
- Resume a stopped session with a message (it keeps its context and its clone) rather than starting a fresh one.
- Finish and ship what is nearly done before starting anything new, and get a playable build to the creator early.
- Have sessions commit and push after every step, so a limit never strands work.
