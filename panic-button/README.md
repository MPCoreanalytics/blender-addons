# Panic Button

**One cute button that helps you find your way in Blender.** Free add-on.

<p align="center">
  <img src="images/panic_button_mascot.gif" alt="Panic Button: click the mascot, fix the scene" width="45%">
</p>

Lost your model? View cut in half? Which mode are you in, and why does the mouse feel wrong? A small mascot sits in the corner of the 3D Viewport and never interrupts you. Click it and a card with big icons opens. **Fix My Scene** repairs the usual mess in one click. The other icons start functions Blender already has and tell you what Blender calls them, where they are and which key does the same.

It is a helper, not a modeling tool.

**[Download the user guide (PDF, 12 pages)](docs/PanicButton_User_Guide.pdf)**

| | |
|---|---|
| **Version** | 2.0.0 |
| **Price** | Free |
| **Blender** | 4.2 LTS and newer. Tested on Windows in Blender 4.2, 4.3, 5.1, 5.2 LTS and 5.3 |
| **Dependencies** | None. Works offline; only Help opens your web browser |
| **License** | GPL-3.0-or-later |

---

<p align="center">
  <img src="images/panic_button_card.jpg" alt="The icon card in Blender" width="80%">
</p>

## Always on the card

| Icon | What happens |
|---|---|
| **Fix My Scene** | Finds the lost model, repairs the view, scale, double points and inside-out faces. One Ctrl+Z takes it all back |
| **Find** · **Reset** | Show the whole model · make the view look like in a fresh Blender |
| **X-Ray** · **Measure** | See and select through the part · measure from point to point |
| **Help** | Type a word, press Enter: its page of the official Blender Manual opens |

## Four tabs

The green tab is the mode Blender is in. Each mode shows only the tools that make sense in it.

| Tab | What you work with | Icons |
|---|---|---|
| **Object** | the whole part | Move, Rotate, Scale, Center, Origin, Smooth |
| **Edit** | its points, edges and faces | Points, Edges, Faces, Move, Rotate |
| **Sculpt** | the surface, like clay | Blender's own brushes Smooth, Grab and Draw |
| **Setup** | units and mouse | mm, cm, m, inch · mouse like in Blender, Fusion or SolidWorks · orbit around the view or the selected part |

<p align="center">
  <img src="images/panic_button_tab_sculpt.png" alt="Sculpt tab with the brushes Smooth, Grab and Draw" width="48%">
</p>

A dimmed icon cannot work yet. Hover over it and it tells you what to do first. While something is on, a small bar at the top says what it is. **Done** or **Esc** brings you back.

<p align="center">
  <img src="images/panic_button_bar.png" alt="The bar at the top of the view in Edit Mode" width="60%">
</p>

## Help

Type *extrude*, *fillet*, *hole* or *loop cut* and press Enter. The page about it opens from the official Blender Manual, for your Blender version. CAD words and typing mistakes are fine.

<p align="center">
  <img src="images/panic_button_search.png" alt="Help: fillet is called Bevel in Blender" width="40%">
</p>

## Units and mouse

- **mm** in a new scene sets Length to Millimeters and Unit Scale to 0.001 (cm: 0.01). If you already have a part and units were
  never set, it asks first. If they were set, only the reading changes and the part stays as big as it is.
- **Fusion**: middle button moves the view, Shift + middle turns it. **SolidWorks**: middle turns, Ctrl + middle moves.
  One click on **Blender** brings the normal buttons back.

<p align="center">
  <img src="images/panic_button_tab_setup.png" alt="Setup tab: units, mouse and orbit" width="48%">
</p>

It works with polygon meshes. It does not open STEP files and does not make sketches with constraints.

---

Part of the [Mirosław Pałucki Blender add-ons](../) family · Fusion is a trademark of Autodesk, SolidWorks of Dassault Systèmes; this add-on is not connected with them · Documentation © 2026 Mirosław Pałucki, [CC BY-NC-ND 4.0](../LICENSE)
