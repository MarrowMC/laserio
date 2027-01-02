# LaserIO Parity Manifest

Unofficial, clean-room Marrow port of `Direwolf20-MC/LaserIO` (MIT), written in Blood for standalone vanilla Minecraft `26.4.1`.

## Pinned Upstream Reference

- **Repository:** `https://github.com/Direwolf20-MC/LaserIO`
- **License:** MIT (`LICENSE-UPSTREAM`, `THIRD_PARTY_NOTICES.md`)
- **Primary parity target:** `v1.9.11` (commit `4d278a6351a434d343fbf70d942baeeaf2607536`, Minecraft `1.21.1`)
- **Secondary asset reference (`import.bcfg`):** `v1.10.2` (commit `3ec81b9e2ee88ba779144fa45ea249b7d54aeb70`, Minecraft `26.1.2`)
- **Marrow target:** Minecraft `26.4.1`, SDK `^0.3.16`

## Per-Surface Status

| Surface | Status | Notes |
| --- | --- | --- |
| Blocks (3/3) | Complete | `laser_node` (64 arm-mask `MSH2` shapes), `laser_connector`, `laser_connector_advanced` (15-box x 6-facing `MSH2` shapes, cross-dimension pairing). |
| Items (17/17 standalone) | Complete | `logic_chip_raw`, `logic_chip`, `laser_wrench`, `card_holder` (15 slots + active auto-pickup), `card_cloner`, `overclocker_card`, `overclocker_node`, 5 cards (`item`, `fluid`, `energy`, `redstone`, `chemical`), 5 filters (`basic`, `count`, `tag`, `mod`, `nbt`). |
| Card mechanics | Complete | Insert/Extract/Stock/Sensor modes, 16 channels, priority (`-4096..4096`), tick speed (`1..1200`), sneaky sides, round-robin/enforced, exact/regulate/AND filter flags, redstone input/output/logic/complement/invert/comparator/strong modes, and overclock scaling. |
| Recipes (25/30) | Partial | 20 core crafting/smelting recipes + 5 filter reset recipes (compiled `MRCP` v2 + Minecraft `26.4.1` bare-string datapack JSONs). The 5 `laserio:cardclear` card reset recipes are published in `data/laserio/marrow_recipe/` (with `MRCC` category `data/laserio/marrow_recipe_category/cardclear.json`) rather than `data/laserio/recipe/`: plain shapeless crafting has no remainder and would destroy the filter and overclockers in the card. |
| Configuration (5/5) | Complete | `base_milli_buckets_fluid` (`5000`), `multiplier_milli_buckets_fluid` (`10000`), `max_fe_tick` (`1000000`), `base_milli_buckets_chemical` (`15000`), `multiplier_milli_buckets_chemical` (`60000`). Backed by `marrow.Save.cfg_get` (`laserio.<key>`), reloaded on `on_init`, `on_world_load`, and `on_config_reload`, and exposed in Marrow's built-in mod settings screen via `has_config_screen: true` and `pub fn config_schema() -> content.CfgSchema` (`config.blood`, requires Marrow `>= 0.3.16`). |
| Beams & block rendering | Complete | Dual-layer halo/core beams (`Gpu.beam_draw`), custom node/connector RGBA and wrench alpha, `LaserWrench` selection wireframe, and cross-dimension advanced connector shimmer rings. |
| Transfer flow particles | Partial | Link and face transfer flow particles now submit via `Gpu.particles_draw_textured` using lazily uploaded `16x16` `TEX_FLAG_NEAREST` per-domain pixel-art sprites (item parcel, fluid droplet, chemical bubble with alpha blending; energy/redstone spark with additive blending), zero steady-state heap allocations, and cleanup via `Gpu.tex_destroy`. Per-stack arbitrary item/fluid sprites (upstream `ItemFlowParticle` / `FluidFlowParticle`) are not yet wired: `S2C_FLOW_PARTICLES` codecs exist in `recipes_net.blood`, but `LaserWorld` / `hooks.blood` do not yet emit or drain per-transfer `resource_hash` records, and `Gpu.particles_draw_textured` maps full `[0, 1]` UVs of a single `tex_id` (future per-stack rendering would combine `Gpu.world_item_draw` for items and `Data.fluid_sprite` + `Gpu.texture_from_sprite` for fluids). |
| GUIs & networking | Complete | `LaserNodeScreen`, `CardScreen` (all 5 kinds), `FilterScreen` (all 5 kinds), `CardHolderScreen` (plus docked drawer), `ConnectorScreen` / `LaserNodeSettingsScreen`, `marrow:ghost_set` JEI integration, and `laserio:c2s` / `laserio:s2c` protocol. |
| Standalone assets | Complete | `build_laserio_mcnt_clot` exports clean-room procedural blockstates, models, textures, `items/*.json`, `en_us.json`, loot tables, tags, and `26.4.1` recipes for `marrow pack` and `marrow fuse`. Optional `--assets-from <dir>` overrides procedural fallbacks with upstream MIT artwork via `import.bcfg`. |
| Localization (`en_us`) | Complete | Exact 95-key upstream `en_us.json` compiled into `MLOC` and shipped in `SECT_ASSET_VFS`. |
| Non-English locales (`pt_br`, `zh_cn`) | Excluded | Intentionally excluded in `import.bcfg`, `defs.blood`, and `THIRD_PARTY_NOTICES.md` because upstream community translations lack verified contributor license chains. |
| Patchouli guidebook (`laseriobook`) | N/A | External third-party mod dependency (Patchouli is not part of standalone Marrow). `patchouli_books/**`, `textures/book/**`, and `my_book_recipe_shapeless.json` remain excluded in `import.bcfg` and `THIRD_PARTY_NOTICES.md`. |

## Platform Notes

- No Marrow SDK blockers remain for the 5 config knobs, the loader-opened config screen (`v0.3.16+`), or domain-textured flow particles (`Gpu.particles_draw_textured`, `v0.3.8+`).
- `Gpu.particles_draw_textured` currently expands each 32-byte instance to a camera-facing quad covering full `[0, 1] x [0, 1]` UVs of `tex_id`, so each sprite uses its own `tex_id` handle (4 handles total, well within `GPU_TEX_MAX_LIVE = 256`).
