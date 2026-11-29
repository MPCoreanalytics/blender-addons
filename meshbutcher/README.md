# MeshButcher

**Mesh model in. Slices for machining out.** Cut a sculpture or a 3D scan into layers of plywood, MDF or acrylic for your CNC: closed slices of the real material thickness, alignment holes, spokes, DXF for CAM, 3D bodies and a gluing guide.

<p align="center">
  <img src="images/meshbutcher-hero.jpg" alt="MeshButcher: a sculpture rebuilt from glued wooden layers" width="45%">
</p>

> **A plan and an estimate, not a guarantee.** Material estimates, sheets to order and the machined preview are a plan. Check sizes, holes and the layout in your CAM software before cutting. The mesh may not match the real shape or scale of the object.

Layered sculptures look simple until you try to make one: every slice must be closed, numbered, aligned with its neighbours and fit on a sheet, and loose islands need something to hold them. MeshButcher does that work from one sidebar panel and leaves your model untouched.

**[Download the user guide (PDF, 8 pages)](docs/MeshButcher_User_Guide.pdf)** · **[Get MeshButcher on Gumroad](https://mpcoreanalytics.gumroad.com)**

| | |
|---|---|
| **Version** | 1.8.1 |
| **Blender** | 4.2 and newer (developed and tested on Windows with Blender 5.1, 5.2 LTS and 5.3) |
| **Dependencies** | None. Uses only modules bundled with Blender |
| **License** | GPL-3.0-or-later |
| **Get it** | [Gumroad](https://mpcoreanalytics.gumroad.com) · Superhive |
| **Family** | Works well after [MeshPharmacy](../meshpharmacy/): reduce a dense scan to 1–2 million faces first |

---

## Three tabs

**1 · Preview.** Set the material thickness (measure the real sheet) and the cut plane: XY, XZ or YZ, straight or tilted. **Recommend cut plane** compares the options and suggests the ones with the fewest separate pieces per slice. **Preview slices** draws the cut lines on the model; **Explode** pulls the slices apart.

**2 · Slice & lay out.** Choose the sheet, tick **Alignment holes**, **Spokes / bridges** and **Machine the more sculpted side**, and press one button. You get closed slices, dowel holes, spokes that hold loose pieces, contours with slice numbers and a material estimate. Each thickness / plane / spokes combination is kept as its own result set. **Preview (machined slices assembly)** shows the slices as a 3-axis machine leaves them.

**3 · Export.** **DXF for CAM** (contours, numbers, holes; smooth curves or polylines), **3D bodies** (STL / OBJ) and a **gluing guide** (PDF), all in one folder per result set. Millimetres or inches.

<p align="center">
  <img src="images/meshbutcher-preview-machined.jpg" alt="MeshButcher: exploded slice preview and the machined slices assembly preview" width="100%">
  <br><sub>Exploded slice preview · machined slices assembly preview (blue: slices turned over so the more sculpted side is cut from the top).</sub>
</p>

---

## What to expect

- **Non-destructive.** Your model is never changed. Every result set is a separate collection you can show, hide or delete.
- **Responsive.** Long steps run in the background with a progress bar and Cancel (Esc), so Blender stays usable.
- **Difficult scans.** Self-intersecting or folded scans are repaired in a copy as far as possible; slices that still cannot be joined are shown in red.
- **Scale check.** A model that is far too big or tiny (usually a wrong unit) gets a plain hint before anything is cut.
- **Limits.** The layout uses bounding rectangles, not true-shape nesting. The machined preview uses a small cutter footprint, not your real tool. Bridges may cross visible openings; cut them off after gluing.

---

Part of the [Mirosław Pałucki Blender add-ons](../) family · Documentation © 2026 Mirosław Pałucki, [CC BY-NC-ND 4.0](../LICENSE)
