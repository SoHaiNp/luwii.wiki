# Files on the card

Everything is in `luwii/` on the SD card (or on the USB drive, if the card has no `luwii/` folder):

| | |
|---|---|
| `roms/` | your games, every console's in the same folder |
| `saves/<console>/<core>/` | battery saves (`<game>.srm`) and cartridge clocks (`<game>.rtc`): `saves/gb/gambatte/`, `saves/nes/fceumm/` |
| `states/<console>/<core>/` | save states (`<game>.state1` to `.state10`) and their pictures (`.png`) |
| `luwii.log` | the last run's log; the four before it are `luwii.1.log` to `luwii.4.log` |
| `retroachievements.cfg` | the RetroAchievements login (the token, never the password) |
| `settings.cfg` | settings, such as Achievements On or Off |
| `last-console.dat` | the console played last, where LuWii opens |
| `last-game/<console>.dat` | each console's last game (`gb.dat`, `nes.dat`), where its list opens |
| `last-game.dat` | 0.1.0's last game: read until you pick a Game Boy game, never written again |
| `crash/` | reports of the times LuWii stopped working (`1.txt`, `2.txt`...): see [Problems and logs](Problems-and-logs#when-luwii-stops-working) |
| `cache/` | files LuWii rebuilds by itself (which zips hold which games): deleting it loses nothing |
| `system/` | BIOS files, for cores that need them: `disksys.rom` for Famicom Disk System games (Game Boy and NES need none) |
| `args.txt` | optional extra arguments (for testing) |

## Saves

- **A folder per console and emulator** (`saves/gb/gambatte/`, `saves/nes/fceumm/`), so a Game Boy and a NES game with the same name never share a save. 0.1.0 kept them all in `saves/`: each Game Boy save moves to `saves/gb/gambatte/` by itself, the first time its game starts.
- **Named after the game's file**, as in RetroArch, so they move between the two. A game in `Tetris.zip` and a loose `Tetris.gb` share `Tetris.srm`.
- **The `.srm` is the same file as RetroArch's** and moves between a PC and the Wii. The `.rtc` (the clock) stays on the Wii.
- **A save LuWii cannot use is never written over.** A save of the wrong size is renamed to `<game>.srm.kept` (or `.rtc.kept`; then `.kept2`, up to `.kept9`), and the game starts afresh with a note on screen.
- **A failed write** is tried again 30 s later, with a note on screen.

To back up your progress, copy `saves/` (and `states/`, for your save states) to your computer.

## Save states

`states/<console>/<core>/<game>.state1` to `.state10`, one per slot, each with a `.png` of its moment. They are RetroArch's files: LuWii's states load in RetroArch with the same core, and RetroArch's load in LuWii if saved uncompressed (RetroArch's Savestate Compression off); otherwise the menu says why it cannot load one. A state also holds the game's battery save of that moment and the achievements' progress.

## Updating LuWii

Updating replaces only `apps/luwii/`, never this folder: see [Installing and updating](Installing#update).
