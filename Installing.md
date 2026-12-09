# Installing and updating

You need a Wii with the [Homebrew Channel](https://wiibrew.org/wiki/Homebrew_Channel), an SD card (or a USB drive) and your own Game Boy, Game Boy Color or NES games. **LuWii comes with no games.**

## Install

1. Download `luwii-<version>-wii.zip` from the [latest release](https://github.com/SoHaiNp/luwii/releases/latest).
2. Unpack it on your computer. Inside are two folders:
   - `apps/`, with `luwii/` in it: the program, for the Homebrew Channel;
   - `luwii/`, with an empty `roms/` in it: for your games.
3. Copy both folders to the **root** of the SD card, next to the card's own `apps/` if it has one.
   - **Merge, never replace.** If the card already has `apps/`, the copy must add `luwii/` to it. Windows merges folders by itself. On a Mac, Finder's **Replace** deletes the card's `apps/` with every other app in it: hold **Option** while dragging and choose **Merge**.
   - **The folders must be at the root.** Windows' "Extract All" puts them in a `luwii-<version>-wii` folder: copy what is inside it, not the folder. The Homebrew Channel only looks in `apps/` at the root.
4. Put your games in `luwii/roms/`, all in the same folder: `.gb`, `.gbc` or `.dmg` (Game Boy), `.nes`, `.unf` or `.unif` (NES), or a `.zip` with one inside (`.7z` is not read). LuWii sorts them by console. Famicom Disk System games (`.fds`) also need the BIOS, `disksys.rom`, in `luwii/system/` (LuWii makes that folder), and a Classic or GameCube controller to turn the disk over (not tried yet).
5. Put the card in the Wii, open the Homebrew Channel and start **LuWii**.

LuWii looks for `luwii/` on the SD card first; if the card has no `luwii/` folder, it uses a USB drive.

## Update

Copy only `apps/luwii/` from the new zip over the card's `apps/luwii/`.

**Never copy the zip's `luwii/` folder onto the card again:** with Replace, it would delete your games, saves and login.

**From 0.1.0:** back up `luwii/saves/` to your computer first. 0.2.0 keeps saves in a folder per console: each Game Boy save moves from `luwii/saves/` to `luwii/saves/gb/gambatte/` by itself, the first time its game starts. A save not moved yet stays where it was, so a game you have not played since stays as it is.

## What is in `apps/luwii/`

Besides the program, the folder holds `licenses/` and `luwii-source.tar.gz`, the exact source of the program. The program includes Gambatte and FCEUmm, under the GPL-2.0: if you pass LuWii on to someone, pass on the whole folder.

Next: [Controls](Controls).
