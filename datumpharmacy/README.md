# DatumPharmacy

**Line up all your scans in one click.** Put three (or four) reference balls of different sizes next to the part, scan it from every side, import everything, select all, one click: the scans are aligned, the fixture is removed and the parts stand in a neat row. No balls? Use the 3-2-1 method on planes, cylinders, circles, lines or points of the scan.

<p align="center">
  <img src="images/datumpharmacy-hero.jpg" alt="DatumPharmacy: a scan aligned to X, Y, Z using the reference-ball fixture" width="70%">
</p>

> **Not a measuring or inspection tool.** DatumPharmacy is a helper that speeds up work with scans. Calculations and corrections can contain large errors; always check the results yourself.

**[Download the user guide (PDF, 9 pages)](docs/DatumPharmacy_User_Guide.pdf)** · **[Gumroad](https://mpcoreanalytics.gumroad.com)** · **[Superhive](https://superhivemarket.com/creators/mpcoreanalytics)**

| | |
|---|---|
| **Version** | 1.12.3 |
| **Blender** | 4.2 and newer (developed and tested on Windows) |
| **Dependencies** | None. Uses only modules bundled with Blender |
| **License** | GPL-3.0-or-later |
| **Family** | Clean the scans first with [MeshPharmacy](../meshpharmacy/) |

---

## Two methods, one simple panel

**Sphere fixture.** Finds the reference balls automatically (multi-million-triangle scans in seconds, in the background, Esc to stop), or click them in the viewport when a scan is too rough. With 4 balls any 3 visible are enough.

**3-2-1 datum.** Click a plane, a cylinder, a circle, a line or points on the scan and align the part to X, Y, Z and zero: boxes, turned parts, flanges.

## Features

- Aligns many scans at once into one shared frame; rotation and translation only, scans keep their real size
- Works on copies: your original scans stay untouched
- Lays aligned scans out in a row, a grid or at your own offsets
- Checks and corrects the scanner's scale error using the balls
- Scan the empty fixture once and it is removed from every scan automatically
- Save your fixture once ("My Rig") so every project lands in the same frame
- Your own axes: X from ball A to B, Y toward C, origin on any ball
- Millimeters or inches (inch ball sizes built in)
- Viewport overlay: fitted balls, centers, axes and fit quality per scan
- Printable L fixture included (STEP, STL and parametric source)

<p align="center">
  <img src="images/datumpharmacy-result.jpg" alt="DatumPharmacy: result in the viewport" width="40%">
</p>

---

Part of the [Mirosław Pałucki Blender add-ons](../) family · Documentation © 2026 Mirosław Pałucki, [CC BY-NC-ND 4.0](../LICENSE)
