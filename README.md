# Snake Death

Ty Taylor's hit 2010 XBOX Live Indie Game, converted to eleven machines and the web. Ported by Claude and zeiche.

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
| Commodore 64 | `SnakeDeath.crt` | Cartridge image (EasyFlash): it starts by itself |
| Commodore 64 | `SnakeDeath.tap` | Tape image: `LOAD` then `RUN` |
| Commodore 64 | `SnakeDeath.wav` | The same tape as sound, to play into a datasette: `LOAD` then `RUN` |
| Atari 800 / XL / XE | `SnakeDeath.atr` | Self-booting disk: insert it and switch on |
| Amiga | `SnakeDeath.adf` | Self-booting disk: insert it and switch on |
| Atari ST | `SnakeDeath.st` | Self-booting disk: insert it and switch on |
| Linux x64 / arm64 | `SnakeDeath-linux-x64`, `SnakeDeath-linux-arm64` | `chmod +x` and run; nothing to install |
| macOS 15 or later | `SnakeDeath-mac-unsigned.zip` | Unzip; the app is not signed by a developer certificate, so the first time: Control-click it, choose Open, then Open again |
| Windows x64 / arm64 | `SnakeDeath-windows-x64.exe`, `SnakeDeath-windows-arm64.exe` | Run the exe; nothing to install |
| Sega Mega Drive / Genesis | `SnakeDeath.gen` | Cartridge image |
| Nintendo 64 | `SnakeDeath.z64` | Cartridge image |
| SNK Neo Geo | `SnakeDeath.neo` | Cartridge image, for an arcade board (MVS) or a home console (AES) |
| Super Nintendo | `SnakeDeath.sfc` | Cartridge image |

The Commodore 64, Atari 800 / XL / XE, Amiga and Atari ST versions have no audio.

The console versions are made for 60 Hz (NTSC) consoles: on a PAL console the Mega Drive and Super Nintendo versions play slower.

The Neo Geo version runs on the home console (AES) and on the arcade board (MVS). On the AES it plays as the original.
On the MVS it is an arcade game: insert a coin and press Player 1 Start, or with two or more credits Player 2 Start
for two players taking turns. There is no pause. The operator's menu sets SNAKES, how many snakes a game begins with
(1 to 9; 9 at first), and DEMO SOUND.

## Controls

On the title, left and right choose Play or About, and A or Start takes the choice. A or B leaves the About page. In
a game, A does nothing, Start pauses, and B while paused goes back to the title.

The Neo Geo arcade board (MVS) is the exception: its title offers no choices and a game has no pause, so only the stick
and the Player 1 and Player 2 Start buttons are used.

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
| SNK Neo Geo, home console (AES) | Stick | A | Start | B | One button at a time: two or more of A to D together count as none |
| SNK Neo Geo, arcade board (MVS) | Stick | not used | Player 1 Start or Player 2 Start begins a game | not used | |
| Super Nintendo | D-pad | A | Start | B | |

The Atari 800's keyboard gives one key at a time: let go of one direction before pressing the next.
