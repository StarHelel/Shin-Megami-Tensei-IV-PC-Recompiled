# Créditos

Mikado é um projeto de fãs, sem relação com ATLUS, SEGA, Nintendo ou NVIDIA. Todo conteúdo de terceiros pertence aos
seus autores; os arquivos incluídos aqui estão com as licenças e créditos deles. Se você é autor de algo listado e
quer outro crédito, ou quer que o conteúdo seja removido, abra uma *issue*.

## O jogo

- **Shin Megami Tensei IV** © ATLUS / SEGA. *Shin Megami Tensei* é marca da ATLUS. Nenhum arquivo do jogo está neste
  repositório: cada jogador compila o port a partir da própria cópia.
- **Ícone do `SMTIV_PC.exe`** (`launcher/assets/icon.ico`, `icon.png`): arte oficial de *Shin Megami Tensei IV*
  © ATLUS.

## O port

- **[smt4-recomp](https://github.com/Invictus-potens/smt4-recomp)**, de felip (Invictus-potens), MIT: o projeto de
  onde o Mikado partiu (builder, overrides, launcher, ferramentas de assets).
- **[Zakuro](https://github.com/fearkov/zakuro)**, de fearkov, MIT: o runtime que reimplementa o 3DS (kernel,
  serviços, PICA200 → Vulkan, áudio, entrada). Em `third_party/zakuro/`.
- **[3dsrecomp](https://github.com/fearkov/3dsrecomp)**, de fearkov: o recompilador estático (ARM → C), baixado na hora
  do build e nunca redistribuído.
- Código do Mikado: feito quase todo com IA (Claude, via Claude Code), dirigido e testado por StarHelel. Licença MIT.

## NVIDIA DLSS

Este programa usa o **NVIDIA DLSS SDK** e o **NVIDIA Streamline SDK 2.14.16** © NVIDIA Corporation. NVIDIA, RTX e DLSS
são marcas da NVIDIA Corporation.

- DLLs incluídas sem modificação em `third_party/streamline/bin/x64/` (`sl.interposer.dll`, `sl.common.dll`,
  `sl.dlss.dll`, `nvngx_dlss.dll`, `NvLowLatencyVk.dll`) e headers em `third_party/streamline/include/`.
- Licenças: `third_party/streamline/license.txt` (Streamline, MIT), `third_party/streamline/3rd-party-licenses.md`,
  `third_party/streamline/bin/x64/nvngx_dlss.license.txt` e `reflex.license.txt` (NVIDIA RTX SDKs).

## Tradução PT-BR v1.0 — Equipe Amala

Incluída em `translations/Shin Megami Tensei IV PT-BR v1.0/`, lançada em 30/12/2023. Créditos da equipe (do
`Leia isso.txt` dela):

- **Líder do projeto:** Zeros7
- **Tradução:** AceDefective, alliekya, Castaway, flancatto, Guin, Haikiryu, Silver, Syn, Tequila Sunset, Vic,
  xtremegat
- **Revisão:** deuce, ElevenWAV Violeta, Hyan, JackieDesgrace, Nicki Wazolski, Nova, Verhalt, zix65
- **Edição de imagens e vídeo:** ElevenWAV Violeta, Zeros7
- **Beta testers:** Jorge padarias, Madruga, clovesasd, Erick, Felipow, Jeffil, Marsh Touchdown, NinjaX, PHSticks,
  Siquie, smokejiro o entregador de gás, Torrente
- **Colaboradores:** Monochrom, Megaflan, Fan Translations International, Hareon, Elite dos Quatro Traduções,
  Linkmadao, Brazil Alliance, Larie, Velvet Association, matheusito, Magall, Shin Megami Tensei Brasil, Grindingcast
- **Discord da equipe:** https://discord.gg/xNBtcHgN4S

## Texturas e ícones

- **Texturas HD "SMT IV HD" 1.3** (formato Citra / Azahar): dos seus autores. Não estão no repositório; o instalador as
  baixa.
- **Ícones de Xbox / PlayStation**: os pacotes "Xbox UI" (`Xbox_UI.pak`) e "PS4 UI" (`PS4_UI.pak`), mods do GameBanana
  feitos para *Shin Megami Tensei III: Nocturne HD Remaster*, dos seus autores. Incluídos em `tools/padicons/packs/`;
  o port tira deles os símbolos dos botões.

## Outros

- **[Vulkan-Headers](https://github.com/KhronosGroup/Vulkan-Headers)** © The Khronos Group, Apache-2.0 OR MIT, em
  `third_party/vulkan/`.
- **Crates Rust** (`Cargo.lock`): as licenças de cada uma, a maioria MIT / Apache-2.0, entre elas
  [egui / eframe](https://github.com/emilk/egui) e [gilrs](https://gitlab.com/gilrs-project/gilrs) no launcher.
- **MinGW-w64 GCC** (MSYS2), usado na compilação: GPL com exceção de runtime.
- Referências (sem código copiado): Monado (recompilação de Xenoblade Chronicles DE), Citra / Azahar (formato e hash dos
  pacotes de textura), melonDS (layouts de tela), a decompilação de Ocarina of Time 3D do zeldaret, TriAevum,
  MM3D-PC e a lista Recompendium.

Detalhes de licenças e origens em [`NOTICE.md`](NOTICE.md); mudanças em arquivos de terceiros, em
[`docs/UPSTREAM.md`](docs/UPSTREAM.md).
