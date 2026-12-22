# Botanical Point-Lines Studio

An interactive WebGL artwork that draws flowers entirely from points and fine
lines — no images. Each flower is generated in code as a 3D point cloud with
gossamer filament lines, then rendered on a full-screen canvas with a gentle
sway and a bloom opening/closing animation when you switch flowers.

**Live:** https://abdallh-ahmed7.github.io/botanical-point-lines/

## Flowers

- Lily
- Rose
- Spider Lily
- Sunflower
- Lavender
- Hydrangea
- Mixed Bouquet

## Controls

- **Flower pills** (bottom bar) — switch flower
- **Mouse move / drag** — tilt the view
- **Mouse wheel / pinch** — zoom in and out
- **Arrow keys** — previous / next flower
- **Number keys 1–7** — jump straight to a flower
- **Space** — pause / resume the animation

## How it works

- `index.html` — page structure and the flower selector
- `style.css` — layout and the glass pill bar
- `app.js` — everything else: a deterministic seeded random generator, the
  per-flower geometry builders (petals, stems, leaves, stamens as sampled
  points), and a small WebGL renderer with custom shaders that draws the
  point cloud plus three line passes (connections, filaments, hair lines).

The same seed is used every load, so each flower always grows the same way.
If WebGL is unavailable, the page shows a short explanation instead of a
blank screen.

## Running locally

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000
