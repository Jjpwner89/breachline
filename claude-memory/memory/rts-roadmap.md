---
name: rts-roadmap
description: "RTS version plan; V2 and V3 are already built (as of 2026-12-01), only finishing and release remain (creator, 2026-11-22) — V1 ships online for family; V2 \"Heroes\" puts your character on the map; V3 \"Heroes and Magic\" adds a late-game university and mages; the game is named Hearth and Host"
metadata:
  node_type: memory
  type: project
  originSessionId: 24c3b7bf-f5d4-49d0-bd6c-0fe586374566
  modified: 2026-11-23T05:57:28.067Z
---

The creator's plan, 2026-11-22:

- **V1, the current work:** finish the game we have to "pretty complete". Think Age of Empires plus Total War plus Crusader Kings, as far as it goes. Then ship it online so the creator's sister can play. **The game is named "Hearth and Host"** (creator, 2026-11-23). Code, storage keys and the repo keep "RTS". The sister plays on a laptop (mouse or trackpad), so touch controls are out of scope for V1 (creator, 2026-11-23). Publishing to Pages waits on the creator's go at "V1 done". Credits name third-party assets only; no note about how the painted art was made ("i dont want a disclaimer on the page, that's weird", 2026-11-23).
- **V2, subtitle "Heroes":** the same game, but your character is a real unit on the map, CK2/Bannerlord-style. It's more personal and relationship-heavy: the house relationships grow into you and other characters.
  - Personal units are stronger, with keybound abilities (rally, inspire, strike fear). This fits the slower, more tactical combat.
  - First magic: wizards as a character type with mana abilities (fireballs, big flashy damage).
  - Not ruled in yet: the creator trailed off on "the ability for you to dot at".
- **V3, "Heroes and Magic":** a tier beyond knights. A late-game university or mage academy that needs a real city to build, and lots of gold, maybe a new resource. It trains mages as hard-won super-troops.
  - It answers Norhold's huge armies, which may bring frost giants.
  - The setting grows more magical as you grow stronger, opening up Warhammer and Total War-style fantasy.

**Status (checked 2026-12-01): V2 and V3 are BUILT**, including the V3-7 honours tree (commits 5ef0e27..4912280), court, succession, mages and the Norrhold homeland. What remains is finishing and releasing the whole game: playtest fixes, balance, an unseen-screens pass, then the creator's "V1 done" to publish. Nothing past V3 is planned without their go.

**Why:** knights are the top of the ladder today; each version adds a rung above.

**How to apply:**
- Keep V1 grounded and finish it before starting V2 or V3 work.
- Don't build magic or heroes into V1.
- Design V1 systems (characters, relationships, unit tiers) so V2 and V3 can extend them rather than replace them.

Related: [[rts-north-star]], [[rts-project]].

**V2 and V3 were designed with the creator on 2026-11-28.** The decisions are in `V2_V3_DESIGN.md` and the plan for building them in `V2_V3_BUILD_PLAN.md`, both in the RTS repo; they replace the sketch above where they differ. In short:
- V2: one character record; families of about six with fast-growing children and slow ageing; opinions with three ties; passive presence only in battle; the lord can die rarely (last of his unit to fall; capture and ransom are usual) and an heir carries on with no automatic rebellion; a light lord's sheet (command, stewardship, diplomacy, prowess); the lord's presence is a bonus, never required; no magic.
- V3: wyrdstone (only to build the Academy and make mages); mages are single named units from Duke, about 10 in a great city and 30 at the limit; a basic bolt plus active spells (the game's only active abilities), autocast with group casting; Cleric at the Cathedral, Wizard at the Observatory, Sorcerer at the Conclave; spell upgrades come from use, one of Potent, Wide or Swift; the campaign ends in Norrhold's homeland (war camps, jarldoms, the Winter Throne; jarls can't be turned; a plain victory).
- Opus and Sonnet build it, one spec at a time.
- **Phases overlap where they can** (creator, 2026-11-28, later the same day): "if there are things that can be done in parallel, then those things should be started. if it is waiting on another pass from an earlier version we can wait. specs especially... i dont feel the need to not make progress on something while were waiting on sonnet to qc unless we have to". So V2 and V3 specs, asset hunts and art briefs start without waiting for V1 to be declared done; a build waits only when it truly stands on an earlier pass (the V2 character record waits for V1's fix round). The creator asked whether everything could be done in two or three 5-hour windows. Publishing to Pages still waits for their "V1 done".
- **Decided later on 2026-11-28** (also in `V2_V3_DESIGN.md`): the eldest child inherits, son or daughter alike; lesser matches allowed; several lords per battle; upgrades for lords and captains are NOT in V2 ("no upgrades for lords until v3"): they are V3-7 in the build plan, "probably as a tree", passive ("more like earlier total wars where it is buffs to units and governance, not like active abilities bc those are not actually that fun to me") and distinct from spells "because wizard-lords should be possible". The creator does not find active abilities fun: keep them to mages' spells.
- **Ideas past V3 are set aside** (creator, 2026-11-29): "we'll mostly leave all the new ideas aside. I think we have a lot of ideas in the game currently." Of choose your house, unlocks across campaigns, dynasty legacy and a reign page, they like "beat a house and be able to play it" most, with one condition: "I don't want someone to start like super strong just because they beat a house and like kind of skip the beginning of the game because I do like that part." Don't build or spec any of it without their go.
- **The name is not liked** (creator, 2026-11-30): "I don't actually like the name of the game", and never reference it when discussing design decisions. Treat "Hearth and Host" as a working name only; see [[rts-core-loop]].
