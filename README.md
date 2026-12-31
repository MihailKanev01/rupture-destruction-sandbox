# RUPTURE — Awakened District (v0.7.0)

A browser-based third-person 3D destruction sandbox built with Three.js.

## Play online

Production: https://rupture-destruction-sandbox-live.vercel.app/

## v0.7.0 — expanded city and detailed character

- Expands the playable destructible terrain to a 100 × 100 metre district, with movement bounds extended to the new perimeter.
- Builds 16 destructible buildings in four architectural styles: glass/concrete high-rises, brick apartments, industrial blocks and narrow towers.
- Adds facade ribs, floor bands, inset balconies, railings, lit window materials, external AC units, service conduits, roof parapets and ventilation housings.
- Adds a three-axis arterial street grid, sidewalks, road dashes, crosswalks, 48 instanced street lights, wet-road reflections, more sakura trees and eight cars aligned to the roads.
- Extends the skyline around the full city horizon and increases visible draw distance.
- Adds a more detailed sorcerer model: fabric texture, layered chest and shoulder armour, lapels, belt hardware, harness straps, back emblem, pouches, articulated guards, knee pads, detailed boots, facial contours, side locks and layered silver hair.
- Adds world/local transforms for rotated voxel objects so the cars remain correctly destructible.
- Optimises terrain cells to two-metre voxels (the full map remains the same size), scales down ground debris and removes unnecessary terrain shadow casting for better GPU performance.
- Keeps the four anime-inspired abilities, mobile/desktop controls, camera orbit and collision-aware follow camera.

## Controls

- WASD: move; mouse: look/orbit and aim; mouse wheel: zoom.
- Space: jump; Shift: sprint.
- Q/E/R/F: select Rasengan, Void Pull, Infinity Guard and Hollow Red.
- Right click / mobile CAST: use the selected ability.
- Mobile left joystick: move; right touch area: orbit/aim.

## Run locally

Serve the repository root with a static HTTP server and open `http://localhost:8000`.

```bash
python -m http.server 8000
```

## Source layout

- `index.html`: static entry loader.
- `game-original.html`: complete readable Three.js game source, restored by GitHub Actions.
- `src/game-gzip-*.b64`: three parts of the compressed complete game source.
- `SOURCE.md`: source reconstruction instructions.

## Deployment

The Vercel project `rupture-destruction-sandbox-live` is connected to this repository's `main` branch. Merging to `main` triggers the production deployment.
