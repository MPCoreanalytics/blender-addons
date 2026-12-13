# DatumPharmacy

**Scan in. Square to X Y Z and zero.** A 3D scan comes out floating somewhere in space: tilted, turned, far from zero. DatumPharmacy puts it on X, Y, Z with all 6 degrees of freedom locked. Use three spheres of known size next to the part (many scans, one click), or click planes, cylinders, lines and points on the part itself (the 3-2-1 method, one scan, no extras).

<p align="center">
  <img src="images/datumpharmacy-hero.jpg" alt="DatumPharmacy: a scanned figurine on X, Y, Z with the sphere fixture next to it" width="80%">
</p>

> **A helper for working with scans, not a measuring tool.** Check the results before you rely on them.

**[Download the user guide (PDF, 10 pages)](docs/DatumPharmacy_User_Guide.pdf)** · **[Gumroad](https://mpcoreanalytics.gumroad.com/l/datumpharmacy)** · **[Superhive](https://superhivemarket.com/creators/mpcoreanalytics)** · **[Video walkthrough](https://www.youtube.com/watch?v=muIkqppXoII)** · **[Short](https://www.youtube.com/shorts/aAr7Gcke8B8)**

| | |
|---|---|
| **Version** | 1.13.1 |
| **Blender** | 4.2 LTS and newer. Tested on Windows in Blender 4.2, 4.3, 5.1, 5.2 LTS and 5.3, Vulkan and OpenGL |
| **Dependencies** | None. Uses only modules bundled with Blender |
| **License** | GPL-3.0-or-later |
| **Family** | Clean the scans first with [MeshPharmacy](../meshpharmacy/) |

---

## Two methods, one simple panel

<p align="center">
  <img src="images/datumpharmacy-before-after.jpg" alt="Before: scan as it comes from the scanner. After: on X, Y, Z" width="80%">
</p>

**1 · 3-2-1 on the part.** A few clicks on a flat face make a plane; also cylinders, circles, lines and points. Step 1 locks 3 directions, step 2 locks 2, step 3 locks 1, and the panel shows when 6 of 6 are locked. Put the zero exactly where you want it, for example the corner of a base.

<p align="center">
  <img src="images/datumpharmacy-3-2-1.jpg" alt="3-2-1: three steps lock six directions" width="80%">
</p>

**2 · Three spheres.** Type the three sphere sizes and click Auto Align. The spheres are found by themselves in the background (Esc stops it, Blender stays usable), each one is checked for size, roundness and coverage, and the scan lands on the spheres' X, Y, Z. Every scan made on the same fixture ends up in the same place.

<p align="center">
  <img src="images/datumpharmacy-spheres.jpg" alt="Three spheres found automatically, every sphere checked" width="80%">
</p>

## A fixture for under $10

A 3D-printed L, three stainless steel spheres (Ø 30, 25 and 20 mm) and three hex bolts. Plain CNC-machined spheres from online shops are enough; no metrology spheres needed. STEP and STL of the fixture come with the add-on. You can also build your own: any rigid holder with three spheres of known, different sizes works. Enter the sizes once and save it as **My Rig**.

<p align="center">
  <img src="images/datumpharmacy-fixture.jpg" alt="Exploded view of the printed L fixture with spheres and bolts" width="80%">
</p>

## Features

- Aligns many scans at once; rotation and translation only, scans keep their real size
- Works on copies: your original scans stay untouched
- Removes the fixture and the table from every scan in one click (scan the empty fixture once)
- Lays aligned scans out in a row, a grid or at your own offsets
- Scanner scale check from the known sphere sizes
- Your own axes: X from sphere A to B, Y toward C, zero on any sphere
- 3 or 4 spheres; millimetres or inches
- Viewport overlay: fitted spheres, centres, axes and fit quality per scan

<p align="center">
  <img src="images/datumpharmacy-many-scans.jpg" alt="Four scans, one X Y Z, laid out in a row" width="80%">
</p>

---

Part of the [Mirosław Pałucki Blender add-ons](../) family · Documentation © 2026 Mirosław Pałucki, [CC BY-NC-ND 4.0](../LICENSE)
