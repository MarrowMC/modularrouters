# Modular Routers Parity Manifest (`PARITY.md`)

- **Upstream:** [desht/ModularRouters](https://github.com/desht/ModularRouters)
- **Pinned branch / version:** `MC26.4-master` (`mod_version = 26.4.1.1`, Minecraft `26.4.1`; latest release tag `v26.1.2.3`)
- **Pinned commit SHA:** `39ff92201473afa3875cc26e205e892789c6430e` (2026-12-21)
- **License:** MIT (`Copyright (c) 2016 Des Herriott`; see `LICENSE-UPSTREAM` and `THIRD_PARTY_NOTICES.md`)
- **Target:** Standalone Marrow (`sdk: "^0.3.8"`), Blood `0.0.23`, unmodified vanilla Minecraft `26.4.1`
- **Verified `v0.0.1` snapshot:** Standalone Marrow `v0.3.9` (`snap-40b25370`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`), Blood `0.0.22`, unmodified vanilla Minecraft `26.4.1`
- **Status:** `SHIPPED` (`v0.0.1`; `213 / 213` applicable rows `done`, `2` `n/a`, `0` `blocked`, `0` `todo`)

Status values: `done` | `blocked:<gap>` | `n/a` (optional third-party mod integration only).

## Summary

| Category | Total | `done` | `blocked` | `n/a` |
| --- | ---: | ---: | ---: | ---: |
| Blocks & Block Entities | 2 | 2 | 0 | 0 |
| Base Items | 4 | 4 | 0 | 0 |
| Modules | 22 | 22 | 0 | 0 |
| Upgrades | 9 | 9 | 0 | 0 |
| Augments | 11 | 11 | 0 | 0 |
| Smart Filters & Filter Engine | 6 | 6 | 0 | 0 |
| Creative Tab | 1 | 1 | 0 | 0 |
| Recipes (54 vanilla + 4 special) | 58 | 57 | 0 | 1 |
| Tags, Loot Tables & Advancements | 66 | 66 | 0 | 0 |
| GUIs & Tooltips | 10 | 10 | 0 | 0 |
| Keybinds & Commands | 3 | 2 | 0 | 1 |
| Config (Common + Client) | 5 | 5 | 0 | 0 |
| Visuals, Audio & Locales | 12 | 12 | 0 | 0 |
| Interop & Security Invariants | 6 | 6 | 0 | 0 |
| **Total** | **215** | **213** | **0** | **2** |

## 1. Blocks & Block Entities (2)

| ID | Upstream Behavior | Status | Notes |
| --- | --- | --- | --- |
| `modularrouters:modular_router` | `strength(1.5, 6.0)`, `METAL` sound, `noOcclusion`, `facing` (4-way horizontal), `active`, `can_emit`, 1-slot buffer, 9 module slots, 5 upgrade slots, redstone (5 modes + pulse via `BEV_NEIGHBOR_CHANGED`), eco mode, energy buffer, comparator output, sided weak/strong redstone, `PortBus` item/fluid/energy, stateful break drop | `done` | Full block, states, routing, comparator, sided redstone, `MBLX_SIGNAL_SOURCE_PROP` (`can_emit`), `Gpu.set_block_mimic`, per-pos `IMITATE_SHAPE \| IMITATE_COLLISION_SHAPE` when camouflaged, per-pos `20000f` blast resistance + `BLAST_FLAG_NO_ENTITY_DESTROY` (`Blast Upgrade`, re-applied on reload), and fault-safe stateful break/place. Plain empty routers use vanilla's loot table; configured routers keep normal buffer items inline alongside modules, upgrades, energy, redstone, and eco mode; nested `modular_router` or `> 8 KiB` `MCP1` buffers spill in-world to prevent recursive NBT bombs. |
| `modularrouters:template_frame` | No `BlockItem`, `strength(0, 0)`, `noOcclusion`, zero drops, `isValidSpawn = false`, `Gpu.set_block_mimic`, `getCloneItemStack` (`"..?"` suffix), extended mimic (hardness, shape, light, blast resistance, redstone) | `done` | Placement, retract, zero-drop anti-dupe (`MBLX_NO_LOOT_TABLE`), `MBLX_NO_MOB_SPAWN`, `MBLX_LIGHT_FROM_PROP` (`light=0..15`), `Gpu.set_block_mimic`, `IMITATE_CLONE_ITEM \| IMITATE_CLONE_GHOST_SUFFIX` (`"..?"`), `IMITATE_SHAPE \| IMITATE_COLLISION_SHAPE`, and with `Mimic Augment`: `IMITATE_DESTROY_PROGRESS \| IMITATE_EXPLOSION_RESISTANCE \| IMITATE_REDSTONE` + `BlockMeta.light_emission`. |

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
| `activator_module` | `255,255,195` | `done` | Full `WorldWrite.synthetic_player_act` wiring: `ItemOrBlock` (`SYNTH_FLAG_FALLBACK_USE_ITEM`, air miss `SYNTH_ACT_USE_ITEM`, `Level`/`Above`/`Below` + full-cube QoL), `UseItemOnEntity`, `AttackEntity` (`SYNTH_FLAG_FULL_COOLDOWN`, `150` FE default cost, `Security Upgrade` skips permitted players), `Sneak`, `Nearest`/`Random`/`RoundRobin`, range `5..10`, item/entity blacklist tags, updated main hand + overflow drops at front face, and session-scoped `SYNTH_STATUS_THREW` blacklist. |
| `breaker_module` | `240,208,208` | `done` | Custom pickaxe-transfer recipe, GUI (`By: Drop`/`By: Block` + stored pickaxe icon), `block_tool_check_for` harvest-tier check (`breakerHarvestLevelLimit`), unbreakable/operator-only/liquid refusal, `roll_block_loot` (`ROLL_LOOT_INCLUDE_BE`, Silk Touch & Fortune via stored pickaxe `meta_id`), buffer-first insert + overflow drop, `block_spawn_after_break` XP (`blockBreakXPDrops`), `LEVEL_EVENT_DESTROY_BLOCK` when unmuffled, `template_frame` zero-drop, and sibling-router `Security Upgrade` + stateful drop. |
| `creative_module` | `187,38,185` | `done` | Cycles raw filter stacks, inserts up to `items_per_tick` preserving `MCP1`. |
| `detector_module` | `255,255,195` | `done` | Signal `0..15`, weak/strong, omnidirectional (`None`) or single face, `redstone_set_sided` + `can_emit` state prop gated via `MBLX_SIGNAL_SOURCE_PROP`. |
| `distributor_module` | `240,240,60` | `done` | Up to 8 targets, distance-sorted, `RoundRobin`/`Random`/`NearestFirst`/`FurthestFirst`, push/pull, `custom_model_data` pull icon, beams + flying items, target highlight. |
| `dropper_module` | `230,204,240` | `done` | Exact `pos + 0.5 + 0.2 * face`, zero velocity, `PickupDelayAugment * 10` ticks via `drop_item_ex`, regulator. |
| `energy_distributor_module` | `79,9,90` | `done` | Up to 8 targets, range `8..48`, push (`0xFF4040`) / pull (`0xC040A0` reversed) beams, `custom_model_data` pull icon, sibling routers + `PortBus` `PORT_DOMAIN_ENERGY`. |
| `energy_output_module` | `106,12,120` | `done` | Pushes up to `energy_xfer` FE/op to adjacent sibling router or `PortBus` `PORT_DOMAIN_ENERGY`. |
| `extruder_module_1` | `227,174,27` | `done` | Custom recipe inheriting Breaker pickaxe, range `16..32`, `shouldExtend` (`Always`/`High`/`Low`), oriented/stateful `BlockItem` extend via `SYNTH_FLAG_BLOCK_ITEM_ONLY` (plus own `modular_router` restore and `SolidBucketItem` remainder), entity push (`0.55 + 0.15 * aug`, skipping `ED_FLAG_PISTON_IGNORE`), ascending/descending-pitch sounds, and full air/fluid/solid retract via `try_break_block`. |
| `extruder_module_2` | `227,174,27` | `done` | 9-slot ghost template (LMB `-1`, RMB `+1`, Shift clear), non-block spacers, range `32..64`, oriented `template_frame` mimic (`axis`/`facing`), extend/retract, zero-drop anti-dupe, `IMITATE_SHAPE \| IMITATE_COLLISION_SHAPE`, extended `Mimic Augment` (hardness, `light=0..15`, blast resistance, arbitrary redstone), and entity push skipping `ED_FLAG_PISTON_IGNORE`. |
| `flinger_module` | `230,204,240` | `done` | Speed `0..20`, pitch `-90..90`, yaw `-60..60`, `UP`/`DOWN` base yaw from router facing, `LARGE_SMOKE` (`muffler < 2`), `modularrouters:thud` (`muffler == 0`), `PickupDelayAugment`. |
| `fluid_module` | `79,191,255` | `done` | `PortBus` fluid tanks, sibling routers, vanilla buckets + `marrow:fluid`, `maxTransfer`, per-tick allowance, `forceEmpty`, `%`/`mB` regulator, and general in-world `fluid_pickup_block` / `fluid_place_block` (`BucketPickup` / `LiquidBlockContainer` for water, waterlogged blocks, lava, powder snow, and arbitrary modded fluids) plus `EnvironmentAttributes.WATER_EVAPORATES` in any dimension. |
| `fluid_module_2` | `64,224,255` | `done` | Same as `fluid_module` with remote bound target (range `12..24`) and cyan X-ray target highlight. |
| `placer_module` | `240,208,208` | `done` | Places oriented and stateful `BlockItem`s (stairs, logs, chests, filled shulker boxes, renamed/BE-data blocks, and own `modular_router` with saved state) via `synthetic_player_act` (`SYNTH_FLAG_BLOCK_ITEM_ONLY`, exact `yaw`/`pitch`, `MCP1` preserved, remainder returned, `world_border` + `player_may_interact`, and `LEVEL_EVENT_DESTROY_BLOCK` particles). |
| `player_module` | `255,208,144` | `done` | Strictly owner-UUID-only (auto-bound on craft via `EV_FLAG_ITEM_CRAFTED`, or sneak-RMB), `dimensionBlacklist`, `player_module_blacklist`, `Main`, `MainNoHotbar`, `Armor` (`EQUIPPABLE` + `PREVENT_ARMOR_CHANGE`), `Offhand`, and atomic `MCP1`-preserving `Ender` chest (`player_ender_chest_slots` + `player_ender_chest_transfer`, honoring regulator and stack upgrades). |
| `puller_module_1` | `192,192,255` | `done` | Adjacent pull from sibling router, `PortBus` (e.g. `storagedrawers`), and vanilla containers; regulator; last-match-slot cursor. |
| `puller_module_2` | `128,128,255` | `done` | Remote bound pull (range `12..24`), `0x6080FF` reversed beam + flying item, target highlight. |
| `sender_module_1` | `221,255,163` | `done` | Line-of-sight scan (range `8..16`), passes through non-solid-render/non-sturdy blocks (e.g. glass), `0xFFC000` beam + flying item, regulator. |
| `sender_module_2` | `149,255,93` | `done` | Remote bound push (range `24..48`), `0xFF8000` beam + flying item, target highlight, regulator. |
| `sender_module_3` | `25,255,11` | `done` | Unlimited-range cross-dimension push (loaded chunks only), `dimensionBlacklist`, `0x800080` fading 1-block front beam + flying item. |
| `vacuum_module` | `120,48,191` | `done` | Omni or directional offset `range + 1` (range `6..12`), item pickup via `entity_item_take` respecting `ED_FLAG_PICKUP_DELAY` unless `Fast Pickup Augment` is installed, `CLOUD` particles, regulator, and XP mode (`XPVacuumAugment` -> `Bottle o' Enchanting` 7 XP + dynamic modded solid/fluid XP types). |
| `void_module` | `255,0,0` | `done` | Destroys matching buffer items up to `items_per_tick`, respecting `Regulator Augment`. |

## 4. Upgrades (9)

| ID | Stack Limit | Status | Notes |
| --- | ---: | --- | --- |
| `blast_upgrade` | 1 | `done` | Per-position `set_block_blast_resistance` (`20000f`, `BLAST_FLAG_NO_ENTITY_DESTROY` for Wither, Ender Dragon, and dangerous Wither skulls); cleared on upgrade removal/break and re-applied on world reload. |
| `camouflage_upgrade` | 1 | `done` | RMB copies valid `BlockState` (rejects air/fluid/routers/frames/BE-only/blacklist), dynamic `TOOLTIP_KIND_NAME` (`Camouflage Upgrade: <Block>`), `Gpu.set_block_mimic`, per-pos `IMITATE_SHAPE \| IMITATE_COLLISION_SHAPE` (slabs/stairs/fences, re-applied on reload), and cyan X-ray highlight when holding an MR item. |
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
| `fast_pickup_augment` | `done` | `Vacuum`, max 1; bypasses `ED_FLAG_PICKUP_DELAY` so freshly dropped items are collected immediately. |
| `filter_round_robin_augment` | `done` | All modules except `Creative`, max 1; cycles `rr_counter` on each successful execution. |
| `mimic_augment` | `done` | `Extruder Mk2`, max 1; enables `IMITATE_DESTROY_PROGRESS \| IMITATE_EXPLOSION_RESISTANCE \| IMITATE_REDSTONE` and `template_frame[light=0..15]` from `BlockMeta.light_emission`. |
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
| Shaped crafting recipes | 22 | `done` | Uses `#c:*` tags (`include_c_tags: true` in `marrow.blood`, 320 `c:*` tags fused); zero vanilla `26.4.1` collisions. |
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
| Anti-exploit & conservation invariants | 3 | `done` | Server-authoritative `NetC2s`, rate limit (`120/s`), locked held slot, stacked-module augment-dupe block, carried-stack refund on close/leave/break, `template_frame` zero-drop, ReDoS-safe regex, 1,000-step unit conservation fuzz, and 60,000-step `marrow fuzz` (0 violations, 0 traps). |
