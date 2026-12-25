# Third Thumb: Project State
Last updated: Dec 25 2026

This file is the source of truth for the project. At the end of a working session, ask Claude to rewrite it with the changes folded in and commit it to this repo.

## What it is
A wearable robotic third thumb with EMG control and tendon drive: a servo winds a line onto a spool, and the line pulls a flexible TPU thumb closed. Built by Brendan and Magnus, both McGill Mechanical. The base design is the HexDigit repo (https://github.com/c1ph3r-fsocitey/HexDigit-EMG-Controlled-Wearable-Third-Thumb), inspired by Dani Clode's Third Thumb. The goal is to redesign it into our own device, not just rebuild the repo.

Targets: hold an apple and support real weight; no false triggering while walking; clean wiring; modular, replaceable parts.

## Roles (informal)
- Brendan: CAD and mechanical, everything around the spool, and the lathe work.
- Magnus: most of the electronics (EMG, power, wiring).

## Where things stand
- Stock HexDigit thumb printed unmodified in TPU, as a demo. Measurement only.
- Measured line travel on the stock thumb: about 33 to 35 mm (rough setup).
- Non-finger parts in TPU didn't hold up. They'll be reprinted rigid (material not chosen). The finger will be redesigned for printability.
- Locations over the break: Brendan in Vancouver after his Dec 22 exam, leaving the morning of Jan 8. Magnus in Winnipeg, with a Bambu P2S. McGill Robotics printers (A1 mini, X1 Carbon) are in Montreal.
- Shared raw notes: Google Doc "Project overview" in the "Third thumb" Drive folder. Raw notes only; this file wins.

## Decided
- **Redesign the thumb, larger.** The tip closes forward into the palm instead of curling to the side, and must be big enough to reach across.
- **Servo and spool on top of the forearm, on one plate with the electronics.** Servo on its side, shaft across the forearm, spool standing on edge, line leaving the bottom of the spool tangentially toward the wrist. A cradle or plate slot holds the servo, with a shroud over the spool.
- **Two lathe-machined aluminum parts:** the spool and a knurled thumbscrew line tensioner. Everything else is printed.
- **The thumb itself stays TPU** (flexure hinges).
- **Servo: DSSERVO DS3235SG, 270° version (7.4 V coreless).** Stemedu 2-pack ordered Dec 20 to Vancouver, along with 25T 20 mm aluminum disc horns (4x M3 threaded, arriving Dec 23), a servo tester, a 4xAA holder and NiMH AAs. Buy M3 socket head bolts (8, 10, 12 mm) and a 2.5 mm hex key at a Vancouver hardware store.
  - Stall torque about 29 to 34 kg·cm (2.8 to 3.3 N·m) at the planned 7.0 V buck, depending on revision. Datasheets disagree; check the label.
  - 270° needs 500 to 2500 µs pulses. The Arduino Servo default (544 to 2400 µs) loses about 10°. Set the range explicitly.
  - No primary-source drawing for tab spacing, ear height or shaft offset. Measure on arrival.
  - Horn bolt circle is likely 14 mm diameter. Transfer holes from the real horn, not the listing.

## Spool (drafts in cad/spool/)
- **One groove is the current preference** (SPOOL_SPEC_1groove.md, 7.5 mm wide). The printed thumb reopens on its own with one line in a hand test (Dec 25). Not yet tested with servo or sleeve friction. Fallback if it won't fully reopen: an elastic along the back of the thumb. The two-groove antagonist version (SPOOL_SPEC_2groove.md, 11 mm) is kept but not planned; its opening line also had about 30 mm of slack at full close.
- Effective radius 15 mm. Design max travel about 70 mm (2x stock, covers the base joint). That gives 63 mm at 240° and 71 mm at 270°, 185 to 220 N stall tension. Under one wrap. Limit rotation in code for less travel. Grip is tuned in the printed thumb (tendon moment arm at each joint), not on the spool.
- Ø34 flanges, Ø29.5 groove root, Ø6.5 bore. Horn pocket (Ø20.1 x 1.0), bolt circle and bolt length stay provisional until the horn is measured. **Needs ≥35 mm bar** (1.5" works; 1.25" is too small).
- **Line must not be the weak link.** Current Red Wolf 30 lb (about 133 N) is below stall tension. Get braid rated at least 80 lb.

## Critical path: lathe time, early January (Jan 4 to 7)
- Shop: Argyle Secondary, North Vancouver, supervised by Bryan Taylor (by text). Any day Jan 4 to 7 works. He doesn't know what bar stock the shop has; Edgar would know better. Bring your own ≥35 mm bar if unsure.
- Brendan is rusty and wants a refresher. He'll bring finished drawings and pay for stock.
- Next: measure the servo and horn when they arrive and finalize the spool drawing. Draw the line guide and the tensioner.

## Electronics (Magnus; specs drafted, parts not chosen)
- Power: LiPo with XT30 or XT60, fuse, switch and star ground on the main plate. Buck: 9 to 12.6 V in, 7.0 V out (6.8 to 7.2 V adjustable), at least 5 A labelled (3.5 A real continuous), short-circuit and thermal protection.
- EMG: single-channel analog, 0 to 5 V output, 5 V supply, 3 snap electrodes, input impedance at least 1 GΩ, stated (ideally adjustable) gain. Dry electrodes on a band are being considered.
- Strain relief so a ripped-off sensor can't tear wires off the board.

## Open questions
- How much line tension the thumb actually needs to hold an apple.
- How the thumb attaches to the hand.
- Tensioner design.
- Rigid material for the non-finger parts.
- Microcontroller, and how to turn EMG into reliable open/close commands without false triggers while walking. Which muscle to read.

## Print lessons (Overture 95A TPU, Bambu printers)
- Standard TPU can't go through the AMS (Bambu's "TPU for AMS" is the only exception). Feed it from the external spool path.
- Settings that improved the finger: nozzle 215°C, max volumetric speed 2.5 mm³/s, outer walls about 25 mm/s, overhang speeds halved, part fan high, "avoid crossing walls" on, finger alone on the plate.
- Stringing at a normal temperature usually means damp filament. Dry it.
- Horizontal tendon holes droop whatever the settings. Make them teardrop-shaped or oversized; clear existing ones with a drill bit.
- Supports bond hard to TPU, so orient parts to need as few as possible.
