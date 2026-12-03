# 3D Obby

A small 3D obstacle-course ("obby") game that runs in the browser. Hop across platforms, dodge the lava, and reach the finish pad.

**[▶ Play it live](https://cursedcoderr.github.io/obby-game/)**

![Three.js](https://img.shields.io/badge/Three.js-0.160.0-black?logo=three.js)
![License](https://img.shields.io/badge/license-MIT-blue)

## Controls

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` | Move |
| `Space` | Jump |

## How to play

Follow the green platforms down the course to the large yellow pad at the end.

- **Red blocks are lava.** Touch one and you respawn.
- **The yellow block is a checkpoint.** Pass it and your respawn point moves forward, so you don't have to restart from the beginning.
- Fall off the world and you respawn at your last checkpoint.
- Reach the finish pad to win.

## Tech

- Single-file HTML/CSS/JavaScript — no build step, no dependencies to install.
- [Three.js](https://threejs.org/) r160, loaded as an ES module from the jsDelivr CDN.
- Simple AABB collision against platform and lava meshes, with a follow camera and a fixed-step gravity loop.

## Run locally

Because everything is in one file, you can just open it:

```bash
# Option 1: open directly
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux

# Option 2: serve over HTTP (recommended)
python -m http.server 8000
# then visit http://localhost:8000
```

An internet connection is required the first time so the CDN can serve Three.js.

## Project structure

```
obby-game/
├── index.html              # the entire game
├── .nojekyll               # tells GitHub Pages to serve files as-is
├── LICENSE
└── .github/
    └── workflows/
        └── deploy.yml      # publishes to GitHub Pages on every push to main
```

## Deployment

Pushes to `main` are automatically published to GitHub Pages by the workflow in `.github/workflows/deploy.yml`.

## License

[MIT](LICENSE) © Luca Mazzeo Veronezi
