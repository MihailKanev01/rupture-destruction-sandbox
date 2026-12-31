# RUPTURE — Awakened District (v0.6.3)

A browser-based third-person 3D destruction sandbox built with Three.js.

## Play online

Production: https://rupture-destruction-sandbox-live.vercel.app/

## v0.6.3 casting pose pass

- Larger silver-haired sorcerer with a more readable right-hand casting pose and purple energy piping.
- The selected ability projectile now launches from the character's actual hand position.
- Closer over-the-shoulder camera with free 360° orbit, zoom, smooth follow and collision against nearby destructible geometry.
- Compact bottom ability dock to keep the four skills separate from CAST/DASH controls.
- Hollow Red area shockwave damages nearby buildings, vehicles, trees and terrain.
- Five taller destructible city buildings, voxel terrain, sakura trees, wet-street lighting and a neon city skyline.
- Cinematic hero panel, HP/EP, compass, score, objectives and mobile/desktop controls.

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
