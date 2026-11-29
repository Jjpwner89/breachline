# Screen tour, `main` at 8965e1e (1366x768, PNG)

All 18 reached. Test worlds are on the front page (shown with `?dev`), or add the address `world.html?test=<name>`. Each opens on charter cards (not in Magic): take any, then pause (Space). "Realm" means the Tab key or the Realm button.

| File | What it is | How to get there |
|---|---|---|
| 01-people-your-house.png | Your house on the People tab | **duke** → Realm → People |
| 02-person-card-opinions.png | A vassal's card, with their reasons | **duke** → Realm → People → Sir Edmund Crane (names can differ) |
| 03-family-and-marriage.png | Your family after arranging a match | **duke** → Realm → People → your sister → "Find a match (150 gold)" |
| 03b-marriage-offer-card.png | A house offers your sister marriage | **king** → run at 4x about 3 minutes; the offer arrives by itself |
| 04-your-lord-sheet.png | Your lord's four skills and honours | **duke** → Realm → Realm tab → scroll to the bottom, "Your lord" |
| 05-honours-tree-lord.png | Honours tree for your lord | from 04 → "Honours 2 of 4" |
| 06-honours-tree-captain.png | Honours tree for a captain | **duke** → Realm → People → Gunnora Brand → "Honours" |
| 07-court-feast.png | Holding a feast for your court | **duke** → Realm → People → "Hold a feast" |
| 07b-council-seats.png | Your council's three seats | **duke** → Realm → Council |
| 07c-court-actions-on-a-lord.png | A house's lord and your actions | **duke** → on the map's right panel, click Lady Rohese Wyndham |
| 08-succession-heir-card.png | Your lord dies; the heir succeeds | **king**; the death was forced from the console (`game.world.lordDies(0,'age')`) |
| 09-named-villager-card.png | A villager the realm remembers | load `tools/fixtures/save-v2-8.json` with "Load a save from a file" → enter Cranholm Castle → click the villager (only two there are named; hard to find by eye) |
| 10-academy-training.png | The Academy with a mage training | **wyrdstone** → build the Academy in Ashford → wait 2 to 3 minutes → click it. For the picture the stone and building goods were given from the console |
| 11-mage-card-school-and-picks.png | A wizard's page, picks and forms | **magic** → Realm → People → "Your mages" → Osbert. The level and the 99 Firebolt casts were given from the console |
| 11b-mage-spell-picks.png | The same page, scrolled to spells | from 11, scroll down |
| 12-muster-with-mages.png | Muster sheet with mages ticked | **magic** → "Muster a host" → at Ashford → ▸ beside "Mages" |
| 13-odds-card-with-mages.png | Odds card counting both sides' mages | **magic**; two hosts with mages were placed from the console so they would meet |
| 14-crown-claim-and-deeds.png | Claim to the crown, house by house | **duke** → Realm → Realm tab (top left) |
| 15-trial-of-arms.png | Challenge a house to the field | from 14 → "Meet them in the field" |
| 16-homeland-map-jarl-card.png | The north's holds, one jarl's card | **homeland** → pan north past the Gate → click Skarmark Fell |
| 17-winter-throne-end-card.png | The war won: the end card | **throne** → click the Winter Throne → "Attack" → "Storm it" → Begin. The defenders were struck down from the console |
| 18-battle-mages-spell-bar.png | Field battle, three mages' spell bar | as 13 → "Fight it" → Begin → select the three mage cards (Shift-click) → "Spells ▸" if shown |

## Looked broken on the way
- **People tab, a vassal's card:** the Dues and Levies − / + buttons stack down the middle of the page instead of sitting in a row (see 02).
- **Magic world:** the Academy reads "Mages: 8 of 5 · Your cities can keep no more", more mages than the cap, and trains nobody.
- Your lord's card on the People tab shows no skills; they are only at the bottom of the Realm tab (04).
- A woman captain's honours tree says "His host marches…" under a footer that says "she" (06).
- The attack card still says "held by the norrhold host" in lower case.
