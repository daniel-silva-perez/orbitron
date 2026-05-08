# Orbitron — Real-Time Space Trading Roguelike

## What is it?
A top-down space trading roguelike where you navigate sectors, trade goods, fight enemies, and upgrade your ship — all in real-time with procedural generation and permadeath.

## Controls
- **WASD** — Move ship (physics-based with inertia)
- **Mouse** — Aim turret
- **Left Click** — Fire weapons
- **Space** — Use shield
- **E** — Interact (docked at station)
- **Tab** — Toggle inventory/trade panel
- **Escape** — Pause menu

## Core Loop
1. Jump into sector (procedurally generated with asteroid fields, stations, enemies)
2. Mine asteroids for ore, trade at stations, fight pirates
3. Earn credits → upgrade ship → survive deeper sectors
4. Permadeath: one life, one run

## Entities
- **Player ship** — Physics-based movement, directional shield, homing missiles + auto-cannon
- **Pirates** — 3 types (scout=speedy/weak, fighter=balanced, cruiser=heavy/damaging)
- **Asteroids** — Mining target, also collision hazard
- **Stations** — Repair, refuel, trade, buy upgrades
- **Planets** — Atmosphere bodies (visuals)
- **Black holes** — Gravity wells that pull ships in (dangerous)
- **Debris fields** — Navigational hazards

## Tech Stack
- **Single HTML file** — Canvas 2D, vanilla TypeScript, no build step
- **Game engine** — Custom ECS-style loop at 60fps with delta-time
- **Rendering** — Canvas 2D with glow effects (shadowBlur)
- **Audio** — Web Audio API for laser shots, explosions, ambient hum

## Project Name
Orbitron (fresh, not used before in our projects)