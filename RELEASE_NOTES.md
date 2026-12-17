# Need for Speed: Underground 2 for MorphOS 1.0

Native PowerPC port of **Need for Speed: Underground 2** for **MorphOS**, built for PowerPC G4, PowerPC G5, Mirari, and AmigaOne X5000 systems.

## Download

- **`NFSU2-MorphOS.lha`** — Combined archive containing both builds:
  - `G4-G5/` — PowerPC G4 and PowerPC G5 systems (Mac mini, PowerBook, iBook, Power Mac G4/G5, Pegasos II)
  - `Mirari-X5000/` — Mirari and AmigaOne X5000 systems

## Highlights

- Native MorphOS game executable (`nfsu2`) and launcher (`NFSU2Launcher`).
- Hardware-accelerated 3D rendering up to 2048×2048 in dedicated full-screen, Ambient full-screen, and windowed modes with automatic widescreen HUD scaling.
- Full post-processing and visual effects support (road reflections, car environment maps, headlights, light glow, light streaks, overbright, bleach bypass, depth of field, motion blur, rain, and optional edge smoothing).
- Five graphics presets (`In-Game`, `Ultra`, `High`, `Medium`, `Low`) and configurable draw distance for high-end and low-VRAM systems alike.
- Stereo 22 kHz audio output, keyboard, mouse, and USB game controller support.
- Persistent launcher preferences.

## Installation

> No copyrighted game data is included. Supply your own PC installation of **Need for Speed: Underground 2** (v1.2 North America). Other game versions or regional releases have not been tested and are not guaranteed to run.

1. Extract `NFSU2-MorphOS.lha` on MorphOS and open `G4-G5` or `Mirari-X5000` for your machine.
2. Copy `NFSU2Launcher`, `nfsu2`, and `gamedata` into your game folder (for example, `Work:Games/NFSU2`).
3. Copy your PC installation files (`SPEED2.EXE` v1.2 North America, `CARS/`, `GLOBAL/`, `TRACKS/`, `SOUND/`, `MOVIES/`, and all remaining game folders) into `gamedata/`.
4. Double-click `NFSU2Launcher`, select your display and graphics options, and click **Play**.

## Credits

MorphOS PowerPC port by **pampers** ([wiktorglowacki](https://github.com/wiktorglowacki)). Built on [nfsu2-recompiled-r36s](https://github.com/manuelpllull/nfsu2-recompiled-r36s) by Manuel Peña ([manuelpllull](https://github.com/manuelpllull)), [nfsu2-recompiled](https://github.com/codepdbh/nfsu2-recompiled) by [codepdbh](https://github.com/codepdbh), [pcrecomp](https://github.com/sp00nznet/pcrecomp) by [sp00nznet](https://github.com/sp00nznet), [MojoShader](https://github.com/icculus/mojoshader) by Ryan C. Gordon ([icculus](https://github.com/icculus)), [DXVK](https://github.com/doitsujin/dxvk) by Philip Rebohle ([doitsujin](https://github.com/doitsujin)), [MorphOS SDL2](https://github.com/MorphOS-Ports/SDL) by [BeWorld](https://github.com/BeWorld2018), and MorphOS TinyGL by the [MorphOS Development Team](https://www.morphos-team.net/).

## SHA-256

```text
793ca857d371637e4c1b5f563d1700c5bf994178ff271c19499e1559ee2066b6  NFSU2-MorphOS.lha
```
