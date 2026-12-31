# RUPTURE source archive

The playable Three.js source is stored as a gzip-compressed UTF-8 HTML document split into three base64 text parts so GitHub can store and review it reliably.

## Reconstruct the original HTML source

Run these commands from the repository root:

```bash
cat src/game-gzip-00.b64 src/game-gzip-01.b64 src/game-gzip-02.b64 > /tmp/rupture-source.b64
base64 -d /tmp/rupture-source.b64 > /tmp/rupture-game.html.gz
gzip -dc /tmp/rupture-game.html.gz > game-original.html
```

The `.github/workflows/restore-source.yml` workflow performs this reconstruction automatically whenever the compressed source changes on `main`, then commits the readable `game-original.html`.

## Game modules

The source includes the Three.js 100 × 100 metre city district, destructible four-style voxel buildings, arterial street grid, instanced lighting, surrounding skyline, detailed rig-driven sorcerer model, third-person controller, collision-aware orbit camera, abilities and responsive desktop/mobile HUD.

Current release: **v0.7.0 — Expanded Awakened District**.
