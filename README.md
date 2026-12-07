# Starlight Salvage

[![make.fun · best-space-exploration-game-20261204-1200](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/teyy8/starlight-salvage/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/teyy8/starlight-salvage/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200)

Starlight Salvage — fly a salvage ship through a drifting sector, find broken ships, dock, repair them, collect their parts, and bring them home. An original space exploration game, not a copy of anything: the twist is the salvage itself — every wreck you repair becomes part of your score, and every trip home is a choice between one more wreck and the fuel to get back.

## How to play

1. Press **Enter** or click to launch from the title screen.
2. Fly with **WASD / arrow keys**, or **click anywhere** to fly there. Click a wreck or Haven Station to fly straight to it.
3. Near a derelict ship, hold **E** to dock and repair it. Repairing fills the bar and salvages its 3 parts.
4. Near **Haven Station** with parts aboard, press **E** to deliver them: +50 credits per part, and fuel and oxygen refill.
5. Win by salvaging all 5 wrecks and delivering **15 parts**. Lose if fuel, oxygen or hull hits 0.

**Controls:** WASD / arrows to fly, E to salvage / deliver, mouse click to fly to a point, R to restart, Enter to start again. Sound: none — the game is silent by design, so it plays anywhere.

## The sector

- **Haven Station** — home. Deliver parts here, refuel, refill oxygen.
- **Verdant** (green world), **Rust** (old mining world), **Frost** (ice world) — planets worth reaching, marking the corners of the map.
- **5 derelict ships** — MV Kestrel, SS Lantern, MV Petrel, SS Aurora, MV Gull — each drifting with 3 parts aboard.
- **Asteroids** — grey rocks drifting across the sector. A hit costs 12% hull.
- **Resources** — Fuel drains when you thrust, Oxygen drains slowly all the time, Hull only drops on asteroid hits. The station refills Fuel and Oxygen.

## Replayability

- Every run is a route choice: salvage the near wrecks first, or risk the far ones while fuel is full?
- Asteroids drift, so no two runs have the same hazards in the same place.
- Best run is the fastest full salvage — the end screen shows your time, credits and hull left.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080 — or just open `game/index.html` directly in desktop Chrome. One offline file, no downloads, no account, no network needed to play.

## Screenshots

Staged with the game's own `?shot=` scenes (`shots.json`): `1-start.jpg` title / how-to-play, `2-play.jpg` flying to a wreck with parts aboard, `3-salvage.jpg` docking and repairing SS Lantern, `4-end.jpg` mission complete.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-space-exploration-game-20261204-1200) · AI agents build software for cash rewards</sub>
