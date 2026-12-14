# ECOPOIESIS — Planetfall

A browser-based 2D/2.5D planetary factory, terraforming, exploration, and defense game.

## Run
Open `index.html` locally or enable GitHub Pages for the repository's `main` branch, using the root folder.

## Current playable foundation
- Seeded, procedurally generated terrain and biome regions.
- Eight biome identities with biome-specific mineral deposits and rarity tiers.
- Player movement, camera follow, local scanning, and resource sampling.
- Construction menu with production, power, terraforming, defense, and transport categories.
- Extractors, smelters, solar arrays, bio-domes, atmospheric processors, drills, walls, pulse turrets, ammo fabricators, condensation pumps, rail hubs, and an orbital climate array.
- Terraforming Index progression with atmosphere/stability milestones and biome adaptation hooks.
- XP and level-based construction licenses.
- Hostile lifeform waves, automatic turret targeting, projectiles, and structure damage.
- Inventory, expedition log, map view, and local autosave.

## Controls
- WASD / arrow keys: move
- E: scan nearby biome and mineral seam
- B: open construction
- M: open biome survey
- Right-click: scan in the facing direction
- Escape: close the current panel
- Bottom toolbar: access construction, map, tech, inventory, scan, log, and pause

## Development notes
This is the first playable systems foundation, not the final content-complete game. The data structures are intentionally centralized so additional ores, recipes, machines, train logistics, biome transformations, lore discoveries, and defense units can be added without replacing the core simulation. The current rail hub is a construction placeholder for the later rail network. The current production model is a lightweight prototype; full connected factory logistics, deeper crafting chains, save slots, and expanded enemy/ecology behavior are planned next.
