# IRONFRONT — Tactical Operations

A mobile-first, third-person tactical shooter browser prototype.

## Current playable build
- Arabic tactical lobby with Play, Operator and Arsenal sections.
- Three selectable arenas: Urban District, Desert Base and Industrial Complex.
- Procedural 3D buildings with doors/windows, streets, cover barriers, crates and lighting.
- Three selectable operator looks: Ranger, Breach and Ghost.
- Three selectable weapon profiles: M4 Carbine, Compact SMG and Tactical Shotgun.
- Local 5v5 simulation: player + four allied bots versus five enemy bots.
- Third-person camera, touch movement, drag-to-look, aim, fire, reload, jump, crouch and prone/crawl controls.
- Score, health and ammunition HUD.
- Return-to-lobby control.

## Play
Open the published game on a phone and rotate the device to landscape:

https://prosw-coder.github.io/ironfront-5v5/

The game is designed for a modern browser with WebGL and an internet connection for the Three.js CDN dependency.

## Controls
- Left virtual joystick: move.
- Drag on the right side: rotate camera / aim direction.
- Fire: shoot.
- Aim: shoulder aim.
- Crouch / Crawl: lower the operator profile.
- Swap: cycle the selected weapon.
- Reload / Jump: reload magazine / jump.
- Lobby: return to the main menu.

## Important scope and limitations
This is a playable **offline browser prototype**, not a finished commercial AAA game. The 3D operators, weapons and environments are currently procedural prototype models; they are not production-grade scanned assets or finished animation rigs. The 5v5 match uses local bots only. There is no real online multiplayer, account system, matchmaking, anti-cheat, cloud save, or mobile app package yet.

## Production roadmap
1. Replace procedural characters, weapons, buildings and props with licensed high-quality 3D assets.
2. Add proper skeletal rigs and motion-captured locomotion, crouch, prone, reload and weapon animations.
3. Improve map navigation, cover, collision, sound, effects, optimization and accessibility.
4. Build a production client in Unity 6 + URP for Android and iOS.
5. Add authoritative multiplayer servers, matchmaking, parties, accounts, progression, anti-cheat and live operations.

## Technology
- Current prototype: Three.js + WebGL.
- Production target: Unity 6 + URP.
- 3D pipeline: Blender and licensed game-ready assets.
- Online services: to be selected and implemented as a separate production phase.

## License
All rights reserved unless a separate license is added.
