# Spool spec, one groove (current preference, Dec 25 2026)

![Section](spool_section_1groove.svg)

One aluminum spool, bolted to a 25T 20 mm disc horn on the DS3235SG 270°. A single groove carries the closing line. The printed thumb reopens on its own (Brendan's hand test, Dec 25). Not yet tested with the servo or with PTFE sleeve friction in the line. If it doesn't fully reopen once those are in, add an elastic along the back of the thumb. That needs no re-machining. The two-groove version stays in [SPOOL_SPEC_2groove.md](SPOOL_SPEC_2groove.md) as a fallback.

## Design numbers (unchanged from the two-groove draft)
| Item | Value | Basis |
|---|---|---|
| Effective radius | 15 mm to line centre | Travel ceiling about 70 mm (2x the stock thumb) |
| Travel | 63 mm at 240°, 71 mm at 270° | $L = r\theta$ |
| Stall tension | about 185 to 220 N (lower if the servo is rated high) | $T = \tau/r$, 2.8 to 3.3 N·m at 7.0 V, unverified |
| Wraps | under 1 | $2\pi \times 15 = 94$ mm > 71 mm |
| Line | braid, about 0.5 mm, at least 80 lb rated | Current 30 lb line (about 133 N) is below stall tension |

## Dimensions (mm)
| Feature | Size | Tolerance | Note |
|---|---|---|---|
| Flange OD | Ø34.0 | ±0.2 | Needs ≥35 mm bar. 1.25" (31.75) is too small; 1.5" (38.1) works |
| Groove root | Ø29.5 | ±0.05 | Sets r_eff. Smooth finish, radius the groove edges |
| Groove width | 2.5 | +0.2 / 0 | Flat bottom, one plunge with a 2.5 mm grooving or parting tool |
| Axial stack from horn face | 2.5 flange, 2.5 groove, 2.5 flange | ±0.1 | **7.5 overall** (was 11.0) |
| Through bore | Ø6.5 | ±0.1 | Access to the horn's centre screw |
| Horn pocket (horn side) | Ø20.1 x 1.0 deep | Ø = horn OD +0.05/+0.10 | **Provisional until the horn is measured** |
| Bolt holes | 4x Ø3.4 thru on Ø14 BC | transfer from horn | **Provisional.** BC from the listing, not verified |
| Counterbores (outer face) | 4x Ø6.0 x 3.2 deep | | Leaves 3.3 mm of spool under each bolt head |
| Bolt length | 3.3 + horn thread engagement | | **Provisional.** Likely M3 x 6. M3 x 8 only if the horn's threads are at least 4.7 mm deep and the tip clears the servo case |
| Line anchor | 1x Ø1.5, radial from the groove floor into the bore | | Knot or crimp inside the bore. Lightly countersink so the edge can't cut the line |

The two faces must be parallel within about 0.05 mm, or the spool wobbles on the horn.

## Measure before cutting (servo and horns not here yet)
1. Horn OD and thickness, bolt circle, and whether the centre screw head stands proud of the horn face.
2. Depth of the horn's threaded holes, which sets the bolt length.
3. How far the horn's centre screw head stands above the horn face. It must be at most 2.0 mm, or it covers the anchor hole and leaves no room for the knot.
4. Diameter of the line actually bought. If it's not about 0.5 mm, change the groove root so that root/2 + line/2 = 15.

If the horn hasn't arrived by the lathe day, turn everything except the pocket: leave the horn face flat and bore the pocket in a second setup later. The pocket is a shallow bore, so any lathe works, or drop it and centre on the bolts alone (about ±0.2 mm runout).

## Order of work
**Lathe (Argyle, Jan 4 to 7):**
1. Face, turn OD to Ø34.0 over about 12 mm.
2. Centre drill, drill and bore Ø6.5 through.
3. Bore the horn pocket on this face (Ø20.1 x 1.0).
4. Cut the groove to Ø29.5, then break all edges.
5. Part off at 7.8, flip into soft jaws or a collet, face to 7.5.

**Drill press:**
6. Seat the horn in the pocket, clamp, spot all 4 holes through it. Drill Ø3.4, counterbore Ø6.0 x 3.2 from the outer face.
7. Drill the Ø1.5 anchor hole **midway between two bolt holes (45°)**. It passes at the same depth as the Ø3.4 holes, so within about 32° of a bolt it breaks into that hole; at 45° it leaves 1.2 mm of wall to the counterbores. Set servo zero in code so the line starts with a short wrap at thumb-open.

**Stock:** about 30 mm of bar per spool including grip and parting. Ask for 80 to 100 mm of 1.5" (or ≥35 mm) bar, enough for a spare.

## Open
- Line guide where the line leaves the spool toward the wrist.
- Tensioner thumbscrew drawing.
