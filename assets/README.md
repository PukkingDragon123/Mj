# 🎨 assets/

This folder holds the **visual reference material** for *Squishy.co* — concept art, palette swatches, UI mockups, character sheets, and any uploaded mood references.

## Suggested structure

```
assets/
├── concept/        # squishies, employees, environments, key art
├── palette/        # swatch sheets, gradient strips (see docs/10-art-direction.md)
├── ui/             # screen mockups & wireframe exports (see docs/11-ui-ux-design.md)
├── characters/     # the 6 animal employee sheets, expressions, walk cycles
└── reference/      # external mood references (Squishmallows, Animal Crossing, kawaii)
```

## ⚠️ Note on reference images

The brief referenced **uploaded concept images** to guide the art style, colors, atmosphere, UI, and character design. **Those images were not accessible in the build environment** where this GDD was authored (a fresh remote container with no attached media), so they are not committed here.

To keep the project unblocked, the art target is instead **specified precisely in text** in [`docs/10-art-direction.md`](../docs/10-art-direction.md) — exact palette hexes, shape language, modeling/material rules, lighting, and per-stage environment mood — so it can either be:

1. **Matched against the original reference images** once they're re-supplied (drop them in `reference/`), or
2. **Used directly to brief artists / image-generation tools.**

The canonical palette and visual language live in [`docs/00-design-bible.md §12`](../docs/00-design-bible.md) and [`docs/10-art-direction.md`](../docs/10-art-direction.md).
