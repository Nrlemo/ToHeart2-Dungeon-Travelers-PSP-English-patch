# ToHeart2 Dungeon Travelers (PSP): English Patch

![Platform: PSP](https://img.shields.io/badge/platform-PSP-555555)
![Translation: Japanese to English](https://img.shields.io/badge/translation-Japanese%20%E2%86%92%20English-blue)
![Status: fully playable](https://img.shields.io/badge/status-fully%20playable-brightgreen)
![Font: VWF](https://img.shields.io/badge/font-variable--width%20(VWF)-purple)
[![Release: v1.00-rc01](https://img.shields.io/badge/release-v1.00--rc01-yellow)](https://github.com/Nrlemo/ToHeart2-Dungeon-Travelers-PSP-English-patch/releases)
[![Total downloads](https://img.shields.io/github/downloads/Nrlemo/ToHeart2-Dungeon-Travelers-PSP-English-patch/total?label=total%20downloads&cacheSeconds=300)](https://github.com/Nrlemo/ToHeart2-Dungeon-Travelers-PSP-English-patch/releases)
[![Open issues](https://img.shields.io/github/issues/Nrlemo/ToHeart2-Dungeon-Travelers-PSP-English-patch?label=issues)](https://github.com/Nrlemo/ToHeart2-Dungeon-Travelers-PSP-English-patch/issues)

An English fan patch for **ToHeart2 Dungeon Travelers** (ToHeart2 ダンジョントラベラーズ, ULJM-05873), which was only released in Japan on PSP. It is distributed as an xdelta patch for your own Japanese dump.

<p align="center">
  <img src="screenshots/cover.jpg" width="100%" alt="Dungeon Travelers: To Heart 2 in Another World, English translation for PSP">
  <br><sub>Game artwork and logo © AQUAPLUS, shown only to identify the game.</sub>
</p>

**Download:** [Releases page](https://github.com/Nrlemo/ToHeart2-Dungeon-Travelers-PSP-English-patch/releases) (v1.00-rc01)

## What is translated

- Story and events, using the **official English text of the PC release (Shiravune)** aligned to the PSP Japanese script.
- Menus, items, equipment, skills, classes, monsters, quests, trophies and system messages, including battle messages.
- Text drawn in graphics: title logo, menu and screen labels, and lesson screens.
- A variable-width Latin font, so English fits the PSP text boxes.
- A dedication screen at startup.

Voices remain in Japanese.

## Status

**Fully playable.** Current build: release candidate **v1.00-rc01**. Developed and played on the PPSSPP emulator.

**Real hardware:** an early beta was tested on a **PSP-2000 with 6.60 ME**, where the game started and played correctly. Thanks to [@MXPHunter](https://github.com/MXPHunter). Reports from v1.00-rc01 and other models are very welcome.

Known limitations:

- The character introduction video and the ending credits keep their original Japanese text.
- Wording problems or leftover Japanese may still turn up.

## Screenshots

Captured on PPSSPP from pre-release builds.

| | |
|---|---|
| <img src="screenshots/gallery/01-dialogue.png" alt="Story dialogue"><br><sub>Story dialogue</sub> | <img src="screenshots/gallery/02-profiles.png" alt="Character profiles"><br><sub>Character profiles</sub> |
| <img src="screenshots/gallery/03-world-map.png" alt="World map"><br><sub>World map</sub> | <img src="screenshots/gallery/04-character-select.png" alt="Character selection"><br><sub>Character selection</sub> |
| <img src="screenshots/gallery/05-battle.png" alt="Battle"><br><sub>Battle</sub> | <img src="screenshots/gallery/06-result.png" alt="Battle results"><br><sub>Battle results</sub> |
| <img src="screenshots/gallery/07-dungeon-menu.png" alt="Dungeon menu"><br><sub>Dungeon menu</sub> | <img src="screenshots/gallery/08-status.png" alt="Status and equipment"><br><sub>Status and equipment</sub> |

<p align="center">
  <img src="screenshots/gallery/00-dedication.jpg" width="640" alt="Dedication screen artwork">
  <br><sub>Dedication screen artwork</sub>
</p>

## Installation

You need **your own copy** of the Japanese game. No game image or game data is distributed here, only a patch.

**1. Check your base ISO**

| File | MD5 | Size |
|---|---|---|
| Japanese ISO (ULJM-05873, v1.04, [redump 114177](http://redump.org/disc/114177/)), required base | `874b70a7c78de667994d79826f876902` | 1,317,830,656 B |
| `ToHeart2DT_PSP_EN_v1.00-rc01.xdelta` | TBD | TBD |
| Patched ISO (result), v1.00-rc01 | TBD | TBD |

**2. Download** the `.xdelta` file from the [Releases page](https://github.com/Nrlemo/ToHeart2-Dungeon-Travelers-PSP-English-patch/releases).

**3. Apply it**

- **Windows / macOS / Linux (GUI):** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) or [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
- **Command line:**

```sh
xdelta3 -d -s "ToHeart2 Dungeon Travelers (Japan).iso" ToHeart2DT_PSP_EN_v1.00-rc01.xdelta "ToHeart2 Dungeon Travelers (English).iso"
```

Your original ISO is never modified. Check the result with `scripts/verify_md5.sh <file> <md5>`.

**4. Play** on PPSSPP or on a PSP that can load ISOs.

> 💾 **Data Install:** the patched game uses its own install folder, so data installed by the Japanese game is ignored. Run the install again from the title menu if you want it. The old folder, `PSP/SAVEDATA/ULJM05873T2DT_DATA`, is not used by the patched game and can be deleted to free space. If you installed with a test build of this patch, delete `ULJM05873T2DT_DATB` and install again.
>
> Emulator save states from the Japanese game or other builds will not work correctly.

## Reporting problems

Please [open an issue](https://github.com/Nrlemo/ToHeart2-Dungeon-Travelers-PSP-English-patch/issues) with a screenshot, where it happened, the patch version and how you ran it (PPSSPP version, or console model and firmware). Japanese left on screen, cut-off or overlapping text, wrong lines and freezes are the most useful reports. Please do not attach game files.

## Support

| Report issues | Support development |
|:---:|:---:|
| <img src="screenshots/qr_github.png" width="180" alt="QR code for the GitHub repository"> | <img src="screenshots/qr_bmc.png" width="180" alt="QR code for Buy Me a Coffee"> |
| [GitHub Issues](https://github.com/Nrlemo/ToHeart2-Dungeon-Travelers-PSP-English-patch/issues) | [buymeacoffee.com/Srwa_en](https://buymeacoffee.com/Srwa_en) |

<a href="https://www.buymeacoffee.com/Srwa_en" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 60px !important;width: 217px !important;"></a>

## Credits and rights

- *ToHeart2 Dungeon Travelers* © AQUAPLUS; developed by Sting. Official English text and logo: Shiravune's PC release.
- Artwork: © AQUAPLUS; illustrations by Kawata Hisashi and Mitsumi Misato.
- Real hardware testing: [@MXPHunter](https://github.com/MXPHunter).
- Reference: Seraphiel's walkthrough and guide for the PC release.
- Tools: [PPSSPP](https://www.ppsspp.org/), [Ghidra](https://ghidra-sre.org/) with ghidra-allegrex, [xdelta3](https://github.com/jmacd/xdelta), Python. Fonts include Noto Sans and Roboto.

This is an unofficial fan translation, not affiliated with or endorsed by AQUAPLUS, Sting or Shiravune. No disc image, BIOS or firmware is provided. All trademarks and copyrighted material belong to their owners; the GPL-3.0 [license](LICENSE) of this repository does not cover the game or its assets. Please support the official releases.
