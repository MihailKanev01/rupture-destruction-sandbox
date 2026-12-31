# RUPTURE — Anime Destruction Sandbox

A browser-based third-person 3D destruction game built with Three.js. This repository is the source of the Vercel-hosted game.

## Play online

The production game is deployed from the `main` branch through Vercel. The active Vercel project is `rupture-destruction-sandbox-live`: https://rupture-destruction-sandbox-live.vercel.app/.

## Run locally

Serve the repository root with any static HTTP server and open `http://localhost:8000`.

```bash
python -m http.server 8000
```

## Controls

- WASD: move; mouse: orbit/look and aim; Space: jump; Shift: sprint.
- Q/E/R/F: select Rasengan, Void Pull, Infinity and Hollow Red.
- Hold the primary attack control to cast the selected ability.

## Source layout

- `index.html`: small browser loader for the packed source.
- `src/game-gzip-*.b64`: the complete original Three.js game source, gzip-compressed and base64-split for safe storage.
- `SOURCE.md`: commands to reconstruct the complete original HTML source as `game-original.html`.

## Deployment

Vercel is connected to this repository's `main` branch. Every push to `main` can trigger a production deployment.
