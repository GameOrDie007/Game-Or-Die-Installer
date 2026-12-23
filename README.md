# Game Or Die Installer

One download for every Game Or Die VR mod. Pick a game, press **INSTALL**, then **PRESS START**.

**[Download Game Or Die Installer](https://github.com/GameOrDie007/Game-Or-Die-Installer/releases/latest/download/Game.Or.Die.Installer.exe)**

On Linux? **[Get the Linux beta](https://github.com/GameOrDie007/Game-Or-Die-Installer/releases/tag/linux)**

## Installing

1. Download the installer and double click it. There is nothing to unzip.
2. Windows may show "Windows protected your PC", because the installer is not signed with a paid
   certificate. Click **More info**, then **Run anyway**. It's not a virus:
   [this short video shows how](https://www.youtube.com/shorts/Vr1U4Qj8MGU). If your browser
   holds the download back, open its downloads list and choose **Keep**.
3. Pick a game on the left and press **INSTALL**. The installer finds your copy of the game
   (Steam, GOG or a disc install), puts the VR files in a VR folder beside it, and adds a desktop
   shortcut and a Steam library entry.
4. Start Virtual Desktop or SteamVR, put your headset on, and press **PRESS START**.

A game that runs from one file you own (the N64 Racer's cartridge file) asks for it instead: press
**FIND MY GAME** and pick it, or drop it on the window. A game that also plays on the monitor has a
**PC** button beside **PC VR**, for playing with no headset.

Games with a Quest 3 or Steam Frame version have tabs for those too. The Quest installs over the
USB cable the first time; after that, Wi-Fi turns on by itself and the installer reaches your Quest
over your network, restarts included. It puts a small helper on your Quest, Game Or Die Wi-Fi, which
turns Wi-Fi debugging back on when the Quest starts. **stop using Wi-Fi** removes it again and keeps
it off for that Quest.

The installer keeps itself up to date and shows **UPDATE** when a game has a new version. Your
saves and settings are kept through every update and uninstall.

## Linux (beta)

The [Linux version](https://github.com/GameOrDie007/Game-Or-Die-Installer/releases/tag/linux) installs the games for PC VR through
Proton and adds them to your Steam library. It also puts games on a Quest 3 or a Steam Frame.
PC VR on Linux has not been tested on a real Linux gaming PC with a headset yet, so please tell me
how it goes. The download page says what you need and how to send logs.

## The games

Every Game Or Die VR mod is in it, and new ones show up by themselves as they come out. A few of
the older games download with one click and install with their own Setup for now; each one moves to
one-click install with its next update. Every game's own page on GitHub has its source, its release
notes and how to install it by hand.

## Something not working?

Press **SEND LOGS** at the bottom right of the installer, say what happened, and press **SEND**. Your
logs go straight to Game Or Die, and you get a code to quote on the
[Game Or Die Discord](https://discord.gg/tZdccWFpAc). Leave **Include my latest save** ticked and your
newest save comes with them, so we can load right where you were: your progress and in-game name,
nothing else.

## For tools and hubs

The installer takes the same switches as every Game Or Die `Setup.bat`, after the game's name:

```
"Game Or Die Installer.exe" forsaken -Quiet -Json [-GamePath "<folder>"] [-AddToSteam] [-CloseSteam]
"Game Or Die Installer.exe" descent -Detect -Json
"Game Or Die Installer.exe" descent -Uninstall -Quiet
```

Exit codes: 0 done, 1 nothing could be installed, 2 error.

## Supporting the mods

The mods are free, always. If you'd like to support them, I'm on
[Patreon](https://www.patreon.com/GameOrDie). Videos of every game and everything else I make are
at [gameordie.net](https://gameordie.net).

The installer's lettering is the Press Start 2P font, by The Press Start 2P Project Authors, under
the SIL Open Font License (`licenses/`).
