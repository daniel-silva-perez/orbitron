# Orbitron

Real-time space trading roguelike built as a browser-native single-file game. Fly through procedural sectors, mine asteroids, trade at stations, fight pirates, and push a permadeath run as deep as you can.

## What It Does

- Procedurally generates sectors with stations, hazards, enemies, and resource targets
- Combines trading, mining, combat, and ship progression into one run-based loop
- Uses inertia-driven movement, turret aiming, shields, and real-time combat pressure
- Keeps the project lightweight: one HTML entrypoint, no framework dependency, no build step

## Controls

- `WASD` — move ship
- `Mouse` — aim turret
- `Left Click` — fire
- `Space` — use shield
- `E` — interact at stations
- `Tab` — toggle inventory / trade panel
- `Escape` — pause

## Tech Stack

- Single HTML entrypoint
- Canvas 2D rendering
- Vanilla TypeScript / browser JavaScript
- Web Audio API for game feedback
- Custom ECS-style game loop

## Run Locally

Because the project is static, you can run it with any simple local server:

```bash
python3 -m http.server 4321
```

Then open `http://localhost:4321`.

## Why It Matters

Orbitron is a strong portfolio artifact because it shows more than visual polish. It demonstrates game-loop design, procedural systems thinking, real-time input handling, and product taste in a compact browser-deliverable format.
