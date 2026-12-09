# Problems and logs

## Report a problem

Open an [issue](https://github.com/SoHaiNp/luwii/issues) with what you did and `luwii/luwii.log` from right after it happened: LuWii keeps only the last five runs (`luwii.log`, then `luwii.1.log` to `luwii.4.log`), so copy it before playing again.

The log never contains your password or token. It does contain your RetroAchievements user name and your Wii's address on your home network: remove them before posting if you prefer.

## When LuWii stops working

If LuWii hits a fault it cannot go on from, it shows its own screen, instead of a red screen of numbers: LuWii had to stop, and a report was saved on the card (or the USB drive LuWii runs from), `luwii/crash/1.txt` (then `2.txt`, and so on). Attach that file to an [issue](https://github.com/SoHaiNp/luwii/issues), with what you were doing. **RESET** on the Wii, **HOME**, or Start + Z on a GameCube controller goes back to the Homebrew Channel, as the screen's bottom line says (after some faults, only RESET works, and the line says so); the Power button turns the Wii off.

The report holds what happened and where, LuWii's version, and the log's last lines: never your password or your login token, but those lines name your RetroAchievements user and the games you played, so look at it before you post it. If the report could not be saved, the screen says so: take a picture of the screen instead. The next time LuWii starts, its log names a new report once.

## What the log holds

- where LuWii was started from, and with which arguments;
- each controller connected or disconnected, and why Wii Remote 1 disconnected (idle for 5 minutes, its power button, the batteries, the signal lost);
- moments a controller could not be read, a slow Bluetooth link, the battery level;
- the controllers used, the HOME menu choices;
- the network and RetroAchievements: login, the game identified, unlocks;
- the health numbers every 5 minutes;
- why LuWii closed.

A Wii turned off by force keeps its log up to the last few seconds of the game.

For more detail, put `--log-level debug` in `luwii/args.txt` (create it if needed), and delete it afterwards: debug logs are long.

## The health overlay

Hold **A + B** (Wii Remote) or **L + R** (Classic or GameCube controller) for a second in a game. At the top left it shows the frame rate, missed refreshes, how long each frame takes, free memory, the network and the controller's link. A screenshot or photo of it helps with slowdowns.

## Known limits

- **16:9:** with the Wii set to widescreen, the TV stretches the picture sideways. Set the Wii to 4:3 for square pixels.
- **PAL 50 Hz:** the rows are not all the same height, and the game keeps its own speed, so some frames are not shown. If your TV takes 60 Hz, setting the Wii to EURGB60 avoids both.
- **480i:** the edges are a little soft, on purpose, against flicker on a CRT.
- **Sound:** after a slow moment, the sound pauses for a fraction of a second to refill rather than crackle.
- **GameCube controller:** tried only in Dolphin so far.
- **NES speed:** a NES game runs 0.27% slow on a 60 Hz TV (the NES makes 60.10 frames a second, the TV shows 59.94), with no frame skipped.
- **Famicom Disk System:** not tried yet.
- **One player only:** every controller plays as player 1.
- **No Zapper:** light gun games (Duck Hunt) cannot be played.
- **Leaving with the network stuck** (a server name that never resolves) may freeze the Wii on the way back to the Homebrew Channel: hold the Power button ([#125](https://github.com/SoHaiNp/luwii/issues/125), not seen so far).

The picture limits are tracked in [#51](https://github.com/SoHaiNp/luwii/issues/51).
