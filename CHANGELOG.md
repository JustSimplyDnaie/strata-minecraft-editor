# Changelog

All notable changes to Strata by JustSimplyDnaie. Versions follow [Semantic Versioning](https://semver.org).
While Strata is in beta (0.x), a MINOR version adds features and a PATCH version only fixes bugs.

## [Unreleased]

## [0.1.0] beta — first release

### NBT editor
- Opens any NBT file: Java (big endian) and Bedrock (little endian), gzip, zlib or uncompressed, Bedrock level.dat header.
- Form view by default:
  - level.dat: settings, spawn, time slider, game rules as checkboxes, abilities, experiments.
  - Players: status, position, inventory and ender-chest grids, effects, spawn point.
  - Entities, containers, signs and spawners.
- Remaining fields grouped into collapsible categories with search.
- Raw NBT tree: edit, add, rename, delete, reorder, SNBT, search, copy/paste.
- World data menu: level.dat, players (searchable), global records and NBT files of the open world.

### Worlds
- Free dnaie.com account required (sign in once in the browser; remembered for 30 days). Worlds never leave your PC.
- World health check: corrupted or unusual chunks, blocks, entities, players and records, with safe fixes.
- Textured 3D view (Pixel Perfection CE by default, or your own pack from your Minecraft install) and player models showing facing and pose.
- Opening big worlds no longer freezes the window: detailed loading screen with Cancel.
- Update check with one-click, verified updates.
- Java 1.13+ (Anvil, LZ4) and Bedrock 1.2.13+ (LevelDB; `.mcworld` opened as a reusable working copy, exported back).
- 2D map with levels of detail, block and biome colouring, measuring, Go to, spawn marker.
- Player markers, merged into numbered clusters when zoomed out. The map opens at the world spawn.
- 3D view with place, break and pick tools, and entity markers.
- Fill, replace, biome fill, copy/paste, delete chunks, find blocks, entity and block-entity lists.
- Structure export/import (.mcstructure / Java structure .nbt) with rotation and mirroring.
- Undo/redo for world edits; backups before first overwrite.

### Player identification
- Investigate tool ("who is this player?"), run on request and cached per player, findings first:
  - who wrote which sign (Bedrock sign writer XUIDs linked to book authors)
  - every item they hold with Go buttons into the inventory editor (shulker contents too)
  - account IDs and places
  - books and authors, renamed items
  - nearby signs, pets, named mobs
  - neighbours and scoreboard
- Per-world nicknames. Bedrock account-ID records folded into their player.
