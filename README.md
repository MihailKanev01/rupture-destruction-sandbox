# RUPTURE — Awakened District (v0.8.1)

A browser-based third-person 3D destruction sandbox built with Three.js.

## Play online

Production: https://rupture-destruction-sandbox-live.vercel.app/

## v0.8.1 — dual Rasengan techniques

The Rasengan ability now has two selectable styles in the HUD:

- **THROW / RASENSHURIKEN** — forms a spinning blue Rasengan in the character's palm, grows into a four-bladed shuriken, then launches along the aim direction. Swept collision detects what it hits; impact damages and breaks nearby voxel geometry.
- **DASH / CHARGE IMPACT** — forms the Rasengan in the palm, scans a forward cone for the nearest destructible obstacle, then propels the character into it. Capsule-style obstacle checks stop the movement at intact geometry; impact damages the targeted structure and nearby terrain.

The HUD shows the two modes whenever Rasengan is selected. Both desktop and mobile have direct mode buttons.

## Controls

- WASD: move; mouse: look/orbit and aim; mouse wheel: zoom.
- Space: jump; Shift: sprint.
- Q/E/R/F: select Rasengan, Void Pull, Infinity Guard and Hollow Red.
- V: choose Rasenshuriken THROW mode.
- B: choose Rasengan DASH mode.
- C / desktop CAST button / mobile CAST button: activate the selected ability.
- Mobile left joystick: move; right touch area: orbit/aim.

## Earlier v0.8.0 world and character work

- 200 × 200 metre destructible city district with expanded buildings and streets.
- Detailed procedural sorcerer model with layered armour, coat texture, straps, back emblem, face and hair details.
- Voxel collision for player movement and destructible objects.
- Four anime-inspired abilities and responsive HUD.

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
