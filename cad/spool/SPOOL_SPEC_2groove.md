# Spool spec, two grooves (fallback, Dec 20 2026)

Kept in case the thumb does not reopen on its own. The current preference is one groove: see SPOOL_SPEC_1groove.md.

![Section](spool_section_2groove.svg)

One aluminum spool, bolted to a 25T 20 mm disc horn on the DS3235SG 270°. Two grooves wound in opposite directions: the **close** line (flexes the thumb) and the **open** line (pulls it back straight). As the servo turns, one winds in while the other pays out.

## Design numbers
| Item | Value | Basis |
|---|---|---|
| Effective radius, both grooves | 15 mm to line centre | Travel ceiling about 70 mm (2x the stock thumb) |
| Travel | 63 mm at 240°, 71 mm at 270° | $L = r\theta$ |
| Stall tension | about 185 to 220 N (lower if the servo is rated high) | $T = \tau/r$, 2.8 to 3.3 N·m at 7.0 V |
| Wraps | under 1 per groove | $2\pi \times 15 = 94$ mm > 71 mm |
| Line | braid, about 0.5 mm, at least 80 lb rated | Line must not be the weak link (current 30 lb line is about 133 N) |

## Dimensions (mm)
| Feature | Size | Tolerance | Note |
|---|---|---|---|
| Flange OD | Ø34.0 | ±0.2 | Needs ≥35 mm bar. 1.25" (31.75) is too small; 1.5" (38.1) works |
| Groove root | Ø29.5 | ±0.05 | Sets r_eff. Smooth finish, radius the groove edges |
| Groove width | 2.5 | +0.2 / 0 | Flat bottom; a 2.5 mm grooving or parting tool cuts it in one plunge |
| Axial stack from horn face | 2.5 flange, 2.5 close groove, 2.0 flange, 2.5 open groove, 1.5 flange | ±0.1 | 11.0 overall |
| Through bore | Ø6.5 | ±0.1 | Access to the horn's centre screw |
| Horn pocket (horn side) | Ø20.1 x 1.0 deep | Ø = horn OD +0.05/+0.10 | Centres the spool on the horn. **Measure the horn first** |
| Bolt holes | 4x Ø3.4 thru on Ø14 BC | transfer from horn | BC not verified. Use the real horn as the drill template |
| Counterbores (outer face) | 4x Ø6.0 x 3.2 deep | | M3 x 10 socket heads sit flush; leaves 0.75 mm wall to the bore |
| Line anchors | 2x Ø1.5, radial from each groove floor into the bore | | Knot or crimp inside the bore. Countersink lightly so the edge can't cut the line |

The two faces must be parallel within about 0.05 mm, or the spool wobbles on the horn.

## Measure before cutting
1. Horn OD and thickness, bolt circle, and whether the centre screw head stands proud of the horn face.
2. Depth of the horn's threaded holes, to confirm M3 x 10 engages at least 2 mm.
3. How far the horn's centre screw head stands above the horn face. It must be at most 2.0 mm, or it covers the anchor hole and leaves no room for the knot.
4. Diameter of the line actually bought. If it's not about 0.5 mm, change the groove root so that root/2 + line/2 = 15.

## Order of work
**Lathe (Argyle, Jan 4 to 7):**
1. Face, turn OD to Ø34.0 over about 15 mm.
2. Centre drill, drill and bore Ø6.5 through.
3. Bore the horn pocket on this face (Ø20.1 x 1.0).
4. Cut the two grooves to Ø29.5, then break all edges.
5. Part off at 11.3, flip into soft jaws or a collet, face to 11.0.

**Drill press (Argyle or McGill):**
6. Seat the horn in the pocket, clamp, and spot all 4 holes through it. Drill Ø3.4, counterbore Ø6.0 x 3.2 from the outer face.
7. Drill the two Ø1.5 anchor holes, each **midway between two bolt holes (45°)**. Within about 32° of a bolt they break into its hole or counterbore. Which of the four 45° positions to use depends on the line guide layout.

**Stock:** about 35 mm of bar per spool including chuck grip and parting. Ask for 80 to 100 mm so you can make a second one if the first goes wrong.

## Open
- Line guide: the close line leaves the bottom tangent and the open line leaves the top tangent, both toward the wrist. This sets the anchor clocking.
- The open line needs give (an elastic section, or the knurled tensioner) because its travel won't match the close line exactly through the flexures.
- Tensioner thumbscrew drawing.
