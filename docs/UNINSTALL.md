# Uninstallation

Nothing in the game file, in the game's own data or in Windows was changed, so there is little
to remove.

## With the app

1. Close Cemu.
2. **Settings > Remove the packs > Remove.** This deletes the files of both packs and their
   entries in Cemu's settings. Everything else in Cemu stays as it is.
3. Close the app and delete its folder. Your profiles and backups are in there: keep the
   folder `settings\backups` if you still want them.

If the app could not write next to itself, its settings are in
`%LOCALAPPDATA%\AL19 Splatoon Mod Menu`. Delete that folder too.

## By hand

1. Close Cemu.
2. Delete the folders `AL19_Splatoon_Look` and `AL19_Splatoon_Story` from Cemu's folder
   `graphicPacks` (`portable\graphicPacks` next to `Cemu.exe`, or
   `%APPDATA%\Cemu\graphicPacks`).
3. Delete the folder of the app.

## Bringing things back

- **Resolution, shadows, VSync and the other Cemu settings** that you changed with the app stay
  as you set them. To get the state from before the first change, close Cemu and copy
  `settings\backups\cemu settings original.xml` over Cemu's `settings.xml`.
- **Save data:** levels started from the menu, Practice Mode and the egg cheats are not saved
  unless you allowed it. A level that you finish in the normal way is saved by the game as
  always, also with other cheats on. If you want an older state, use **Story Mode > Backups >
  Restore** before you remove the app, or copy the content of a backup folder to
  `mlc01\usr\save\00050000\10176a00\user` in Cemu's data folder.
