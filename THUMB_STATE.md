# Third Thumb: Project State
Last updated: Dec 19 2026

This file is the source of truth for the project. At the end of a working session, ask Claude to rewrite it with the changes folded in, then replace the old copy in project knowledge.

## What it is
A wearable robotic third thumb with EMG control and tendon drive: a servo winds a line onto a spool, and the line pulls a flexible TPU thumb closed. Built by Brendan and Magnus, both McGill Mechanical. The base design is the HexDigit repo (https://github.com/c1ph3r-fsocitey/HexDigit-EMG-Controlled-Wearable-Third-Thumb), inspired by Dani Clode's Third Thumb. The goal is to redesign it into our own device, not just rebuild the repo.

## Roles (informal)
- Brendan: CAD and mechanical, everything around the spool, and the lathe work.
- Magnus: most of the electronics; currently looking into EMG and electronics hardware.

## Where things stand
- Stock HexDigit thumb printed unmodified in TPU, as a demo. Prototype quality, used for measurement only.
- Measured line travel on the stock thumb: about 33 to 35 mm. The measurement setup was rough. An earlier estimate of about 30 mm was low.
- Non-finger parts printed in TPU didn't hold up well. Next step: reprint them in a rigid material (not chosen yet).
- Finger reprint with adjusted settings was only slightly better. The finger will be redesigned for printability.
- Locations over the break: Brendan in Vancouver after his Dec 22 exam. Magnus in Winnipeg, with a Bambu P2S. McGill Robotics printers (A1 mini, X1 Carbon) are in Montreal.
- Shared raw notes: Word doc "2nd thumb!" on Magnus's McGill OneDrive.

## Decided
- **Redesign the thumb, larger.** The tip should close forward into the palm instead of curling to the side, and it has to be big enough to actually reach across. The holder gets reoriented to match.
- **Spool on top of the forearm,** lying parallel to its outer top surface, not off to the side as in HexDigit. Reason: a lower, cleaner profile.
- **Low-profile electronics,** which means looking for a flatter servo.
- **Two lathe-machined aluminum parts:** the spool and a knurled thumbscrew line tensioner. Everything else is printed. Reason: real machined parts in the build.
- **The thumb itself stays TPU,** because it bends through flexure hinges, and a rigid material would defeat them.

## Critical path: lathe time, early January (Jan 4-7)
- Shop: Brendan's former high school (Argyle), supervised by Bryan Taylor. Taylor has confirmed. Exact days are not set yet.
  - Still to ask Taylor: which days, and what aluminum round stock sizes the shop carries.
  - Brendan is rusty on the lathe and wants a quick refresher. He'll bring drawings and pay for the stock.
- Order of work:
  1. Choose the servo.
  2. That fixes the metal horn, whose spline and bolt pattern set the spool's bore and holes.
  3. Order both before holiday shipping slows down.
  4. Draw the spool and tensioner.
- **Open conflict:** the spool has to be sized before the redesigned thumb exists, so its required travel is unknown, and a bigger thumb likely needs more than 33-35 mm.
  - Travel = spool radius x servo rotation, and rotation can be limited in code later. So the spool only has to be large enough for the maximum plausible travel.
  - Tradeoff: line tension = servo torque / spool radius. A bigger spool gives more travel but less pull for the same servo. This is the real decision behind the servo and spool choice.

## Servo: OPEN
- Candidates considered so far (neither chosen):
  - MG995, the repo's servo.
  - An SPT4420LV-type low-profile servo: 20 kg·cm, 25T spline, about $32 from GOUP RC on Amazon.ca, paired with a 25T aluminum disc horn (20 mm, 4x M3). Specs came from search previews and need verifying on the actual listing.
- Selection depends on the tension the thumb needs to grip, and on the spool radius. Servos are rated in torque, not force.

## Open questions
Mechanical:
- How much line tension the thumb needs to hold objects.
- Flatter servo options.
- How the thumb attaches to the hand.
- Spool sizing against the unknown travel of the redesign (see the conflict above).
- Which rigid material for the non-finger parts.

Electronics (Magnus investigating; hardware undecided):
- How the servo connects to the board (PWM, UART, other).
- How the EMG sensor sends data to the board.
- How to turn the EMG signal into reliable open/close commands.
- What code and language are needed.
- Which muscle to read from, and how to avoid false triggering.

## Print lessons (Overture 95A TPU, Bambu printers)
- Standard TPU can't go through the AMS (Bambu's "TPU for AMS" is the only exception). Feed it from the external spool path.
- Settings that improved the finger: nozzle 215°C, max volumetric speed 2.5 mm³/s, outer walls about 25 mm/s, overhang speeds halved, part fan high, "avoid crossing walls" on, finger alone on the plate.
- Stringing at a normal temperature usually means the spool is damp. Dry it.
- Horizontal tendon holes droop whatever the settings. In the redesign, make them teardrop-shaped or oversized. On existing prints, clear them with a drill bit.
- Supports bond hard to TPU, so orient parts to need as few as possible.
