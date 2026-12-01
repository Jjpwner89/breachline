# RTS handoff (short form, from 2026-11-30)

The long handoff (223 items, about 35,000 words) is in `archive/ORCHESTRATOR_HANDOFF-2026-11.md`. Do not read it unless you need the history of one decision. Read these instead, in this order:

1. `GAME_BUILD_PLAYBOOK.md` (this folder): how we build now, and why.
2. In the game's repository (`~/rts-work/fable`, GitHub `Jjpwner89/RTS`, branch `main`): `ONE_PAGE.md` (what the game is), `KNOWN_ISSUES.md` (everything open, ranked), `HOW_WE_BUILD.md` (rules, section 10 is the gate).
3. Memory notes `rts-core-loop`, `game-build-playbook`, `rts-north-star`.

## State on 2026-11-30

- **Feature freeze** (creator: "I'm calling a feature freeze"). Every system is built. The work left is the interface, ceremony for big moments, the houses keeping pace, and the items in `KNOWN_ISSUES.md`.
- **One session does the work** (this one), in `~/rts-work/fable`. No fleet, no relay, no scheduled check-ins. The about 60 old sessions were archived on 2026-11-30 at the creator's word.
- **The gate:** `python3 tools/headless/run.py gate` before every push; the pre-push hook is on in `~/rts-work/fable`. `--full` adds the in-game checks. `tools/headless` also runs battles and short campaigns in text.
- **The creator's game** is served from `~/.rts-serve/site` on port 8792 (`git archive <commit> | tar -x -C ~/.rts-serve/site`, then write `.served-commit`). Never touch their save; never open their tab.
- **Old specs and plans** are in the game repo's `archive/`; old reports in the notes folder's `archive-2026-11/`.

## Standing rules that still hold

- The creator's rulings in their own words; plain, warm English to them; they/them.
- Any help for the computer players is cleared by the creator first.
- Art: Codex makes 2D only (Claude writes briefs); 3D from free assets or our own code; the creator makes any purchase.
- Nothing is published to Pages until the creator says V1 is done.
- Never argue a design choice from the game's name.
- Show a mock-up or a playable piece before building an interface or writing rules at length.

## Since the short handoff was written (2026-11-30, later)

- Opening is 25 villagers, bands base 5 and 9 (main 6b561e3, served). The agreed work list (court tidy and a stick, test settings cut, five feature quests) is in the game repo's `KNOWN_ISSUES.md`.
- Layout mock-ups: `tools/mockups/screens.html`, served at `http://localhost:8792/tools/mockups/screens.html`; the creator has not picked yet.
- The game server (preview `rts-latest`) went down when the old sessions were archived and was restarted; check it is up before giving the creator a link.
- This conversation is very long (over 600,000 tokens); new build work should start in a fresh session with the playbook and `KNOWN_ISSUES.md`.

## Next, in the creator's order

1. A mock-up of the campaign screen for them to react to.
2. Feature-exploration quests: prepared saves with a short chain of goals that walks one feature (their examples: win round a dangerous vassal who dislikes you; from a lode of wyrdstone to the Academy to a first mage to a schooled one).
3. After their next playthrough: their run log against the houses' curve.

## Interface refresh, where it stands (2026-11-30, evening)

- Fifteen screens are approved to build; twelve more are on the mock-up page under "To decide" and wait for the creator (RTS main 9269b89; `KNOWN_ISSUES.md` section D has both lists). The creator's page is `http://localhost:8792/tools/mockups/screens.html` (copied by hand into `~/.rts-serve/site/tools/mockups/`; the game served there is still 6b561e3).
- Two cards wait for the creator to start: task_ddb5a229 (interface part one: shared parts, campaign, village; Sonnet) and task_b6d90449 (the court and two plots). Run them one at a time.
- Usage at 84% of the week with extra usage off (resets 2026-12-04 22:00Z). The whole refresh will not fit before the reset without extra usage; the creator has been told.
- Later the same evening: all twenty-seven screens approved. Part one (shared parts, campaign, village) is built, checked by the orchestrator (gate --full 626 pass; screens compared by eye) and served on :8792 at e2430ca. It cost about 1% of the week on Sonnet, so the earlier usage worry was wrong. Cards waiting for the creator: parts two (task_d349efb6, battle and front door), three (task_bac292cd, the four doors) and four (task_093c2b42, cards and the keep), which touch different files and may run together; the court card (task_b6d90449) should wait until part three is in. Build notes for these sessions: RTS `tools/mockups/BUILD_NOTES.md`. Icons for people and workers: candidates on the mock-up page, the creator has not picked (orchestrator suggested people A, workers C).
- Night of 2026-11-30: the creator was angry that approved work sat as cards; everything decided is now building. Running sessions (all Sonnet, own clones under `~/rts-work/`): interface parts two (`ui2`, pushed 2374ce5, not yet checked by the orchestrator), three (`ui3`), four (`ui4`); quests (`quests`); court, plots, clean-up, two quests, plus the new succession and ties rulings (`court`); friendly fire and shamans losing Dread (`ff`). Orchestrator fixed the hired company starving on the road (c1d469d, served). Each part must be checked against the mock-ups and the full gate before it is served on :8792 (served now: c1d469d). Open with the creator: the Conclave shape (picture sent), confirming people icon C. Six "first time" paintings are briefed (BRIEFS 10.6) and not made.
