# The Atlantic Trade Route

A MakeCode Arcade game about a British Atlantic trade voyage.

## Objective
Sail from London to the British Caribbean colony, dock at the pier, speak to the trader, collect the cargo, return to your ship, and deliver it to London. Avoid the pirate ship along the way.

## Controls
- Arrow keys: steer the ship or walk as the sailor
- A: disembark at the dock, speak to the trader, or board the ship
- B: use the temporary compass speed boost

## Project structure
- `main.ts`: game setup, map generation, and gameplay events
- `pxt.json`: MakeCode project settings and the sprite asset dependency
- The 200 x 200 world map is built by the isolated `buildWorldMap()` function. The gameplay below it uses MakeCode Arcade sprites, overlaps, controller events, and simple conditions.

Sprite art is provided by the `atlantic-trade-route-assets` extension.
