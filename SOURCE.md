# RUPTURE source archive

The playable Three.js source is stored as a gzip-compressed UTF-8 HTML document split into three base64 text parts so GitHub can store and review it reliably.

## Reconstruct the original HTML source

```bash
cat src/game-gzip-00.b64 src/game-gzip-01.b64 src/game-gzip-02.b64 > /tmp/rupture-source.b64
base64 -d /tmp/rupture-source.b64 > /tmp/rupture-game.html.gz
gzip -dc /tmp/rupture-game.html.gz > game-original.html
```

The `.github/workflows/restore-source.yml` workflow performs this reconstruction automatically whenever the compressed source changes on `main`, then commits the readable `game-original.html`.

## Game modules

The source includes the 200 × 200 metre destructible city district, four-style voxel buildings, collision-aware third-person controller, detailed procedural sorcerer model, mobile/desktop HUD, and abilities.

Rasengan contains two gameplay modes:
- Four-bladed Rasenshuriken throw with palm charging, scaling, forward projectile travel, swept collision and voxel impact damage.
- Forward-cone target-seeking charge dash with obstacle collision and point-blank voxel impact damage.

Current release: **v0.8.1 — Dual Rasengan**.
