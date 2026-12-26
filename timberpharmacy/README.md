# TimberPharmacy

**Real wood for any mesh.** TimberPharmacy cuts your model out of a virtual log, so the grain on every face, edge and corner matches like in real solid wood: end grain on the ends, arches on the flat faces. Works on boards, carvings and 3D scans, with no image textures and no UV unwrapping.

<p align="center">
  <img src="images/timberpharmacy-hero.jpg" alt="TimberPharmacy: a scanned figurine turned into solid wood" width="80%">
</p>

**[Download the user guide (PDF, 11 pages)](docs/TimberPharmacy_User_Guide.pdf)** · **[Gumroad](https://mpcoreanalytics.gumroad.com/l/timberpharmacy)** · **[Video walkthrough](https://www.youtube.com/watch?v=6TaCbp5VFMY)** · **[Short](https://www.youtube.com/shorts/U9um_mgxmt8)**

| | |
|---|---|
| **Version** | 1.0.1 |
| **Blender** | 4.2 LTS and newer. Tested on Windows in Blender 4.2, 4.3, 5.1, 5.2 LTS and 5.3 |
| **Render engines** | EEVEE in every version. Cycles on the graphics card from Blender 5.2, on the processor before that |
| **Dependencies** | None. Uses only modules bundled with Blender |
| **License** | GPL-3.0-or-later |
| **Family** | Clean rough scans first with [MeshPharmacy](../meshpharmacy/) |

---

## Workflow

**Select one mesh → pick a species → Apply Wood → adjust live.**

<p align="center">
  <img src="images/timberpharmacy-scan-to-wood.jpg" alt="A grey 3D scan and its wooden copy" width="80%">
</p>

The wood goes on a copy. Your original mesh is hidden and never changed.

## Ten species

Scots pine, Norway spruce, silver fir, European larch, European oak, European beech, European ash, silver birch, European walnut and wild cherry. Ring width, density and colour are set for each one from published data.

<p align="center">
  <img src="images/timberpharmacy-species.jpg" alt="The ten wood species" width="80%">
</p>

## Sawn like at the sawmill

Where the piece sits in the log decides the grain: flat-sawn, rift-sawn, quarter-sawn or cross-cut. The panel shows the log with your model inside, and you can turn the log along X, Y or Z.

<p align="center">
  <img src="images/timberpharmacy-cuts.jpg" alt="Flat-sawn, rift-sawn, quarter-sawn and cross-cut wood" width="80%">
</p>

<p align="center">
  <img src="images/timberpharmacy-log.jpg" alt="The same scan with the log turned along X, Y and Z" width="80%">
</p>

## Every board its own tree

Each object gets its own rings, figure and knots, even when objects share one material.

<p align="center">
  <img src="images/timberpharmacy-boards.jpg" alt="Boards with different rings, and knots with the grain flowing round them" width="80%">
</p>

## Aging

One slider takes the wood from freshly planed to decades old, indoors or outdoors. Dust, cracks, woodworm and decay typical of the species have their own controls.

<p align="center">
  <img src="images/timberpharmacy-aging.jpg" alt="New, aged indoors, weathered outdoors and cracked wood" width="80%">
</p>

## Bake Textures

Bakes the wood to Base Color, Roughness and Normal images for game engines and export. It runs in the background with a progress bar and a Cancel button, so Blender stays usable.

<p align="center">
  <img src="images/timberpharmacy-bake.jpg" alt="Live wood, the Base Color map and the baked copy" width="80%">
</p>

## Features

- Rays, open pores and knots that suit the species, with the rings flowing round the knots
- Works on dense scans: the wood is computed in 3D, so no UVs are needed
- **Real Depth** turns cracks and holes into real dents in Cycles renders, without changing your mesh
- **Tree ID** brings the same wood back; **New Tree** gives a new one
- Everything stays editable in one node group, and files render without the add-on installed

## Good to know

- The first time, the graphics card has to prepare the wood shader. This can take up to several minutes, and the panel shows what is going on. After that, changes show at once.
- Baking is much slower before Blender 5.2, because it runs on the processor.
- Species presets are artistic approximations of typical wood, not measurements of a particular tree.
- Not tested on macOS, Linux or integrated graphics.

---

Part of the [Mirosław Pałucki Blender add-ons](../) family · Documentation © 2026 Mirosław Pałucki, [CC BY-NC-ND 4.0](../LICENSE)
