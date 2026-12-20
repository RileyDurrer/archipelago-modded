# Archipelago Modded: mod list (planning)

Base: **NeoForge, Minecraft 1.21.1**. Themes: tech/automation, exploration, vanilla+.
Multiplayer: dedicated server on the home server.
Keystone: **Create Aeronautics**.
World: an **archipelago**, with no continents and no massive islands. Decided
2026-11-22: Tectonic stays on its default config, and Riley picks a seed with
the right island layout when the world is created. If no seed works, the
fallbacks are tuning Tectonic (Ocean Offset, Continents Scale, the Islands
settings) or Sky Archipelago (see Watchlist).

Started 2026-11-19. Versions and sides were checked against the Modrinth API on
2026-11-19 unless noted. This list is the pack's credit record until the mods
are installed (see [CREDITS.md](../CREDITS.md)).

Status key: **Batch N** = planned, added in build batch N · **Undecided** =
waiting on Riley · **Watchlist** = wanted, not ready yet · **Dropped** = decided
against (reason given).

## Planned

### Batch 1: keystone and performance
| Mod | Source | Version checked | Sides (client/server) | Licence | Notes |
|---|---|---|---|---|---|
| Create | Modrinth `create` | 6.0.10+mc1.21.1 | optional / required | Create Mod License | |
| Create Aeronautics (bundled: Simulated, Aeronautics, Offroad) | Modrinth `create-aeronautics` | 1.3.2+mc1.21.1 | required / required | Simulated Project License | Keystone |
| Sable | Modrinth `sable` | 2.0.6+mc1.21.1 | required / required | PolyForm Shield 1.0.0 | Required by Aeronautics. Its page warns it often conflicts with other mods |
| Waterworks | Modrinth `waterworks` | 1.2.2.1 | required / required | All Rights Reserved | Hides water inside hulls (water occlusion), plus sailing, waves, sinking |
| Sodium | Modrinth `sodium` | mc1.21.1-0.8.13-neoforge | required / unsupported | PolyForm Shield 1.0.0 | Open Aeronautics bug report: vertex glitch with Sodium. Test first |
| Iris | Modrinth `iris` | 1.8.14-beta.1 | required / unsupported | LGPL-3.0 | Open Aeronautics bug report: visual glitch with shaders. Test first |
| FerriteCore | Modrinth `ferrite-core` | 7.0.3-neoforge | optional / optional | MIT | |
| ModernFix | Modrinth `modernfix` | 5.27.27+mc1.21.1 | optional / optional | LGPL-3.0 | |
| Lithium | Modrinth `lithium` | mc1.21.1-0.15.4-neoforge | optional / optional | LGPL-3.0 | |
| Entity Culling | Modrinth `entityculling` | 1.12.1 | required / unsupported | tr7zw Protective License | |
| ImmediatelyFast | Modrinth `immediatelyfast` | 1.6.15+1.21.1-neoforge | required / unsupported | LGPL-3.0 | |
| spark | Modrinth `spark` | 1.10.124-neoforge-1.21.1 | optional / optional | GPL-3.0 | Server lag profiling |

### Batch 2: tech
| Mod | Source | Version checked | Licence | Notes |
|---|---|---|---|---|
| Create Crafts & Additions | Modrinth `createaddition` | neoforge-1.21.1-1.7.2 | MIT | Electricity |
| Create: Enchantment Industry | Modrinth `create-enchantment-industry` | 2.5.4b | LGPL-3.0 | |
| Create: Copycats+ | Modrinth `copycats` | (latest 1.21.1) | | Light blocks for ship hulls |
| Create Big Cannons | Modrinth `create-big-cannons` | 5.11.7 (2026-06-22) | Create Big Cannons License | Airship combat. Needs Ritchie's Projectile Library (`rpl`, MIT). Many open crash reports with Aeronautics/Sable; must pass the cannon tests below or move to Watchlist |
| Ritchie's Projectile Library | Modrinth `rpl` | (latest 1.21.1) | MIT | Required by Big Cannons |
| Create: The Factory Must Grow (TFMG) | Modrinth `create-tfmg` | 1.2.0 (2026-01-07; tagged for all 1.21.x, so confirm the jar loads on 1.21.1, else 1.1.1 `tfmg-1.1.1-1.21.1.jar`) | MIT Non-AI License | Requested by players 2026-11-22: oil, refining, diesel and engines for a shared power plant and a fuel depot. Only reported Sable issue is a model-loading warning ([Sable #1430](https://github.com/ryanhcode/sable/issues/1430)). Test: a TFMG engine running on a moving ship |
| Create: Numismatics | Modrinth `numismatics` | 1.1.0+neoforge-mc1.21.1 (2026-08-27) | LGPL-3.0 | Requested by players 2026-11-22: currency, bank accounts and vendor blocks, so players can sell power and goods. No Sable issues found |
| Farmer's Delight | Modrinth `farmers-delight` | 1.21.1-1.3.4 (2026-08-29) | MIT | Added by Riley 2026-11-21: crops, meals and cooking blocks (pot, stove, skillet, cutting board). No dependencies. Supports AppleSkin and JEI. Its chest loot uses vanilla tables, so most YUNG's chests won't carry it. Cooking-pot and cutting-board dupes on ship assembly are fixed ([FD #1278](https://github.com/vectorwing/FarmersDelight/issues/1278), [Sable #612](https://github.com/ryanhcode/sable/issues/612)); a general container dupe is still open ([Sable #170](https://github.com/ryanhcode/sable/issues/170)). Test: assemble a ship with a full cooking pot |
| Create Slice & Dice | Modrinth `slice-and-dice` | 4.3.4 (2026-09-20) | All Rights Reserved; modpacks allowed when downloaded unmodified from official sources | Added by Riley 2026-11-21: automates Farmer's Delight with Create (Slicer, Mixer cooking, sprinklers). Needs Kotlin for Forge. Supports Aeronautics ships since 4.3.0 ([#297](https://github.com/PssbleTrngle/SliceAndDice/issues/297)); sprinklers on ships are "a bit experimental" per the author ([#281](https://github.com/PssbleTrngle/SliceAndDice/issues/281)) |
| Create: Additional Logistics | Modrinth `create-additional-logistics` | 1.4.5 (2026-01-14) | MIT | Added by Riley 2026-11-21. Stops factory gauges flooding the network with ingredient packages. See [storage research](research/2026-11-21-create-storage.md) |
| Create: Re-Packager Fix | Modrinth `create-re-packager-fix` | 1.1.0 (2026-09-12) | MIT | Added by Riley 2026-11-21. Server-side patch for Create 6.0.10's open re-packager dupe ([Create #8082](https://github.com/Creators-of-Create/Create/issues/8082)); remove once Create fixes it |
| Create: Vibrant Vaults | Modrinth `create-vibrant-vaults` | 0.3.2 (2025-03-31) | MIT; modpacks must take downloads from Modrinth, which packwiz does | Added by Riley 2026-11-21. Vault styles, shipping containers, colour-coded frogports and packagers |
| Storage Drawers | Modrinth `storagedrawers` | 1.21.1-13.11.4 (2025-09-14) | MIT | Added by Riley 2026-11-21 as simple storage for players who find Create logistics hard. Works with Create funnels. Bases only: on ships, drawer contents don't render ([Sable #178](https://github.com/ryanhcode/sable/issues/178)) and taking items out causes lag ([Sable #761](https://github.com/ryanhcode/sable/issues/761)) |
| Kotlin for Forge | Modrinth `kotlin-for-forge` | (latest 1.21.1) | | Required by Slice & Dice |
| Sophisticated Backpacks | Modrinth `sophisticated-backpacks` | 1.21.1-3.26.22.2257 | All Rights Reserved | |

### Batch 3: world and exploration
| Mod | Source | Version checked | Licence | Notes |
|---|---|---|---|---|
| Terralith | Modrinth `terralith` | 2.6.2 | Stardust Labs License | Server-side world generation. 2.6.x needs Lithostitched ([Modrinth](https://modrinth.com/mod/terralith)). Kept by Riley 2026-11-21 after seeing its biomes |
| Tectonic | Modrinth `tectonic` | 3.0.28-neoforge-21.1 | MIT | Server-side world generation. Needs Lithostitched; has built-in Terralith support ([Modrinth](https://modrinth.com/mod/tectonic)) |
| YUNG's Better Dungeons, Mineshafts, Strongholds, Desert Temples, Jungle Temples, Ocean Monuments, Nether Fortresses, Witch Huts | Modrinth `yungs-better-*` | 1.21.1-NeoForge (2024–25 builds) | LGPL-3.0 | Server-side; need YUNG's API |
| When Dungeons Arise | Modrinth `when-dungeons-arise` | 2.1.68 | All Rights Reserved | Includes sky dungeons, good airship targets |
| Explorify | Modrinth `explorify` | v1.6.6 | All Rights Reserved | |
| Structory | Modrinth `structory` | 1.3.17 | Stardust Labs License | |
| Nullscape | Modrinth `nullscape` | 1.2.14 | Stardust Labs License | |
| Aquamirae | Modrinth `aquamirae` | 7.2.13 | Obscuria Modding License | Kept by Riley 2026-11-21, checked against Terralith and Tectonic the same day. Needs Fragmentum (5.0.0+) and GeckoLib (4.8.0+). The Ice Maze is not a new biome: a biome modifier turns vanilla deep frozen and deep cold oceans into it (config `ice_maze_biomes`), and Terralith still generates both, so there is nothing for it to drop. Watch for: the Ice Maze covering huge areas with Tectonic's oceans ([Aquamirae #18](https://github.com/ObscuriaLithium/aquamirae/issues/18); fix by limiting it to `deep_frozen_ocean`), and pirate structures spawning too low ([Aquamirae #45](https://github.com/ObscuriaLithium/aquamirae/issues/45), reported on 1.20.1). Test with `/locate structure aquamirae:pirate_ship`. No Sable or Aeronautics reports found |
| Artifacts | Modrinth `artifacts` | 13.2.5 | MIT | Kept by Riley 2026-11-21 for exploration. Loot only lands in vanilla loot tables, so most YUNG's rooms, Structory and probably When Dungeons Arise won't carry it; campsites, mineshafts and temples will. See [Artifacts loot research](research/2026-11-21-artifacts-loot.md) |
| Naturalist | Modrinth `naturalist` | 2.0.7+1.21.1-neoforge | Custom | |

### Batch 4: vanilla+ / QoL
| Mod | Source | Version checked | Licence | Notes |
|---|---|---|---|---|
| JEI | Modrinth `jei` | 19.70.0.469 | MIT | Recipe viewer |
| Jade | Modrinth `jade` | 15.10.6+neoforge | CC-BY-NC-SA-4.0 | |
| Xaero's World Map | Modrinth `xaeros-world-map` | neoforge-1.21.1-1.47.0 | All Rights Reserved | |
| AppleSkin | Modrinth `appleskin` | 3.0.9+mc1.21 | Unlicense | |
| Controlling | Modrinth `controlling` | 19.0.5 | MIT | |
| Carry On | Modrinth `carry-on` | 2.2.6 | LGPL-3.0 | |
| Carry On + Create Aeronautics Compat | Modrinth `carryon-aeronautics-compat` | (latest 1.21.1) | | Lets Carry On work on moving ships; server-side |
| Comforts | Modrinth `comforts` | 9.0.5+1.21.1 | LGPL-3.0 | |
| Polymorph | Modrinth `polymorph` | 1.2.0+1.21.1 | LGPL-3.0 | |
| GraveStone Mod | Modrinth `gravestone-mod` | neoforge-1.21.1-1.0.40 | All Rights Reserved | |
| Chunky | Modrinth `chunky` | 1.4.23 | GPL-3.0 | Pre-generate the world on the server |
| Create: Winery | Modrinth `create-winery` | 2.0.3 (2026-10-24), `create_winery-2.0.3-neoforge-1.21.1.jar`, 0.5 MB | All Rights Reserved | Requested by Riley 2026-12-18. Create add-on: grapes, wine and a winery build. Client and server. Requires Create (already in the pack); JEI optional. Not tested with Sable or Aeronautics; Riley loads the final pack and reports problems |
| Book of Dragons | Modrinth `book-of-dragons` | 1.4.2 (2026-11-18), `bookofdragons-1.4.2-1.21.1.jar`, 13.7 MB | All Rights Reserved | Requested by Riley 2026-12-18. Dreamworks Dragons creatures and more. Client and server. Requires FAUNA Engine (below). Not tested with Sable, Aeronautics or Tectonic; Riley loads the final pack and reports problems |
| FAUNA Engine | Modrinth `fauna-engine` | 1.3 (2026-11-18), `faunaengine-1.3+1.21.1-neoforge.jar`, 3.8 MB | All Rights Reserved | Required by Book of Dragons. Client and server |
| Book of Dragons: Playable Dragons | Modrinth `playabledragons` | 3.11.0 (2026-12-11), `playabledragons-1.21.1-3.11.0.jar`, 3.2 MB | All Rights Reserved | Added with Book of Dragons 2026-12-18 (official add-on, picked by Claude; drop if too much). Lets a player become a dragon (Rite of Shadows, real flight). Client and server. Requires Book of Dragons. Not tested with Sable or Aeronautics |
| Dragonlift | Modrinth `dragonlift` | 1.0.8 (2026-12-17), `dragonlift-1.0.8.jar`, 11 KB | All Rights Reserved | Added with Book of Dragons 2026-12-18 (picked by Claude). One keybind (V): a following dragon catches you mid-fall or mid-glide. Client and server. Add-on for Book of Dragons and FAUNA Engine |
| Hands-On Delight | Modrinth `handson-delight` | 1.10.0+1.21.1-neoforge (2026-12-12), `handson_delight-neoforge-1.21.1-1.10.0.jar`, 2.2 MB | MIT | Requested by Riley 2026-12-18. Farmer's Delight add-on: its cooking menus become interactive in-world stations. Client and server. Requires Farmer's Delight (batch 2) and Diegesis (below); EMI, REI and JEI optional. Sable compatibility issues ([#3](https://github.com/Pocky-l/handson-delight/issues/3), [#13](https://github.com/Pocky-l/handson-delight/issues/13), [#42](https://github.com/Pocky-l/handson-delight/issues/42)) are closed; test a cooking pot on a ship |
| Diegesis | Modrinth `diegesis-api` | 1.0.0-beta.27+1.21.1-neoforge (2026-12-14), `diegesis-neoforge-1.21.1-1.0.0-beta.27.jar`, 2.1 MB | MIT | Required by Hands-On Delight. Client and server. Beta |
| Living Wind | Modrinth `living-wind` | 1.5.1 (2026-12-17), `LivingWind-NeoForge-1.21.1-v1.5.1.jar`, 20.9 MB | All Rights Reserved | Requested by Riley 2026-12-18. Dynamic wind: particles, sounds, weather and dimension-specific wind. Client and server. No required dependencies. Has direct Create, Create Aeronautics and Sable integration: wind forces on sails (and optionally other moving contraptions, experimental) and Create windmill bearings scaled by wind strength. Open bug: Create sails do not react to wind on a Sable assembly when Create: Deep Seas is installed ([#47](https://github.com/MacatMovie/Living_Wind/issues/47); we do not have Deep Seas). Test: a sail on an Aeronautics ship, with Waterworks. A client-only edition (`living-wind-client-edition`) exists; not used, since wind forces need the server |
| Create: Sky | CurseForge `create-sky` (project 1809901); not found on Modrinth | 0.1.2 (2026-11-23), `createsky-0.1.2.jar`, size not stated | All Rights Reserved | Requested by Riley 2026-12-18 ("a cloud mod"; not the Fabric 1.20.1 skyblock mod of the same name on Modrinth, nor Create: Sky Realm). Replaces flat clouds with large 3D block clouds; with Create Aeronautics, airships can be struck by lightning in storms. Client and server: the clouds work as a client mod, but local storms need it on the server. No required dependencies; Distant Horizons and Aeronautics optional; steps aside for shader packs. Sable, Sodium and Iris compatibility not stated. Early version (0.x). Author LockBoss (Create: Sky Team); no source or issue tracker, only a Discord. Download policy unstated: confirm packwiz can fetch it. Riley loads the final pack and reports problems |
| Create: Aeroworks | Modrinth `create-aeroworks` | 1.5.0+mc1.21.1 (2026-08-27), `aeroworks-1.5.0.jar`, 0.8 MB | Create-Aeroworks-License ([text](https://github.com/aeroworks-hangar/aeroworks-license/blob/main/LICENSE.md); not yet read, check before shipping) | Requested by Riley 2026-12-18. Add-on for Create Aeronautics: Gyroscope (keeps a ship level, powered by rotation) and Joystick, with more blocks planned. Client and server. Requires Create and Sable, both already in batch 1. No Sable issue naming Aeroworks found. Test: a gyroscope levelling an Aeronautics ship |
| Touch'n Motion | CurseForge `touch-and-motion` (project 1734204); Modrinth not stated | 1.0.5 (2026-11-09), `touch_n_motion_neoforge_1.21.1_1.0.5.jar`, 1.1 MB | GPL-3.0 | Requested by Riley 2026-12-18. Player hands reach for levers, buttons, doors, chests and similar blocks; has Create and Create Aeronautics gestures (steering wheel, throttle, rope winch). Client and server, but the page says the server needs neither EMF nor EMF Compat: Core, and a server jar is optional (it lets players see each other's gestures). Client needs [EMF] Entity Model Features, EMF Compat: Core, and an enabled resource pack with an EMF player model (for example Fresh Animations: Player Extension); the page also lists Fabric API as required, which is odd for NeoForge, so check the jar. EMF is shared with Conquest Reforged (batch 4). Sable, Sodium and Iris compatibility not stated. Download policy unstated: confirm packwiz can fetch it. Riley loads the final pack and reports problems |
| Fresh Animations: Player Extension (resource pack) | Modrinth `fa-player-extension` | 1.1.0 (2026-06-14), `FA+Player-v1.1.zip`, 0.1 MB | All Rights Reserved | Requested by Riley 2026-12-19, for Touch'n Motion (it needs a resource pack with an EMF player model). Client only; the server does not need it. Official Fresh Animations extension. Goes in the pack's resource packs, enabled by default if packwiz allows. Needs Entity Model Features and Entity Texture Features on the client (see Conquest Reforged and Touch'n Motion) |
| Conquest Reforged (ConquestStudios) | Modrinth `conquest-reforged` and CurseForge (project 250077) | 1.7.0 (2026-12-04) | All Rights Reserved | Requested by Riley 2026-12-17; **Riley will not test it beforehand**: he loads the final pack and reports back if it fails. Building blocks (12,000+, 32x textures); 232 MB; client and server. Needs Polytone, Entity Model Features and Entity Texture Features (CurseForge; Modrinth lists none, so check the jar), also on the server. Download policy unstated: confirm packwiz can fetch it. Untested with Sodium and Sable; no open issues for them (Sable not searched). If the pack fails to load, suspect this first |

### Cannon tests (batch 2)
Decided 2026-11-21: Big Cannons is in unless plain TNT cannons already work
well on ships. Research that day (bug trackers for Aeronautics and Sable)
showed neither is proven:

- **TNT on ships:** open reports that TNT moving on a ship and hitting blocks
  can freeze the server ([Aeronautics #1395](https://github.com/Creators-of-Aeronautics/Simulated-Project/issues/1395),
  [Sable #1510](https://github.com/ryanhcode/sable/issues/1510)), and that
  TNT explodes in water when it shouldn't ([Sable #193](https://github.com/ryanhcode/sable/issues/193)).
  No reports found about water/redstone TNT cannons specifically.
- **Big Cannons on ships:** many of the early crashes are closed, but open
  ones remain. Crash detonating high-explosive shells
  ([Sable #1657](https://github.com/ryanhcode/sable/issues/1657), 2026-11-05);
  crash when a shell destroys a ship
  ([Sable #1454](https://github.com/ryanhcode/sable/issues/1454)); cannons
  falling apart on ships ([Aeronautics #1429](https://github.com/Creators-of-Aeronautics/Simulated-Project/issues/1429));
  crash from explosions in unloaded chunks ([Sable #1412](https://github.com/ryanhcode/sable/issues/1412)).
- Add-ons built for using both together exist (armour blocks, shields), so
  people do play this combination.

Tests on the server in batch 2, each checked in the logs:
1. Place a cannon mount on a ship, assemble and fly it.
2. Fire solid shot and high-explosive shells from a moving ship.
3. Hit one ship with another ship's shell.
4. Build a plain TNT cannon on a ship and fire it, for comparison.

If 1–3 crash and 4 works, drop Big Cannons to the Watchlist and use TNT cannons.

## Undecided
| Mod | Source | Question |
|---|---|---|
| Create Aeronautics: Transmission & Linkage | Modrinth `create-aeronautics-transmission-linkage` | Extra vehicle parts: in or out? |

## Watchlist (wanted, not ready yet)
| Mod | Source | Checked | Why it's waiting | What would make it ready |
|---|---|---|---|---|
| **TownTopia** | CurseForge `towntopia` | 2026-11-20: v0.1.3, NeoForge 1.21.1, updated 2026-11-15, ~2.8k downloads, All Rights Reserved, needs GeckoLib | Very early alpha ("in active development"). CurseForge-only, and it's unknown whether the author allows automatic downloads (packwiz needs that for hands-off installs and the server). Untested with Sable | A more stable release, plus a confirmed automatic download when packwiz adds it. Goes in batch 4 |
| TownTopia: Additions | CurseForge (fan add-on by AnthonyS1337) | 2026-11-20 | Depends on TownTopia | Add after TownTopia works |
| TownTopia: Integrations | CurseForge (fan add-on by AnthonyS1337) | 2026-11-20 | Depends on TownTopia | Add after TownTopia works |
| Sky Archipelago | Modrinth `sky-archipelago` | 2026-11-22: v1.4 (2026-10-31), NeoForge 1.21.1 only, All Rights Reserved | Fallback world type if no Tectonic seed gives a good archipelago. Configurable island sizes, spacing and ocean layer; built for Aeronautics. Replaces terrain, so Tectonic would come out; unknown whether Terralith biomes survive | Only if seed hunting with default Tectonic fails |
| Portolan Project | Unknown (no Modrinth, CurseForge or GitHub page found 2026-12-18) | 2026-12-18: not released yet, per Riley | Requested by Riley 2026-12-18. Nothing is known about its loader, version, licence or download policy | A public release on NeoForge 1.21.1, then the usual checks (Sodium, Sable, packwiz download, server side) |
| Aero Ship Buoyancy | Modrinth `aero-ship-buoyancy` | 2026-11-19: v1.4.0 | May overlap Waterworks' buoyancy | Only if Waterworks' buoyancy isn't enough |

## Dropped
| Mod | Reason |
|---|---|
| Mekanism | Open bug report of a rendering problem with Aeronautics/Sable; pulls play away from Create (Crafts & Additions covers power). Confirmed by Riley 2026-11-21 |
| Waystones | Airships make getting there the fun part. Confirmed by Riley 2026-11-21 |
| Applied Energistics 2 | Decided by Riley 2026-11-21: Create 6's own storage (vaults, packagers, Stock Keeper) covers search and ordering in a more physical, Create-style way, and AE2 has several open crash reports on Sable ([Sable #1222](https://github.com/ryanhcode/sable/issues/1222)). See [storage research](research/2026-11-21-create-storage.md) |
| Refined Storage | Another digital storage mod; same reasons as AE2 |
| Embeddium | Sodium now has a native NeoForge build |
| Sophisticated Storage | Cut by Riley 2026-11-21: the storage mod needs a deliberate choice (see Undecided) |
| Xaero's Minimap | Players who want a minimap can add their own. Decided by Riley 2026-11-21. Also had an open loading-screen hang report with Sable ([Sable #1109](https://github.com/ryanhcode/sable/issues/1109)) |
| Mouse Tweaks | Changes how inventory clicks and drags behave, which breaks players' habits. Decided by Riley 2026-11-21 |
| Inventory Profiles Next | Same reason as Mouse Tweaks: changes inventory behaviour players are used to |
| C2ME | Still alpha |
| Noisium | No update since 2024 |
| Sable Water Fix | Single release, ~1k downloads, code stated as AI-generated; too risky beside Sable |
| Alex's Mobs | No official 1.21.1 build |
| Archipelago (mod) | One 0.0.2 release from 2024; the author says it's untested with other mods |
| Aero Islands | Floating islands over void, no sea; would make Waterworks pointless |
| Storage Drawers, Repurposed Structures, L_Ender's Cataclysm, FTB Chunks | Not found on Modrinth under those names; check CurseForge if wanted |
