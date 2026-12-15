---
name: scifi-reference-pipeline
description: Sci-fi RTS armor is built from orthographic reference sheets with refshell/refpanel/refmatch and self-checked by score before the creator sees it (2026-12-14)
metadata:
  node_type: memory
  type: project
  originSessionId: 05367824-dc85-4686-a923-6fe149ac00ca
  modified: 2026-12-14T17:56:29.858Z
---

The creator was frustrated that modeling passes missed geometry obvious in the reference pictures and burned usage on passes with known errors. He declined fal and any image-to-3D service. On 2026-12-14 a reference pipeline went into `Games/sci-fi rts/art/blender` (commit 4a76504, local): `refimg.py` (outlines, scores, overlays, grid crops; no extra packages, Blender's numpy), `refshell.py` (views placed in the world, surface fitted to the outlines, pixel -> surface point), `refpanel.py` (plates cut at corners picked on the pictures; dark liner), `refmatch.py` (renders from each reference camera: overlay, seam check, IoU and mm scores). Worked example: `units/tc_e1_helmet.py`, the Powered Rifles helmet (outline overlap 0.95 to 0.97 in all four views). README section "Built from a reference sheet" has the how-to.

**Why:** he wants to use reference images and never be shown a pass with obvious errors.

**How to apply:** for any armor piece with a reference sheet (boots next), write a recipe like tc_e1_helmet.py, run refmatch, read the seam check and the shaded render view by view, fix, and only then show him reference | model | overlay with the numbers. Pick corners on the view that sees them face-on (front-view picks near the outline land far back; use two-view picks). AI reference sheets disagree between views; say which view the recipe sides with. Open question raised with him: the sheet's helmet is about 10% of figure height, ours about 15% because it is fitted over the base head. See [[scifi-compact-models]], [[scifi-rts-project]].
