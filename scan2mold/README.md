# Scan2Mold

**Take the part. Print the mold.** You have a figure, a spare part or a 3D scan and want to cast it in silicone, resin, wax, plaster or concrete. Scan2Mold splits it, builds the mold with everything it needs to close tight and open again, and saves STL files for an FDM printer.

<p align="center">
  <img src="images/scan2mold-hero.jpg" alt="Scan2Mold: a mold for a demo mug pulled apart, base with core, two sides and funnel" width="90%">
</p>

**Coming soon to the stores.** &nbsp; **[Download the user guide (PDF, 18 pages)](docs/Scan2Mold_User_Guide.pdf)**

> **Important:** Scan2Mold is a hobby tool. It is not intended for food, medical or safety-critical use. You are responsible for choosing the materials and for checking that the mold or box is tight before you pour. The author accepts no liability for molds or casts made with this tool or any resulting damage. Note: For visual mesh estimation only. Not for exact metrology.

| | |
|---|---|
| **Version** | 1.0.0 |
| **Blender** | 4.2 LTS and newer. Tested on Windows in Blender 4.2, 4.3, 5.1, 5.2 LTS and 5.3, Vulkan and OpenGL |
| **Dependencies** | None. Uses only modules bundled with Blender |
| **License** | GPL-3.0-or-later |
| **Family** | Clean a rough scan first with [MeshPharmacy](../meshpharmacy/) |

---

## A mold in three steps

**Split → Mold → Export.**

**1 · Split.** Pick the kind of mold by its picture. The add-on finds the parting plane or axis; you move it until the red is gone.

**2 · Mold.** A shell with a flange or a plain block, a groove for a silicone cord, pins, bolt holes and a funnel, and the shrinkage of your casting material. **Make Mold** works in the background with a progress bar; Esc stops it.

**3 · Export.** The panel says how much material to mix and saves the STL files, 1:1 in millimeters, lying the right way for the printer.

## Kinds of mold

<p align="center">
  <img src="images/scan2mold-kinds.jpg" alt="The list of mold kinds as pictures and a demo column in a mold of four parts" width="80%">
</p>

- **Two parts**, one flat plane
- **Three parts**: 3 × 120°, or one half and two quarters (180 / 90 / 90)
- **Four parts**: 4 × 90°, for a part at least 30 mm across and up to 2000 mm
- **Sides + Base and Core**: for cups, mugs, bells and buckets
- **Silicone Box**: a printed round box to pour a soft mold around the part

## Move the cut until the red is gone

<p align="center">
  <img src="images/scan2mold-split.jpg" alt="The parting planes with their handles and the undercut colors on two demo parts" width="80%">
</p>

The add-on finds a good parting plane, then you drag it with handles in the view or type the numbers. Green comes out of the mold, yellow rubs, red is an undercut. Optional **Taper** opens upright walls so that a stiff cast does not jam.

## Four parts for columns and figures

<p align="center">
  <img src="images/scan2mold-four.jpg" alt="A demo column with its capital, the closed mold of four parts and one quarter" width="80%">
</p>

For a larger part with detail on every side. Every joint has its own cord, and the screws of the flanges, which meet at a right angle, are kept clear of each other.

## Cups, mugs and bells: a base with a core

<p align="center">
  <img src="images/scan2mold-base-core.jpg" alt="A demo mug, the base with its core and one side of the mold" width="80%">
</p>

The base carries a core that goes into the opening, and two to four sides close around it. One ring of cord seals the base all around. The core narrows a little towards its tip so that the cast lets go of it, and it can be hollow to save filament.

## A silicone cord seals the joint

<p align="center">
  <img src="images/scan2mold-cord.jpg" alt="A silicone cord running from the spool through the groove of a demo mold" width="80%">
</p>

The groove takes a 6 or 4 mm cord (1/4 or 5/32 in), or your own size. It is in one side only and its bends do not kink the cord. No cutting and no glue: the same cord serves the next cast.

## Or print a box and pour silicone

<p align="center">
  <img src="images/scan2mold-box.jpg" alt="A demo gear in the printed box, and the two pours of silicone pulled apart" width="80%">
</p>

A round wall in two to four pieces on a flat base, held by screws and pins, or by clips and rubber bands. **Show the Silicone** draws the two pours and says how much each one takes.

## Features

- Round pins, bolt holes for M3 to M8 or #4 to 5/16 in, nut pockets
- Funnel in three standard sizes: print it once, use it for every mold
- Air vents (also added by clicking on the part), slots for a screwdriver, part numbers
- **Explode** slider: see how the mold comes apart, with the cord in its groove and the cord length you need
- Large scans: the view works on a light copy, long steps show a progress bar, Esc stops them
- Shrinkage in percent, for all directions or for each one
- All settings can be saved to a file and loaded again
- Millimeters or inches in the panel and the amounts, with metric or inch bolts and cords (STL files are always in mm)
- Your part is never changed

The mold comes apart along flat planes: a part with deep undercuts needs soft silicone or more parts, and some shapes cannot be cast this way. One mold is made for one body. The add-on is made for parts up to 1000 mm; a larger one is built too, with a note in the panel (a printed mold of four parts stops at 2000 mm). A very large mold can take many minutes and several GB of memory. Pictures show artificial demo models.

---

Part of the [Mirosław Pałucki Blender add-ons](../) family · Documentation © 2026 Mirosław Pałucki, [CC BY-NC-ND 4.0](../LICENSE)
