# Modular Routers (Unofficial Marrow Port)

![Modular Routers live item beam on Minecraft 26.4.1](docs/cover.webp)

An **unofficial, clean-room Marrow port** of [Modular Routers](https://github.com/desht/ModularRouters) (`MC26.4-master`, `26.4.1.1`, commit `39ff92201473afa3875cc26e205e892789c6430e`, MIT) written from scratch in Blood for standalone, unmodified vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with Des Herriott (`desht`) or the upstream Modular Routers contributors. Credit and thanks to Des Herriott, Ridanisaurus (16x16 textures), Reitanna Seishin (CC0 `thud.ogg`), and all upstream contributors; see [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Status: `v0.0.1` (100% Applicable Parity)

All **213 / 213** applicable [`PARITY.md`](PARITY.md) rows are `done` (`2` `n/a`: optional external Patchouli `guide_book` and zero upstream commands; `0` `blocked`, `0` `todo`). Built and verified against standalone Marrow `v0.3.9` (`snap-40b25370`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`), Blood `0.0.22`, and unmodified vanilla Minecraft `26.4.1`.

## Included Content

- **2 Blocks:**
  - `modular_router`: 1-slot buffer, 9 module slots, 5 upgrade slots, 4-way facing, animated `active` front, `can_emit`-gated redstone signal source (`MBLX_SIGNAL_SOURCE_PROP`), comparator output, sided weak/strong redstone, `PortBus` item/fluid/energy endpoints, per-position camouflage shape/collision imitation, per-position Blast Upgrade resistance (`20000f` + boss immunity), and fault-safe stateful break/place (spilling nested routers or `> 8 KiB` `MCP1` buffers to prevent recursive NBT bombs).
  - `template_frame`: Extruder Mk2 mimic block with zero drops (`MBLX_NO_LOOT_TABLE`), no mob spawning (`MBLX_NO_MOB_SPAWN`), dynamic `light=0..15` (`MBLX_LIGHT_FROM_PROP`), shape/collision imitation, `"..?"` ghost pick-block suffix, and extended Mimic Augment hardness, blast resistance, and redstone delegation.
- **22 Modules:** Activator (block/item/air use, entity interact, entity attack, sneak, look direction, `Nearest`/`Random`/`RoundRobin`, blacklist tags, overflow drops, session-scoped throw blacklist), Breaker (custom-crafted stored pickaxe with harvest tier, Silk Touch, Fortune, `By: Drop`/`By: Block`, and `spawnAfterBreak` XP), Creative, Detector, Distributor (8 targets, 4 strategies, push/pull + dynamic icon), Dropper, Energy Distributor (push/pull + dynamic icon), Energy Output, Extruder Mk1 (oriented/stateful extend + solid retract + entity push), Extruder Mk2 (9-slot ghost template, spacers, extend/retract), Flinger, Fluid Mk1 & Mk2 (`PortBus` tanks, buckets, `marrow:fluid`, in-world `BucketPickup`/`LiquidBlockContainer` including waterlogging, modded fluids, powder snow, and `WATER_EVAPORATES`), Placer (oriented and stateful `BlockItem`s including filled shulker boxes and saved routers), Player (strictly owner-only: `Main`, `MainNoHotbar`, `Armor`, `Offhand`, and atomic `MCP1`-preserving `Ender` chest), Puller Mk1 & Mk2, Sender Mk1, Mk2 & Mk3 (cross-dimension with wildcard `dimensionBlacklist`), Vacuum (item pickup respecting `hasPickUpDelay()` + XP orb mode), and Void.
- **9 Upgrades:** Blast (`20000f` + Wither/Ender Dragon/blue Wither skull immunity), Camouflage (`Gpu.set_block_mimic`, real `VoxelShape`/collision imitation, and cyan X-ray highlight), Energy, Fluid, Muffler (3 tiers), Security (owner + 6 trusted, plus Activator attack skip for permitted players), Speed, Stack, Sync.
- **11 Augments:** Fast Pickup, Filter Round Robin, Mimic, Pickup Delay, Pushing, Range Down, Range Up, Redstone, Regulator, Stack, XP Vacuum.
- **5 Smart Filters:** Bulk Item (54 slots + inventory merge/load), Inspection, Mod, Regex (linear-time, ReDoS-immune Thompson NFA), Tag.
- **4 Base Items:** Blank Module, Blank Upgrade, Augment Core, Override Card.
- **9 Native Minecraft Screens:** Router (with fused Energy wing), Module (all 22 variants, subtle module-color tint, in-place `C` / middle-click / `Back`), Bulk/Mod/Tag/Regex/Inspection Filters, Sync Upgrade, and Config (`OPEN_CONFIG`).
- **57 Recipes** (22 shaped, 32 shapeless, 3 `marrow:custom_crafting`: `breaker_module`, `extruder_module_1`, `reset_module`), **54 Advancements**, **11 Tags**, **1 Loot Table**, **3 Sounds**, **2 Keybinds** (`C`), **6 Locales** (`en_us`, `fr_fr`, `ja_jp`, `ko_kr`, `ru_ru`, `zh_cn`).

## License & Clean-Room Note

MIT License ([`LICENSE`](LICENSE), [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)). Two upstream helper files with GPLv3 `pnc-repressurized` headers (`ModCraftingHelper.java`, `WildcardedRLMatcher.java`) and `Scheduler.java` (`@author diesieben07`) were strictly quarantined (bodies never read or copied). Two upstream CC-BY Freesound files (`success.ogg`, `error.ogg`) were excluded and replaced with original clean-room MIT synthesized audio; `thud.ogg` is CC0 1.0 (Reitanna Seishin). See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
