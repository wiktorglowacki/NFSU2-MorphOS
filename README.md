# Need for Speed: Underground 2 for MorphOS

Native PowerPC port of **Need for Speed: Underground 2** for **MorphOS**, built for **PowerPC G4**, **PowerPC G5**, **Mirari**, and **AmigaOne X5000** systems.

> [!IMPORTANT]
> No game data is included in this repository or in the release archive. You need your own copy of the original PC version of **Need for Speed: Underground 2** (v1.2 North America). Other game versions or regional releases have not been tested and are not guaranteed to run.

## System Requirements

- MorphOS 3.18 or newer
- PowerPC G4, PowerPC G5, Mirari, or AmigaOne X5000
- Graphics card supported by MorphOS TinyGL (128 MB VRAM or more recommended for high detail and 1080p; 32 MB and 64 MB VRAM cards are supported at lower resolutions and detail presets)
- About 1.8 GB of disk space for the PC game data and MorphOS binaries

## Installation

1. Download `NFSU2-MorphOS.lha` from the [Releases](../../releases) page and extract it on MorphOS.
2. Open the extracted `NFSU2-MorphOS` drawer and select the build matching your hardware:
   - `G4-G5` — PowerPC G4 and PowerPC G5 systems (Mac mini, PowerBook, iBook, Power Mac G4/G5, Pegasos II)
   - `Mirari-X5000` — Mirari and AmigaOne X5000 systems
3. Copy the contents of that drawer (`NFSU2Launcher`, `nfsu2`, and `gamedata`) to your target directory, for example `Work:Games/NFSU2`. To update an existing installation, replace `NFSU2Launcher` and `nfsu2`.
4. Copy your PC installation files (`SPEED2.EXE` v1.2 North America, `CARS/`, `GLOBAL/`, `TRACKS/`, `SOUND/`, `MOVIES/`, and all remaining game directories) into `Work:Games/NFSU2/gamedata/`.
5. Double-click `NFSU2Launcher`, choose your display mode, resolution, graphics preset, and language, and click **Play**.

## Launcher Settings

- **Display:** Full-screen (own screen), Full-screen (Ambient), or Windowed.
- **Resolution:** Native screen and window modes up to 2048×2048, with automatic widescreen HUD and aspect ratio adjustment.
- **VSync:** Synchronize frame presentation with vertical blank.
- **Edge smoothing:** Optional post-process antialiasing pass.
- **Language:** In-game text language selection.
- **Graphics preset:** `In-Game`, `Ultra`, `High`, `Medium`, or `Low` (including road reflections, car environment maps, headlights, glow, light streaks, overbright, bleach bypass, depth of field, motion blur, and rain).
- **Draw distance:** Default or custom scenery draw distance cap for slower systems.
- **FPS counter:** Show on-screen frame rate and frame time.
- **Debug console:** Open a console output window during gameplay.

Use **Settings → Save Defaults** in the launcher menu (or click **Play**) to save your preferences.

## Controls and Shortcuts

- Keyboard, mouse, and SDL2-compatible USB game controllers are supported.
- `Alt+Enter` — Toggle between full-screen and windowed mode.
- `F11` — Toggle the on-screen FPS counter.
- `F10`, `Alt+F4`, `Amiga+Q`, or window close button — Quit the game.

## Starting from Shell

To launch `nfsu2` directly from a MorphOS Shell:

```text
CD Work:Games/NFSU2
nfsu2 gamedata RES=1280x720 FULLSCREEN LANG=English FPS
```

Type `nfsu2 ?` to view the command template:

```text
DIR,RES/K,FULLSCREEN/S,BORDERLESS/S,WINDOWED/S,LANG/K,CAP/K/N,FPS/S,AUTOADVANCE/S
```

## Credits

- **MorphOS PowerPC port:** **pampers** ([wiktorglowacki](https://github.com/wiktorglowacki))
- **[nfsu2-recompiled-r36s](https://github.com/manuelpllull/nfsu2-recompiled-r36s)** by **Manuel Peña ([manuelpllull](https://github.com/manuelpllull))** — OpenGL ES renderer for Direct3D 9, runtime optimizations, and recompiler patches.
- **[nfsu2-recompiled](https://github.com/codepdbh/nfsu2-recompiled)** by **[codepdbh](https://github.com/codepdbh)** — Original Need for Speed: Underground 2 static recompilation project.
- **[pcrecomp](https://github.com/sp00nznet/pcrecomp)** by **[sp00nznet](https://github.com/sp00nznet)** — Static x86-to-C recompiler and runtime.
- **[MojoShader](https://github.com/icculus/mojoshader)** ([icculus.org/mojoshader](https://icculus.org/mojoshader/)) by **Ryan C. Gordon ([icculus](https://github.com/icculus))** — Direct3D shader translator.
- **[DXVK](https://github.com/doitsujin/dxvk)** by **Philip Rebohle ([doitsujin](https://github.com/doitsujin))** and contributors — Direct3D 9 and Win32 interface headers.
- **[MorphOS SDL2](https://github.com/MorphOS-Ports/SDL)** by **[BeWorld](https://github.com/BeWorld2018)** and **MorphOS TinyGL** by the **[MorphOS Development Team](https://www.morphos-team.net/)** — Windowing, input, AHI audio, and 3D hardware acceleration on MorphOS.

## License and Legal

Port launcher and runtime components are licensed under the [MIT License](LICENSE). Third-party libraries retain their respective licenses (see [LICENSE](LICENSE) and [UPSTREAM](UPSTREAM)).

Need for Speed, Underground, EA, and all associated game materials, logos, and trademarks are the property of Electronic Arts Inc. No proprietary game assets or original executables are distributed in this repository.
