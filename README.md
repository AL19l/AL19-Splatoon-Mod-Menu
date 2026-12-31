# AL19 Splatoon Mod Menu

A mod menu for the first Splatoon (Wii U) in the Cemu emulator. Choose your own ink colors, get a
sharper picture, dress up and use cheats in the offline Story Mode. The menu opens above the game
when you press Right Shift.

**[Download version 1.1.0](https://github.com/AL19l/AL19-Splatoon-Mod-Menu/releases/latest)**

![The menu in Octo Valley with a few cheats switched on](pictures/menu.png)

## What you need

- Windows 11
- Cemu 2.6
- Your own copy of Splatoon, **Europe/Australia, version 16 without an update**

In any other version or region the mod does nothing, and the menu tells you so. You won't find the
game here, and please don't ask for it.

## Installation

1. Download `AL19-Splatoon-Mod-Menu-1.1.0.zip` from the
   [release page](https://github.com/AL19l/AL19-Splatoon-Mod-Menu/releases/latest) and unpack it.
   The files called "Source code" over there only contain this page.
2. Close Cemu.
3. Start `AL19 Splatoon Mod Menu.exe` and click **Install**.
4. Start Splatoon in Cemu and press **Right Shift** in the game. Leave the app running while you
   play.

For cheats, go to Octo Valley, pick what you want and switch on **Story cheats** at the top.

[INSTALL](docs/INSTALL.md) has the whole way with good first settings, also without the app.
[UNINSTALL](docs/UNINSTALL.md) shows how to get rid of everything again.

**You already have an older version?** Close Cemu and the app, put the new files over the old ones, but
keep your folders `settings` and `profiles`. Then start the app and click **Update**.

## What it can do

### Ink colors

![The page for ink colors](pictures/ink.png)

- Your ink, the Octarians and the bosses, changed live while you play
- Color picker, HEX, 14 presets, random colors, rainbow and other animations
- Different colors for every level

### Picture

![The page for resolution, shadows and filters](pictures/graphics.png)

- 1080p, 1440p or 4K, cleaner shadows and sharper textures through Cemu's community pack
- Brightness, contrast, saturation and gamma
- No bloom and no depth of field, if you want

### Story Mode cheats

![A page with cheats](pictures/cheats.png)

- 64 cheats and 7 actions: rapid fire, unlimited ink, God Mode, flying, noclip, boss health, game
  speed, free camera, any level or boss and more
- Every cheat has its own switch, and all of them are off at the start
- **Ctrl + Backspace** switches everything off at once

### Wardrobe

- Every headgear, clothing and shoes in your game: 208 pieces, also the ones from amiibo, the Hero Suit,
  the Splatfest Tee and 28 that are finished on the disc but not for sale
- On your real character in Octo Valley and its levels, changed while you play
- Pictures, search and filters, a 3D preview that turns all the way around, random outfits, favorites
  and saved outfits
- Only the look changes. Your own clothes come back when you leave the Story Mode

The app draws the clothes from your own game file. None of them are in the download, and that is also why
there is no picture of this page here.

### Menu

- Search, favorites, shortcuts, profiles, FPS counter, dark and light

## Good to know

- **Only for offline.** The cheats work in Octo Valley and its levels, nowhere else. The app won't
  switch them on while Cemu is set to go online. Colors and picture were never tested online.
- **Your save data.** The app makes a backup before the first cheat. If you finish a level in the
  normal way, the game saves it as always, also with cheats on. Levels started from the menu,
  Practice Mode and the egg cheats are not saved.
- **Tested on one PC so far.** [FEATURES](docs/FEATURES.md) shows what was tested, what wasn't and
  what is missing. The menu can be used with a controller, but that is untested.
- **No 120 FPS.** The game gets faster with more pictures per second, so 120 FPS would mean double
  speed. [KNOWN_LIMITATIONS](docs/KNOWN_LIMITATIONS.md) has the details.
- **Warnings.** The app has no paid signature and changes values inside the running Cemu. Windows
  or your antivirus may not like that. Please don't switch your protection off for it. The two
  packs also work without the app.

## If something doesn't work

[TROUBLESHOOTING](docs/TROUBLESHOOTING.md) covers the usual cases. If that doesn't help, open an
[issue](https://github.com/AL19l/AL19-Splatoon-Mod-Menu/issues) and say which level you were in and
what was switched on. [HOW_IT_WORKS](docs/HOW_IT_WORKS.md) explains what the mod does in the game.

---

Made by AL19_. This is an unofficial fan project and has nothing to do with Nintendo or the makers
of Cemu. Splatoon and all names from it belong to Nintendo.
