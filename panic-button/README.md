# Panic Button

**One cute button that fixes a beginner's scene and speaks CAD.** Free add-on.

<p align="center">
  <img src="images/panic_button_mascot.gif" alt="Panic Button: click the mascot, fix the scene" width="45%">
</p>

Lost your model? View cut in half? Rounding uneven? A small mascot sits in the corner of the 3D Viewport and never interrupts you: a little number tells you how many things it can fix. Click it and a card with big icons opens. **Fix My Scene** repairs the usual mess in one click, and the other icons do the steps you know from CAD, made the Blender way.

**[Download the user guide (PDF, 12 pages)](docs/PanicButton_User_Guide.pdf)**

| | |
|---|---|
| **Version** | 1.9.0 |
| **Price** | Free |
| **Blender** | 4.2 LTS and newer. Tested on Windows in Blender 4.2, 4.3, 5.1, 5.2 LTS and 5.3 |
| **Dependencies** | None. Works offline |
| **License** | GPL-3.0-or-later |

---

## What the icons do

<p align="center">
  <img src="images/panic_button_card.jpg" alt="The icon card in Blender after a Fillet" width="80%">
</p>

| Icon | What happens |
|---|---|
| **Fix My Scene** | Finds the lost model, repairs the view, scale, double points and inside-out faces. One Ctrl+Z takes it all back |
| **Find** · **Reset** | Shows the whole model · makes the view look like in a fresh Blender |
| **Center** · **Scale** | Brings the part to 0, 0, 0 · sets the scale to 1, the size stays |
| **Move** · **Rotate** | The part follows the mouse. X, Y or Z keeps it straight, a number makes it exact |
| **Origin** · **Edit** | Puts the orange dot in the center of mass · switches between the whole part and its points, edges and faces |
| **Extrude** · **Fillet** · **Shell** · **Mirror** | The CAD steps you know |
| **Cut** · **Join** | Uses one part to cut another, or makes one solid from two |
| **Pattern** · **Measure** | Copies in a row, each one a part of its own · measures from point to point |

## Type the number

A small bar at the top says what is on now. Click a number, type, press Enter. **Done** or **Esc** brings you back, one step at a time.

<p align="center">
  <img src="images/panic_button_bar.png" alt="The bar at the top of the view: Pattern, count 4, spacing 25 mm" width="60%">
</p>

## How do I…?

Type *fillet*, *hole*, *revolve* or *section view* and see what Blender calls it, where it is and, for the common ones, a button that does it. Typing mistakes are fine.

<p align="center">
  <img src="images/panic_button_search.png" alt="Search with your own words: chamfre finds Chamfer, in Blender Bevel" width="40%">
</p>

## Features

- Teaches Blender while it helps: each step shows its Blender name, its place in the menus and its shortcut
- **Like CAD** in one click: orbit around the part, zoom to the mouse, millimeters
- Laptop switches: no numpad, no middle mouse button
- Typing mistakes such as 1000000 are refused with a hint what fits
- No pop-ups; follows your light or dark Blender theme; the mascot can be hidden

It works with polygon meshes. It does not open STEP files and does not make sketches with constraints.

---

Part of the [Mirosław Pałucki Blender add-ons](../) family · Documentation © 2026 Mirosław Pałucki, [CC BY-NC-ND 4.0](../LICENSE)
