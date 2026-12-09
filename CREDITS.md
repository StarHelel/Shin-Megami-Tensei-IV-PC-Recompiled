# Credits

Mikado is a fan project, not affiliated with ATLUS, SEGA, Nintendo or NVIDIA. All third-party content belongs to its
authors; the files included here keep their licenses and credits. If you are the author of something listed here and
want a different credit, or want it removed, please open an *issue*.

## The game

- **Shin Megami Tensei IV** © ATLUS / SEGA. *Shin Megami Tensei* is a trademark of ATLUS. No game files are in this
  repository: each player builds the port from their own copy.
- **The `SMTIV_PC.exe` icon** (`launcher/assets/icon.ico`, `icon.png`): official *Shin Megami Tensei IV* art © ATLUS.

## The port

- **[smt4-recomp](https://github.com/Invictus-potens/smt4-recomp)** by felip (Invictus-potens), MIT: the project
  Mikado started from (builder, overrides, launcher, asset tools).
- **[Zakuro](https://github.com/fearkov/zakuro)** by fearkov, MIT: the runtime reimplementing the 3DS (kernel,
  services, PICA200 → Vulkan, audio, input). In `third_party/zakuro/`.
- **[3dsrecomp](https://github.com/fearkov/3dsrecomp)** by fearkov: the static recompiler (ARM → C), fetched at build
  time and never redistributed.
- Mikado's code: made almost entirely with AI (Claude, through Claude Code), directed and tested by StarHelel. MIT
  license.

## NVIDIA DLSS

This program uses the **NVIDIA DLSS SDK** and the **NVIDIA Streamline SDK 2.14.16** © NVIDIA Corporation. NVIDIA, RTX
and DLSS are trademarks of NVIDIA Corporation.

- DLLs included unmodified in `third_party/streamline/bin/x64/` (`sl.interposer.dll`, `sl.common.dll`, `sl.dlss.dll`,
  `nvngx_dlss.dll`, `NvLowLatencyVk.dll`), headers in `third_party/streamline/include/`.
- Licenses: `third_party/streamline/license.txt` (Streamline, MIT), `third_party/streamline/3rd-party-licenses.md`,
  `third_party/streamline/bin/x64/nvngx_dlss.license.txt` and `reflex.license.txt` (NVIDIA RTX SDKs).

## PT-BR translation v1.0 — Equipe Amala

Included in `translations/Shin Megami Tensei IV PT-BR v1.0/`, released on 2023-12-30. The team's credits (from its
`Leia isso.txt`):

- **Project lead:** Zeros7
- **Translation:** AceDefective, alliekya, Castaway, flancatto, Guin, Haikiryu, Silver, Syn, Tequila Sunset, Vic,
  xtremegat
- **Review:** deuce, ElevenWAV Violeta, Hyan, JackieDesgrace, Nicki Wazolski, Nova, Verhalt, zix65
- **Image and video editing:** ElevenWAV Violeta, Zeros7
- **Beta testers:** Jorge padarias, Madruga, clovesasd, Erick, Felipow, Jeffil, Marsh Touchdown, NinjaX, PHSticks,
  Siquie, smokejiro o entregador de gás, Torrente
- **Collaborators:** Monochrom, Megaflan, Fan Translations International, Hareon, Elite dos Quatro Traduções,
  Linkmadao, Brazil Alliance, Larie, Velvet Association, matheusito, Magall, Shin Megami Tensei Brasil, Grindingcast
- **The team's Discord:** https://discord.gg/xNBtcHgN4S

## Textures and icons

- **"SMT IV HD" 1.3 HD textures** (Citra / Azahar format): by their authors. Not in the repository; the installer
  downloads them.
- **Xbox / PlayStation icons**: the "Xbox UI" (`Xbox_UI.pak`) and "PS4 UI" (`PS4_UI.pak`) packs, GameBanana mods made
  for *Shin Megami Tensei III: Nocturne HD Remaster*, by their authors. Included in `tools/padicons/packs/`; the port
  takes the button symbols from them.

## Others

- **[Vulkan-Headers](https://github.com/KhronosGroup/Vulkan-Headers)** © The Khronos Group, Apache-2.0 OR MIT, in
  `third_party/vulkan/`.
- **Rust crates** (`Cargo.lock`): each under its own license, mostly MIT / Apache-2.0, among them
  [egui / eframe](https://github.com/emilk/egui) and [gilrs](https://gitlab.com/gilrs-project/gilrs) in the launcher.
- **MinGW-w64 GCC** (MSYS2), used for the build: GPL with the runtime exception.
- References (no code copied): Monado (the Xenoblade Chronicles DE recompilation), Citra / Azahar (texture pack format
  and hashing), melonDS (screen layouts), zeldaret's Ocarina of Time 3D decompilation, TriAevum, MM3D-PC and the
  Recompendium list.

License and origin details in [`NOTICE.md`](NOTICE.md); changes to third-party files in
[`docs/UPSTREAM.md`](docs/UPSTREAM.md).
