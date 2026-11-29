# Meshure

**Model in. Volume, weight and cost out.** Estimate how much material a 3D model needs for casting, solid or hollow, and how much paint or metal coating its surface needs, with the cost for any number of pieces. All inside Blender.

<p align="center">
  <img src="images/meshure-hero.png" alt="Meshure: a bust model shown in the colour of a 24k gold casting" width="40%">
  <br><sub>Illustration only: a public-domain (CC0) bust scan, shown as a 24k gold casting. The model is not part of Meshure and is not sold with it.</sub>
</p>

> **Estimates only.** Results depend on the mesh, which may not match the real shape, size or scale of the part, and on the densities, prices and settings you enter. They are not a measurement, a guarantee or a binding offer. Check every quantity and price before you order material or give a quote.

Before you cast a part or paint a batch, you want to know: how many kilograms of bronze, how many litres of resin to pour, how many litres of primer and topcoat, and what it all costs. Meshure measures the model and answers that in three steps, in metric, US or UK units and in your currency.

**[Download the user guide (PDF, 8 pages)](docs/Meshure_User_Guide.pdf)** · **[Get Meshure on Gumroad](https://mpcoreanalytics.gumroad.com)**

| | |
|---|---|
| **Version** | 2.0.5 |
| **Blender** | 4.2 LTS and newer (developed and tested on Windows with Blender 5.1, 5.2 LTS and 5.3) |
| **Dependencies** | None. Uses only modules bundled with Blender |
| **License** | GPL-3.0-or-later |
| **Get it** | [Gumroad](https://mpcoreanalytics.gumroad.com) · Superhive |
| **Family** | Works well after [MeshPharmacy](../meshpharmacy/): repair and close the mesh first, then measure it |

---

## Choose what you want to know, then three steps

At the top of the panel choose **Casting** or **Coating / Painting**.

**1 · Analyze Object.** Volume, outer surface and size of the active object. Small scan holes are closed automatically in a copy, so the volume is exact. An open model, such as a partial scan, is a surface: Meshure switches to Coating by itself.

**2 · Cast or Coat.**
- **Casting:** solid or hollow (wall 1–5 mm or your own), material and number of pieces give the mass of one piece, the material to buy (with reserve and casting shrinkage), the litres to pour and the cost. **Create Hollow Model** builds the inner wall in one click on a copy; **Inside** and **Sections** show the wall from within.
- **Coating / Painting:** liquid paint (primer and topcoats, coverage and price) or metallization (thermal spray, cold metal, plating) gives the litres or kilograms to buy and the cost. **Paint Visualization** shows the surface in the paint colour with a grid, and **Layers** shows the coats as a cross-section.

**3 · Report.** Save as Markdown, CSV or TXT, or copy to the clipboard.

<p align="center">
  <img src="images/meshure-cast-and-paint.jpg" alt="Meshure: solid gold casting, a hollow copy cut open from the inside, and the surface with paint visualization" width="100%">
  <br><sub>Solid casting in gold · the hollow copy seen from the inside · Paint Visualization with a grid.</sub>
</p>

---

## What to expect

- **Non-destructive.** Your model is never changed. Hollow models are new copies; Ctrl+Z works.
- **Your materials and prices.** Fifteen materials to start with (metals including bronze, gold and silver, resin, plaster, concrete, wax, glass), your own list saved between Blender versions, prices shown in €, $, £, ¥, CN¥ or zł.
- **Metric, US or UK units.** Switching units never changes a result.
- **Responsive.** Long jobs show a progress bar, Esc cancels, and big meshes are processed in a separate background process.
- **Tells you when a mesh needs repair.** Meshure measures; it does not repair. A mesh with real problems gets a clear note to repair it first, for example with MeshPharmacy.
- **Material costs only.** Labour, energy and machine time are not included.

---

Part of the [Mirosław Pałucki Blender add-ons](../) family · Documentation © 2026 Mirosław Pałucki, [CC BY-NC-ND 4.0](../LICENSE)
