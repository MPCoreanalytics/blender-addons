<p align="center">
  <img src="assets/mpcoreanalytics-banner.jpg" alt="MPCoreAnalytics · Reverse Engineering Tools" width="100%">
</p>

# MPCoreAnalytics · Blender add-ons for 3D scans, meshes and reverse engineering

Practical Blender add-ons that take a raw scan or model and turn it into geometry you can **3D print, measure, cut or cast**, without leaving Blender.

This repository is the public home of the add-ons: one page per add-on with pictures, details and a PDF guide. Click an add-on name to open its page.

---

## Add-ons

| Add-on | What it does | Version |
|---|---|---|
| **[MeshPharmacy](meshpharmacy/)** | Cleans, repairs, reduces and quad-remeshes dense scan meshes, and reports whether the result is watertight. | 1.4.3 |
| **[ThreadPharmacy](threadpharmacy/)** | Finds threads on a scan and rebuilds them as clean metric, inch or pipe threads, with a fit for 3D printing. | 1.0.8 |
| **[GearPharmacy](gearpharmacy/)** | Reads a scanned spur gear (tooth count, module or DP) and rebuilds it as a clean, printable gear. | 0.8.3 |
| **[MeshUnderskin](meshunderskin/)** | Live section with a wall-thickness heatmap: finds thin walls and can add material on a copy. | 1.6.6 |
| **[Meshure](meshure/)** | Volume, weight and cost of a model for casting (solid or hollow) and for paint or coating. | 2.0.6 |
| **[MeshButcher](meshbutcher/)** | Slices a model into sheet-material layers for CNC, with DXF for CAM, 3D bodies and a gluing guide. | 1.8.1 |
| **[DatumPharmacy](datumpharmacy/)** | Puts scans on X, Y, Z and zero: three spheres on a low-cost fixture (many scans, one click) or the 3-2-1 method on the part. | 1.13.1 |
| **[UmbraHora](umbrahora/)** | Generates a sundial computed for your exact location, ready for 3D printing or CNC. | 1.0.0 |
| **[Scan2Gasket](scan2gasket/)** | Click a few spots on a scanned face and get a clean gasket or cord seal, ready to print (STL) or cut (DXF, SVG). | 1.2.0 |
| **[BrailleSurface](braillesurface/)** | Raised braille labels in real size on flat and curved parts and on scans, ready for 3D printing. | 1.0.1 |
| **[TimberPharmacy](timberpharmacy/)** | Turns any mesh or scan into solid wood cut from a virtual log: 10 species, aging and texture baking, no UVs needed. | 1.0.1 |
| **[Panic Button](panic-button/)** | One cute button that fixes a beginner's Blender scene, explains Object, Edit and Sculpt Mode, and sets units and mouse like in CAD. | 2.0.0 |

**Coming soon:** [Scan2Mold](scan2mold/) (casting molds for 3D printing from a mesh or scan) and [WeldPharmacy](weldpharmacy/) (realistic weld seams on parts and scans)

All paid add-ons are sold on **[Gumroad](https://mpcoreanalytics.gumroad.com)** and **[Superhive](https://superhivemarket.com/creators/mpcoreanalytics)**.

---

## How they work

- **Non-destructive.** Every add-on works on a copy. Your original object is never edited.
- **Honest results.** Every run ends with numbers you can check: face counts, deviation, watertight status, confidence levels.
- **Responsive on big scans.** Heavy work runs in the background or can be cancelled with Esc.
- **No extra installs.** Only what ships with Blender. No pip packages, no external programs.
- **Current Blender.** Blender 4.2 LTS and newer, packaged as Blender extensions. Developed and tested on Windows (Blender 5.1, 5.2 and 5.3).

---

## About me

**Mirosław Pałucki** · [LinkedIn](https://www.linkedin.com/in/mirosław-pałucki-7948ba35) · [YouTube](https://www.youtube.com/@MPCoreAnalytics)

Digitalization specialist with 17+ years of international experience in aerospace, automotive and battery manufacturing, working where engineering, quality and IT meet. My foundation is industrial metrology, quality management and precision inspection on one side, data and software on the other.

These add-ons started as tools I needed myself for reverse engineering and 3D scanning. I build them the way I expect an engineering tool to behave: predictable, reversible, and honest about what it changed.

---

## Support

- **Questions and bug reports:** use the message function on the product page, or open an [issue](../../issues) in this repository.
- **Documentation:** every add-on page has a README and a PDF guide.

## License

Documentation, images and text in this repository: [CC BY-NC-ND 4.0](LICENSE).
The add-ons themselves are licensed **GPL-3.0-or-later**.

© 2026 Mirosław Pałucki
