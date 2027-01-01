# BLUUNBI

BLUUNBI is the browser-based 3D action game.

## Selected maps

This game is limited to exactly three player-accessible maps:

1. **Loading Room** — the player's starting spawn.
2. **My Personal Reactor HQ** — the personal headquarters destination.
3. **01 Business Tycoon** — the Tycoon arena selected from the testing build and available through the phone.

No other maps are listed in the phone. The Tycoon arena is the only combat arena retained in the map-stage list.

## Player gameplay

- Human-player movement, camera control, aiming, shooting, reload, dodge, and weapon switching.
- Player projectile hit detection, enemy hit reactions, damage, and death effects.
- Enemy combat against the human player in Business Tycoon.
- Personal Reactor HQ and its reactor progression.

**BLUUNBI TESTER 1 and its bot-only AI controls have been removed.** The player uses the shared shooting and combat systems directly.

## Main files

- `index.html` — browser entry point and interface.
- `game.js` — 3D game scene and gameplay systems.
- `styles.css` — HUD, controls, and responsive presentation.
- `WORLD-LOCATION-DIRECTORY.md` — world reference.
- `PLAYER-MECHANICS-BLUEPRINT.md` — mechanics reference.

## Recovery and source preservation

- The original ShooterLand repository remains unchanged.
- Pre-change BLUUNBI state is preserved on `recovery/pre-three-map-player-game-20270101`.
- The first copied baseline is preserved on `recovery/pre-first-game-transfer-20270101`.

## Current status

The three-map phone list, single Tycoon arena list, Loading Room starting flow, and removal of the test bot have been committed. This is **not yet a verified full transfer or deployment**: remaining media/assets, source-repository music references, startup validation, and deployment verification still need to be completed.
