# skyline-dash

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/whwa450/skyline-dash/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/whwa450/skyline-dash/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

SKYLINE DASH is a complete, original, single-file flight game that runs offline in a desktop browser. You pilot a chase-view plane over sunset mountains and a perspective runway grid, threading golden target rings to score points and gain time while dodging snow-capped rock spires and the ground. Three hull hits end the flight. Every 8 rings levels you up: faster flight, smaller rings, denser obstacles, and bonus time. The HUD shows score, combo, level, countdown, hull, ring count, plus live speed (km/h), altitude (m), heading (degrees), and an artificial-horizon instrument. Controls: WASD / arrow keys or mouse to steer and climb/dive, Shift to boost, Space to brake, P/Esc to pause, M for sound, Enter to start or restart. All art and sound are generated in code (canvas drawing and WebAudio synthesis); there are no external assets and no network requests.

## Run it

```sh
# Option 1: just open the game file in a desktop browser (fully offline)
xdg-open game/index.html

# Option 2: serve it locally
python3 -m http.server 8080 --directory game
# then open http://localhost:8080

# Build the make.fun dossier locally
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=car0rjhr&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
