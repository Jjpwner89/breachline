---
name: rts-core-loop
description: "The RTS's core loop, pillars and look target as the creator stated them on 2026-11-30; and never argue design from the game's name, which they dislike"
metadata:
  node_type: memory
  type: project
  originSessionId: 24c3b7bf-f5d4-49d0-bd6c-0fe586374566
  modified: 2026-11-30T16:11:41.103Z
---

On 2026-11-30 the creator corrected my draft one-page design for the RTS. The page is `ONE_PAGE.md` at the RTS repo root; read it before any design work.

- **Core loop, their words:** "develop economy to strengthen army to face new threat. New threat, unlocks new capabilities, which allow you to do new economy upgrade for new capability to face new bigger threat throughout the game." Supply chains are the route to power (barracks and swords, then leather, then the armoury chain and mail for men-at-arms and knights, then vassals, mages, captains). "A soldier is a worker taken from work" is "a huge loop, major feature, but not a core loop"; population is "just one core... the most important resource".
- **Loss and revenge:** "that feeling of loss and then that feeling of revenge"; "the cresting and the breaking of the waves". A house should take an undefended place while your host is away; "I actually have to send the relief army". You can lose a war without being destroyed (as in Crusader Kings). The houses must be strong enough and must not "immediately roll over upon first loss".
- **Unlocks must feel significant:** first knights, first veterans, first men-at-arms.
- **Decided and built (2026-11-30, main 28d88d6):** the household guard is raised only at the seat and armed from your own racks in the armour you pick, like arming the ban ("that way you get strong veterans but still need econ loop to get troops that strong"); a hired company marches to you from where it waits ("i like the mercenary units marching out to you"). They want to have to garrison the periphery.
- **Built to be tried by play, not yet judged (2026-11-30, main a367c4a):** a new campaign begins with 32 villagers and nobody under arms (the old lord's retinue of twenty swordsmen is gone), the first outlaw band a little smaller and the second at 16 to 18 minutes, so the first men are armed with weapons the village made. Their condition: "we don't want the game to be too punishing early". Ask for their read before tuning further.
- **Look target:** Crusader Kings 3's interface (clean, clear where attention goes, key numbers top right, character bottom left, built of "real things") and Total War's (Rome, Shogun 2). They find ours "kind of flat" and "not very clean".
- **The name:** "please never reference the name of the game when we're talking about design decisions. I don't actually like the name of the game." Do not justify a design choice from the name "Hearth and Host", and do not treat the name as settled.

- **Feature freeze (creator, 2026-11-30):** "I'm calling a feature freeze." Nothing new is built; the work is finishing what exists (the RTS repo's `KNOWN_ISSUES.md`). They also said yes to: treating the houses' growth as a curve to hit ("a high priority once I play next", from their run log), more ceremony when a goal is hit, and interface mock-ups before building ("should be kind of standard"). They will not watch someone else play. An early goal should tell the player to kit out ten spearmen before the second raid.
- **Art exists:** Codex made 11 lord portraits and 54 family portraits, in the game. Only common-born people (captains, mages, sellswords) show initials. Check `assets/art` before saying art is missing.

- **The court (creator, 2026-11-30):** no two ways of doing the same thing, but real freedom. One "send a gift"; hostages and wards merged into the ward; a stick for a turning vassal (demand a ward, take back a grant); no Crusader Kings plot system ("you don't need"); other lords' friendships and rivalries exist and can be looked up but stay out of the player's log. The opening is **25 villagers** ("I meant the 25-person start"; "you're not gonna lose your village no matter what, but it's gonna be hard"). They like to choose from A, B and C options, shown full size with a toggle and real detail, not small stacked sketches. The agreed work list is in the RTS repo's `KNOWN_ISSUES.md`.

**Why:** the creator wants design driven by the loop and the feeling, stated explicitly, after the 2026-11-30 audit ([[game-build-playbook]]).

**How to apply:** test any proposed feature or balance change against the loop and the three pillars in ONE_PAGE.md. Related: [[rts-north-star]], [[rts-roadmap]], [[rts-keep-it-simple-and-tense]].
