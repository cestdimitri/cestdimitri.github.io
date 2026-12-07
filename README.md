# Dmitrii Andreenko — graphic design

Portfolio of print and graphic work. Static HTML, CSS and JavaScript in one file. No framework, no build step.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, styles, scripts, work list |
| `img/c/` | Full images, shown in the viewer: `<id>-1.webp`, `<id>-2.webp`, … |
| `img/t/` | Cropped covers for print works, used on the page |
| `img/d/` | Pre-dithered fallbacks, shown until the live 2-bit filter runs |
| `thumb.png` | Link preview image (1200 × 630) |

## Adding a work

1. Put its images in `img/c/` as `<id>-1.webp`, `<id>-2.webp` (long side up to about 2600 px).
2. Add one line to `GFX` or one entry to `PRINT` in the script in `index.html`. A print work also needs a cropped cover in `img/t/<id>.webp`.
3. Add the image sizes to `SIZES` (and `TSIZE` for a print cover) in the same script.
4. Optionally add `img/d/<id>.png`, a small dithered preview shown while the page loads.

## Deployment

GitHub Pages from the `main` branch. Open `index.html` in a browser to preview locally.
