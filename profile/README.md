# To Recomp

Static recompilation of the **Tales of** series: each game is translated ahead of time into native code that runs on a modern PC, with no emulator in the loop. The goal is to cover the whole main series, console by console, starting from the original releases.

## Where we are

Nothing is stable yet: every playable port is **alpha** (it starts from your own image and plays a stretch of the game).

| Game | Platform | State |
| --- | --- | --- |
| Tales of Phantasia | Super Famicom, PlayStation, Game Boy Advance, PSP (Full Voice Edition) | **alpha, released** ([top-recomp](https://github.com/To-Recomp/top-recomp) v0.1.4): prepared from your image, checked on Linux and Windows |
| Tales of Symphonia | GameCube (seven regions) | **alpha, released** ([tos-recomp](https://github.com/To-Recomp/tos-recomp) release candidates): OpenGL backend, audio, saves, cheats, launcher manifests |
| Tales of Symphonia | PlayStation 2 (Japan) | in progress: logos, movies, title, new game, first battle, save and load across a restart; slow in heavy scenes |
| Tales of Symphonia | PlayStation 3 (Chronicles, USA) | in progress: New Game, Iselia, two battles, save and Continue with scripted input |
| Tales of Symphonia | Nintendo Switch (Remastered, USA) | in progress: front end and run-time (Horizon services, NVN on OpenGL, Maxwell shaders to GLSL) |
| Tales of Symphonia: Dawn of the New World | Wii (USA, Europe, Japan) | in progress: boots to the title screen on every region; first fights checked on Windows |
| Tales of the Abyss | PlayStation 2 and Nintendo 3DS | in progress: both reach the title screen and the first rooms; PS2 walked to the first battle, 3DS leaves the bedroom and saves |
| Tales of Eternia | PlayStation, PSP, Switch Remastered | in progress: PlayStation and PSP analysis; Switch starts Unity and the pad walks Reid on Linux and Windows |
| Tales of Vesperia | Xbox 360 (Japan) | in progress: recompiled and booting on the host, GPU path (Vulkan) under way, no stable frame yet |

Everything else in the catalog (Destiny, Rebirth, Legendia, Graces, Xillia, Zestiria, Berseria, Arise and the other platforms of the games above) is **planned**: no code exists yet. The launcher catalog may list a console as `in-progress` before its first release, even where the repository already reaches `alpha`.

## Repositories

| Repository | Role | Status |
| --- | --- | --- |
| [top-recomp](https://github.com/To-Recomp/top-recomp) | Tales of Phantasia (SFC, PS1, GBA, PSP) | alpha, v0.1.4 |
| [tos-recomp](https://github.com/To-Recomp/tos-recomp) | Tales of Symphonia (GameCube, PS2, PS3, Switch) | alpha on GameCube, others in progress |
| [tosdnw-recomp](https://github.com/To-Recomp/tosdnw-recomp) | Tales of Symphonia: Dawn of the New World (Wii, PS3 HD) | Wii in progress |
| [toa-recomp](https://github.com/To-Recomp/toa-recomp) | Tales of the Abyss (PS2, 3DS) | in progress |
| [toe-recomp](https://github.com/To-Recomp/toe-recomp) | Tales of Eternia (PS1, PSP, Switch) | in progress |
| [tov-recomp](https://github.com/To-Recomp/tov-recomp) | Tales of Vesperia (Xbox 360, PS3, Definitive Edition) | in progress (boot) |
| [gcrecomp](https://github.com/To-Recomp/gcrecomp) | GameCube and Wii recompiler and runtime (PowerPC 750, GX, audio, input, Dolphin OS, MEM2 and IOS for Wii). Fork of [sp00nznet/gcrecomp](https://github.com/sp00nznet/gcrecomp) | in use |
| [ps2recomp](https://github.com/To-Recomp/ps2recomp) | PlayStation 2 recompiler and runtime (R5900, VU0/VU1, GS, IOP, IPU) | in use |
| [ps3recomp](https://github.com/To-Recomp/ps3recomp) | PlayStation 3 toolkit (Cell PPU and SPU, RSX, lv2) | in use |
| [nxrecomp](https://github.com/To-Recomp/nxrecomp) | Nintendo Switch toolkit (AArch64, Horizon, NVN) | in use |
| [snes-core](https://github.com/To-Recomp/snes-core), [nds-core](https://github.com/To-Recomp/nds-core) | Super Famicom and DS/GBA engines (interpreter, lifter, machine, frontends) | in use by top-recomp |
| [common](https://github.com/To-Recomp/common) | Shared C++17 library: disc reading (GameCube ISO, CISO, GCZ, WIA, RVZ; PlayStation 2 ISO and CVM), dump verification, extraction, AFS2 and TLDAT/TLZC archives | GameCube and PS2 |
| [overlay](https://github.com/To-Recomp/overlay) | In-game settings overlay of every recomp, driven by the game's `recomplauncher.json` | in use |
| [launcher](https://github.com/To-Recomp/launcher) | Tauri + Svelte app to install, prepare, configure and launch the recomps | v0.3.0 |
| [catalog](https://github.com/To-Recomp/catalog) | `catalog.json`: games and platforms shown in the launcher, edited by pull request | active |
| [tools](https://github.com/To-Recomp/tools) | Tools we write ourselves: `sdk-identify` (Dolphin SDK names, GameCube and Wii), `arm11` (3DS front end and runtime) | active |

Tools we only fork keep their original name and live in the organization as separate forks. GitHub Actions only build releases: workflows run on release tags, not on branches or pull requests.

## What we will cover

- **Games**: the main Tales of games, from *Phantasia* (1995) to *Arise* (2021), one `<game>-recomp` repository per game once work starts.
- **Platforms**: GameCube first, then the other platforms of each game (Super Famicom, Game Boy Advance, PlayStation 1/2/3, PSP, Wii, Xbox 360, 3DS, Switch and later releases). Each platform needs its own recompiler or toolchain; shared parts go to `common`.
- **One launcher**: a single place to install, prepare and run every recomp. Each recomp stays usable standalone, and releases also work with RecompLauncher through a `recomplauncher.json` manifest.

## Ground rules

- **No game files.** You bring your own copy of the game. The game is prepared once from your dump (verified against Redump or a known-compatible content hash), then runs without it.
- Not affiliated with or endorsed by Bandai Namco Entertainment, Sony Interactive Entertainment, Nintendo or any game publisher or developer.
- Licence: GPL v3. Contributions are signed off (DCO) and follow each repository's `CONTRIBUTING.md`.
- **AI-assisted.** A large part of the code, tests, documentation and issues is written by AI agents; the maintainer directs and reviews the work. Mistakes are possible: check what matters to you.

## Contributing

Issues live in each repository's GitHub Issues. To propose a game or platform for the launcher, open a pull request on [catalog](https://github.com/To-Recomp/catalog); only games that have a recomp repository are listed.
