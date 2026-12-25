# Scan2Gasket

**Click the face, get the gasket.** The old gasket is torn and nobody sells a new one, but you have a 3D scan of the part. Click once on the flat sealing face and Scan2Gasket makes a clean gasket with all bolt holes and openings, ready to print or cut.

<p align="center">
  <img src="images/scan2gasket-hero.jpg" alt="Scan2Gasket: a demo flange, the gasket on it and the finished gasket" width="90%">
</p>

> **A helper for hobby and repair work, not a measuring tool.** It does not know the material, pressure, temperature or medium of your joint. Try the gasket on the part first, and do not use it where a leak could hurt someone.

**[Download the user guide (PDF, 8 pages)](docs/Scan2Gasket_User_Guide.pdf)** · **Gumroad and Superhive: coming soon**

| | |
|---|---|
| **Version** | 1.1.0 |
| **Blender** | 4.2 LTS and newer. Tested on Windows in Blender 4.2, 4.3, 5.1, 5.2 LTS and 5.3, Vulkan and OpenGL |
| **Dependencies** | None. Uses only modules bundled with Blender |
| **License** | GPL-3.0-or-later |
| **Family** | Clean the scan first with [MeshPharmacy](../meshpharmacy/) |

---

## Flat gasket in four steps

**Pick → Holes → Size → Export.**

<p align="center">
  <img src="images/scan2gasket-panel.jpg" alt="The four steps in the Scan2Gasket panel: pick, holes, size, export" width="90%">
</p>

**1 · Pick.** Click the flat face once. The outline and every hole are found in the background (Esc stops it). For a warped or worn face, or a face in separate parts, click three or more spots instead (**Patches**).

**2 · Holes.** Every hole gets a number and its diameter in the viewport: bolt, opening or closed. Click a hole to change it, make it round, type its finished diameter, or add one the scanner did not see.

<p align="center">
  <img src="images/scan2gasket-holes.jpg" alt="Numbered holes with diameters on the gasket" width="60%">
</p>

**3 · Size.** Thickness and clearances for bolt holes, openings and the outer edge. The gasket follows at once.

**4 · Export.** STL for the 3D printer, DXF or SVG for a laser, a plotter or a paper template. All files are 1:1 in millimetres and lie flat.

<p align="center">
  <img src="images/scan2gasket-hub.jpg" alt="A scanned hub and the gasket found on its flange" width="80%">
</p>

## Cord seal

Click the bottom of a seal groove that runs all around. Scan2Gasket shows the groove width and depth, suggests a cord (round, flat base or square) and checks squeeze and groove fill while you change the size.

<p align="center">
  <img src="images/scan2gasket-cord-seal.jpg" alt="Cord seal in a groove and the finished cord" width="80%">
</p>

## Features

- True circles, slots, straight lines and arcs, not the ragged edge of the scan
- Separate clearances for bolt holes and openings, live while you drag
- Settings for rough, rusty and worn parts; scan cracks are closed
- Several gaskets from one scan, each one stays editable
- Works on scans with millions of triangles without freezing Blender
- Millimetres or inches; scans in mm, inch, m or any unit
- Your scan is never changed

The sealing face has to be flat. Curved faces are not supported.

---

Part of the [Mirosław Pałucki Blender add-ons](../) family · Documentation © 2026 Mirosław Pałucki, [CC BY-NC-ND 4.0](../LICENSE)
