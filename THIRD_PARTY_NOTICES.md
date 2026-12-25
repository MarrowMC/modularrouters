# Third-Party Notices

This repository is an **unofficial, clean-room Marrow port** of **Modular Routers**,
written from scratch in Blood for standalone, unmodified vanilla Minecraft `26.4.1`.
It is not made by, endorsed by, or affiliated with Des Herriott (`desht`) or the
upstream Modular Routers contributors.

## Upstream: Modular Routers

- **Repository:** https://github.com/desht/ModularRouters
- **Author / Copyright:** Copyright (c) 2016 Des Herriott (and upstream contributors)
- **Branch / Version:** `MC26.4-master` (`mod_version = 26.4.1.1`, targeting Minecraft `26.4.1`; latest tagged release `v26.1.2.3`)
- **Pinned commit SHA:** `39ff92201473afa3875cc26e205e892789c6430e` (2026-12-21)
- **License:** MIT License (verbatim in upstream `README.md`, `license = "MIT"` in `src/main/resources/META-INF/neoforge.mods.toml`, `mod_license = MIT` in `gradle.properties`, Modrinth project `EuTS81Z3`), preserved verbatim in [`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)
- **Upstream `README.md` Git blob SHA-1:** `edd29766a8af7504067005c9be7c0f1679589192`
- **Textures:** 16x16 texture overhaul contributed to the MIT repository by **Ridanisaurus** (upstream PR #103, merged 2021-01-01), with subsequent updates by Des Herriott and Ridanisaurus.

## License Audit Summary

- Full recursive scan of `MC26.4-master` (306 Java files, 84 PNGs, 3 OGGs, 223 `src/main/resources` files, 234 `src/generated/resources` files) found zero nested `LICENSE*`, `COPYING*`, `NOTICE*`, `CREDITS*`, or `LICENSE.ASSETS` files, and zero bundled font files.
- **Botania note in upstream `README.md`:** References `me.desht.modularrouters.client.fx`. That package no longer exists in `MC26.4-master` (removed upstream); zero Botania code or assets are present or used.
- **Quarantined upstream Java files (never read beyond header, never copied):**
  - `src/main/java/me/desht/modularrouters/recipe/ModCraftingHelper.java` (2,239 bytes; carries a GNU GPL v3 header from `pnc-repressurized`). Only its license header was observed during the audit; its body was never read, copied, or translated.
  - `src/main/java/me/desht/modularrouters/util/WildcardedRLMatcher.java` (1,824 bytes; carries a GNU GPL v3 header from `pnc-repressurized`). Only its license header was observed during the audit; its body was never read, copied, or translated.
  - `src/main/java/me/desht/modularrouters/util/Scheduler.java` (carries `@author diesieben07` without a separate file license header). Only lines 1-35 (header/Javadoc) were inspected; its body was never read, copied, or translated.
- **All other 303 upstream Java files** carry no non-MIT license headers. No Java source files are copied; all `.blood` code is written clean-room from scratch.

## Audio Assets

Upstream `README.md` credits three Freesound files:

| File | Upstream Source | Upstream License | Status in This Port |
| --- | --- | --- | --- |
| `assets/modularrouters/sounds/thud.ogg` | [Freesound #332661](https://freesound.org/people/Reitanna/sounds/332661/) ("big thud.wav" by Reitanna Seishin) | CC0 1.0 Universal (Public Domain) | **Included** verbatim (credit to Reitanna Seishin). |
| `assets/modularrouters/sounds/success.ogg` | [Freesound #345297](https://freesound.org/people/Scrampunk/sounds/345297/) ("Itemize" by Scrampunk) | CC-BY-3.0 (embedded tag) / CC-BY-4.0 (Freesound) | **Excluded** (outside MIT/BSD/Apache-2.0/CC0/Unlicense allowlist). Replaced with an original clean-room synthesized ascending 3-note chime (MIT, 44.1 kHz mono Vorbis, 0.42 s). |
| `assets/modularrouters/sounds/error.ogg` | [Freesound #142608](https://freesound.org/people/Autistic%20Lucario/sounds/142608/) ("Error.wav" by Autistic Lucario) | CC-BY-4.0 (Freesound) | **Excluded** (outside MIT/BSD/Apache-2.0/CC0/Unlicense allowlist). Replaced with an original clean-room synthesized descending 2-tone blip (MIT, 44.1 kHz mono Vorbis, 0.28 s). |

## Imported Upstream Resources (MIT)

- `assets/modularrouters/blockstates/` (2 files: `modular_router.json`, `template_frame.json`).
- `assets/modularrouters/models/` (56 block and item model JSON files).
- `assets/modularrouters/items/` (52 client item definitions, migrated to vanilla `26.4.1`: `modularrouters:module_tint` replaced with exact `minecraft:constant` ARGB values, and `modularrouters:distributor_mode` replaced with `minecraft:custom_model_data` string index `0`).
- `assets/modularrouters/textures/{block,item,misc}/` (block textures, item textures, `particleblob.png`, and `.mcmeta` files; `icon.png` is a 4x nearest-neighbor upscale of `modular_router_front.png`).
- `assets/modularrouters/sounds.json` and `sounds/thud.ogg` (CC0 1.0).
- `assets/modularrouters/lang/` (6 locales: `en_us`, `fr_fr`, `ja_jp`, `ko_kr`, `ru_ru`, `zh_cn`, with `key.modularrouters.module_info` and `itemGroup.modularrouters.default` aliases added).
- `data/minecraft/tags/block/` (2 files), `data/modularrouters/tags/` (9 files), `data/modularrouters/advancement/` (54 recipe advancements), `data/modularrouters/recipe/` (54 vanilla shaped/shapeless recipes plus 3 migrated `marrow:custom_crafting` recipes: `breaker_module`, `extruder_module_1`, `reset_module`), and `data/modularrouters/loot_table/blocks/modular_router.json` (migrated to vanilla `26.4.1`).

## Excluded Upstream Files

- All `src/main/java/**/*.java` and `src/test/**` files (including the 3 quarantined files above).
- Upstream `sounds/success.ogg` and `sounds/error.ogg` (CC-BY; replaced with original MIT audio).
- `assets/modularrouters/textures/gui/*.png` (container sheets; rebuilt natively with Marrow's `kit_vanilla` and `marrow.Ui` integer-pixel 9-slice bevels).
- `assets/modularrouters/patchouli_books/**`, `data/modularrouters/patchouli_books/**`, `textures/patchouli/**`, `textures/item/manual.png`, and `data/modularrouters/recipe/guide_book.json` (optional external Patchouli guidebook, gated on `neoforge:mod_loaded: patchouli`).
- `assets/modularrouters/ftbchunks_block_colors.json`, `mixins.modularrouters.json`, `META-INF/`, and Gradle wrapper/build files.
