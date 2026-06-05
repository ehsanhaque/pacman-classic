# Classic Maze Arcade — 2D Top-Down Game

![Classic Maze Arcade — 2D](social-preview.png)

A single-file, browser-based **2D top-down maze arcade game** in the classic style:
eat all the dots, dodge four ghosts with distinct personalities, grab power pellets
to turn the tables, and clear the board.

> **Built with [Claude Code](https://claude.com/claude-code).** Designed and written
> in collaboration with Anthropic's Claude Code.

> ⚠️ **Demo / experimental project — not affiliated with or endorsed by any rights
> holder.** This is a non-commercial, educational re-creation exploring tile-based
> movement, ghost AI, and Canvas 2D rendering. It is *inspired by* classic maze-arcade
> mechanics but uses no original assets, art, audio, characters, or trademarks from
> any existing game. "Pac-Man" and any related marks are the property of their
> respective owners; this project is not associated with them in any way. Provided
> as-is for learning and demonstration purposes only.

---

## Play it

It's a **single self-contained HTML file** — no build step, no dependencies.

Open `index.html` in any modern browser and press **Space** or **Enter** to start.

## Controls

| Input | Action |
|-------|--------|
| **Arrow keys / WASD** | Move |
| **P** | Pause |
| **Space / Enter** | Start / restart |

## Features

- Tile-based maze on a Canvas — classic blue walls, dots, pulsing power pellets, and
  a wrap-around tunnel.
- Animated player with opening/closing mouth; movement and turns resolve only when
  centered on a tile.
- Four ghosts with authentic personalities (direct chase, ambush-ahead, flanking, and
  shy/retreat), scatter/chase mode cycling, and staggered house release.
- Power pellets trigger frightened mode: ghosts flee and turn blue, flash before it
  ends, and are eaten for escalating points; eaten ghosts return home as eyes.
- 3 lives, score, high score saved in `localStorage`, tunnel slowdown, and menu /
  pause / win / game-over overlays.

## Tech

- **Plain HTML + CSS + JavaScript**, Canvas 2D. **Zero dependencies, no build step.**

## License & attribution

Released for **demonstration and educational use**. Not for commercial use. No
warranty. This project is fan/experimental work, is **not affiliated with, sponsored
by, or endorsed by** any game publisher, and includes none of their proprietary
assets or trademarks.
