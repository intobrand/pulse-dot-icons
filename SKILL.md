---
name: pulse-dot-icons
description: Create crisp, sculptural 11x11 uniform circular dot-matrix SVG icons in the Pulse Dot Icons visual language. Use when authoring new icons, expanding an existing product icon library, or auditing dot-lattice alignment and optical balance.
version: 1.0.0
category: iconography
title: Pulse Dot Icons Style Skill
license: Free Commercial License v1.0
---

# Pulse Dot Icons Style Skill

Author bold, modern circular dot-matrix icons engineered on a **48x48 viewBox** with an **11x11 odd-symmetry lattice**. Every icon uses a single uniform circle radius, disciplined negative-space cutouts, and balanced optical weight so marks stay sharp across both large hero displays and compact 20-32px UI controls.

## 1. Geometric Lattice Contract

- **Canvas**: `viewBox="0 0 48 48"`, `width="48"`, `height="48"`, `fill="currentColor"`.
- **Safe Area**: `[2.0, 2.0, 46.0, 46.0]` (2px inset on all sides).
- **11x11 Odd-Symmetry Grid**:
  - Column/row indices run `0..10`.
  - Exact mathematical center is index `(5, 5)` at coordinate `(24, 24)`.
  - Pitch is `4.0px`; coordinates follow `cx = 4 + col * 4`, `cy = 4 + row * 4`.
- **Uniform Single-Diameter Dot Rule**:
  - Every dot is a `<circle cx="..." cy="..." r="1.62"/>` (diameter `3.24px`, edge-to-edge gap `0.76px`).
  - Use **only one dot radius** across the entire icon and library. Never mix micro-dots, half-dots, or variable radii.
  - Zero `<stroke>`, zero `<filter>`, zero gradients, zero embedded raster images, and zero background rectangles.

## 2. Seven Core Craft Laws

1. **Uniform Dot Discipline**: Build all silhouettes, details, and rhythm exclusively with `r="1.62"` circles on integer lattice coordinates.
2. **Optical Scale & Mass Balance**:
   - Primary silhouette span must cover `9-11` lattice cells on at least one major axis so every icon shares the same visual presence.
   - Each dot contributes `π × 1.62² / 48² = 0.358%` ink: solid sculpted containers target `18%-27%` (`51-75` dots); open linear/radial/slider/diagonal marks target `10%-17.5%` (`28-48` dots); hybrid icons combining a solid core with open limbs may sit in `16%-19%` (`45-53` dots).
3. **Zero Unnecessary Decoration**: Omit floating specks, extra top crown rows, or detached decorative dots. Every single circle must serve the core silhouette or metaphor.
4. **Strict Bilateral Symmetry**: Whenever an object is naturally symmetric (pins, clouds, shields, bells, locks, globes, hourglasses, diamonds, cameras, trays), enforce exact left-right mirror symmetry across column `5`. Naturally directional or organic silhouettes (lightning bolt, flame, staggered faders, music note, wrench) are exempt while maintaining balanced optical mass.
5. **Vertical & Negative-Space Centering**: Keep both the outer silhouette and carved interior cutouts centered optically. Never jam a cutout against the top edge while leaving empty dead rows below.
6. **1-Second Semantic Clarity**: Because dot matrices have lower fidelity than thin line icons, select unmistakable real-world silhouettes that remain instantly legible without a text label at `20px` and `24px`. Reject abstract, ambiguous metaphors.
7. **Soft Chamfered Corner & Edge Grammar**:
   - **Rectangular / Box / Container / Shield Outer Corners**: Mandatory `1-cell chamfer` (omit the outermost 90-degree corner dot) so macro contour curvature harmonizes with the circular dot primitive (e.g., shields, locks, cameras, folders, calendars, trays, hourglass caps). Never leave harsh 90-degree square block corners on solid containers.
   - **Crisp Stepped Diagonals & Tips**: Naturally sharp or pointed silhouettes (lightning bolt, diamond facets, arrow tips, pin tips, rocket nose) keep clean stepped diagonals and crisp 1-dot tips—never pad extra rounding dots onto diagonal slopes.

## 3. SVG Authoring Template

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48" width="48" height="48" fill="currentColor">
  <circle cx="24" cy="4" r="1.62"/>
  <circle cx="24" cy="8" r="1.62"/>
  <!-- Additional lattice dots -->
</svg>
```

Use `examples/` (8 anchor icons) and `presets/keyline-grid-48px.svg` as your structural references when creating new icons.

## 4. Verification Checklist

Run the bundled zero-dependency auditor on every new or updated icon:

```bash
python3 scripts/icon_audit.py path/to/icons --mode solid --safe-inset 2.0 --strict
```

Confirm before shipping:
- Exit code `0` (`0` errors, `0` warnings).
- Only `<circle>` primitives with `r="1.62"` on valid `11x11` lattice centers.
- Clear legibility at `20px`, `24px`, and `32px` on both light (`#FFFFFF` / `#111317`) and dark (`#0D0F12` / `#F4F6F8`) surfaces.
