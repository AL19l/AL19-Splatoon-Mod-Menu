# How it works

## What it was made for

| | |
|---|---|
| Emulator | Cemu 2.6 with Vulkan |
| Game | Splatoon, Europe/Australia, title `00050000-10176a00`, version 16, no update and no DLC installed |
| Module | checksum `0x08ED6677`, RPX hash `8d354cea` |
| Pack format | `rules.txt` with presets, plus `patch_*.asm` with code patches |
| Existing packs used | Cemu's community pack `Splatoon/Graphics` (resolution, shadows, bloom, texture filtering, aspect ratio) and `Enhancements/NoVignette` |

Cemu offers no way to draw a menu inside the game. That is why the menu is an app of its own
that opens above the game window.

## The three parts

```
AL19 Splatoon Mod Menu.exe  --- values, commands --->  graphic pack B  --->  the running game
        |          <--- scene, position ----       |
        |                                          only in Octo Valley and its levels
        |--- colors, picture values --------->  graphic pack A
        |--- presets, options --------------->  Cemu's settings.xml (only while Cemu is closed)
```

**Graphic packs.** Cemu loads their code next to the game's code. At a few places the game
jumps into the pack, the pack does its part and jumps back. The game file stays untouched, and
without the packs nothing is left.

**The app.** Each pack has a small block of memory of its own with a signature and its values.
The app looks for these blocks in the running Cemu and writes only into them, never into the
game's own data. It listens to the shortcuts you chose, and only while the game or the menu is
in front. It has no connection to the internet and contains no code for one.

**The Wardrobe.** The app opens your own game file, only for reading, and takes the list of clothes,
their English names and their 3D models from it. From those it draws the pictures and the preview
itself. The finished pictures are kept in `settings\wardrobe pictures.bin`, so they are there at once
the next time. Nothing of that is part of the download.

In the game the app only hands over the name of a model and a few facts about it, for example
whether it hides the hair. The pack then lets the game's own functions load that model and put it on
the character's skeleton, the way they do it with your real clothes. That is why animations, squid
form and ink colors fit. The new piece is loaded next to the old one and swapped when it is complete.
Before that the pack checks that the game has the model and that there is enough memory. If not, you
keep what you have on.

## Offline and online

The two packages are separate packs with separate values, profiles and files.

**Package A** changes only how things look on your own screen. Own ink colors work in Octo
Valley and its levels. Picture values also work in other offline places. In the lobby, in
matches and in the Battle Dojo package A does nothing at all, the game shows its own look.
It was **not** tested online, and there is no claim that it would be fine there.

**Package B** is for the offline Story Mode only:

1. Everything is off by default. Installing, starting the game or loading a profile switches
   nothing on.
2. The app switches the story cheats on only by your own click or key. Before that it checks in
   Cemu's settings that online mode is off, and it makes a save backup. Without a backup there
   are no cheats.
3. The pack asks the game in every frame which scene is running. Only for Octo Valley and for a
   level the chosen values are used. In every other scene, during a scene change and when the
   scene is unknown, all values are the neutral ones.
4. Leaving Story Mode, closing the game, closing the app or the emergency key ends everything.
5. Nothing touches network code, accounts or files for online play. There is no protection
   against detection and no attempt to hide anything.

## Modules

Every module has a switch or a neutral value, limits for its values, and a way back.

| Module | Default | Checks before use | Way back |
|---|---|---|---|
| Ink colors | game's own colors | scene is Octo Valley or a level, color object of the game exists | the original colors of the level are remembered and restored |
| Picture values | neutral | scene is on the list of allowed scenes | values are only multiplied while drawing, the game's numbers are never changed |
| Combat | off | story gate, only the player's hero weapons | the game's weapon data is copied, the original is never changed |
| Movement, survival | off | story gate, player object belongs to the running scene and is you, not an Octoling | neutral values from the next frame on |
| World, enemies | off | story gate, enemy is no part of a boss where that matters | as above |
| Camera, HUD | off | story gate, camera of the main picture | the game sets its camera again in every frame |
| Wardrobe | game's own clothes | story gate, the player is you, the model exists, enough memory is left | the own clothes stay loaded underneath and are shown again |
| Story and saving | temporary | see below | save backups |
| Cemu settings | unchanged | Cemu is closed, `settings.xml` has the known format | first version is kept as `cemu settings original.xml` |

If a check fails, that one feature does nothing. The rest keeps working.

## Save data

The game keeps its progress in memory and writes it to the save file at certain moments. Every
such step first builds a changed copy and then takes it over. While something temporary is
going on, the pack leaves out the taking over. The save file itself is never touched by the
pack.

Temporary are: levels and bosses started from the menu, Practice Mode, Unlimited Power Eggs
and the Power Egg Multiplier. Once a level is temporary, it stays so until you are back in
Octo Valley. Cheats such as God Mode or Rapid Fire do **not** make a level temporary: if you
finish a level in the normal way with them, the game saves that as usual.

Upgrades bought with Unlimited Power Eggs or in Practice Mode work at once, but the pack only
remembers them itself. They are gone when you leave Story Mode or switch the cheats off.

The Wardrobe writes nothing into the save data at all. What your character owns and wears in the
game stays as it is.

**Story Mode > Allow saving** lifts this, after a question and with a new backup, and only until
the game is closed.

## Speed

One step of the game logic belongs to one picture, so a cheat costs a few instructions per
frame. The app looks at the game four times a second while the menu is open, once a second
while it is closed, and every three seconds when no game is running. Shortcuts are checked
while the game is in front, and only the keys you chose. There is no background service and
nothing that starts with Windows.
