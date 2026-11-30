---
name: rts-art-preferences
description: RTS 3D art picks so far — complete finished models over modular kits; Quaternius Fantasy RTS buildings liked; scan broad before narrowing
metadata:
  node_type: memory
  type: feedback
  originSessionId: 51969946-6ca2-4365-90c5-592f529ba206
  modified: 2026-11-19T03:47:21.172Z
---

For the RTS's 3D art (2026-11-18), the user preferred Quaternius "Ultimate Fantasy RTS" buildings over modular kits (Quaternius Medieval Village MegaKit, Kenney), because they "feel like more complete assets". They like Quaternius for props and the Quaternius 2018 knight, want gear swappable per unit, and asked for helmets and gear to be refitted to whichever body is chosen. No final pick yet.

**Why:** they want the game to look finished, and they found first-pass asset searches poor (same with an earlier soundtrack hunt).

**How to apply:** when sourcing models, scan broadly first (all styles, free and paid, past page one), then narrow. Favour complete, finished models (ideally with upgrade stages) over kits that have to be assembled. The building list can bend to fit good assets: the game must keep gathering buildings and a layered resource system (raw → refined → finished goods), but the exact workshops (ropemaker, bowyer and so on) are not fixed. The comparison page is the "RTS Model Lineup" artifact. See [[rts-project]].

Checked 2026-11-19: the free (Standard) Quaternius "Modular Character Outfits – Fantasy" has only the peasant and ranger outfits. The knight, noble, king and queen in its preview are in the paid Source version. Its peasant clothes fit a "Regular" body that the free "Universal Base Characters" lacks (that pack has only the muscular "Superhero" bodies, which poke through). Both packs are slimmer and textured, unlike the chunky flat-coloured game people. Don't re-download them hoping for armour.

2026-11-19: the creator turned down Codex's prototype bodies (assets/codex-prototypes/, the asset workshop): keep the Quaternius soldiers and their rig. Since 2026-11-21 Codex does no 3D or animation at all: see [[rts-no-codex-3d]].

**Paying for assets** (creator, 2026-11-28): "i am also willing to pay for some assets... but like default to free, but ya know". So free stays the default; where nothing free fits (frost giants and mages for V3 are the likely cases), list the best paid option with its price and licence and let the creator decide and buy. Claude never buys or signs in. Check the licence allows shipping the raw model files in a public repo and on GitHub Pages, since many store licences forbid that.

**Breachline's assets** (creator, 2026-11-28): the card art is "not super likely to fit here, but worth thinking about", and "the spell effects and sounds and assets might be useful". Checked the same day: `Games/breachline/sfx/` has 95 sounds with a full `CREDITS.md` (mostly CC0, a few CC-BY that need their credit line carried over), including spell sounds in stages (charge, launch, flight, impact, spell) for fire, ice, lightning, holy ("vigil"), plus heal, ward, curse and level-up; `Games/breachline/art/fx/` has 17 painted effect sprites (impact fire, frost, holy, storm, blight; heal, summon, death) made for the creator by Codex. These fit V3's spells directly. The card paintings cannot help with 3D; they might serve as style reference or stand-in portraits for V2 (my view, not the creator's).

**A look at the restricted stores, later** (creator, 2026-11-28): packs from stores whose licences forbid shipping raw files in a public repo (Synty, Unity, Fab, CGTrader and the like) are not ruled out for good. "after a lot of dev work is done" the creator wants "to see what those asset packs look like to see if we want to change our hosting approach to get those in to the game. visual assets can be moved around easier than whole mechanics can be rebuilt." The route if they say yes: a private repo, models packed into the game's own format, hosting on Vercel or similar (the creator named Vercel). So: build mechanics on our own and CC0 models now; when V2 and V3's mechanics are in, run a picture survey of the best paid packs beside our own models for the creator to judge by eye. Do not restructure hosting before they choose. They also noted the animation work has improved.

**Interface look (creator, 2026-11-30):** flat parchment panels "look kind of cheap"; Crusader Kings 3 "looks more expensive" because of shadows and opacity for depth, a little depth on every button, textures that are not flat, better icons and art, and a map left open. Of plain treatments they prefer all-parchment over dark leather frames. Shogun 2: the battle is the hero and the interface feels part of the game. **Check `assets/art/ui` before asking Codex for anything:** a full painted kit (9-slice panels, buttons with states, 57 icons, a portrait frame) was made on 2026-11-19 and had never been wired into the game; `tools/mockups/screens.html` look 4 shows it in use over the live game.

**Icons and alerts (creator, 2026-11-30):** the painted icon set is "too cartoonish... they look like they're for a toy set"; big round counted seals are "pretty ugly". They want "an interface that takes itself more seriously": single-colour ink silhouettes (the game's `assets/icons`), small restrained counted tabs, never cartoon icons or blobs. They like the weight of the painted buttons (hover and pressed art) and want a light click sound on presses.

**Interface rules the creator has set (2026-11-30):** "I don't like when you over explain things. It should be obvious in the interface, not written out for the user": a thing not yet possible is a greyed button with the reason in its tooltip, never a sentence on the panel; detail opens on a click. No frames on what always stands on the screen; a frame only for what was opened; keep the middle clear and the game visible. Start wide (totals first). Two figures that are "this and that" go either side of a flat upright rule, not a slash. They choose from A, B and C at full size with real detail, and like a Before and After switch. Mock-ups live in the RTS repo at `tools/mockups/screens.html`.
