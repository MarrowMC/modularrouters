# Modular Routers (Unofficial Marrow Port)

An **unofficial, clean-room Marrow port** of [Modular Routers](https://github.com/desht/ModularRouters) (`MC26.4-master`, `26.4.1.1`, commit `39ff92201473afa3875cc26e205e892789c6430e`, MIT) written from scratch in Blood for standalone, unmodified vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with Des Herriott (`desht`) or the upstream Modular Routers contributors. Credit and thanks to Des Herriott, Ridanisaurus (16x16 textures), Reitanna Seishin (CC0 `thud.ogg`), and all upstream contributors; see [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Current Status: `BLOCKED_ON_CORE` (Untagged)

The complete working slice (**198 / 215** `PARITY.md` rows `done`, `2` `n/a`, `15` `blocked`) is implemented, unit-tested, and verified live on standalone Minecraft `26.4.1` (Marrow `snap-4cc6ac48`, `0.3.8`). The repo stays **untagged** (no `v0.0.1` release or registry entry yet) until the remaining additive Marrow core primitives land (`0` new primary `HOOK_*` bits):

- **`GAP-MR-01` (P0):** Synthetic/fake-player server action opcode (`useItemOn`, `useItem`, `interactOn`, `attack`) for `Activator Module` (currently `minecraft:bone_meal` works via `apply_bonemeal`; other actions fail closed) and stateful/oriented `BlockItem` placement in `Placer Module` / `Extruder Mk1` (plain `BlockItem`s and `modular_router` work; foreign items with container/BE/custom-name components fail closed to protect data).
- **`GAP-MR-02` (P0):** Atomic server-side `WorldWrite.player_ender_chest_transfer` for `Player Module` `Ender` section (`Main`, `MainNoHotbar`, `Armor`, and `Offhand` work live; `Ender` fails closed).
- **`GAP-MR-03` (P0, delta on `GAP-BG2-04`):** `WorldRead.block_tool_check_for(item_hash, meta_id, state_id)` and `spawnAfterBreak` XP support alongside in-flight `GAP-BG2-04` `roll_block_loot` for `Breaker Module` and `Extruder Mk1` solid-block retract (both fail closed so drops are never voided).
- **`GAP-MR-04` (P1):** Per-position `set_block_imitate` extensions (`IMITATE_SHAPE`, `IMITATE_EXPLOSION_RESISTANCE`, `IMITATE_REDSTONE`), `set_block_blast_resistance` (`Blast Upgrade` `20000f` + Wither/EnderDragon immunity), `MBLX_LIGHT_FROM_PROP` (`0..15` light for `Mimic Augment`), `MBLX_SIGNAL_SOURCE_PROP` (`can_emit` gating), `MBLX_NO_MOB_SPAWN`, and `ED_FLAG_PISTON_IGNORE`.
- **`GAP-MR-05` (P1, plus `GAP-BG2-04` `WATER_EVAPORATES`):** General in-world `BucketPickup` / `LiquidBlockContainer` opcodes for arbitrary modded fluids (`Fluid Module` Mk1/Mk2 already handle `PortBus` fluid tanks, vanilla water/waterlogged blocks, lava, powder snow, and `minecraft:the_nether` evaporation).
- **`GAP-ART-08.2` (queued, shared with `artifacts`):** `ED_FLAG_PICKUP_DELAY` (`ItemEntity.hasPickUpDelay()`) for `Vacuum Module` and `Fast Pickup Augment`.

## Included Content

- **2 Blocks:** `modular_router` (1-slot buffer, 9 module slots, 5 upgrade slots, 4-way facing, `active`, `can_emit`, comparator, sided weak/strong redstone, `PortBus` item/fluid/energy, stateful break/place) and `template_frame` (Extruder Mk2 mimic block, zero drops).
- **22 Modules:** Activator, Breaker, Creative, Detector, Distributor (push/pull + dynamic icon), Dropper, Energy Distributor (push/pull + dynamic icon), Energy Output, Extruder Mk1 & Mk2, Flinger, Fluid Mk1 & Mk2, Placer, Player, Puller Mk1 & Mk2, Sender Mk1, Mk2 & Mk3 (cross-dimension), Vacuum (item + XP), Void.
- **9 Upgrades:** Blast, Camouflage (with `Gpu.set_block_mimic` and cyan X-ray highlight), Energy, Fluid, Muffler (3 tiers), Security (owner + 6 trusted), Speed, Stack, Sync.
- **11 Augments:** Fast Pickup, Filter Round Robin, Mimic, Pickup Delay, Pushing, Range Down, Range Up, Redstone, Regulator, Stack, XP Vacuum.
- **5 Smart Filters:** Bulk Item (54 slots + inventory merge/load), Inspection, Mod, Regex (linear-time, ReDoS-immune Thompson NFA), Tag.
- **4 Base Items:** Blank Module, Blank Upgrade, Augment Core, Override Card.
- **9 Native Minecraft Screens:** Router (with fused Energy wing), Module (all 22 variants, subtle module-color tint, in-place `C` / middle-click / `Back`), Bulk/Mod/Tag/Regex/Inspection Filters, Sync Upgrade, and Config (`OPEN_CONFIG`).
- **57 Recipes** (22 shaped, 32 shapeless, 3 `marrow:custom_crafting`: `breaker_module`, `extruder_module_1`, `reset_module`), **54 Advancements**, **11 Tags**, **1 Loot Table**, **3 Sounds**, **2 Keybinds** (`C`), **6 Locales** (`en_us`, `fr_fr`, `ja_jp`, `ko_kr`, `ru_ru`, `zh_cn`).

## License & Clean-Room Note

MIT License ([`LICENSE`](LICENSE), [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)). Two upstream helper files with GPLv3 `pnc-repressurized` headers (`ModCraftingHelper.java`, `WildcardedRLMatcher.java`) and `Scheduler.java` (`@author diesieben07`) were strictly quarantined (bodies never read or copied). Two upstream CC-BY Freesound files (`success.ogg`, `error.ogg`) were excluded and replaced with original clean-room MIT synthesized audio; `thud.ogg` is CC0 1.0 (Reitanna Seishin). See [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
