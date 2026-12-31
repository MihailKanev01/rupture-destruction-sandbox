# RUPTURE — Awakened District (v0.6.1)

A browser-based third-person 3D destruction sandbox built with Three.js.

## Play online

Production: https://rupture-destruction-sandbox-live.vercel.app/

## v0.6.1 gameplay pass

- Stylized silver-haired sorcerer with a dark coat, purple aura, animated coat tails and casting pose.
- Over-the-shoulder third-person camera with free 360° orbit, zoom, smooth follow and collision against nearby destructible geometry.
- Five taller destructible city buildings, voxel terrain, cars, sakura trees, wet-street lighting and a distant neon city skyline.
- Four distinct techniques: Rasengan, Void Pull, Infinity Guard and Hollow Red. Hollow Red now has an area shockwave that damages nearby structures and terrain.
- Cinematic HUD with hero portrait, HP/EP, compass, destruction score, objectives and ability selection.
- Desktop and mobile touch controls.

## Controls

- WASD: move; mouse: look/orbit and aim; mouse wheel: zoom.
- Space: jump; Shift: sprint.
- Q/E/R/F: select Rasengan, Void Pull, Infinity Guard and Hollow Red.
- Left click / mobile CAST: use the selected ability.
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
