# 🦀 CLAUDE CRAB

An original NES-style (1986-flavored) side-scrolling platformer starring **Claude Crab** —
a rust-orange crab scuttling through Reef 1-1.

A loving homage to 8-bit platformers of the era, built entirely from original pixel art,
an original level, and original chiptune-style sound. No Nintendo assets are used.

## Play

Open `index.html` in any modern browser. That's it — no build step, no dependencies.

```bash
# or serve it locally
python3 -m http.server 8000
# then open http://localhost:8000
```

## Controls

| Key           | Action                 |
| ------------- | ---------------------- |
| ← → / A D     | Scuttle left / right   |
| Space / ↑ / W | Jump (hold for higher) |
| Enter         | Start                  |

## Features

- Authentic 256×240 internal resolution with pixel-perfect upscaling
- Tile-grid physics: variable-height jumps, momentum, head-bump block detection
- ? blocks with coin pops, stompable byte-bugs, pits, coral tubes, a final staircase and flag
- Score / coins / lives / countdown timer HUD, title → play → game over loop
- WebAudio chiptune sound effects (jump, coin, stomp, bump, defeat, victory)
- Single self-contained HTML file — the whole game engine is ~500 lines of vanilla JS

## Tech

Vanilla JavaScript + Canvas 2D. All sprites are drawn from pixel-art string maps in code.
The only external resource is the "Press Start 2P" font from Google Fonts.

---

© 2026 Reefware (a very serious game studio). MIT licensed.
