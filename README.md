# Snake Death

Ty Taylor's 2010 Xbox 360 indie game, converted from the Xbox 360 program to eleven machines and the web.
Ported by Claude and zeiche.

Download from [Releases](../../releases), or [play it in a web browser](https://zeiche.github.io/snake-death/).

Images below are from the Commodore 64 version.

![Title](screenshots/snakedeath-c64-title.png)
![Gameplay](screenshots/snakedeath-c64-gameplay.gif)

## How to play

Get inside the goal, the one the arrows point to, to finish a level. The snake never stops, and it leaves a trail.
Touching a wall or the trail loses a snake. There are nine levels, and nine snakes to finish them with. Hold the
direction the snake is already going to speed it up.

## How to run

| Platform | File | How to start it |
|---|---|---|
| Web | [zeiche.github.io/snake-death](https://zeiche.github.io/snake-death/) | Click or press a key. It needs a keyboard or a controller: there are no touch controls |
| Commodore 64 | `SnakeDeath.prg` | Load it, then `RUN` |
| Commodore 64 | `SnakeDeath.d64` | Disk image: `LOAD"*",8` then `RUN` |
| Atari 800 / XL / XE | `SnakeDeath.atr` | Self-booting disk: insert it and switch on |
| Amiga | `SnakeDeath.adf` | Self-booting disk: insert it and switch on |
| Atari ST | `SnakeDeath.st` | Self-booting disk: insert it and switch on |
| Linux x64 / arm64 | `SnakeDeath-linux-x64`, `SnakeDeath-linux-arm64` | `chmod +x` and run; nothing to install |
| macOS 15 or later | `SnakeDeath-mac-unsigned.zip` | Unzip; the app is not signed by a developer certificate, so the first time: Control-click it, choose Open, then Open again |
| Windows x64 / arm64 | `SnakeDeath-windows-x64.exe`, `SnakeDeath-windows-arm64.exe` | Run the exe; nothing to install |
| Sega Mega Drive / Genesis | `SnakeDeath.gen` | Cartridge image: open it in MAME or the MiSTer's Mega Drive core |
| Nintendo 64 | `SnakeDeath.z64` | Cartridge image: open it in MAME or the MiSTer's N64 core |
| SNK Neo Geo | `SnakeDeath.neo` | For the MiSTer's Neo Geo core, as an arcade board (MVS) or a home console (AES) |
| Super Nintendo | `SnakeDeath.sfc` | Cartridge image: open it in MAME or the MiSTer's SNES core |

The Commodore 64, Atari 800 / XL / XE, Amiga and Atari ST versions have no audio.

The console versions have been run on MAME and on the MiSTer, not yet on a real console. They are made for 60 Hz
(NTSC) consoles: on a PAL console the Mega Drive and Super Nintendo versions play slower.

On a Neo Geo arcade board (MVS) it is an arcade game: insert a coin and press Start, for one player. The title is
silent until a game begins, and the operator's menu sets SNAKES, how many snakes a game begins with (1 to 9; 9 at
first). The home console (AES) needs no coin.

## Controls

On the title, left and right choose Play or About, and A or Start takes the choice. In a game, Start pauses, and B
while paused goes back to the title.

| Platform | Move | A | Start | B | Other keys |
|---|---|---|---|---|---|
| Commodore 64 | Joystick in port 2, or WASD | Fire or Space | Return | B | |
| Atari 800 / XL / XE | Joystick in port 1, or WASD | Fire or Space | START | SELECT | |
| Amiga | Joystick in port 2, arrow keys or WASD | Fire or Space | Return | B | |
| Atari ST | Joystick in port 1, arrow keys or WASD | Fire or Space | Return | B | |
| Web | Arrow keys, WASD or a controller | Space or the controller's A | Return or the controller's Start | Backspace, B or the controller's B | |
| Linux | Arrow keys, WASD or a controller | Space or the controller's A | Return or the controller's Start | Backspace, B or the controller's B | Alt+Enter or F11: full screen |
| macOS | Arrow keys, WASD or a controller | Space or the controller's A | Return or the controller's Menu | Backspace, B or the controller's B | Option+Enter or F11: full screen |
| Windows | Arrow keys, WASD or a controller | Space or the controller's A | Return or the controller's Start | Backspace, B or the controller's B | Alt+Enter or F11: full screen. Esc: quit |
| Sega Mega Drive / Genesis | D-pad | A | Start | B | |
| Nintendo 64 | D-pad or the stick | A | Start | B | The first controller plays |
| SNK Neo Geo | Stick | A | Start | B | One button at a time: two or more of A to D together count as none |
| Super Nintendo | D-pad | A | Start | B | |

The Atari 800's keyboard gives one key at a time: let go of one direction before pressing the next.
