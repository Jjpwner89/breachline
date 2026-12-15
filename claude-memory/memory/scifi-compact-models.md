---
name: scifi-compact-models
description: "Sci-fi RTS Terran Compact model rebuild (2026-12-14) - hard-plate kit, side-by-side checks, the creator's taste on armor"
metadata:
  node_type: memory
  type: project
  originSessionId: c1884bdd-ec5b-4913-9ef5-dc0cd159c548
  modified: 2026-12-14T15:12:43.502Z
---

Rebuilding the Terran Compact unit models to art/COMPACT_ART_DIRECTION.md (in the sci-fi rts repo). Order: Powered Rifles, Breacher, Rangefinder, Line Trooper.

- Kit: art/blender/units/compact.py. Plates are convex-hull solids of projected control points (no grid projection: that gave spikes and jagged rims). New recipes are tc_*_v2.py until swapped in; compare.py renders a model beside its concept sheet.
- Creator's taste (2026-12-14): armor should be form-fitting, helmets compact, overall geometry matters far more than rivets or studs.
- Picks (2026-12-14): Powered Rifles = between 01 Powered and Breacher, 01 Powered helmet; 15 F = Rangefinder. Full notes in the art doc.
- Build plates as authored solids (compact.solid / faceted_plate: a flat face, chamfers, a rim on the body), not projected grids or hulls of samples. Review piece by piece (chest and helmet first).

- Standing rule (2026-12-14): before modeling a piece, list its parts as read from the image for the creator to correct; if the reference is too small, angled or covered, flag the piece and the view needed (he can generate a cleaner turnaround).

**Why:** the first models were rejected as untrue to the sheets; the creator reviews each unit side by side before the next.
**How to apply:** show a side-by-side render per unit before moving on; don't export rifle units while another thread is exporting them. See [[scifi-rts-project]].
