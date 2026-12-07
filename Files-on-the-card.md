# Files on the card

Everything is in `luwii/` on the SD card (or on the USB drive, if the card has no `luwii/` folder):

| | |
|---|---|
| `roms/` | your games |
| `saves/` | battery saves (`<game>.srm`) and cartridge clocks (`<game>.rtc`) |
| `luwii.log` | the last run's log; the four before it are `luwii.1.log` to `luwii.4.log` |
| `retroachievements.cfg` | the RetroAchievements login (the token, never the password) |
| `settings.cfg` | settings, such as Achievements On or Off |
| `last-game.dat` | the last game picked in the list, where the list opens |
| `system/` | BIOS files, for cores that need them (Game Boy does not) |
| `args.txt` | optional extra arguments (for testing) |

## Saves

- **Named after the game's file**, as in RetroArch, so they move between the two. A game in `Tetris.zip` and a loose `Tetris.gb` share `Tetris.srm`.
- **The `.srm` is the same file as RetroArch's** and moves between a PC and the Wii. The `.rtc` (the clock) stays on the Wii.
- **A save LuWii cannot use is never written over.** A save of the wrong size is renamed to `<game>.srm.kept` (or `.rtc.kept`; then `.kept2`, up to `.kept9`), and the game starts afresh with a note on screen.
- **A failed write** is tried again 30 s later, with a note on screen.

To back up your progress, copy `saves/` to your computer.

## Updating LuWii

Updating replaces only `apps/luwii/`, never this folder: see [Installing and updating](Installing#update).
