# Pulse Dot Icons (v1.0.0)

[Preview Pulse Dot Icons](https://intobrand.design/icons/pulse-dot) · 100 designs · v1.0.0

Install this skill:

```sh
npx skills add intobrand/pulse-dot-icons
```

Commercial end use is allowed under the [intobrand Free Commercial License](LICENSE.txt). Do not resell or redistribute the files as a standalone asset pack.

A commercial, sculptural **100-icon** circular dot-matrix icon system engineered on an **11x11 odd-symmetry lattice** (`48x48` viewBox, uniform `r="1.62"` circles, Soft Chamfered corner grammar, `currentColor` monochrome).

## Directory Structure

```text
pulse-dot-icons/
├── SKILL.md                       # Complete 7-law style grammar and authoring guide
├── README.md                      # Quick overview and usage guide
├── spec.json                      # Machine-readable lattice and optical tokens
├── assets/
│   ├── keyline-grid-48px.svg      # 11x11 optical keyline grid template
│   └── icons/                     # 100 production-ready monochrome SVG icons
├── examples/                      # 8 approved anchor icons (pure SVG)
└── scripts/
    └── icon_audit.py              # Zero-dependency SVG verification script
```

## Quick Start

1. Drop any `.svg` from `assets/icons/` directly into your web app, React/Vue component, or vector editor.
2. Icons inherit `currentColor` automatically—switch seamlessly between light, dark, and brand accent surfaces.
3. To generate new matching icons, load `SKILL.md` and validate each export with:

```bash
python3 scripts/icon_audit.py assets/icons --mode solid --safe-inset 2.0 --strict
```
