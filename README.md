# BLUUNBI

BLUUNBI is a browser-based 3D action shooter. This repository is the new BLUUNBI project home and receives a copied browser-game foundation from the ShooterLand project; the original ShooterLand repository remains unchanged.

## Included in this initial transfer

- Three.js 3D game scene, player, camera, controls, weapons, enemies, boss areas, and connected-world implementation from the selected ShooterLand main build.
- Mobile touch controls and desktop keyboard/mouse support.
- Game HUD, settings, map-travel phone, weapon and combat systems.
- Player mechanics blueprint and connected-world location directory.

## Main files

- `index.html` — browser entry point and interface.
- `game.js` — Three.js scene and game systems.
- `styles.css` — HUD, controls, and responsive presentation.
- `WORLD-LOCATION-DIRECTORY.md` — world and location reference.
- `PLAYER-MECHANICS-BLUEPRINT.md` — mechanics design reference.

## Project safety

- The source ShooterLand repository is preserved; this transfer is a copy, not a move.
- The original ShooterLand main commit used for this transfer is `69d575524a73cc48bac653c9fb34b1b9663441f1`.
- The new repository's initial state is preserved in branch `recovery/pre-first-game-transfer-20270101`.
- Before future changes, make a recovery snapshot, preserve existing maps and mechanics, and verify the resulting commit and deployment before calling work complete.

## Current status

This is an initial source transfer, not a claim that the game is finished or deployed. The browser build still needs a clean startup check, dependency and asset validation, and device testing before it is shared with testers.
