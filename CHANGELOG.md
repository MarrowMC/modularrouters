# Changelog

All notable changes to this unofficial Marrow port of Modular Routers are recorded here.

## 2026-12-28 v0.0.2

### Highlights

- Fluids are counted correctly when they move between this mod and other mods. Before, amounts could be off by a factor of 81. ([#8](https://github.com/MarrowMC/modularrouters/pull/8))
- Energy moves between routers and mods that use the common energy type of Marrow. ([#8](https://github.com/MarrowMC/modularrouters/pull/8))

**Full Changelog**: https://github.com/MarrowMC/modularrouters/compare/v0.0.1...v0.0.2

## 2026-12-26 v0.0.1

### Highlights

- First release of the unofficial, clean-room Blood port of [Modular Routers](https://github.com/desht/ModularRouters) (`MC26.4-master`, `26.4.1.1`, commit `39ff92201473afa3875cc26e205e892789c6430e`, MIT) for standalone, unmodified vanilla Minecraft `26.4.1` on Marrow `v0.3.9` (`SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`).
- Reaches **213 / 213** applicable parity rows (`2` `n/a`: optional Patchouli `guide_book` and zero upstream commands): 2 blocks, 52 items, all 22 modules, 9 upgrades, 11 augments, 5 smart filters, 9 native Minecraft GUIs, 57 recipes, 54 advancements, 11 tags, 3 sounds, and 6 locales.

### Blocks, Modules & Upgrades

#### Improvements

- Added `modular_router` (4-way facing, animated `active` front, `can_emit`-gated redstone source, 1-slot buffer, 9 module slots, 5 upgrade slots, comparator, sided weak/strong redstone, `PortBus` item/fluid/energy endpoints, and stateful break/place) and `template_frame` (zero-drop mimic block, no mob spawn, dynamic `light=0..15`, `"..?"` ghost pick-block suffix).
- Added all 22 modules: `Puller Mk1/Mk2`, `Sender Mk1/Mk2/Mk3` (cross-dimension with wildcard `dimensionBlacklist`), `Distributor`, `Energy Output`, `Energy Distributor`, `Fluid Mk1/Mk2` (`PortBus`, buckets, `marrow:fluid`, in-world `BucketPickup`/`LiquidBlockContainer`, waterlogging, powder snow, and `WATER_EVAPORATES`), `Dropper`, `Flinger`, `Vacuum` (item pickup respecting `hasPickUpDelay()` plus XP orb mode), `Detector`, `Placer` (oriented and stateful `BlockItem`s), `Breaker` (stored pickaxe tier, Silk Touch, Fortune, `By: Drop`/`By: Block`, and `spawnAfterBreak` XP), `Extruder Mk1` (oriented/stateful extend and solid retract), `Extruder Mk2` (9-slot template, spacers, extend/retract), `Activator` (block/item/air use, entity interact, entity attack, sneak, look direction, `Nearest`/`Random`/`RoundRobin`, blacklist tags, overflow drops, session-scoped throw blacklist), `Player` (owner-only `Main`, `MainNoHotbar`, `Armor`, `Offhand`, and atomic `MCP1`-preserving `Ender` chest), `Creative`, and `Void`.
- Added all 9 upgrades (including `Blast Upgrade` `20000f` explosion resistance and boss-griefing immunity, `Camouflage Upgrade` with chunk-baked mimic and real outline/collision shape imitation, and `Security Upgrade` with owner + 6 trusted players) and all 11 augments (including `Fast Pickup`, `Mimic` with hardness/blast/redstone/light delegation, `Pickup Delay`, `Pushing` honoring `PushReaction.IGNORE_ENTITY`, and `XP Vacuum`).
- Added all 5 smart filters (`Bulk Item`, `Inspection`, `Mod`, `Tag`, and a linear-time, ReDoS-immune Thompson NFA `Regex Filter`) and all 4 base items.

### UI, Visuals, Audio & Data

#### Improvements

- Added 9 native `kit_vanilla` light-stone pixel-art screens (Router with fused Energy wing, module-tinted Module GUI, 5 filter GUIs, Sync Upgrade, and `OPEN_CONFIG` Config) with flicker-free in-place `C` / middle-click / `Back` navigation and two-step `Escape`.
- Added 3D item and energy transfer beams with spinning flying items, X-ray bound-target highlights, and cyan X-ray highlights for nearby camouflaged routers.
- Added 57 recipes (including 3 `marrow:custom_crafting` recipes: `breaker_module`, `extruder_module_1`, and `reset_module` with augment refund), `include_c_tags: true` in `marrow.blood`, 54 advancements, 11 tags, 1 loot table, 2 GUI keybinds (`C`), 6 locales, CC0 `thud.ogg`, and clean-room MIT `success.ogg` and `error.ogg`.

### Safety & Conservation

#### Bug fixes

- Hardened `on_block_break` and GUI player-slot writes against command-ring exhaustion and fault-injected drop/slot failures: plain empty routers use vanilla's loot table (zero ring records), stateful drops execute before cleanup writes (cancelling cancellable breaks on failure and queueing committed-break retries in `pending_drops`), and failed player-slot writes roll back `carried`/slot state. Verified across 60,000 `marrow fuzz` steps (`0` violations, `0` traps).
- Guarded against stale `is_open == false` S2C refresh packets reopening a just-closed screen, and spilled nested `modular_router` or `> 8 KiB` `MCP1` buffers on break to prevent recursive NBT bombs.

### Credits

- Thanks to Des Herriott (`desht`) for creating Modular Routers, Ridanisaurus for the upstream 16x16 textures, and Reitanna Seishin for the CC0 `thud.ogg` sound.
