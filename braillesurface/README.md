# BrailleSurface

**Type a text, click your model, print it.** BrailleSurface writes raised braille in real millimetres on flat and curved parts: a mug, a ball, a door sign or a 3D scan. The dots follow the surface, and the label stays editable until you merge it with the part.

<p align="center">
  <img src="images/braillesurface-hero.jpg" alt="BrailleSurface: raised braille on a mug, a ball, a plate and a scanned weight" width="80%">
</p>

> **Have a braille reader check the text before you use it on a real product.** Uncontracted (Grade 1) English braille only.

**[Download the user guide (PDF, 11 pages)](docs/BrailleSurface_User_Guide.pdf)** · **[Gumroad](https://mpcoreanalytics.gumroad.com/l/BrailleSurface)** · **[Superhive](https://superhivemarket.com/creators/mpcoreanalytics)** · **[Video walkthrough](https://www.youtube.com/watch?v=RGyQmRpH3SM)** · **[Short](https://www.youtube.com/shorts/BaVb4pIPTp4)**

| | |
|---|---|
| **Version** | 1.0.1 |
| **Blender** | 4.2 LTS and newer. Tested on Windows in Blender 4.2, 4.3, 5.1, 5.2 LTS and 5.3 |
| **Dependencies** | None. Uses only modules bundled with Blender |
| **License** | GPL-3.0-or-later |
| **Family** | Clean rough scans first with [MeshPharmacy](../meshpharmacy/) |

---

## Workflow

**Type the text → click the part → adjust → Merge with Surface → Export STL.**

<p align="center">
  <img src="images/braillesurface-live-text.jpg" alt="Type the text, click the part: the dots on the model change at once" width="80%">
</p>

The label updates live while you change the text, position, rotation or dot size. Blue dots fit, red dots do not. A frame shows where the text is, and a small drawing shows one dot in cross-section.

## Follows the curve

Spacing is measured along the surface, so it stays right on tubes, bottles, handles and balls.

<p align="center">
  <img src="images/braillesurface-curves.jpg" alt="Braille on a mug, on a ball and over an edge" width="80%">
</p>

## Works on rough scans

Every dot is lifted above the small bumps around it. On a wavy or noisy surface, switch on **Base Pad**: a smooth raised plate with round corners under the text.

<p align="center">
  <img src="images/braillesurface-real-scan.jpg" alt="Braille label on a real 3D scan of a 5 kg weight" width="80%">
</p>

<p align="center">
  <img src="images/braillesurface-base-pad.jpg" alt="The same label without and with a base pad" width="80%">
</p>

## Features

- Up to 160 characters: A-Z, numbers, common punctuation, optional capital signs
- Size sets for 3D printing, medicine packs (EU sizes) and US signs (ADA sizes), with warnings when you leave them
- Several labels on one part; move them with the mouse, rotate, copy
- **Merge with Surface** makes one mesh from the part and its labels; **Edit Braille** takes you back
- STL export in real millimetres, whatever units the scene uses
- Save your settings to a small file and use them on the next part
- Your original part is never changed

<p align="center">
  <img src="images/braillesurface-ready-to-print.jpg" alt="Ready to print: one closed mesh, STL in real millimetres" width="80%">
</p>

## Good to know

- Contracted braille and national letters are not included. US signs require contracted braille, so the ADA set covers the dimensions only.
- Merging needs a closed mesh to give a watertight result. Repair scans first.
- Print a short test label first and feel it: no sharp tips, no strings between the dots.

---

Part of the [Mirosław Pałucki Blender add-ons](../) family · Documentation © 2026 Mirosław Pałucki, [CC BY-NC-ND 4.0](../LICENSE)
