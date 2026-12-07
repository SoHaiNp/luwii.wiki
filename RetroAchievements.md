# RetroAchievements

LuWii unlocks [RetroAchievements](https://retroachievements.org) while you play, with a popup over the game.

## Know this first

- **Casual only.** LuWii is not yet approved by RetroAchievements, so it plays in casual (softcore) mode only: there is no hardcore.
- **Your password is not encrypted.** The Wii cannot use HTTPS, so the password travels in clear text over the network, once, at login. **Use a password you use nowhere else.**
- **Only a token is kept.** After login, the card keeps a login token, never the password, in `luwii/retroachievements.cfg`. Anyone who copies the card can use that token.
- **Log out deletes the file.** That does not revoke the token on the server. Changing your password on the RetroAchievements site does.
- **No account, no network.** Without a login, LuWii never starts the Wii's network. A popup in the game says you are not logged in.
- **Achievements: Off** stops LuWii from sending anything new to RetroAchievements; an unlock earned just before, still waiting to be sent, may still go. If the network is already up, it stays up until you leave LuWii.

## Log in

1. Make an account at [retroachievements.org](https://retroachievements.org).
2. In a game, press **HOME**, choose **Achievements**, and press A.
3. If it says **Achievements: Off**, press A on it to turn them On: **Log in** only shows while they are On.
4. Choose **Log in**, and type your user name and password on the on-screen keyboard. The password shows as dots.

| Keyboard | Wii Remote, held sideways | Classic Controller | GameCube controller |
|---|---|---|---|
| move | D-pad | D-pad | D-pad |
| type the key | 2 | a | A |
| erase | 1 | b | B |
| Shift | − | − or L | Z or L |
| symbols | B | R | R |
| space | A | x | X |
| Done | + | + | Start |
| cancel | HOME | HOME | Start + Z held a second |

The D-pad wraps around at the ends of a row. After a log out, the keyboard opens with your last user name filled in and the cursor on the password: go up to reach the user name.

The password goes to the server once and is wiped from memory. If it gets no answer (a slow router, for example), the screen says the login failed: choose **Log in** and press Done again.

Once you are logged in, LuWii logs in by itself with the saved token each time a game starts. If that gets no answer, the Achievements screen says "Login failed: trying again", and LuWii tries again by itself during the game.

## In a game

- An unlock shows as a popup at the bottom left of the screen. Popups wait while the HOME menu is open and show when it closes.
- **HOME → Achievements** shows your account and the game's unlocks.
- On the Achievements screen: **Achievements On / Off** (kept in `luwii/settings.cfg`), **Log in**, **Log out**. Turned On again, achievements start in the game you are playing.
- When you leave LuWii, it waits a few seconds for unlocks still being sent.

## Already logged in on a PC?

If you use LuWii's Linux build, you can copy its `~/.config/luwii/retroachievements.cfg` to `luwii/` on the card instead of typing on the Wii.
