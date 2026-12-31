# RUPTURE source archive

The playable Three.js source is stored as a gzip-compressed UTF-8 HTML document split into three base64 text parts so the GitHub Contents API can store it safely.

## Reconstruct the original game source

Run these commands from the repository root:

```bash
cat src/game-gzip-00.b64 src/game-gzip-01.b64 src/game-gzip-02.b64 > /tmp/rupture-source.b64
base64 -d /tmp/rupture-source.b64 > /tmp/rupture-game.html.gz
gzip -dc /tmp/rupture-game.html.gz > game-original.html
```

Open `game-original.html` through a local static HTTP server. The published `index.html` loader performs the same reconstruction in the browser and then starts the original game.

The original source includes the Three.js scene, voxel destruction system, third-person controller, anime-inspired abilities, ability VFX, and the responsive desktop/mobile HUD.
