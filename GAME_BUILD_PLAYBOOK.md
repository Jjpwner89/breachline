# How we build games: audit and playbook

Written 2026-11-30 after the first big push on Hearth and Host (the RTS). The creator asked for an audit of our process so the next game is faster, better and cheaper. Part 1 is what our own record shows. Part 2 is what people with better outcomes do. Part 3 is the playbook. Part 4 is what to change on the RTS now.

## 1. What our record shows

Eight working days, 18 to 29 November 2026.

| Measure | Figure |
|---|---|
| Code | 66,700 lines of JavaScript, 1,115 commits |
| Of that, checks that only run inside a browser page | 12,900 lines (19%) |
| Sessions started by the orchestrator | about 60 |
| Specs | 26 files, about 131,000 words |
| Design notes | about 69,000 words |
| Orchestrator handoff | about 35,000 words, 218 items |
| Builder and tester reports | 101, about 163,000 words |
| Screenshots taken by testers | 1,270 |
| Commits that are fixes | 142, about one in eight |
| Times the shared code was broken by a push | 3 |
| Paid extra usage | about $98 |

What went wrong, in order of cost:

1. **We specified before anyone played.** The magic specs ran 11,000 to 13,000 words each and were written, reviewed by a second model, corrected, built and tested. The creator then played a practice ground for twenty minutes and found what mattered (leading a moving target, the walk into range, damage that lands evenly, walls that show no hurt). None of it was in any spec or test report. The practice ground was the best tool of the project and it came last.
2. **We tested through pictures.** Testers drove a hidden browser and read screenshots. A pass took 30 to 60 minutes, cost a great deal, and could not judge feel. The rules code (battles, economy, campaign) has no reference to the screen at all, so it could run as plain code with scripted players. We never set that up; Node is not even installed on the machine. The one headless tool we did build (housesim) gave the best balance evidence we had.
3. **The fleet did not buy speed.** The usage window is fixed. A dozen sessions spend it in an hour or two and then everything waits for the reset, which is why the creator came back to less than expected. Each session re-reads the documents, each hand-off (creator to orchestrator to builder to report and back) loses detail, and builders collided in the same few files.
4. **Paper weight.** About 400,000 words of specs, notes, reports and handoff. Every session pays to read its share on every turn.
5. **Design by ruling.** Where a rule was unclear the orchestrator wrote a rule and built it (the crown, the test worlds, the Conclave) instead of showing a cheap picture or a toy and asking. Each cost a round trip and some trust.
6. **No look target.** Interfaces came out flat because nothing defined what good looks like: no reference screens, no shared style values, no pass for motion and sound.
7. **No automatic gate.** A ten-second load test before each push would have stopped all three breakages.

What worked and stays: the creator's rulings recorded in their own words; build the batch, check once, revise; honest test worlds; housesim; a served build separate from the working code; the practice ground with read-outs; clearing any help for the computer players with the creator first.

## 2. What people with better outcomes do

Evidence is from first-hand write-ups and Anthropic's own guidance, gathered 2026-11-30. Strength is marked.

- **They give the agent a cheap way to check its own work in text.** Tests, logs and state dumps, with a gate the agent runs before it says done. Anthropic's guidance names "no way to check its own work" as the main cause of failed sessions. (Strong.)
- **They keep the rules separate from the drawing and run them headless.** One web RTS built this way ran over 1,200 computer-against-computer matches to tune balance, with replays that play back exactly. (One strong first-hand case in our own genre.)
- **They use screenshots sparingly, after the text checks pass,** and for things only a picture shows (layout, a collision box drawn on screen). (Several first-hand cases.)
- **They do not parallelise coupled work.** One project measured it: three rounds of six parallel agents made things slightly worse; one sequential pass with one owner did more than twice as well. Anthropic says multi-agent systems use many times the tokens of a single thread and suit research better than coding. (First-hand and vendor.)
- **They keep a short written intent and check the result against it,** because agents silently drop items. (First-hand and vendor.)
- **The engine is not the gap.** Nothing found shows a three.js project doing worse than a Godot or Unity one. Godot is liked because its files are text and it has a headless mode. A project with no art assets at all scored as "amateur" on looks by its own measure: good looks come from real assets and a look target, not from the engine or the prompt. (Moderate. The third-person shooter the creator saw was not identified.)
- **They clear context between tasks** and use cheaper models for simple helpers. (Vendor.)

What professional designers do that we skipped (interviews and standard texts; strength varies):

- **Play a crude prototype before writing rules** (Age of Empires was built this way), and narrow the idea until one sentence describes it.
- **One cornerstone.** They Are Billions is built around the horde; the tension comes from that one thing.
- **A clock the player can see coming** (Northgard's winter): rising tension that preparation resolves. This is the "wow moment" the creator described.
- **Interesting decisions** (Sid Meier): a real trade-off, that depends on the situation, and echoes later. Every option needs a reason not to take it (Total War's creative director).
- **Loops that produce stories,** not a pile of one-off content.
- **Feel is a separate pass:** everything the player does answers back with motion, sound and a visible result.
- **Watch a fresh player silently.** Five is enough to find most problems.

## 3. The playbook

**Before any code: one page.** The fantasy in one sentence. Three pillars. The core loop. The clock or pressure. Three moments a player should retell, and which system makes each. What is out. Two or three reference games and five reference screenshots for the look. Nothing gets built that the page does not cover.

**Stage 1, the toy (days).** One session. The core action in a practice ground with read-outs. The creator plays it daily. No specs. Stop when the creator says it is fun, or change the idea.

**Stage 2, the slice.** Fifteen minutes of the real game end to end, at finished quality for that slice: look, motion, sound, one of the three moments landing. This sets the bar for everything after.

**Stage 3, widening.** Add systems one at a time, each as: practice ground first, creator plays, then a half-page note of what was decided, then the build into the game.

**Tools from day one.**
- Rules run headless with a fixed seed. Scripted players. Text reports. This is the main test.
- A gate before every push: load test and the headless run. No push without it.
- Screenshots only for layout and looks, and mostly for the creator, not for agents.
- A practice ground and a screen gallery for the creator at every stage, with numbers they can copy back.

**Sessions.**
- One main session does the work. Helpers inside it for research and for a second opinion.
- A second writer only on a part that shares no files with the first. Never more than three.
- A fresh session per feature. No long-lived orchestrator relaying messages; the creator talks to the session doing the work.
- No scheduled check-ins unless something is running that cannot report back.

**Documents.**
- The one page, a short decisions log in the creator's words, and the working rules file. A budget: a session should be able to read everything it needs in under 5,000 words.
- Specs only after play, and no longer than a page.

**Looks.**
- A look target before any interface: reference screens, a small file of shared style values, and real assets chosen early (bought if the creator wants).
- A feel pass in every stage, not at the end.

**Choosing the stack.** By genre. Many small units on a map: three.js is fine and cheap to host. A character seen close up in a 3D world: use an engine with text-based files and a headless mode. Decide on the one page.

## 4. On the RTS, now

1. Set up the headless run for battles, economy and campaign with scripted players, and the push gate. Roughly a day.
2. Write the one page for this game after the fact: fantasy, pillars, the clock, the three moments. Use it to decide what the remaining work is.
3. A feel and look pass on the first hour against a chosen look target.
4. Replace the long notes with a short current-rules summary for sessions to read.
5. Keep one builder and one tester at most; the creator plays practice grounds and the gallery between batches.

## Sources

- Anthropic, multi-agent research system (2025-06-13); Claude Code best practices (current).
- Simon Willison, Battle Drones and vibe game development (October 2026).
- Claude of Duty (three.js shooter, 2026); Project Aegis dev log (Unity, March 2026); Godot write-ups (2026).
- Mike Simpson on feature-led design (MCV); Sid Meier, Interesting Decisions (GDC 2012); They Are Billions making-of (GamesBeat); Northgard victory states (Game Developer); Bruce Shelley interviews (Game Developer); Schell, The Art of Game Design; Lost Garden, Loops and Arcs.

Not verified by reading in full: several GDC talks (summaries only), token-cost figures for screenshots (secondhand), and anything about the 3D asset generators (vendor material only).
