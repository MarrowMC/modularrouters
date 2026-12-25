# Modular Routers Parity Manifest (`PARITY.md`)

- **Upstream:** [desht/ModularRouters](https://github.com/desht/ModularRouters)
- **Pinned branch / version:** `MC26.4-master` (`mod_version = 26.4.1.1`, Minecraft `26.4.1`; latest release tag `v26.1.2.3`)
- **Pinned commit SHA:** `39ff92201473afa3875cc26e205e892789c6430e` (2026-12-21)
- **License:** MIT (`Copyright (c) 2016 Des Herriott`; see `LICENSE-UPSTREAM` and `THIRD_PARTY_NOTICES.md`)
- **Target:** Standalone Marrow (`snap-4cc6ac48`, `marrow 0.3.8`, `SDK_SCHEMA_HASH = 0x6F7FB62602418EE1`), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`
- **Status:** `BLOCKED_ON_CORE` (untagged; awaiting `GAP-MR-01..05`, plus in-flight `GAP-BG2-04` and queued `GAP-ART-08.2`)

Status values: `done` | `blocked:<gap>` | `n/a` (optional third-party mod integration only).

## Summary

| Category | Total | `done` | `blocked` | `n/a` |
| --- | ---: | ---: | ---: | ---: |
| Blocks & Block Entities | 2 | 0 | 2 | 0 |
| Base Items | 4 | 4 | 0 | 0 |
| Modules | 22 | 13 | 9 | 0 |
| Upgrades | 9 | 7 | 2 | 0 |
| Augments | 11 | 9 | 2 | 0 |
| Smart Filters & Filter Engine | 6 | 6 | 0 | 0 |
| Creative Tab | 1 | 1 | 0 | 0 |
| Recipes (54 vanilla + 4 special) | 58 | 57 | 0 | 1 |
| Tags, Loot Tables & Advancements | 66 | 66 | 0 | 0 |
| GUIs & Tooltips | 10 | 10 | 0 | 0 |
| Keybinds & Commands | 3 | 2 | 0 | 1 |
| Config (Common + Client) | 5 | 5 | 0 | 0 |
| Visuals, Audio & Locales | 12 | 12 | 0 | 0 |
| Interop & Security Invariants | 6 | 6 | 0 | 0 |
| **Total** | **215** | **198** | **15** | **2** |

## 1. Blocks & Block Entities (2)

| ID | Upstream Behavior | Status | Notes |
| --- | --- | --- | --- |
| `modularrouters:modular_router` | `strength(1.5, 6.0)`, `METAL` sound, `noOcclusion`, `facing` (4-way horizontal), `active`, `can_emit`, 1-slot buffer, 9 module slots, 5 upgrade slots, redstone (5 modes + pulse via `BEV_NEIGHBOR_CHANGED`), eco mode, energy buffer, comparator output, sided weak/strong redstone, `PortBus` item/fluid/energy, stateful break drop | `blocked:GAP-MR-04` | Core block, states, routing, comparator, sided redstone, `Gpu.set_block_mimic`, and stateful break/place all work live. Pending: dynamic `isSignalSource` gated on `can_emit` (`MBLX_SIGNAL_SOURCE_PROP`), per-pos `VoxelShape` when camouflaged (`IMITATE_SHAPE`), and per-pos `20000f` blast resistance / boss immunity (`Blast Upgrade`). Note: on break, normal buffer items stay inline on the dropped router item alongside modules, upgrades, energy, redstone, and eco mode; nested `modular_router` or `> 8 KiB` `MCP1` buffers spill in-world to prevent recursive NBT bombs. |
| `modularrouters:template_frame` | No `BlockItem`, `strength(0, 0)`, `noOcclusion`, zero drops, `isValidSpawn = false`, `Gpu.set_block_mimic`, `getCloneItemStack` (`"..?"` suffix), extended mimic (hardness, shape, light, blast resistance, redstone) | `blocked:GAP-MR-04` | Placement, retract, zero-drop anti-dupe, `Gpu.set_block_mimic`, `IMITATE_CLONE_ITEM`, `IMITATE_DESTROY_PROGRESS`, and `redstone_block` mimic work live. Pending: `IMITATE_SHAPE`, `IMITATE_EXPLOSION_RESISTANCE`, `MBLX_LIGHT_FROM_PROP` (`0..15` light emission), `IMITATE_REDSTONE` for arbitrary emitters, `MBLX_NO_MOB_SPAWN`, and optional `"..?"` pick-block suffix. |

## 2. Base Items (4)

| ID | Status | Notes |
| --- | --- | --- |
| `modularrouters:blank_module` | `done` | Max stack 64, crafting ingredient. |
| `modularrouters:blank_upgrade` | `done` | Max stack 64, crafting ingredient. |
| `modularrouters:augment_core` | `done` | Max stack 64, crafting ingredient. |
| `modularrouters:override_card` | `done` | Creative/admin-only; bypasses `Security Upgrade` when held in main hand or offhand. |

## 3. Modules (22)

| ID | Tint RGB | Status | Notes |
| --- | --- | --- | --- |
| `activator_module` | `255,255,195` | `blocked:GAP-MR-01` | Item, recipe, GUI, settings (`ItemOrBlock`/`UseItemOnEntity`/`AttackEntity`, `Level`/`Above`/`Below`, `Nearest`/`Random`/`RoundRobin`, `Sneak`), range `5..10`, tags, and `minecraft:bone_meal` via `apply_bonemeal` work. General `useItemOn`/`useItem`/`interactOn`/`attack` fail closed pending synthetic-player opcode. |
| `breaker_module` | `240,208,208` | `blocked:GAP-BG2-04,GAP-MR-03` | Item, custom pickaxe-transfer recipe, GUI (`By: Drop`/`By: Block` + stored pickaxe icon), and tooltip work. Live block breaking fails closed (never voids drops or ignores Silk Touch/Fortune/tier) pending `roll_block_loot`, `block_tool_check_for`, and `spawnAfterBreak`. |
| `creative_module` | `187,38,185` | `done` | Cycles raw filter stacks, inserts up to `items_per_tick` preserving `MCP1`. |
| `detector_module` | `255,255,195` | `done` | Signal `0..15`, weak/strong, omnidirectional (`None`) or single face, `redstone_set_sided` + `can_emit` state prop. (Dust-connection gating on `can_emit` tracked in `GAP-MR-04`.) |
| `distributor_module` | `240,240,60` | `done` | Up to 8 targets, distance-sorted, `RoundRobin`/`Random`/`NearestFirst`/`FurthestFirst`, push/pull, `custom_model_data` pull icon, beams + flying items, target highlight. |
| `dropper_module` | `230,204,240` | `done` | Exact `pos + 0.5 + 0.2 * face`, zero velocity, `PickupDelayAugment * 10` ticks via `drop_item_ex`, regulator. |
| `energy_distributor_module` | `79,9,90` | `done` | Up to 8 targets, range `8..48`, push (`0xFF4040`) / pull (`0xC040A0` reversed) beams, `custom_model_data` pull icon, sibling routers + `PortBus` `PORT_DOMAIN_ENERGY`. |
| `energy_output_module` | `106,12,120` | `done` | Pushes up to `energy_xfer` FE/op to adjacent sibling router or `PortBus` `PORT_DOMAIN_ENERGY`. |
| `extruder_module_1` | `227,174,27` | `blocked:GAP-MR-01,GAP-BG2-04,GAP-MR-03` | Custom recipe inheriting Breaker pickaxe, range `16..32`, `shouldExtend` (`Always`/`High`/`Low`), extend for plain `BlockItem`s + own router, entity push (`0.55 + 0.15 * aug`), ascending-pitch sound, and air/fluid retract work. Foreign stateful `BlockItem` placement awaits `GAP-MR-01`; solid-block retract awaits `GAP-BG2-04` + `GAP-MR-03`. |
| `extruder_module_2` | `227,174,27` | `blocked:GAP-MR-04` | 9-slot ghost template (LMB `-1`, RMB `+1`, Shift clear), non-block spacers, range `32..64`, oriented `template_frame` mimic (`axis`/`facing`), extend/retract, zero-drop anti-dupe, and entity push work live. Extended `Mimic Augment` shape/light/blast/arbitrary-redstone and `PushReaction.IGNORE_ENTITY` await `GAP-MR-04`. |
| `flinger_module` | `230,204,240` | `done` | Speed `0..20`, pitch `-90..90`, yaw `-60..60`, `UP`/`DOWN` base yaw from router facing, `LARGE_SMOKE` (`muffler < 2`), `modularrouters:thud` (`muffler == 0`), `PickupDelayAugment`. |
| `fluid_module` | `79,191,255` | `blocked:GAP-MR-05,GAP-BG2-04` | `PortBus` fluid tanks, sibling routers, vanilla buckets + `marrow:fluid`, `maxTransfer`, per-tick allowance, `forceEmpty`, `%`/`mB` regulator, vanilla water (source + `waterlogged`), lava, powder snow, and `minecraft:the_nether` evaporation work live. Arbitrary modded `BucketPickup`/`LiquidBlockContainer` await `GAP-MR-05`; custom-dim `WATER_EVAPORATES` awaits `GAP-BG2-04`. |
| `fluid_module_2` | `64,224,255` | `blocked:GAP-MR-05,GAP-BG2-04` | Same as `fluid_module` with remote bound target (range `12..24`) and cyan X-ray target highlight. |
| `placer_module` | `240,208,208` | `blocked:GAP-MR-01` | Places plain `BlockItem`s (and own `modular_router` with saved state) with `world_border`, `player_may_interact`, and `LEVEL_EVENT_DESTROY_BLOCK` particles. Fails closed on foreign stateful `BlockItem`s (filled shulker boxes, renamed chests, BE data) and offline-facing `yaw` pending `GAP-MR-01`. |
| `player_module` | `255,208,144` | `blocked:GAP-MR-02` | Strictly owner-UUID-only (auto-bound on craft via `EV_FLAG_ITEM_CRAFTED`, or sneak-RMB), `dimensionBlacklist`, `player_module_blacklist`, `Main`, `MainNoHotbar`, `Armor` (`EQUIPPABLE` + `PREVENT_ARMOR_CHANGE`), and `Offhand` work live. `Ender` section fails closed pending `GAP-MR-02`. |
| `puller_module_1` | `192,192,255` | `done` | Adjacent pull from sibling router, `PortBus` (e.g. `storagedrawers`), and vanilla containers; regulator; last-match-slot cursor. |
| `puller_module_2` | `128,128,255` | `done` | Remote bound pull (range `12..24`), `0x6080FF` reversed beam + flying item, target highlight. |
| `sender_module_1` | `221,255,163` | `done` | Line-of-sight scan (range `8..16`), passes through non-solid-render/non-sturdy blocks (e.g. glass), `0xFFC000` beam + flying item, regulator. |
| `sender_module_2` | `149,255,93` | `done` | Remote bound push (range `24..48`), `0xFF8000` beam + flying item, target highlight, regulator. |
| `sender_module_3` | `25,255,11` | `done` | Unlimited-range cross-dimension push (loaded chunks only), `dimensionBlacklist`, `0x800080` fading 1-block front beam + flying item. |
| `vacuum_module` | `120,48,191` | `blocked:GAP-ART-08.2` | Omni or directional offset `range + 1` (range `6..12`), item pickup via `entity_item_take`, `CLOUD` particles, regulator, and XP mode (`XPVacuumAugment` -> `Bottle o' Enchanting` 7 XP + dynamic modded solid/fluid XP types) work live. Respecting `ItemEntity.hasPickUpDelay()` when `Fast Pickup Augment` is absent awaits `GAP-ART-08.2`. |
| `void_module` | `255,0,0` | `done` | Destroys matching buffer items up to `items_per_tick`, respecting `Regulator Augment`. |

## 4. Upgrades (9)

| ID | Stack Limit | Status | Notes |
| --- | ---: | --- | --- |
| `blast_upgrade` | 1 | `blocked:GAP-MR-04` | Item, recipe, slot limit, and tooltip done. Per-position `20000f` explosion resistance and Wither/EnderDragon destroy immunity await `GAP-MR-04`. |
| `camouflage_upgrade` | 1 | `blocked:GAP-MR-04` | RMB copies valid `BlockState` (rejects air/fluid/routers/frames/BE-only/blacklist), dynamic `TOOLTIP_KIND_NAME` (`Camouflage Upgrade: <Block>`), `Gpu.set_block_mimic`, and cyan X-ray highlight when holding MR item all work live. Per-pos `VoxelShape` delegation (`IMITATE_SHAPE`) awaits `GAP-MR-04`. |
| `energy_upgrade` | 64 | `done` | `+50,000` FE capacity, `+1,000` FE/t transfer rate (configurable); unlocks Router GUI energy wing + buffer-item charging (`marrow:energy`). |
| `fluid_upgrade` | 35 | `done` | `+10` mB/t (base `50`, max `400` mB/t, configurable). |
| `muffler_upgrade` | 3 | `done` | `1`: silences sounds & break/place events; `2`: hides beams & particles; `3`: hides active front glow. |
| `security_upgrade` | 1 | `done` | Auto-binds owner on craft (or sneak-RMB); RMB/sneak-RMB another player adds/removes up to 6 trusted players (`HOOK_ENTITY_INTERACT`); enforces access on GUI open, C2S, and block break; bypassed by `override_card`. |
| `speed_upgrade` | 9 | `done` | `-2` ticks/upgrade (base `20`, hard min `2`, configurable). |
| `stack_upgrade` | 6 | `done` | `1 << min(6, count)` items/op (up to `64`). |
| `sync_upgrade` | 1 | `done` | Aligns tick counter to `global_tick % tick_rate == tuning`; GUI (`0..baseTickRate-1`) + sneak-RMB randomize. |

## 5. Augments (11)

| ID | Status | Notes |
| --- | --- | --- |
| `fast_pickup_augment` | `blocked:GAP-ART-08.2` | Slot restriction (`Vacuum`, max 1) and recipe done; `ItemEntity.hasPickUpDelay()` distinction awaits `GAP-ART-08.2`. |
| `filter_round_robin_augment` | `done` | All modules except `Creative`, max 1; cycles `rr_counter` on each successful execution. |
| `mimic_augment` | `blocked:GAP-MR-04` | `Extruder Mk2`, max 1; `IMITATE_DESTROY_PROGRESS` and `redstone_block` work; shape/light/blast/arbitrary-redstone await `GAP-MR-04`. |
| `pickup_delay_augment` | `done` | `Dropper`/`Flinger`, max 20 (`+10` ticks/augment via `drop_item_ex`). |
| `pushing_augment` | `done` | `Extruder Mk1`/`Mk2`, max 64 (`+0.15` blocks/tick per augment). |
| `range_down_augment` | `done` | Ranged modules, max `base - 1`. |
| `range_up_augment` | `done` | Ranged modules, max `hard_max - base`. |
| `redstone_augment` | `done` | All modules, max 1; unlocks per-module 5-mode redstone button in Module GUI. |
| `regulator_augment` | `done` | All except `Detector`/`Extruder Mk2`, max 1; unlocks numeric regulator threshold in Module GUI. |
| `stack_augment` | `done` | Item-moving modules, max 6 (`1 << n` override of router `items_per_tick`). |
| `xp_vacuum_augment` | `done` | `Vacuum`, max 1; collects `ExperienceOrb`s into `Bottle o' Enchanting` (7 XP) or registered modded XP items/fluids. |

## 6. Smart Filters & Filter Engine (6)

| Surface | Status | Notes |
| --- | --- | --- |
| Embedded 9-slot filter | `done` | Whitelist/blacklist, `matchDamage`, `matchComponents`, `matchItemTags`, `matchAll` (AND/OR), tri-state `Termination` (`None`/`Ran`/`NotRan`), `FluidMatcher`. |
| `bulk_item_filter` | `done` | 54 ghost slots (sparse `MCP1`), sneak-RMB inventory merge, in-router `Merge` / `Load` / `Clear`. |
| `inspection_filter` | `done` | Up to 6 rules (`Durability %`, `Fluid %`, `Energy %`, `Enchant`, `Food`; `>`, `<`, `<=`, `>=`, `=`, `!=`; missing = `-1`), `Match ANY`/`ALL`. |
| `mod_filter` | `done` | Up to 6 namespaces via `Data.registry_ids("minecraft:item")`, sample slot + shift-click. |
| `regex_filter` | `done` | Up to 6 patterns on item registry `path`; clean-room, case-insensitive, linear-time Thompson NFA (zero backtracking, ReDoS-immune, max 256 states, `@budget(max_heap_allocs: 0)` match). |
| `tag_filter` | `done` | Up to 6 item tags via `Data.entry_tags` + `Data.tag_has`, sample slot + candidate picker. |

## 7. Creative Tab, Recipes, Tags, Loot, Advancements

| Surface | Count | Status | Notes |
| --- | ---: | --- | --- |
| Creative tab `modularrouters:default` | 1 | `done` | Icon `modular_router`, title `itemGroup.modularrouters`, sorted in upstream `ItemSorter` order (52 items). |
| Shaped crafting recipes | 22 | `done` | Uses `#c:*` tags (all 23 provided by `--include-c-tags`); zero vanilla `26.4.1` collisions. |
| Shapeless crafting recipes | 32 | `done` | Exact upstream `MC26.4-master` recipes. |
| `breaker_module` custom recipe | 1 | `done` | `marrow:custom_crafting` with shaped display; `blank_module` + undamaged `#minecraft:pickaxes`, preserves pickaxe `MCP1` (enchantments/name). |
| `extruder_module_1` custom recipe | 1 | `done` | `marrow:custom_crafting` with shaped display; inherits `breaker_module`'s stored pickaxe. |
| `reset_module` custom recipe | 1 | `done` | `marrow:custom_crafting`; resets module, preserves stored pickaxe, refunds installed augments on `EV_FLAG_ITEM_CRAFTED`. |
| `guide_book` recipe | 1 | `n/a` | Gated on optional external `patchouli` mod (`neoforge:mod_loaded`). |
| Block/item/entity_type tags | 11 | `done` | 2 `minecraft` (`mineable/pickaxe`, `needs_iron_tool`) + 9 `modularrouters` tags. |
| Loot table (`blocks/modular_router`) | 1 | `done` | Native `26.4.1` schema; stateful drop emitted atomically in `on_block_break` with `suppress_vanilla_drops`. |
| Recipe advancements | 54 | `done` | Native `26.4.1` `conditions.recipes` format; zero orphans. |

## 8. GUIs, Tooltips, Keybinds, Config, Visuals, Audio, Locales, Interop

| Surface | Count | Status | Notes |
| --- | ---: | --- | --- |
| Screens (Router, Module x22, Bulk, Mod, Tag, Regex, Inspection, Sync, Config) | 9 | `done` | Native `kit_vanilla` light-stone pixel-art UI, subtle module-color tint wash, single shared host `MarrowScreen` ID for flicker-free `C`/MMB/`Back` navigation, two-step `Escape`, `OPEN_CONFIG`. |
| Tooltips (`HOOK_ITEM_TOOLTIP` + in-GUI `UiLayer.Tooltip`) | 1 | `done` | All 52 items; `TOOLTIP_KIND_NAME` for `Camouflage Upgrade: <Block>`; `C` usage info; `Shift` gating when `!alwaysShowSettings`. |
| Keybinds (`configure`, `module_info`) | 2 | `done` | Default `C`, `KEYCTX_GUI`, category `modularrouters:gui`. |
| Commands | 1 | `n/a` | Upstream registers zero commands. |
| Config groups (Module, Router, Energy Costs, Sound, Client) | 5 | `done` | All upstream `CommonConfig` + `ClientConfig` options, `marrow.Save` persistence, S2C sync, op-gated (`perm_level >= 2`) server save, clean-room wildcard `dimensionBlacklist`. |
| Blockstates/models/item-defs (2 + 56 + 52) | 1 | `done` | `module_tint` -> `minecraft:constant`; `distributor_mode` -> `minecraft:custom_model_data` string index `0`. |
| 3D beams + flying items + target/camo X-ray highlights | 2 | `done` | `Gpu.line_draw`, `Gpu.world_item_draw`, `Gpu.vfx_draw` (`GPU_MAT_VFX_XRAY`), `BEAM_NO_DEPTH`. |
| Sounds (`error`, `success`, `thud`) | 3 | `done` | `thud.ogg` CC0 1.0 (Reitanna Seishin); `success.ogg` & `error.ogg` clean-room MIT replacements for upstream CC-BY files. |
| Locales (`en_us`, `fr_fr`, `ja_jp`, `ko_kr`, `ru_ru`, `zh_cn`) | 6 | `done` | Zero em dashes; `key.modularrouters.module_info` and `itemGroup.modularrouters.default` aliases added. |
| `PortBus` (item/fluid/energy) + hopper + comparator + sided redstone | 3 | `done` | Dynamic `.PortIo` endpoints on `FACE_NONE`; verified co-load with `storagedrawers`; sibling-router direct path avoids `StateLease` re-entrancy. |
| Anti-exploit & conservation invariants | 3 | `done` | Server-authoritative `NetC2s`, rate limit (`120/s`), locked held slot, stacked-module augment-dupe block, carried-stack refund on close/leave/break, `template_frame` zero-drop, ReDoS-safe regex, 1,000-step conservation fuzz. |
