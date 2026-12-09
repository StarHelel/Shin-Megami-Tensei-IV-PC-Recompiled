# Changes to upstream files

Every change is marked `[MIKADO] Txxx` in the code (`grep -rn "\[MIKADO\]"`).

## smt4-recomp (commit 349a707)

| File | Task | Change |
|---|---|---|
| `Cargo.toml` | T001 | package `mikado`; Zakuro from `third_party/zakuro` instead of git |
| `tools/extract/Cargo.toml` | T001 | Zakuro crates from `third_party/zakuro` |
| `tools/build/src/main.rs` | T010 | `--update` / `--no-update`; the v1.2.0 update's code is recompiled (its partition extracted as a `.cxi`, which 3dsrecomp reads); overrides rewritten per version; DLC reported |
| `tools/build/src/patch.rs` | T010 | patch anchors moved to the version recompiled; overrides compiled from `code/overrides` |
| `tools/build/src/version.rs` | T010 | new: v1.0.0 → v1.2.0 address table, CIA reader, partition extraction |
| `src/main.rs` | T011 | `with_origins`: the port says what code it was made from, so Zakuro runs the recompiled update code |
| `tools/build/src/main.rs` | T011 | 3dsrecomp pinned at df82e6e (ABI 5) |
| `Cargo.toml` | T001 | `exclude = ["third_party"]`; `recomp-abi` updated to df82e6e in `Cargo.lock` |
| `launcher/` | T090 | rewritten as the Mikado launcher (the upstream one built upstream smt4-recomp; kept as `docs/upstream/launcher.smt4-recomp.rs`) |
| `README.md`, `README.pt-BR.md` | — | moved to `docs/upstream/` |

## Zakuro (commit 4bae63f), `third_party/zakuro/crates/`

| File | Task | Change |
|---|---|---|
| `zakuro-gpu/src/backend/mod.rs` | T030 | `Overlay` layout; small screen size and place (`set_small_screen`), `set_overlay_hidden`; `layout_with` + test |
| `zakuro-gpu/src/backend/vulkan.rs` | T021 | V-Sync on/off (`set_vsync`): FIFO, else mailbox / immediate |
| `zakuro-gpu/src/raster/hardware.rs` | T022 | twin phases: `TwinSlot`, `select_twin`, `each_phase` (clears and transfers into every phase), `Pass::Echo` |
| `zakuro-gpu/src/raster.rs`, `interpolation.rs`, `lib.rs` | T022 | phase API; uniforms at 0.25 / 0.5 / 0.75 + test; the other phases drawn before the title's draw |
| `zakuro-gpu/src/pack.rs` | T041 | layered packs (`open_layers`, `over`) + test |
| `zakuro-gpu/src/lib.rs` | T030 | exports |
| `zakuro-core/src/lib.rs`, `loader.rs` | T020, T022, T041 | `Config::between`, `Config::button_icons`, 120 FPS pacing (`set_half`, `set_between`) |
| `zakuro-core/src/loader.rs`, `mods.rs` | T041 | icon pack `mods/<tid>/icons/<style>` over the texture pack |
| `zakuro/src/settings.rs` | T020, T021, T030, T041 | `fps`, `vsync`, `button_icons`, `small_screen_size`, `small_screen_place`, `Screens::Overlay` (default) |
| `zakuro/src/lib.rs` | T021, T022, T030, T041 | applies them; two presents a refresh at 120 FPS (only with V-Sync off or a display of 110 Hz+); F7 / L3 hide the overlay's bottom screen |
| `zakuro/src/menus.rs` | T020–T041 | frame rate, V-Sync, small screen and button icon options |
| `zakuro/src/gamepad.rs` | T041 | `PadKind`, `Gamepads::kind` |
| `zakuro/src/present.rs` | T021 | `Backend::set_vsync` |
| `zakuro-common/src/portable.rs` (new), `zakuro/src/lib.rs`, `zakuro/src/settings.rs`, `zakuro-core/src/mods.rs`, `zakuro-gpu/src/raster/hardware.rs` | T070 | portable install: `config/`, `save/`, `mods/`, `cache/` in the project folder; `Screens::Overlay` is the enum default |
| `tools/build/src/main.rs` | T070 | cheats go to `save/cheats` |
| `zakuro-gpu/src/raster/hardware.rs`, `raster.rs`, `lib.rs`, `blend.rs`; `zakuro/src/cli.rs`, `lib.rs` | T080 | pipeline seed (`to_words`, `write_seed`, `note_seed`), `precompile`, `--precompile` |
| `zakuro/src/settings.rs`, `lib.rs` | T090, T100 | `fullscreen` and `window` (size in pixels) settings |
| `zakuro-gpu/src/raster/hardware.rs`, `zakuro/src/menus.rs` | T100 | internal resolution up to 9x (4K) |
| `zakuro-gpu/build.rs`, `dlss/dlss.cpp` (new), `src/dlss.rs` (new), `src/backend/vulkan.rs`, `src/raster/hardware.rs`, `src/raster.rs`, `src/lib.rs`, `shaders/dlss_depth.comp`, `dlss_motion.comp`, `dlss_show_motion.comp`, `velocity.vert`, `velocity.frag` (new); `zakuro-core/src/lib.rs`; `zakuro/src/settings.rs`, `lib.rs` | T120 | DLSS through Streamline: device extensions/features/queues, jitter, depth, evaluation, `upscaler` / `dlss_mode` / `dlss_model` settings |
| `zakuro-gpu/build.rs` | T151 | the DLSS bridge built with Khronos' Vulkan headers from `third_party/vulkan` rather than the compiler's |
| `zakuro-gpu/src/interpolation.rs` (`want_before`, `take_before`, `key` public), `src/shader/mod.rs` (`run_vertices_interpreted`), `src/raster.rs` (`clip_positions`, `VelocityGeometry`), `src/lib.rs` (position history), `src/raster/hardware.rs` (velocity pass) | T121 | DLSS motion vectors |
| `zakuro/src/lib.rs` (`request_exit`, checked in `about_to_wait`); `zakuro-core/src/mods.rs` (`port_files`, `tbb_with_entry`: the port's own layer of changed game files in `cache/port_romfs`) | T140 | Exit Game |
| `zakuro-core/src/mods.rs` (`port_assets`, laid over the game), `src/loader.rs` (its texture layer) | T141 | Exit Game in the Burroughs menu |
| `zakuro-gpu/src/raster/hardware.rs` (DLSS outputs ring, 2D jitter, velocity per picture, ring-staged vertices), `src/raster.rs` (`VelocityGeometry::interpolated`), `src/lib.rs`, `shaders/velocity.vert`, `velocity.frag` | T123-T125 | DLSS shaking |
| `zakuro/src/lib.rs` | T122 | `cache/dlss_status` for the launcher |
| `zakuro-fs/src/layered.rs` (`Layered::new_layers`), `src/lib.rs` (`Title::lay_mods_layers`); `zakuro-common/src/portable.rs` (`translations`); `zakuro-core/src/mods.rs` (`set_translation`, `translation_title`, `translation_port`, the translation in `present`, `code`, `lay`), `src/loader.rs` (its texture layer); `zakuro/src/settings.rs` (`translation`), `lib.rs` | T130 | translations |
