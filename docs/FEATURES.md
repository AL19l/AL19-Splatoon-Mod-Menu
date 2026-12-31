# Features and their state

Every planned feature and what became of it.

| Mark | Meaning |
|---|---|
| **Tested** | implemented, and its effect was seen or measured in the running game or app |
| **Untested** | implemented, but its effect could not be checked |
| **Experimental** | works in the cases that were checked, with known gaps |
| **Missing** | not implemented: the place in the game that decides it was not found |
| **Impossible** | can not work with this game or with Cemu 2.6, the reason is given |

Tests ran on one Windows 11 PC with a current NVIDIA graphics card, in Cemu 2.6 with Vulkan, on a
separate copy of Cemu with its own save data. Other PCs were not tried yet.

## 1. Graphics and performance

| Feature | State | Remark |
|---|---|---|
| Custom resolution, 1080p, 1440p, 4K | **Tested** | Graphics page, presets of Cemu's community pack. 1080p and 4K were run, 1440p is the same setting with another value |
| Improved texture filtering | **Tested** | same pack, 1x to 16x. At 16x floors and tops of crates keep their grain at a flat angle |
| Improved anti-aliasing | **Tested** | by rendering above the screen resolution: 4K on a 1080p screen gives clearly cleaner edges. A filter such as FXAA is impossible, see below |
| Improved shadows | **Tested** | same pack, 50 % to 400 %. Shadow edges are blocky at 100 % and clean at 400 % |
| Performance mode, Maximum quality mode | **Tested** | Graphics page, plus a balanced mode in between. Both held 60 FPS in the levels that were tried, also with a rainbow, bombs and big shots at once |
| Brightness, contrast, saturation, gamma | **Tested** | live, the display elements stay as they are |
| Bloom removal | **Tested** | "Remove Bloom", live. The community pack can also weaken it |
| Depth of field removal | **Tested** | "Remove Depth of Field", live |
| Field of view | **Tested** | Camera page, story package, 27 to 90 degrees |
| Improved frame pacing, less stutter, less input delay | Untested | Performance page: triple buffering, shaders in the background. Uses Cemu's own options, the gain was not measured |
| FPS counter | **Tested** | Performance page, shows the same as a separate measurement |
| Sharpening, FXAA, debanding | Impossible | Cemu 2.6 rejects such shaders from graphic packs with Vulkan |
| True 120 FPS | Impossible | one game step per picture, so 120 pictures mean double speed. Smooth Motion of the NVIDIA driver is the alternative, see KNOWN_LIMITATIONS |
| Custom FPS limit | Impossible | same reason, a limit below 60 slows the game down. "Game Speed" does that on purpose |
| Improved reflections | Missing | no setting found |
| Improved draw distance | Missing | no setting found |
| Motion blur removal | Missing | no blur over the whole picture was found that could be removed |

## 2. Ink colors

| Feature | State | Remark |
|---|---|---|
| Player, Octarian and boss color | **Tested** | live in Octo Valley and its levels |
| Octolings in the Octarian color, with body and hair | **Tested** | in the game most of them have red or black hair. It comes back with the original colors |
| Ink tank, tentacles, particles, explosions, weapon ink | **Tested** | they follow the color of their side. A color of their own is impossible, the game uses one value for all |
| Display elements | **Tested** | the ink parts follow the player's color |
| Color picker, HEX, RGB numbers | **Tested** | |
| 14 presets, own presets | **Tested** | |
| Random colors | **Tested** | |
| Rainbow, animated colors, smooth transitions, speed | **Tested** | up to 8 colors per animation |
| Own colors for single levels | **Tested** | all 27 levels and 5 bosses |
| Original colors back | **Tested** | exact values of the game |

## 3. Story cheats

### Combat

| Feature | State | Remark |
|---|---|---|
| Rapid Fire, Fire Rate | **Tested** | |
| Unlimited Ink | **Tested** | |
| Instant Ink Refill | **Tested** | |
| No Reload Delay | **Tested** | ink recovers right after a shot |
| No Weapon Cooldown | **Tested** | first shot after a bomb comes in half the time |
| No Spread | **Tested** | |
| Weapon Range | **Tested** | |
| Damage Multiplier, One Hit Kill | **Tested** | normal enemies, Octolings and bosses |
| Unlimited Bombs, No Bomb Cooldown | **Tested** | a bomb every quarter of a second |
| Unlimited Special, Instant Special | **Tested** | with the Inkzooka. The Story Mode has no gauge, specials come from cans |
| Projectile Speed, Projectile Size, Ink Coverage | **Tested** | with the Hero Shot |
| Instant Weapon Charge | **Tested** | with the Hero Charger in an amiibo challenge, the only place in the Story Mode where you hold one |
| No Recoil | Impossible | nothing to remove: the Hero Shot's recoil is 0 in the game's own data |
| Bomb Explosion Radius | Missing | place not found |
| Explosive Projectiles | Missing | place not found |

### Movement

| Feature | State | Remark |
|---|---|---|
| Fly, Fast Fly, Fly Speed, Noclip | **Tested** | |
| Speed Hack, Fast Swimming | **Tested** | |
| High Jump, Double Jump, Air Jumps, Infinite Jump | **Tested** | |
| Slow Falling, Custom Gravity, Zero Gravity, Hover | **Tested** | gravity only for the player |
| Swim Anywhere, Climb Any Wall | **Tested** | one switch, "Swim and Climb Anywhere" |
| Walk Through Enemy Ink | **Tested** | |
| No Movement Slowdown | **Tested** | "No Slowdown While Shooting" |
| Save and Load Position, Return to Checkpoint | **Tested** | one position per level |

### Survival

| Feature | State | Remark |
|---|---|---|
| God Mode, No Damage | **Tested** | also against bosses |
| Infinite Health | **Tested** | also against the slam of the first boss, which kills at once without it |
| Instant Health Regeneration | **Tested** | |
| Infinite Armor | **Tested** | |
| No Knockback | **Tested** | |
| Enemy Ink Immunity | **Tested** | "Walk Through Enemy Ink" on the Movement page |
| Hazard Immunity | **Tested** | blocks hits that kill at once, checked with the first boss |
| Explosion Immunity | **Tested** | bombs of the flying Octobombers: a hit that kills at once without it does nothing. It covers everything the game counts as a bomb. The slam of a boss is not one, for that use God Mode or Hazard Immunity |
| Infinite Lives, Instant Respawn | **Tested** | |
| Fall Protection, Out of Bounds Recovery | **Tested** | |

### World and enemies

| Feature | State | Remark |
|---|---|---|
| Freeze Enemies, Disable Enemy AI, Enemy Speed | **Tested** | Octolings too, but they can only be slowed down |
| Enemy Health, Boss Health | **Tested** | Octolings count as normal enemies |
| Enemies Ignore Player | **Tested** | normal enemies, not bosses and not Octolings |
| Slow Motion, Fast Forward, Game Speed | **Tested** | one slider, 0.1x to 4x |
| Freeze Time, frame by frame | **Tested** | |
| Free Camera, Cinematic Camera, Camera Distance | **Tested** | |
| First Person Camera | Experimental | the body stays visible |
| Hide HUD | **Tested** | |
| Disable Camera Shake | Missing | place not found |

### Story Mode

| Feature | State | Remark |
|---|---|---|
| Level selection, replay bosses | **Tested** | temporary, nothing is saved |
| Restart Level | **Tested** | |
| Power Egg Multiplier | **Tested** | temporary |
| Unlimited Power Eggs | **Tested** | bought through the functions of the upgrade menu: free, lasts until you leave the Story Mode, no byte of the save file changed. The menu itself was not opened |
| Maximum Weapon Upgrades | **Tested** | Hero Shot at level 3, and a bomb takes 35 % of the ink tank instead of 70 %. The level of the bombs themselves goes the same way but was not measured |
| Practice Mode | **Tested** | first boss beaten for the first time: nothing changed in the story data, neither in memory nor in the save file |
| Challenges | **Tested** | profiles that make the game harder or stranger |
| Protection of the save data | **Tested** | a boss beaten in a temporary level changed no byte of the save file. With **Allow saving** the same win was saved |
| Automatic backups | **Tested** | before the first cheat of a session and before saving is allowed |

### Wardrobe

| Feature | State | Remark |
|---|---|---|
| All headgear, clothing and shoes | **Tested** | 57 + 99 + 52 pieces, everything version 16 has a finished model for. Each one was worn by the boy and by the girl in the running game |
| amiibo clothes | **Tested** | all three sets |
| Hero Suit and Octoling parts | **Tested** | the Hero Suit in all four stages |
| Event and promotional clothes | **Tested** | the Splatfest Tee and whatever else has a model in version 16. 32 more Splatfest shirts have none, see KNOWN_LIMITATIONS |
| Pieces that are not for sale | **Tested** | 28 finished pieces that are hidden on the disc, with a filter of their own |
| Mixing pieces, changing during a level | **Tested** | about 0.2 seconds for a whole outfit, also while the game loads, while time stands still and with fast clicking |
| Worn by the real character | **Tested** | the game's own models on the game's own skeleton, in all 27 levels, against the 5 bosses and in Octo Valley. Squid form, armor, getting splatted and coming back, restarting a level |
| Movement and physics | **Tested** | no piece has animations of its own, all of them move with the character's skeleton. The seaweed on the Elite Octoling Scope swings like on an Octoling |
| Together with own ink colors | **Tested** | the ink parts of the clothes follow, also with a rainbow |
| Own clothes back when leaving, switching off or closing the app | **Tested** | |
| Pictures, search, filters, brands | **Tested** | drawn from your own game file |
| 3D preview, turning all the way around | **Tested** | with the buttons, the mouse wheel and a double click. Dragging with the mouse was not tried by hand |
| Full outfits, saved outfits, favorites | **Tested** | |
| Random outfit, restore original | **Tested** | both also as shortcuts |
| A piece the game does not have, or no memory left | **Tested** | you keep what you have on and the page says so |
| No effect on how the game plays | **Tested** | running speed, ink per shot and damage per hit are the same with three pieces of Run Speed Up, Ink Saver or Damage Up as in the own clothes |
| Nothing in the save data | **Tested** | a boss beaten in other clothes and the same boss beaten in the own ones leave exactly the same save file |

## 4. Menu

| Feature | State | Remark |
|---|---|---|
| Menu inside the game | Impossible | Cemu has no interface for it, so it is an app that opens above the game |
| 14 pages, search, tooltips | **Tested** | |
| Dark and light, accent colors, scale, animations, transparency | **Tested** | |
| Switches, sliders, lists, color picker | **Tested** | |
| Shortcuts, menu key can be changed | **Tested** | |
| Profiles, import, export | **Tested** | |
| Favorites, list of active cheats | **Tested** | |
| Reset one setting or everything | **Tested** | |
| Emergency key and button | **Tested** | |
| Controller | Untested | |

## 5. Offline and online

| Requirement | State | Remark |
|---|---|---|
| Two separate packages | **Tested** | own packs, own values, own profiles |
| Cheats only in the offline Story Mode | **Tested** | checked in the plaza, in Octo Valley and in levels |
| Off when leaving, in other modes, when unknown | **Tested** | the pack checks the scene in every frame |
| Refuses when Cemu can go online | **Tested** | also when Cemu's settings can not be read |
| Original values when switched off | **Tested** | |
| No network code, no accounts, no bypasses | | nothing of that kind is in the mod |
| Package A online | Untested | not claimed to be fine. In lobbies and matches it does nothing |
