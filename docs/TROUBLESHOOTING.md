# Troubleshooting

## The app

**The menu does not open with Right Shift.**
The app has to be running, and the game or the menu has to be the window in front. Press and
let go of Right Shift alone, within a second. Pick another key under **Keybinds** if your
keyboard sends something else for it.

**The menu does not show up above the game.**
Use Cemu's normal full screen (Alt + Enter), and keep **Settings > Menu stays above the game**
switched on.

**"The packs are switched off in Cemu" or "The packs need an update".**
Close Cemu, then click the button on the General page. If Cemu is still open somewhere, its
icon is in the taskbar.

**"Cemu is running, but not Splatoon", although the game runs.**
The packs are only found when they were installed before the game was started. Close the game,
install, start it again.

**"The offline story pack is not active in this game."**
Cemu loads packs only at the start of a game. Restart the game. If it stays that way, look at
Cemu's **Options > Graphic packs > Splatoon > AL19 Splatoon Mod Menu**: both need a tick.

**"This is version ... of Splatoon" or "This is Splatoon from another region".**
The mod only fits the European and Australian game in version 16, without an update. Later
versions keep everything in other places, so Cemu leaves the packs out and the game runs as
always. There is no setting that changes this.

**"Online mode is switched on in Cemu".**
The story cheats only start when Cemu can not go online. In Cemu: **Options > General settings
> Account**, switch online mode off and restart Cemu. The colors and the picture work either
way.

**Changed graphics settings do nothing.**
They are written when Cemu is closed and apply to the next start. The app says when changes are
waiting.

**Windows or an antivirus complains.**
The app is a small program without a paid signature that few people use, and it changes values
inside the running Cemu. Some scanners dislike that combination. **Do not switch your antivirus
off for it.** Compare the checksum of your zip file with the one on the download page first. If
they differ, delete the file. If you do not want to run the app at all, use the packs without it:
they are plain text files that you can read, see [INSTALL.md](INSTALL.md).

## The game

**A cheat does nothing.**
Look at the top of the page: **Story cheats** has to be on, and you have to be in Octo Valley or
in one of its levels. Some cheats only matter in certain situations, the text of each one says
when.

**The Wardrobe says "The clothes could not be read".**
It needs your game file. Click **Choose game file** and pick your Splatoon: a `.wua` file, or the
`.rpx` file in the folder `code` of an unpacked game. Other formats have to be converted first, in
Cemu's list of games with a right click and **Convert to compressed Wii U archive (.wua)**.

**The outfit is on, but the character does not wear it.**
**Story cheats** has to be on, and you have to be in Octo Valley or in one of its levels. The page says
under the preview when the game could not load a piece or has no memory left for it. In that case you
keep what you have on, and the next level tries it again.

**The Wardrobe says that the packs are older.**
You updated the app, but Cemu still has the packs of an older version. Close Cemu and click **Update**
on the General page.

**A piece of clothing looks incomplete for a moment.**
Cemu translates the shaders of a model when it is shown for the first time. After that it is complete.

**Weapon upgrades do not change right away.**
Maximum Weapon Upgrades starts with the next level.

**The player walks through the floor or falls out of the level.**
Switch Noclip off above solid ground. Fall Protection and Out of Bounds Recovery bring the
player back. Otherwise **Return to Checkpoint** or **Restart Level**.

**A boss stands still for good.**
Disable Enemy AI and Freeze Enemies stop scripted parts of a fight too. Switch them off.

**The colors are the game's own.**
They only change in Octo Valley and its levels. Check that **Use own ink colors** is on and that
the side you look at has a color. Bosses use the Octarians' color until they get their own.

**Cemu closes itself after many levels.**
Cemu 2.6 has a graphics buffer of fixed size. After about 30 different levels in one session it
is full and Cemu ends with "Out-of-memory in GPU buffer" in `log.txt`. This also happens
without this pack. Restart Cemu now and then; the app reminds you after 24 levels.

**It stutters when something appears for the first time.**
Cemu translates the game's shaders the first time they are used. Keep **Compile shaders in the
background** on (Performance page). After a while everything is stored.

**It is slower than 60 FPS.**
Choose **Graphics > Performance**. In 4K the shadows cost the most, so try 200 % there first.
Projectile Size and Ink Coverage at high values also cost a little.

## Emergency

- **Ctrl + Backspace**, or the red button at the bottom left, switches everything off at once.
- Closing the app switches the story cheats off.
- Restarting the game removes every trace of them.
- Save backups: **Story Mode > Backups**.

## Reporting a problem

Useful are the version of the app (**Settings > About**), the level, the list under **Switched
on** on the General page and Cemu's `log.txt` (in `portable`). The log contains the folders of
your PC and with them your Windows user name, so look through it before you show it to anybody.
