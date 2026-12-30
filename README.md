<p align="center"><img src="assets/stratamc-logo.png" alt="StrataMC logo" width="128" height="128"></p>

# StrataMC by JustSimplyDnaie

**The extremely powerful, all-in-one Minecraft NBT editor.**

StrataMC opens Java and Bedrock worlds of any size, from a fresh survival world to a 1 GB+ multiplayer
server, and lets you see and change everything inside them: every NBT value, every player and their
inventory, blocks, biomes, entities, block entities and structures. It also helps you **identify players**
from the clues a world keeps, and checks worlds for corruption. You get a fast 2D map, a 3D view
and undo for world edits. It is one app for Windows, Linux and Android, with no Java runtime or Python needed.

> NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.

---

## What it does

**Simple or Advanced, your choice**
- **Simple** (the default) shows the map, 3D view, players, inventories and world settings, and leaves out the raw data.
- **Advanced** adds the raw NBT tree, database records, every technical field and loose NBT files. Switch at the top right, or under More on a phone.

**NBT editing, made friendly**
- Every NBT file and every NBT record inside a world: level.dat, players, chunks, entities, block
  entities, global records (scoreboard, maps, villages, portals…), loose `.dat` / `.nbt` /
  `.mcstructure` files.
- **Forms instead of raw trees.** level.dat opens as World settings, Spawn, Time and weather, and
  Game rules (as checkboxes), plus Abilities and Experiments. Players open as Status, Position, an
  **inventory, ender-chest and container screens that look like the game's**, with item icons from your texture pack and game-style tooltips, Effects and Spawn point. Containers,
  signs and spawners get their own forms.
- Every other field is **grouped by category** (Identity, Health & combat, Position & movement,
  Inventory & items…), each collapsible and searchable.
- The **raw NBT tree** is one click away in Advanced mode: add, rename, delete and reorder tags, edit as SNBT, search,
  copy and paste. Big or little endian; gzip, zlib or uncompressed; Bedrock level.dat headers are kept.

**World editing**
- Open a world folder, a `.mcworld` or a zipped Java world directly. StrataMC works on its own copy of a `.mcworld` or `.zip`. Bedrock worlds export as `.mcworld`, Java worlds as a `.zip` for your saves folder.
- **2D map** of the whole world with levels of detail; worlds with about 190,000 chunks open and pan smoothly.
  - Block or biome colouring, grid, scale bar, measuring, Go to.
  - Spawn and player markers, with nearby players merged into numbered clusters.
- **Your colours**: six colour schemes, each dark or light. StrataMC follows your system, or you choose.
- **3D view**: fly around with real block shapes and textures, on a PC or a phone. Place, break and pick blocks, see players and entities, and open chests, signs and mobs with a click. Hide everything above a height to look inside houses and caves, and save what you see as a picture.
- Selections: fill, replace, biome fill, copy/paste, delete chunks, find blocks, list entities.
- **Structures**: export and import `.mcstructure` (Bedrock) and structure `.nbt` (Java) with rotation and mirroring.
- **Undo / redo** for world edits; a backup before StrataMC first overwrites a file.

**World health check**
- Scans every chunk, block, entity, player and record for corrupted or unusual data: broken chunks,
  dangling or orphaned entities, block entities with no block, impossible player values, bad items and more.
- Safe, specific fixes, one at a time or all of a kind. Fixes that can be undone are marked; the rest ask you to confirm first.

**Player identification**
- Every player in one searchable list. Bedrock account-ID records are folded into their player.
- **Investigate: "who is this player?"** Minecraft doesn't save gamertags in a world, so StrataMC gathers the clues the
  world does hold, on request, for one player at a time:
  - account IDs, last position, bed, game mode and level
  - every item they hold, including inside shulker boxes, each with a **Go** button that opens it in the
    inventory editor
  - books they carry, with their authors and the authors' Xbox account numbers (XUIDs)
  - **who wrote which sign**: Bedrock signs keep their writer's XUID, so StrataMC links them to the names
    in books
  - signs near their base, pets they own, named mobs nearby, neighbours and scoreboard scores
  - the most telling findings are listed first
- Please respect players' privacy: Investigate is for running and repairing your world, not for
  tracking people down.
- Nicknames you give players are kept on your PC per world.

**Worlds on this PC**
- The sidebar finds your worlds automatically: Minecraft Java, Bedrock (including Store and Preview) and the
  Prism, MultiMC, CurseForge, Modrinth, ATLauncher and GDLauncher launchers. A world opens as a safe copy, so
  the game's own save is never touched while you work.
- **Export to Minecraft** puts your edited world back into the game, as a new world ("Strata-<name>") or by
  replacing the save it came from. The old save is moved to StrataMC's backups first, and it refuses while
  Minecraft is running.
- Several worlds and NBT files open at once in tabs.

**Cheats scan**
- Finds cheat settings (Bedrock commands and the achievements lock, creative default, experiments, behaviour
  packs; Java allowCommands and data packs) and cheat activity (creative or operator players, command blocks,
  items survival can't have, over-max enchantments and stacks, changed game rules).
- "Just turn cheats off" or "Remove everything cheat-related" picks the fixes for you to review. A backup is
  made first, and Bedrock achievements come back on. Marketplace Add-Ons are told apart, since they keep
  achievements on.

**Players**
- **Save a player** as NBT or as a `.strataplayer` file, and **Apply profile from…** to copy their inventory,
  armour, ender chest and more onto another player, never their identity.
- **Transfer player…** packs everything a player owns (inventory, ender chest, XP as bottles) into nested
  shulker boxes or a double chest, then empties them.
- **Book reader**: written books and books & quills open as pages.

**Packs**
- Create and edit Bedrock resource and behaviour packs, Java resource packs and datapacks: details, files,
  texture previews and JSON with error checking. Import and export .mcpack, .mcaddon and .zip.
- Add, rename and delete files with undo, and **install a pack into Minecraft** with one click.
- Java packs up to Minecraft 26.4, with the oldest and newest version you choose.
- Convert texture packs between Java and Bedrock, with a list of anything that didn't convert.
- **Command builder:** ready-made commands for both editions (iron shops, kits, effects, titles,
  scoreboards…), copied or saved straight into your pack as functions.
- **This world's packs:** see the behaviour and resource packs (Bedrock) or datapacks (Java) of every open world, copy or export them, and apply, add or remove them with a backup first.
- Packs in Minecraft's folders are only read; StrataMC works on its own copies.

**Servers**
- **Beacon** (until 0.34 called Bedrock forwarding, or LAN relay in the Android app): show a Bedrock server in the LAN games
  list of the devices on your network, and join it from there, with the PC or the Android app in between. StrataMC lets the device in and
  sends it on; after that it plays on the server directly. Tested on iPhone, Android, PC and PlayStation.
- **Host a server:** get the official Bedrock or Java server from Mojang with one click (after you accept the
  [Minecraft EULA](https://aka.ms/MinecraftEULA)), or pick one you already have. Live console, easy settings, player lists,
  texture packs, backups and one-click world copy. One button shows a Bedrock server to your friends through Beacon. Players read
  why the server restarts or stops, with a countdown. It runs as long as StrataMC is open. Every server gets its own folder, so the ones you have stay as they are. A Java server
  needs Java on your PC. For Bedrock, StrataMC sets the ports joining needs, points out an empty allow list and helps with
  Windows Firewall (only after you accept Windows' own prompt). On Windows, protection like Smart App Control can block a server program; StrataMC tells you when it does.

**Discord**
- Rich Presence (Settings → Discord, on by default): shows "Editing a Minecraft world" on your Discord profile, or that you're hosting or relaying a server; the world name and Beacon's Xbox name only if you allow it.

**Optimise**
- See where a world's space goes (orphan entities, bloated palettes, unused maps, old records…) with
  Safe / Review / Risky labels, previews, undo or a backup, and database compaction.

**Windows warns about a download?** "Windows protected your PC" shows because StrataMC isn't signed. First compare the
file's SHA-256 with the one on the release page. Then "More info" > "Run anyway" should start it. Where Smart App
Control is on, Windows may block StrataMC altogether.

## AI assistants (MCP and command line)

Ask an AI assistant to find things in a world ("where are the elytras?", "who wrote the sign saying welcome?") and let StrataMC show them, or to build: houses, towers, command-block systems and shops, with undo.

- **Build with AI:** fills, hollow boxes and walls, spheres, domes, cylinders, cones, pyramids, clone/move with rotation, structure files (.nbt, .mcstructure, .schem), and a `build` tool that runs many steps as one undo. Command block chains, signs and filled chests in one call.
- **Blueprints:** copy any build as compact text (`export_blueprint`) and place it anywhere (`place_blueprint`), turned or mirrored, Java or Bedrock.
- **World analysis:** `world_overview`, top-down text maps, block statistics for whole areas, block finders with per-chunk counts, entity counts, scoreboards and build-vs-blueprint checks, all in short answers that save the assistant's usage.
- **Raw NBT** for power users and AI: keys, paths, Bedrock database records and world files, with automatic backups.
- **Packs:** assistants can list, read, create, convert and write packs and functions inside StrataMC's packs folder.
- **Your own server (opt-in):** an assistant can see if the server you host in StrataMC is running and who's playing, read its console, send commands and build with `setblock`/`fill`.
- **Play with an AI (opt-in):** Servers → AI player lets an assistant join your Bedrock server, or a world open on a console, phone or PC in your home network, as a player of its own: it follows and guards you, gathers, crafts, builds and chats. You set where it plays, whom it belongs to and what it may do. A server can have settings of its own, and when you ask, the AI moves to another server, world or Realm where you've allowed it. It joins as a guest. It can also use a Microsoft account, but that account can be banned for it: StrataMC has to tell Minecraft's sign-in that it is Minecraft, which isn't approved. A model on your own PC can use it too, over a local address with a token that the page shows.
- **Companion (Android):** the same player without an AI, for phones and tablets. See Android below.
- **Guide:** the `help` tool (and the `strata://guide` resource) teaches assistants the tools and recipes.

- **Needs preferences sync:** since 0.25, AI assistants only work with preferences sync on (Settings → AI assistants → "Turn on preferences sync…"). It keeps your StrataMC settings and nicknames in your dnaie.com account, and since 0.30 the AI player's settings (unless you switch that off) and, only if you want, its Microsoft sign-in, locked so that dnaie.com can't open it. Your worlds stay on your PC.
- **MCP server:** `strata.exe --mcp`. For Claude Code: `claude mcp add --scope user strata -- "C:\path\to\strata.exe" --mcp`. For Claude Desktop and other clients: `{"mcpServers":{"strata":{"command":"C:\\path\\to\\strata.exe","args":["--mcp"]}}}`. Settings → AI assistants has buttons that copy these.
- **Command line:** `strata find-items --item elytra`, `strata find-signs --text welcome`, `strata list-players`, `strata investigate <player>`, `strata show --x 100 --z -20 --3d`, `strata call <tool> '<json>'`, `strata tools`, `strata help`. Add `--json` for structured output.
- **Changing worlds (opt-in):** with Settings → AI assistants → "Let AI assistants change the open world" (off by default, needs the read switch), assistants can also `set_blocks` (up to 4,096 per call), `set_nbt` (player, level.dat or block entity, e.g. `Inventory[3].Count`), `give_item`, `remove_item`, `transfer_player` (everything a player has into one shulker box for somebody else, as "Transfer player…" does it; a dry run unless `dry_run` is false) and `apply_health_fix`. Every change shows in the status bar and under "Recent AI changes"; block changes undo with Ctrl+Z, player and level.dat changes are backed up next to the world first. Changes go to StrataMC's copy and reach Minecraft only when you save and export. CLI: `strata set-blocks`, `set-nbt`, `give-item`, `remove-item`, `transfer-player`, `apply-health-fix`; `--world <folder> --allow-writes` edits a folder in place but never one of Minecraft's own save folders.
- **The server you host (opt-in):** Settings → AI assistants → "Let your AI send commands to the server you host" (off by default, needs the read switch) turns on `server_status`, `server_console`, `server_command` and `server_build`, only for the server this StrataMC started, never for one it forwards. Commands for playing and building work (on a Bedrock server only while its cheats are on); `stop`, `op`, `kick`, `ban`, the allow list, game rules, functions and commands StrataMC doesn't know need a second switch. One command per call, at most 20 in 10 seconds; every command is listed under "Commands from your AI". There's no undo on a running server. Console text comes from your players: it's passed on marked as data and without network addresses, but an assistant can still be misled by it.
- Read tools: with `--world <folder>` (or the `world` argument) a world is opened read-only. Like every tool, it needs preferences sync turned on in StrataMC (Settings → AI assistants). Without `--world` they use the world open in StrataMC, which needs Settings → AI assistants → "Let AI assistants on this PC read the open world" (off by default). That link only listens on 127.0.0.1 and needs a secret token stored in `%LOCALAPPDATA%\Strata\mcp-link.json`.
- Privacy: world data you ask about (player names, XUIDs, positions, sign text, books, and the console with its chat if you turn that on) is sent to your AI assistant's provider. Only enable this for worlds you're allowed to share.

## Supported versions

| | |
|---|---|
| **Java Edition** | 1.13 to 26.4 (Anvil worlds, including LZ4-compressed chunks) |
| **Bedrock Edition** | 1.2.13 and newer (LevelDB worlds, sub-chunk formats 1, 8 and 9; `.mcworld`) |
| **NBT files** | Any NBT file (`.dat`, `.nbt`, `.mcstructure`, `.schem`, `.litematic`…): big or little endian, gzip, zlib or uncompressed |

Older and other editions are on the [roadmap](#roadmap).

## Account

StrataMC needs a free **dnaie.com account**. You sign in once in your browser, and StrataMC remembers you for 30 days. That is the only requirement: no payment and no subscription. (Already have a Retesseo Loop account? You can pick it on the dnaie.com sign-in page.)

**Privacy:** StrataMC signs in only to check your account. Your worlds and files never leave your device unless you share them, and there is no tracking or telemetry.

## Download

Windows 10/11 (64-bit). Download `strata.exe` from the latest release and run it; there's no installer.
Most small versions are for Windows only.

**Linux:** download `strata-linux-x86_64.tar.gz` (or `strata-linux-aarch64.tar.gz` for ARM) from
[version 0.38.0](https://github.com/JustSimplyDnaie/strata-minecraft-editor/releases/tag/v0.38.0), the newest one for Linux, unpack it,
then run `./strata`, or `./install.sh` to add it to your apps menu. Settings and data live in
`~/.local/share/strata`.

**Android:** 8.0 or newer on a 64-bit ARM phone or tablet. Download `strata-android-arm64.apk` from
[version 0.38.0](https://github.com/JustSimplyDnaie/strata-minecraft-editor/releases/tag/v0.38.0), the newest one for Android, and open it; Android asks you to allow installs from your browser the first time. The phone app has its
own interface, made for touch: the 2D map with area selection, players and inventories, world settings, NBT editing,
world checks and Beacon. Tablets get the PC layout. Android doesn't have placing blocks in 3D, server hosting, AI
assistants and the AI player, Discord or preferences sync, and phones don't have the pack editor. Minecraft on Android hides its worlds from other apps:
**Get a world from Minecraft** in the app shows the ways to get one out. Beacon
in the app works with Minecraft Bedrock (tested on iPhone, Android, PC and PlayStation).

**Companion on Android:** a second player that joins your world, follows you and guards you. It goes by simple rules,
without an AI assistant, and needs no account. Press Start on its page (More → Companion), then open your world in
Minecraft on the same phone, with "Multiplayer" and "Visible to LAN players" on. It can also join a world open on another device
in your home network, or a server that lets guests in (elsewhere only if you're allowed to use it there). **Follow me**,
**Come here**, **Stay**, **Guard me**, **Stop** and **Leave** are on its page and on a round button over Minecraft, if you allow
"Display over other apps". The notification has the most important ones. Orders in the game work too: `/tell <its name> follow me`.
It plays only while Minecraft is in front. Everything stays on the phone: it talks only to the world or server you
chose, and nothing about it goes to dnaie.com.

To check the download, compare its SHA-256 with `strata-android-arm64.apk.sha256` on the release page: on a computer,
`Get-FileHash strata-android-arm64.apk` (Windows PowerShell) or `sha256sum strata-android-arm64.apk` (Linux).

If you had an earlier test build of StrataMC on your phone, export your worlds from it and uninstall it first.
Uninstalling deletes the worlds in the app.

The 3D view needs a GPU with DirectX 12 or Vulkan.

StrataMC checks for updates on start. When a new version is out, it asks before updating, and only installs an update that JustSimplyDnaie signed (on Windows and Linux; on Android, the system checks that itself).

Windows may warn that the publisher is unknown, because the app isn't code-signed yet. Each release
lists the file's SHA-256 so you can check your download.

**Always keep a backup of worlds you care about.** StrataMC never edits a `.mcworld` or `.zip` in place, and in
Simple mode it opens Minecraft's own worlds as a copy. It does edit other world folders you open directly (and in
Advanced mode any folder), so back those up first. It doesn't change a world that's open in Minecraft.

## Versioning

StrataMC uses [Semantic Versioning](https://semver.org): `MAJOR.MINOR.PATCH`.

- **While in beta (0.x):** a new MINOR version (0.38.0) brings a batch of new features for all systems; a PATCH version (0.38.1) brings
  fixes and small improvements, mostly for Windows only.
- **The letter behind it:** `b` is a published version (beta), `a` one that's only being tried out.
- **From 1.0.0:** a new MAJOR version is reserved for changes that could affect how your existing files are handled.
- **Version and build:** each build shows its version and build stamp in **Help → About** and in the
  sidebar, for example `StrataMC 0.38.0b (2026-12-27 · c297e91)`.
- **Changelog:** every release is listed in [CHANGELOG.md](CHANGELOG.md).

## Roadmap

- **Wider version support**, built so new formats plug in without touching the editor:
  - Java Edition before 1.13: numeric block IDs, McRegion and Alpha worlds.
  - Bedrock / Pocket Edition before 1.2.13: legacy sub-chunks, LevelDB-era worlds, then `chunks.dat` worlds.
  - Minecraft Education Edition worlds, and console Bedrock exports.
  - Legacy Console Edition saves (Xbox 360 / PS3 / Wii U / Switch) as a stretch goal.
  - Version-aware forms that show only the fields your game version uses.
- macOS builds.

## Terms

StrataMC is free to use. You may not sell it or redistribute modified copies. It is provided "as is",
without warranty of any kind; use it at your own risk and keep backups.
© 2026 JustSimplyDnaie. All rights reserved.

Minecraft is a trademark of Mojang Synergies AB. StrataMC ships no Mojang assets.

The 3D view's default textures are **Pixel Perfection Chorus Edition** by XSSheep and contributors,
licensed CC BY-SA 4.0 (https://github.com/Athemis/PixelPerfectionCE). They are downloaded
separately and are not part of StrataMC. You can also use your own resource pack. See
THIRD_PARTY_NOTICES.txt for the open-source libraries StrataMC uses.
