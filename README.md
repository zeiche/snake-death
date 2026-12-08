# Snake Death

Ty Taylor's 2010 Xbox 360 indie game, converted from the Xbox 360 program to seven machines and the web.
Ported by Claude and zeiche.

> **WARNING: FLASHING SCREENS.** The whole screen flashes rapidly between black and white every time a snake
> crashes. This may trigger seizures in people with photosensitive epilepsy. Do not play if you or anyone
> watching is sensitive to flashing lights, and stop at once if you feel unwell. **Press 6 to toggle the
> flashing**: it is on when the game starts, and the title screen says "Flashing off" when it is off.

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

The Commodore 64, Atari 800 / XL / XE, Amiga and Atari ST versions have no audio.

## Controls

On the title, left and right choose Play or About, and A or Start takes the choice. In a game, Start pauses, and B
while paused goes back to the title.

| Platform | Move | A | Start | B | Other keys |
|---|---|---|---|---|---|
| Commodore 64 | Joystick in port 2, or WASD | Fire or Space | Return | B | 6: toggle flashing |
| Atari 800 / XL / XE | Joystick in port 1, or WASD | Fire or Space | START | SELECT | 6: toggle flashing |
| Amiga | Joystick in port 2, arrow keys or WASD | Fire or Space | Return | B | 6: toggle flashing |
| Atari ST | Joystick in port 1, arrow keys or WASD | Fire or Space | Return | B | 6: toggle flashing |
| Web | Arrow keys, WASD or a controller | Space or the controller's A | Return or the controller's Start | Backspace, B or the controller's B | 6: toggle flashing |
| Linux | Arrow keys, WASD or a controller | Space or the controller's A | Return or the controller's Start | Backspace, B or the controller's B | 6: toggle flashing. Alt+Enter or F11: full screen |
| macOS | Arrow keys, WASD or a controller | Space or the controller's A | Return or the controller's Menu | Backspace, B or the controller's B | 6: toggle flashing. Option+Enter or F11: full screen |
| Windows | Arrow keys, WASD or a controller | Space or the controller's A | Return or the controller's Start | Backspace, B or the controller's B | 6: toggle flashing. Alt+Enter or F11: full screen. Esc: quit |

The Atari 800's keyboard gives one key at a time: let go of one direction before pressing the next.
