# Paper Box 2D CAD Dieline Templates (SVG) & Structural Tolerances

Open-source **2D vector CAD dieline references (`.svg`)** and **Bobst flatbed die-cutting / creasing tolerance tables** maintained by the structural engineers at [TT Packing — Paper & Box Division](https://box.ttpacking.com/).

## Included Vector Templates
- `templates/ste-straight-tuck-end.svg` — Straight Tuck End (STE) cosmetic & retail folding carton (Red = Cut, Blue Dashed = Crease)
- `templates/auto-lock-crash-bottom.svg` — Pre-glued Auto-Lock Crash Bottom carton for heavy glass jars & supplements (up to 3 kg)
- `templates/fefco-0427-corrugated-mailer.svg` — FEFCO 0427 Roll-End Front-Tuck E-Flute e-commerce mailer box (no tape required)
- `specs/dieline-tolerances.json` — Standard bleed, glue flap, tuck allowance, and Bobst creasing matrix formulas

## Key Structural Rules Before Printing
1. **Artwork Bleed**: Extend background colors/photos **3.0 mm** beyond all red cut lines.
2. **Safe Text Zone**: Keep logos, barcodes, and legal copy at least **3.0 mm** inside cut and crease lines.
3. **Grain Direction**: Orient paperboard Machine Direction (MD) parallel to vertical carton height for maximum stacking compression and jam-free automated cartoning.
4. **Creasing Channel Formula**: `Channel Width = (1.5 × Board Caliper) + Crease Rule Thickness` (prevents ink cracking on dark flood-printed folds).

## Need a Custom-Sized Dieline for Your Exact Product?
Send your exact `L × W × H (mm)` and product weight to [box.ttpacking.com/contact](https://box.ttpacking.com/contact) to receive a production-ready `.AI / .PDF / .DXF` CAD dieline within **12 hours**.
