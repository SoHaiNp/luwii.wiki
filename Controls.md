# Controls

| | Wii Remote, held sideways | Classic Controller | GameCube controller |
|---|---|---|---|
| D-pad | D-pad | D-pad or left stick | D-pad or stick |
| A / B | 2 / 1 | a / b | A / B |
| Start / Select | + / − | + / − | Start / Z |
| HOME menu | HOME | HOME | Start + Z held a second |
| Health overlay | A + B held a second | L + R held a second | L + R held a second |

In Game Boy games, the Classic's **x / y** and the GameCube's **X / Y** are turbo A and turbo B: held, they press the button over and over. The sideways Wii Remote has no turbo buttons. In NES games they do nothing.

Every controller plays as player 1: a game's player 2 cannot be played yet.

In Famicom Disk System games (not tried yet), **L** turns the disk over and **R** ejects or inserts it, on the Classic or the GameCube controller: the sideways Wii Remote has no L or R.

The GameCube controller has only been tried in Dolphin so far, not on a real Wii.

## The consoles

LuWii opens on a card per console (Game Boy, NES), each with its number of games, on the console you played last.

- Left and right (or up and down) move.
- **A** opens its game list (**2** on the sideways Wii Remote). A console with no games does not open: it says which files to put in `luwii/roms`.
- **HOME** goes back to the Homebrew Channel.

## The game list

It opens on the last game you picked for that console.

- Up and down move one game; left and right one page.
- **A** plays (**2** on the sideways Wii Remote).
- **HOME** goes back to the consoles.

Games are listed by name, without the extension.

## The HOME menu

In a game, **HOME** pauses it under the menu. Up and down move, A chooses (2 on the sideways Wii Remote).

- **Resume** (also B, or 1 on the sideways Wii Remote, or HOME).
- **Save state** and **Load state**: 10 slots per game. With either selected, left and right change the slot, which shows the picture of its moment and the date it was saved. Save state stays in the menu; Load state goes back to the game from that moment, with its battery save of then. See [Save states](#save-states).
- **Achievements**: your account and the game's unlocks. A opens the Achievements screen: Achievements On or Off, Log in, Log out. See [RetroAchievements](RetroAchievements).
- **Reset** starts the game over; its battery save and its clock are kept.
- **Quit game** writes the battery save and goes back to the game list. You stay logged in.

## The health overlay

It shows the frame rate, timings, memory, the network and the controller's link, at the top left. It is there for reporting problems: the same button pair hides it. See [Problems and logs](Problems-and-logs).

## The console's buttons

- **Reset** quits at once, with the save written.
- **Power**, on the console or on a Wii Remote, turns the Wii off, with the save written first.

## Saving

Games save as on the real cartridge (if the cartridge had a battery): save in the game, as usual. LuWii writes the save to the card 2 to 3 seconds after the game saves, so you can turn the Wii off a few seconds after saving. Games with a clock (Pokémon Gold and Silver, for example) keep their time while the Wii is off.

## Save states

A save state keeps the whole game at one moment, from the HOME menu, even in games that cannot save. The achievements' progress is kept with it. They are RetroArch's files: LuWii's states load in RetroArch with the same core (Gambatte, FCEUmm), and RetroArch's load in LuWii if RetroArch saved them uncompressed (Savestate Compression off) with a version of the core that accepts them. See [Files on the card](Files-on-the-card).
