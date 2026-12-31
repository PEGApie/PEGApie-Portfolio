# PEGApie — The Curiosity Cabinet (V28)

## What's updated
- Separated Cabinet curated categories from the seven Index categories.
- Cabinet object click-through now uses the Cabinet tooltip category names.
- Cabinet and Index use independent project assignment maps, so the same project can appear in both systems under different categories.
- Applied the current Master Project List V1 assignments and latest confirmed corrections.
- Kept Index categories 05 Experiments and 06 Independent Projects available with an empty state until projects are assigned.
- Updated the Index fallback project lists to match the current assignments.

## Current category structure

### Cabinet
3D Modeling; Academic Works; Celebration Card; Illustration; Christmas Spirits; Events & Exhibitions; Craft & Personal; Graphic Design; Halloween Haunts; Spatial design; Love & Letters.

### Index
01 Graphic Design; 02 Illustration; 03 3D Modeling; 04 Spatial & Exhibition; 05 Experiments; 06 Independent Projects; 07 Academic Works.

## Preserved
- Original artwork, all images, videos, and font files.
- Existing Cabinet interactions, Reset Room, Contact footer, and V26 black collection / work-index backgrounds.
- Existing project details and media.

## Publish with GitHub Pages
1. Extract the ZIP.
2. Upload the contents of this folder to the root of your GitHub repository.
3. Keep `index.html`, `.nojekyll`, and the `assets`, `fonts`, and `playback` folders together.
4. In GitHub, open **Settings → Pages** and select **Deploy from a branch**, then choose your `main` branch and `/(root)`.

This is a local HTML package. Nothing has been published.


## V28 fix
- Fixed recursive function-name collisions between the legacy and mapped Cabinet / Index collection handlers.
- Kept Cabinet and Index category maps independent.
- Removed an obsolete Academic Works override so the mapped Tamagot Chu project appears in Index > Academic Works.
