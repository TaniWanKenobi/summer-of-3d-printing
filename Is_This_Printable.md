# Is This Printable?
### A Complete Guide to Evaluating 3D Print Feasibility


---

## Table of Contents
1. [Introduction](#1-introduction)
2. [Quick Printability Checklist](#2-quick-printability-checklist)
3. [Mesh Integrity](#3-mesh-integrity)
4. [Dimensional Considerations](#4-dimensional-considerations)
5. [Overhangs and Supports](#5-overhangs-and-supports)
6. [Orientation on the Build Plate](#6-orientation-on-the-build-plate)
7. [Tolerances and Fit](#7-tolerances-and-fit)
8. [Material-Specific Considerations](#8-material-specific-considerations)
9. [Common Printability Problems and Fixes](#9-common-printability-problems-and-fixes)
10. [Software Tools for Printability Analysis](#10-software-tools-for-printability-analysis)
11. [Step-by-Step Printability Workflow](#11-step-by-step-printability-workflow)
12. [Verdict Decision Tree](#12-verdict-decision-tree)

---

## 1. Introduction

Not every 3D model is ready to print as-is. Before sending a file to a printer, it must pass a series of checks related to geometry, dimensions, overhangs, wall thickness, and more. 

This guide applies primarily to **FDM (Fused Deposition Modeling)** printers! **SLA (resin)** and **SLS (powder)** processes behavior differs significantly.

---

## 2. Quick Printability Checklist


| Check | Notes / Fix |
|---|---|
| Minimum wall thickness met | FDM: About 1.5 mm min |
| Overhangs under 45° |  Beyond 45° may require supports |
| Bridges within limit |  50-100 unsupported bridge |
| No floating geometry |  All parts must connect to build plate |
| Fits within printer volume |  Check X/Y/Z against your printer specs |
| Tolerances for moving parts | Add 0.2–0.4 mm clearance for fit |
| Layer adhesion direction correct | Orient stress-bearing features correctly |


**These are all general tips! Always test tolerances, bridging, etc. Orca has really nice built in tests! These are all dependednt on a case-by-case basis, and differ based on several factors including how accurate you want it, how tight u want the fit to be.**

// future tanishq, rephrase

---



## 4. Dimensional Considerations

### 4.1 Minimum Feature Size

Printers have physical limits on how small a feature can be reproduced reliably. Features smaller than these thresholds will either print poorly or not at all.

| Feature | FDM | 
|---|---|
| Min wall thickness | 1.2 mm |
| Overhang | ≤ 45 degrees |

> **FDM note:** Minimum wall thickness is typically **3× the nozzle diameter**. With a standard 0.4 mm nozzle, the absolute minimum is ~1.2 mm. Thinner walls may simply be skipped by the slicer.

### 4.2 Build Volume

Before slicing, confirm the model fits inside the printer's build volume. Common build volumes for reference:

| Printer | Build Volume (X × Y × Z) |
|---|---|
| Creality Ender 3 | 220 × 220 × 250 mm |
| Prusa MK4 | 250 × 210 × 220 mm |
| Bambu Lab X1 Carbon | 256 × 256 × 256 mm |
| Bambu Lab A1 Mini | 180 × 180 × 180 mm |

If the model is too large, consider **splitting it into interlocking parts** and printing separately. Most slicers (PrusaSlicer, Bambu Studio) have a built-in part-splitting tool.

---

## 5. Overhangs and Supports

### 5.1 The 45-Degree Rule

FDM printers lay material layer by layer. Each new layer must be supported by the layer below it. When a surface extends more than 45° from vertical, it begins to sag or fail without support material underneath.

| Overhang Angle | Printability |
|---|---|
| 0° – 45° | ✅ Printable without supports |
| 45° – 60° | ⚠️ May print with quality degradation |
| 60° – 90° (horizontal) | ❌ Requires supports in almost all cases |

> **Tip:** Orient the model to minimize overhangs *before* adding supports. Rotating a model 180° or onto its side can eliminate the need for supports entirely. Orca has settings that automatically allign!

### 5.2 Bridging

A **bridge** is a horizontal span between two supported points. Think of the top of a doorway arch. FDM printers can bridge short gaps because the extruded filament is pulled taut between two anchor points.

- **Good:** up to 30–50 mm for most FDM machines
- **Acceptable:** 50–80 mm with tuned settings (slower speed, strong cooling fan)
- **Poor:** over 80 mm, sagging likely; redesign or add a support pillar


### 5.3 Support Strategies

When supports are unavoidable, choose the right type for your situation:

| Support Type | Pros | Cons |
|---|---|---|
| Normal / linear | Strong, reliable | Hard to remove, leaves marks |
| Tree supports | Touches model minimally | Longer printing time  |
| Support painting | Precise control | Manual effort required |

---

## 6. Orientation on the Build Plate

How a model sits on the build plate affects print quality, strength, support usage, and surface finish. There is rarely one perfect orientation — it is always a trade-off.

### 6.1 Strength

FDM parts are **weakest along the Z axis** (perpendicular to layers). If a part will experience bending or tensile stress, orient it so the force runs parallel to the layer lines (XY direction), not across them.

### 6.2 Surface Quality

The bottom surface (pressed to the bed or touching supports) have the worst finish. Place cosmetically important faces on the top or sides where layer lines are smooth and uniform.

Additionally, round parts wi

### 6.3 Bed Adhesion and Stability

Tall, narrow parts are prone to toppling during printing. If a model's height is more than 3–4× its base footprint width, consider:

- Reorienting to a more stable position
- Adding a **brim** (extra perimeter lines around the base) to increase adhesion area
- Using a **raft** to create a flat, stable adhesion layer beneath the model

---

## 7. Tolerances and Fit

If a model has parts that must fit together — slots, pegs, snap-fits, hinges — raw CAD dimensions will not produce a perfect fit off the printer. Plastic shrinks slightly when cooling, and FDM lines have a finite width.

### 7.1 Clearance Guidelines

| Fit Type | Clearance per Side |
|---|---|
| Loose fit (removable by hand) | 0.4 – 0.5 mm |
| Standard fit (snug but removable) | 0.2 – 0.3 mm |
| Press fit (requires force to assemble) | 0.0 – 0.1 mm |
| Snap-fit clip deflection | 0.3 – 0.5 mm |

> **Best practice:** Always print a small tolerance test coupon before committing to the full print. A simple pin-and-hole test takes only a few minutes and saves hours of failed assemblies.

### 7.2 Hole Compensation

Circular holes in FDM prints come out slightly **smaller than designed** due to the inward pull of the perimeter line. Compensate by increasing hole diameter by 0.1–0.2 mm in your CAD file, or simply drill to final size after printing.

---

## 8. Material-Specific Considerations

| Material | Warping Risk | Support Behavior | Best Use Case |
|---|---|---|---|
| PLA | Low | Standard 45° rules apply | Prototypes, decorative parts |
| PETG | Low – Medium | Standard 45° rules apply | Functional parts, food-safe applications |
| ABS / ASA | High | Often needed; use enclosure | High-temp or outdoor-rated parts |
| TPU (flexible) | Low | Minimal (flex absorbs stress) | Gaskets, grips, flexible components |
| Nylon | Medium | Requires careful drying | Tough mechanical parts |
| Resin (SLA) | Low | Almost always required | Fine detail, miniatures, dental/jewelry |

> **ABS warning:** Prints in ABS warp aggressively without an enclosure. Always use a heated enclosure and bed temperatures of 100–110°C.

---

## 9. Common Printability Problems and Fixes

### 9.1 Thin Walls Ignored by the Slicer
The slicer generates no toolpath for features thinner than one nozzle diameter (~0.4 mm), so they simply vanish in the print.

**Fix:** Thicken walls to at least 1.2 mm (3 line widths) in your CAD tool, or switch to a 0.2 mm nozzle for very fine detail.

### 9.2 Spaghetti / Failed Overhangs
Drooping filament printed mid-air, creating tangled strands.

**Fix:** Add supports, reorient the model, or redesign overhangs as chamfers (45° or less) instead of horizontal faces.

### 9.3 Warping / Lifting Corners
The base of the print peels off the build plate as material cools unevenly.

**Fix:** Use an enclosure, increase bed temperature, apply adhesion aids (glue stick, PEI sheet, hairspray), or add a brim.

### 9.4 Elephant Foot
The first layer squishes outward, creating a visible flare at the base of the print.

**Fix:** Reduce first-layer flow rate, increase first-layer height, or apply a small horizontal expansion offset (typically −0.1 to −0.2 mm) in the slicer.

### 9.5 Stringing
Fine threads of plastic between separate print islands.

**Fix:** Increase retraction distance and speed, lower print temperature by 5–10°C, or enable combing mode in the slicer to keep the nozzle over printed areas when travelling.

### 9.6 Layer Delamination
Layers split apart, especially visible on tall prints or functional parts under stress.

**Fix:** Increase print temperature, reduce layer height, slow print speed, or enclose the printer to prevent drafts cooling layers too quickly.

---

## 10. Software Tools for Printability Analysis

| Tool | Cost | Key Features |
|---|---|---|
| PrusaSlicer | Free | Overhang highlighting, support painting, multi-material |
| Bambu Studio / OrcaSlicer | Free | AI support generation, fast slicing, built-in repair |
| Cura (Ultimaker) | Free | Massive plugin library, layer analysis, X-Ray view |
| Meshmixer | Free | Mesh repair, overhang analysis, support optimizer |
| Netfabb (Autodesk) | Free / Pro | Industrial mesh repair, tolerance analysis |
| 3D Builder (Windows) | Free | Quick repair for simple mesh issues |
| Materialise Magics | Paid | Professional DfAM tools, batch analysis |

---

## 11. Step-by-Step Printability Workflow

Follow these steps in order for any new model before printing:

1. **Repair the mesh** — Open in Meshmixer or Netfabb. Run automatic analysis and fix any non-manifold geometry, open holes, or inverted normals.
2. **Import into your slicer** — Use X-Ray or transparency view to check for internal geometry issues.
3. **Enable overhang shading** — Identify all surfaces beyond 45°.
4. **Choose orientation** — Minimize overhangs, place the strongest axis under expected load, ensure a stable base.
5. **Evaluate support needs** — Use tree or organic supports where possible to minimize contact marks.
6. **Check wall thickness** — Use the slicer's thin-wall warning. Ensure no features fall below the minimum.
7. **Verify fit to build volume** — If too large, split the model or choose a larger printer.
8. **Apply tolerances** — If parts must fit together, add clearances and print a test coupon first.
9. **Review sliced preview** — Step through layers paying close attention to the first layers, overhang areas, and bridges.
10. **Monitor the first layers** — Watch the print in person for the first 10–15 minutes before walking away.

---

## 12. Verdict Decision Tree

Answer each question in sequence. At the first **No**, apply the fix before continuing.

```
Is the mesh manifold (watertight)?
    No  →  Repair with Meshmixer / Netfabb
    Yes ↓

Are all face normals pointing outward?
    No  →  Recalculate normals in Blender or Meshmixer
    Yes ↓

Does the model fit the build volume?
    No  →  Split the model or use a larger printer
    Yes ↓

Are all walls above the minimum thickness?
    No  →  Thicken in CAD, or use a smaller nozzle
    Yes ↓

Are overhangs under 45°, or have supports been added?
    No  →  Reorient model or add supports
    Yes ↓

Are bridges within 60 mm, or have supports been added?
    No  →  Add support columns or redesign the geometry
    Yes ↓

Is the base stable on the build plate?
    No  →  Add a brim, raft, or reorient
    Yes ↓

Are assembly tolerances applied to all mating features?
    No  →  Add 0.2–0.4 mm clearances in CAD
    Yes ↓

          ✅  ALL CHECKS PASSED — READY TO PRINT
```

---

*Is This Printable? — 3D Print Feasibility Guide*
*Applies to FDM, SLA, and SLS printing technologies. Settings may vary by printer model, material, and slicer software.*
