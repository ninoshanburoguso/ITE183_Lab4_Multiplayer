# ITE183 Lab 4: In-Browser Graphics & Multiplayer Loop

A real-time multiplayer 2D arena game built with HTML5 `<canvas>` and the Bonezegei Scripting Language (BSL) WebSocket server.

## Features
- **60 FPS Render Loop:** `requestAnimationFrame` loop with delta-time (`dt`) movement and smooth linear interpolation (`lerp`) for remote players.
- **Authoritative WebSocket Sync:** 20 Hz position updates and server-validated collision, scoring, and arena state broadcasts over `/game`.
- **Gameplay Mechanics:** Symmetrical espresso-stone obstacles with circle-vs-AABB wall sliding, Spacebar Dash with cooldown ring and motion afterimages, Golden Orbs (`+1 pt`), Ruby Relics (`+3 pts`), 3x streak bonuses, particle bursts, and a live scoreboard and arena feed.

## Controls
- **Move:** `W A S D` or `Arrow Keys`
- **Dash:** `Spacebar`

## Setup & Running Locally
1. Install the BSL `http` dependency:
   ```powershell
   bzg install
