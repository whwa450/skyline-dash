# SKYLINE DASH — Flight Game

A complete, playable pseudo-3D flight game in a **single static file**. No build step, no dependencies, no network requests — just open `index.html` in a desktop browser and fly.

## How to play

You pilot a small prop plane into the sunset. **Golden rings** appear ahead of you — fly through them to score points and gain extra time. **Rock spires** and the ground will damage your hull; three hits and the flight is over. The clock is always ticking, so keep threading rings to stay airborne.

- **Ring:** +100 points, +2 seconds
- **Perfect ring** (through the center): +250 points, +3 seconds
- **Combo:** consecutive rings add +25 points each step; missing a ring resets the combo
- **Close call** (skimming a spire): +25 points
- **Level up** every 8 rings: +8 seconds, but you fly faster, rings shrink, and spires get more frequent

## Controls

| Input | Action |
|---|---|
| `W A S D` or Arrow keys | Steer (climb / dive / bank left / right) |
| Mouse move | Steer toward the cursor |
| `Shift` (hold) | Boost |
| `Space` (hold) | Brake |
| `P` or `Esc` | Pause / resume |
| `M` | Sound on/off |
| `Enter` | Start / restart from menus |

## Features

- Canvas 2.5D rendering: gradient sunset sky, sun glow, parallax mountain layers, scrolling perspective ground grid, drifting clouds
- Banked, bobbing plane with contrails, canopy shine and propeller blur
- HUD with score, combo, level, countdown timer, hull, ring count, plus live speed / altitude / heading instruments and an artificial-horizon gauge
- Start, pause, game-over and restart screens; best score saved in `localStorage`
- Synthesized WebAudio sound: engine hum that follows your speed, ring chimes, perfect-ring arpeggio, hit thud, level-up jingle (no audio files)
- Particle bursts, screen shake and damage flash for feedback

## Run it

Open `index.html` directly in any modern desktop browser (Chrome, Edge, Firefox, Safari). Works fully offline.

## Tech

Pure HTML/CSS/JavaScript in one file (~28 KB). Rendering is hand-rolled canvas projection (no libraries, no images, no fonts fetched). Sound is generated with the Web Audio API.
