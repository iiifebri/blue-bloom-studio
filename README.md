# Blue Bloom Studio

**Project 001 · Live:** https://iiifebri.github.io/blue-bloom-studio/

An interactive ASCII 3D studio in a single HTML file. Flowers grown from letters, rendered as thousands of monospace glyphs on canvas, with a puffy grass text mode.

![Blue Bloom Studio](preview.png)

## What it does

- 5 ASCII 3D flowers: Blue Bloom, Tulip, Daisy, Sunflower, Rose
- Tap a flower to bloom, tap again to close it back into a bud
- A bee that circles the bloom, lands on the center, then takes off again
- Text 3D mode: your words as puffy grass letters, multi-line, rotatable
- Letters mode: flowers drawn from your own text
- 7 backgrounds including Studio Gray, plus custom colors for background, petals, center, and stem
- Drag to rotate with inertia, pinch or scroll to zoom up to 200%
- Export PNG, transparent PNG, and a seamless 10-second video loop
- On iPhone, image exports save through the share sheet straight to Photos
- Corner HUD with project metadata, auto-sized for phone and desktop

## Tech

One self-contained `index.html`, no build step, no dependencies. Fredoka is embedded as base64. Everything renders on a 2D canvas with a small custom 3D projection for the glyph field.

Built with Muse and Antigravity.

## Run locally

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8080
```
