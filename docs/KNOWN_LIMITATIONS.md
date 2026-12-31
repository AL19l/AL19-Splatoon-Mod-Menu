# Known limitations

## True 120 FPS

**Not possible with this game, and not offered.** This was checked in the game's code, not
guessed:

- The main loop computes exactly one step of the game, draws one picture, shows it and waits
  for the screen. Then it starts again.
- No part of it knows how much time has passed. Speeds, timers, animations, enemies and weapons
  all count in steps, 60 of them per second.
- With 120 pictures per second there are 120 steps per second, so everything runs at double
  speed. That is also what happens when a graphic pack raises Cemu's `vsyncFrequency`.

Drawing extra pictures between two steps would need the position of every bone, particle,
camera and ink drop twice, and a second drawing pass that the game does not have. That is a new
renderer, not a patch.

**What works instead:** NVIDIA Smooth Motion. The RTX 50 series can compute a picture between
two real ones, also for Vulkan programs such as Cemu. In the NVIDIA App: **Graphics**, add
`Cemu.exe`, switch **Smooth Motion** on. The game stays at 60 steps, the screen shows 120
pictures. It adds a little delay and can show small errors around fast edges. It was not
tested as part of this project.

For the same reason there is no custom FPS limit: a limit below 60 slows the whole game down.
**Game Speed** in the story cheats does that on purpose.

## Graphics

- **Sharpening, FXAA and similar filters** can not be added by a graphic pack in Cemu 2.6 with
  Vulkan. Cemu puts its own header in front of such a shader and then rejects it. Smooth edges
  come from rendering above the screen resolution instead: 1440p or 4K on a 1080p screen.
- **Reflections and draw distance:** no setting for them was found in the game. A higher
  rendering resolution makes the whole picture sharper, including reflections.
- **Motion blur:** no blur over the whole picture was found in the game, so there is nothing to
  remove.
- Resolution, shadows, texture filtering and the bloom strength come from Cemu's community pack
  `Splatoon/Graphics`. The app only selects its presets. They need a restart of the game.
- **Input latency:** Cemu's delay depends on VSync and full screen. The app offers those
  settings. A pack can not shorten it further.

## Colors

- Own ink colors work in Octo Valley and its levels, not in the plaza.
- The colored splash behind the title of a level keeps the game's colors.
- Ink tank, shots, bombs, particles, explosions and the ink parts of the display follow the
  color of their side. They can not have a color of their own, because the game gives them the
  same color value.
- Black and white ink work, but dark ink hides the edges of the painted area a little.
- Most Octolings have a fixed hair color in the game, red or black. With an own Octarian color
  their hair takes that color. With the original colors the fixed one comes back.

## Story cheats

- **Not possible or not found:** bomb explosion radius, explosive projectiles, switching off
  camera shake. The places in the code that decide this were not found, so there are no
  switches for them.
- **No Recoil** has no switch, because there is nothing to remove: the recoil of the Hero Shot is 0
  in the game's own data.
- **Instant Weapon Charge** only matters in amiibo challenges with the Hero Charger, the roller
  part of **Ink Coverage** only in those with the Hero Roller. The roller part was not tested.
- **Hazard Immunity** blocks hits that would kill at once. Weaker hits still do damage, use
  **God Mode** or **No Damage** against those.
- **First Person Camera:** the body stays visible.
- **Specials:** the Story Mode has no special gauge. **Instant Special** hands out an Inkzooka
  instead.
- **Enemies Ignore Player** does not cover bosses, their fights depend on where the player is. It
  does not cover Octolings either, they look for the player in their own way.
- **Enemy Speed** can slow Octolings down, but not speed them up. They run through the same code as
  the player and get one update per step.
- Extreme values can spoil a level, for example when enemies or the player move far faster than
  the level was made for.

## Wardrobe

- **Only the look changes.** Abilities, brands and prices of a piece have no effect, and nothing is
  added to your collection in the game.
- It shows what version 16 of the game contains: 180 pieces from the game's own list and 28 more that
  are finished on the disc but not for sale in this version. Clothes that came with later updates are
  only there if they are among those 28.
- The list also names 50 pieces that exist only as grey dummies with the word "SAMPLE" on them, and 33
  without any model, 32 of them Splatfest shirts. There is nothing to put on, so they are left out.
- Nintendo never named some hidden pieces in English. The app calls them "Unnamed ...".
- It works in Octo Valley and its levels. In the plaza, in lobbies and in the Battle Dojo you wear
  your own clothes.
- Weapon and ink tank stay, the levels need them. Armor protects you as always, but you see your
  outfit instead of it.
- The app reads the clothes from the game file: a `.wua` file, or a game that is unpacked into
  folders. It can not read `.wud`, `.wux` and `.iso` files. Cemu can convert those to `.wua`.
- The first time you put a piece on, Cemu may need a moment to translate its shaders. Until then
  parts of it can be missing.
- The preview shows the figure standing, without the movements it has in the game.

## Cemu

- After about 30 different levels in one session Cemu 2.6 ends with "Out-of-memory in GPU
  buffer". It happens without this pack as well. Restart Cemu now and then.
- Installing and changing graphics settings need a closed Cemu.

## Scope

- Made for exactly one version: Europe/Australia, version 16 without an update. On any other
  version, also on the later 272 and 288, the packs do nothing. All places in the game would have
  to be found again for those.
- Never tested online and not meant for it.
- The menu can be used with a controller, but the game does not stop reading the same
  controller. **Settings > Pause in the menu** helps in the Story Mode.
