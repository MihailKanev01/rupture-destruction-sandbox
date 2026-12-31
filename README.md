# RUPTURE — Anime Destruction Sandbox

A browser-based third-person 3D destruction game built with Three.js. The playable build and controls are documented here; the game source is tracked in this repository.

## Run locally

Serve the repository root with any static HTTP server and open `http://localhost:8000`.

```bash
python -m http.server 8000
```

## Controls

- WASD: move; mouse: orbit/look and aim; Space: jump; Shift: sprint.
- Q/E/R/F: select Rasengan, Void Pull, Infinity and Hollow Red.
- Hold the primary attack control to cast the selected ability.

## Deployment

Vercel serves the static game from the repository root. Pushes to `main` should trigger production deployments after the Vercel Git connection is established.
