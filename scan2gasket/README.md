# Scan2Gasket

**Click the face. Get the gasket.** The old gasket is torn and nobody sells a new one, but you have a 3D scan of the part. Click a few spots on the flat sealing face and Scan2Gasket makes a clean gasket with all bolt holes and openings, ready to print or cut.

<p align="center">
  <img src="images/scan2gasket-hero.jpg" alt="Scan2Gasket: a demo engine block and the gasket made for it" width="90%">
</p>

**[Download the user guide (PDF, 10 pages)](docs/Scan2Gasket_User_Guide.pdf)** · **[Gumroad](https://mpcoreanalytics.gumroad.com/l/Scangasket)** · **[Video walkthrough](https://youtu.be/mC_zm2JJihg)**

> **Important:** Scan2Gasket is a hobby tool. It is not intended for pressurized or high-temperature gaskets, exact metrology, or safety-critical applications. The author accepts no liability for gaskets made with this tool or any resulting damage. Try the gasket on the part before you use it.

| | |
|---|---|
| **Version** | 1.2.0 |
| **Blender** | 4.2 LTS and newer. Tested on Windows in Blender 4.2, 4.3, 5.1, 5.2 LTS and 5.3, Vulkan and OpenGL |
| **Dependencies** | None. Uses only modules bundled with Blender |
| **License** | GPL-3.0-or-later |
| **Family** | Clean the scan first with [MeshPharmacy](../meshpharmacy/) |

---

## Flat gasket in four steps

**Pick → Holes → Size → Export.**

**1 · Pick.** Click 3 to 20 spots on the face, far apart, then press Enter. The area taken at every click is tinted green. The outline and every hole are found in the background; Esc stops it.

<p align="center">
  <img src="images/scan2gasket-spots.jpg" alt="Spots on the sealing face, then the outline and 30 holes" width="80%">
</p>

**2 · Holes.** Every hole has a number and its diameter: bolt, opening or closed. Remove it, bring it back, make it round, type its finished diameter, or add one the scanner did not see.

<p align="center">
  <img src="images/scan2gasket-holes.jpg" alt="Numbered holes with diameters and the list of holes in the panel" width="80%">
</p>

**3 · Size.** Pick TPU, silicone, paper or cork and get a suggested thickness for your face, or type your own. Gaps for bolt holes, openings and the outer edge follow live.

<p align="center">
  <img src="images/scan2gasket-material.jpg" alt="A material and the suggested thickness in the panel" width="80%">
</p>

**4 · Export.** STL for the 3D printer, DXF or SVG for a laser, a plotter, a waterjet or a paper template. All files are 1:1 in millimeters and lie flat.

<p align="center">
  <img src="images/scan2gasket-print-or-cut.jpg" alt="STL, DXF and SVG for printing, cutting and paper templates" width="80%">
</p>

## Cord seal

Click along a seal groove, closed or open. Scan2Gasket measures its width and depth and suggests a cord (round, flat base or square) that sits tight and stands a little out of the groove. Squeeze and groove fill are checked while you change the size.

<p align="center">
  <img src="images/scan2gasket-cord-seal.jpg" alt="Clicks along the groove of a lamp housing and the finished cord" width="80%">
</p>

<p align="center">
  <img src="images/scan2gasket-squeeze.jpg" alt="The cord is higher than the groove; the closed lid squeezes it by 16 percent" width="70%">
</p>

## Poor scan? Clean edges

**Smooth Edges** turns the wavy edge of a scan into round holes, long lines and arcs. It works live, without a new search.

<p align="center">
  <img src="images/scan2gasket-smooth-edges.jpg" alt="The same gasket with Smooth Edges off and high" width="80%">
</p>

## Features

- True circles, slots, straight lines and arcs, not the ragged edge of the scan
- Uneven face? One Flatness value, and the add-on tells you which one it needs
- The expected compression is shown and saved with the gasket and its files
- Several gaskets from one scan, each one stays editable
- Works on scans with millions of triangles without freezing Blender
- Millimeters or inches; scans in mm, inch, m or any unit
- Your scan is never changed

The sealing face has to be flat. Curved faces are not supported.

---

Part of the [Mirosław Pałucki Blender add-ons](../) family · Documentation © 2026 Mirosław Pałucki, [CC BY-NC-ND 4.0](../LICENSE)
