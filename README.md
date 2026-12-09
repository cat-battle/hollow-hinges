# Hollow Hinges

An isometric horror shooter by Battle Cat Games. You wake at the Crossroads, a moonlit clearing where crooked
doors stand on their own, each hiding a nightmare: a haunted corn maze full
of clowns, an alien mothership, a spider-infested cave, a Christmas town with a very bad
Santa, a neon city of ghosts, a zoo whose animals have gone wrong, and a hospital overrun
by zombies.

## Download

Get the latest version from the **[Releases page](https://github.com/cat-battle/hollow-hinges/releases/latest)**:

| Platform | File |
|---|---|
| Windows (64-bit) installer | `hollow-hinges-<version>-windows-x86_64.msi` |
| Windows (64-bit), no install | `hollow-hinges-<version>-windows-x86_64.zip` |
| Linux (x86_64) | `hollow-hinges-<version>-linux-x86_64.tar.gz` |

Each one includes the game, the level editor and the seven levels.

See [RELEASE_NOTES.md](RELEASE_NOTES.md) for what changed in every version.

## Running

- **Windows:** run the `.msi` installer, then start Hollow Hinges from the Start menu
  (uninstall it from Settings > Apps). Or unzip the `.zip` and double-click `topdown.exe`.
  The level editor is `topdown-editor.exe`. Windows may warn that the app is from an
  unknown publisher; click *More info*, then *Run anyway*.
- **Linux:** run `./hollowhinges`. The level editor is `./topdown-editor`. Keep the `lib/`
  folder next to the executables. It holds the SDL3 library the game uses.

Keep the `levels/` folder next to the game. Levels you make in the editor are saved in
your own folder, so they survive uninstalling and upgrading: `%APPDATA%\HollowHinges\levels`
on Windows, `~/.local/share/HollowHinges/levels` on Linux. Play your own levels from the
editor (F5): their doors at the Crossroads stay locked.

An Xbox (or any SDL-supported) controller works out of the box, and so do keyboard and mouse.

## Controls

| Action        | Controller          | Keyboard / mouse       |
|---------------|---------------------|------------------------|
| Move          | Left stick          | WASD                   |
| Aim           | Right stick         | Mouse                  |
| Fire          | RT                  | Left mouse button      |
| Bat swing     | LT or B             | Right mouse button / F |
| Dash          | A                   | Space                  |
| Reload        | X                   | R                      |
| Hinge oil     | L3 (click stick)    | H                      |
| Switch weapon | LB / RB / D-pad     | Q / E / 1-4            |
| Zoom          | R3 (click stick)    | Ctrl + wheel, - / =    |
| Map           | View                | Tab                    |
| Pause / menu  | Start               | Esc                    |

**Hinge oil** is your heal: a squirt gives back 40% of your health over a moment, then the
can takes 25 seconds to refill (the can by your health bar shows how full it is).

**Kill combos** pay: chain kills within a couple of seconds for bonus XP (up to double), and
every fifth kill in a chain tops up your hinge oil. When you level up, perks tagged
**SPECIAL** change how you play (an exploding dash, bullets that pierce or ricochet) and
can be taken once a run. In a boss fight, a red ring or line on the ground shows where the
next hit will land.

**Runs.** Three doors at the Crossroads are marked I, II and III. Door I starts tonight's
run: those three levels back to back, with your level, perks and weapons carried from one
to the next and tougher enemies each time. Dying ends the run, but you keep every **tooth**
you pulled. Stand by the signpost and press A / Enter to trade teeth to the crow for things
that last: the SPECIAL perks, a gun to start with, more health. Win a run and the crow
lets you raise the **dread**, which makes the night harder and pays more. The other doors
stay locked: the night decides where you go.
Quit in the middle of a run and the Crossroads menu offers **Continue run**, which puts you back at
the start of the stage you were on.

In the game, Esc / Start opens the menu; **Settings** has the difficulty (Easy, Normal or
Hard), the music and sound volume, the screen shake, fullscreen and the full list of controls. F11 also toggles fullscreen.
The game remembers your settings next time. Press F1 in the editor for its controls.

Hollow Hinges is free to play and to share unmodified; it may not be sold or modified (see
LICENSE). Versions 0.6.0 and earlier were released under the MIT License. Built with SDL3
(zlib license; its licence text ships in each download).

This repository only hosts the game's downloads.
