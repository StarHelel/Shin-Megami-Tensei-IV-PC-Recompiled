# Mikado — handoff (newest first)

## Session 1j (2026-12-09): SMTIV_PC.exe, the installer in the launcher

- The launcher is now `SMTIV_PC.exe` (launcher/Cargo.toml `[[bin]]`), copied to the port's root; its icon is the
  official SMT IV key art (credited to ATLUS). `Instalar Mikado.bat` and `Play Mikado.bat` are gone.
- Install tab (`tab_install`, `Install`, `Step`, `CHOICES` in launcher/src/main.rs): 9 choices, the PC check, the steps
  run one after the other (winget tools, HD download, `cargo build-game`, DLSS DLLs, translation tool, translation,
  icons, Exit button), the progress, the log, credits. `apply_parts` turns off what wasn't picked (`exit_game`,
  `button_icons = "console"`, `upscaler = "off"`, `translation = ""`, the HD pack moved to `disabled`).
- Bundled: `translations/Shin Megami Tensei IV PT-BR v1.0`, `tools/padicons/packs/*.pak`,
  `third_party/streamline/bin/x64/*.dll` (see NOTICE.md).
- Not yet tested: a full install on a clean PC (winget installs, the 20-40 min build from scratch).

## Session 1i (2026-11-10): install for players

- The user asked whether installing is simple enough for less experienced players: it wasn't (cargo, MSYS2, PowerShell
  and Python commands by hand). Now: `Instalar Mikado.bat` installs the tools with winget and opens the launcher, whose
  first-time setup picks and checks the ROM and builds the game with a progress bar (T150).
- Not verified: the installer on a clean PC (here everything was already installed) and a whole build started from the
  setup screen.

## Session 1h (2026-11-10): DLSS shaking

- The user saw the picture shake with DLSS, most in the 2D scenes. Measured on their ShadowPlay videos and on short
  gdigrab captures of a 900x500 region (the whole 4K desktop captures at ~12 fps): numpy phase correlation for global
  shifts (none), and a per-pixel frame-to-frame change map: the edges of the 2D pictures flickered, the bottom screen
  (no DLSS) didn't.
- Sweeps through files read at run time (since removed): jitter sign/axes/scale didn't fix it; motion vectors scaled
  to 0 did. Cause: the motion was once per frame, halved for the two pictures shown, though frame interpolation often
  doesn't draw the 2D pictures in between; and the flat pictures under a slowly moving camera did better with none.
  Fix in the velocity pass (T125). The velocity pass also called device_wait_idle every frame; it now stages its
  vertices in the batch's ring.
- Not verified: a long play session in 3D with DLSS after T125 (the field's motion view looks as before).

## Session 1g (2026-11-10): Exit Game

- Title menu: 5 items (patches in the generated C, overrides/exit.c); the table's fifth entry added at load time.
- Burroughs menu: a camp command 0x36 with its own icon and labels (tools/padicons/make_exit.py into
  cache/port_assets/<en or translation>), launcher runs it on PLAY. `mikado_exit_game` (src/main.rs) closes the window.
- Reverse engineering kit (scratch, not committed): Capstone in a venv, `armdis.py` (disassembly with literals),
  `xref.py` (literal and ADR references), `callers.py`, `relocate.py` (v1.2.0 -> v1.0.0 addresses by masked
  instruction match; it reproduces version.rs's known pairs). The generated C in `code/` names every instruction.
- `smt4-translate` got `dump-code`, `dump-file`, `grep-romfs`, `stex-png` for looking into the game (outputs never
  shared).
- Not done: touch for the title menu's fifth item (its four have touch areas from the screen's layout); the "Version
  1.1" text slightly overlaps the fifth item's highlight bar.

## Session 1f (2026-11-10): translations

- `translations/<name>/` holds a Luma3DS-layout translation; the runtime finds `romfs/` and `code.ips` in it (or in a
  folder named by the title id, any depth). `translation = "<name>"` in settings.toml picks it.
- The PT-BR v1.0 code.ips is for **v1.0.0** (it overwrites full-width Shift-JIS text, "None" → "Nenhuma"); the port
  runs v1.2.0, whose code differs in 2.97 MB of 3.6 MB. `smt4-translate build` moves it (`<translation>/port/code.ips`);
  without the update the original applies. Its check: every moved pointer points at the same bytes as in v1.0.0.
- `port/textures`: translated textures over the HD pack. Ordering of texture layers: icons, translation, HD pack.
- The Bash tool's heredocs ate backslashes (`\t`, `\b`, `\r` became control characters) in `Build Mikado.bat` and
  `make_icons.py`: edit through script files (scratchpad) or the Edit tool. Both were repaired.
- Not verified: a long play session in Portuguese (event text, battles, DLC text), the game without the update with a
  translation, the 40 `.bam` models the translation changes (their textures aren't redrawn over the HD pack).

## Session 1e (2026-11-10): DLSS

- Streamline (Vulkan, manual hooking) through `zakuro-gpu/dlss/dlss.cpp`, built with MinGW g++ (static libstdc++)
  when the toolchain is GNU or `VULKAN_SDK` is set. DLLs next to `target/release/mikado.exe`.
- SMT IV draws the top screen at 480x400 and the display transfer halves it (factor 2x1): depth and jitter follow the
  factor. Depth goes through a device-local buffer (host-visible memory gave 9 fps).
- Motion vectors: CPU-shaded positions with the *interpreter* (the shader JIT crashed on SMT IV's shaders). The frame
  before's positions are the same draw's (interpolation's key + place) from the last frame, else re-shaded with the
  frame before's uniforms. The frame boundary is `Gpu::frame_done` with interpolation on, the new own batch without.
- Debug: create `cache/dlss_show_motion` (or `MIKADO_DLSS_SHOW_MOTION`) to see the motion vectors instead of the
  picture (red right, green down, blue left/up); `MIKADO_NO_VELOCITY` skips the velocity pass; `MIKADO_DLSS_LOG`
  makes Streamline verbose.
- Verified: DLAA / Quality at 60 fps (4K output, RTX 4060 Ti, model 4.5); field motion correct, no ghosting seen.
  Battle demons are 2D sprites composed into a 256x256 texture: their quads don't move, which is right.
- Not verified: Balanced / Performance in a long session, 120 FPS with DLSS, a non-RTX GPU (should write
  `unsupported` and fall back to the internal resolution).
- Pitfall: Windows' execution policy blocks `.ps1` scripts; test input scripts ran through `powershell -Command`.

## Session 1d (2026-11-09): resolutions and icons that follow the bindings

- Internal resolution names: 720p 3x, 1080p 5x (2000x1200, no 4.5x), 1440p 6x, 4K 9x (renderer limit raised to 9x;
  seen at 59.8 fps). `window = "WxH"` sets the window in physical pixels.
- `tools/padicons/make_icons.py --map a=South,...` draws each 3DS letter as the glyph of the controller button the
  player bound it to; the launcher remakes the icons on Save / PLAY when `mods/<tid>/icons/mapping.txt` differs from
  the `[pad]` bindings (needs Python and the packs kept in `mods/<tid>/icons/source/`). Keyboard keys are not drawn.

## Session 1c (2026-11-09): launcher and shader precompilation

- `launcher/` is now the Mikado launcher (egui, like Monado's ImGui one): Graphics / Controls / Audio and language /
  Mods tabs, PLAY, save, defaults, report, quit; PT/EN/ES. It edits `config/settings.toml` (keeps keys it doesn't
  know) and `save/cheats/<tid>.txt` (`*citra_enabled` lines); `config/launcher.toml` holds the ROM and its language.
  `--shot <png> <tab>` renders a tab (screenshots were checked for every tab).
- Precompilation: the game adds the pipeline keys it compiles to `cache/zakuro/pipelines/<tid>.seed` (every 16 and at
  exit; translated vertex stages stored as the interpreter's); `mikado.exe <rom> --precompile` compiles the seed into
  the Vulkan cache, writing `cache/precompile_progress.txt`. PLAY precompiles first when `cache/precompile_done.txt`
  doesn't match the exe size + seed count. Verified: 48 variants, 8 compiled in 2 s; PLAY → progress bar → game.
- The game is started without a console; its output goes to `save/stderr.log` (precompile: `save/precompile.log`).
- Zakuro-gpu's renderer tests need `--features vulkan` (187 pass); without it they're left out.

## Session 1b (2026-11-09): portable install

Settings, saves, mods and caches moved into the project folder (`config/`, `save/`, `mods/`, `cache/`), found from the
program upwards by the `.mikado` marker (or `MIKADO_ROOT`). The old `%APPDATA%\zakuro` and `%LOCALAPPDATA%\zakuro`
were renamed `zakuro.moved-to-mikado` after their contents were copied. Verified: the run log reads the mods from
`mods\00040000000E5C00` and writes `save\zakuro.log`; zakuro tests 59 + 150 + 4 pass.

## Session 1 (2026-11-09): built and running

Machine: Windows 11, RTX 4060 Ti, 3840x2160 display at 60 Hz (75 max). Build: `cargo build-game` from the user's
`.3ds` + v1.2.0 update `.cia` + DLC `.cia`; Rust 1.99 (windows-gnu), MSYS2 GCC 16.

### Verified in the game (logs in `build/run*.log`, not committed)
- **Recompiled update code runs:** "running the recompiled code linked in, 114704 entry points". Needed 3dsrecomp
  df82e6e (ABI 5) and `with_origins` in `src/main.rs`; with c3f21f9 Zakuro interpreted everything.
- **Update v1.2.0** attached, **DLC** 18 of 18 contents loaded.
- **HD pack:** 1576 pictures (8 duplicates left out). **Icons:** Xbox pack layered over it; prompts read B / Y / LB where
  the 3DS has A / X / L.
- **Frame rate:** 120 FPS with V-Sync off: 119.6 pictures shown, 59.8 game frames a second (game speed unchanged).
  120 with V-Sync on a 60 Hz display: holds 60 and warns (it would otherwise run the game at half speed). 60: frame
  interpolation on; 30: off.
- **Overlay layout** (default): top screen fills the window, bottom one at the lower right corner; input works.

### Not verified
- 120 FPS on a real 120 Hz+ display with V-Sync on (the code path is the same as V-Sync off, gated by refresh rate).
- PlayStation icons in game (same code path as Xbox; texture previews checked).
- F7 / L3 hiding the bottom screen (layout math unit-tested), the new menu entries (built, not clicked through).
- Long play sessions on this build (smt4-recomp reports 15 h+ stable on its own build).
- 120 FPS interpolation quality: the three pictures in between are drawn from twin phases swapped in the renderer;
  clears and display transfers go into every phase. A scene with render-to-texture effects could show artifacts:
  compare with 60.

### Pitfalls
- Root `Cargo.toml` must `exclude = ["third_party"]`, or Cargo makes Zakuro's crates members of the root workspace.
- `recomp-abi` in `Cargo.lock` must match Zakuro's (`cargo update -p recomp-abi --precise <Zakuro's lock rev>`).
- 3dsrecomp refuses an update `.cia`; the builder extracts its partition to `.build/update-v1.2.0.cxi`.
- The upstream smt4-recomp launcher clones and builds *upstream* smt4-recomp; it is not used. Use
  `Build Mikado.bat` / `Play Mikado.bat` (T060 open).

### Tests
- `tools/build`: `cargo test` (14, incl. version table, anchors, CIA reader).
- `third_party/zakuro`: `cargo test -p zakuro-gpu --lib` (138 pass, incl. overlay layout, layered packs, three
  interpolation fractions).
- `tools/padicons/cityhash.py` self-test; `make_icons.py` output checked against the HD pack's hash name.
