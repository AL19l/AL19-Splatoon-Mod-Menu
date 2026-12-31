# Installation

## What you need

- Windows 11
- Cemu 2.6
- Your own copy of Splatoon for Wii U, Europe/Australia, **version 16 without an update**, title
  `00050000-10176a00`. A `.wua` file is fine. It is only read, by Cemu and by the Wardrobe, and
  never changed.

With the later versions 272 and 288, or with a game from another region, the packs do nothing.
The app tells you if your game does not fit. Cemu's `log.txt` names the version in the line
`TitleVersion`.

You need no administrator rights and no other downloads. The app uses the .NET Framework that is
part of Windows.

## With the app (recommended)

1. **Close Cemu.** It overwrites its settings when it exits, so nothing can be installed
   while it runs.
2. Unpack the zip file and put the folder `AL19 Splatoon Mod Menu` where you want to keep it, for
   example in Documents. Do not put it into the Cemu folder.
3. Start `AL19 Splatoon Mod Menu.exe`. It has no paid signature, so Windows may ask before the first
   start. The app looks for Cemu in the usual places. If it picks the wrong one, or none:
   **Settings > Cemu > Choose**.
4. On the **General** page click **Install**. This copies two graphic packs into Cemu and
   switches them on. The app keeps a copy of Cemu's settings first
   (`settings\backups\cemu settings original.xml`).
5. Start Splatoon in Cemu and press **Right Shift** in the game. The menu opens above it.

Leave the app running while you play. Without it the shortcuts do not work. If you close it,
the story cheats are switched off, your own colors stay.

### Good first settings

- **Graphics > Maximum quality**: 4K rendering, shadows at 400 %, 16x texture filtering. This
  page uses Cemu's own community packs. If they are missing, the page says where Cemu
  downloads them.
- **Performance > Recommended settings > Apply**: shaders are compiled in the background,
  triple buffering against tearing.

Changes to Cemu's settings need a closed Cemu. If it is running, the app keeps them and
applies them as soon as Cemu is closed.

### Using the story cheats

1. Go to Octo Valley.
2. Open the menu and choose what you want. Everything is off at the start.
3. Switch on **Story cheats** at the top of the page. The app checks that Cemu is offline and
   makes a backup of your save data. Then the chosen cheats start.

They only work in Octo Valley and its levels. In the plaza, in lobbies, in matches and in
every other place the pack switches itself off.

### Using the Wardrobe

1. Open the page **Wardrobe**. The app finds the game file through Cemu's own list. If it can not,
   the page has a button to choose it: a `.wua` file, or the `.rpx` file of an unpacked game. The
   first time the pictures take a few seconds, after that they are stored.
2. Click a picture to try the piece on in the preview. Click it again, or **Equip**, to wear it in
   the game. Drag the figure to turn it, use the mouse wheel to look closer.
3. Switch on **Story cheats** at the top. Your character wears the outfit in Octo Valley and its
   levels, and your own clothes everywhere else.

**Restore original** takes everything off. **Random** draws only from the pieces that fit your
filters. An outfit can be saved with a name, it is then under **Saved Outfits**. Switching the
outfit on and off and a random outfit can get a key on the **Keybinds** page. Profiles do not contain
the outfit.

### Emergency key

**Ctrl + Backspace** switches everything off at once. You can change this key and all others
on the **Keybinds** page.

## Without the app

The packs also work alone, with the choices that Cemu's own window offers.

1. Close Cemu.
2. Copy the two folders from `graphicPacks` into the `graphicPacks` folder of Cemu. That is
   `portable\graphicPacks` next to `Cemu.exe`, or `%APPDATA%\Cemu\graphicPacks` if there is no
   folder `portable`.
3. Start Cemu and open **Options > Graphic packs**. Both packs are under
   **Splatoon > AL19 Splatoon Mod Menu**:
   - **A - Colors and Picture**
   - **B - Offline Story Mode**, all off. It needs **Master Switch: On** and the options you
     want.
4. Start the game. Changes in this window only work after a restart of the game.

What is missing without the app: free colors, colors per level, live changes, shortcuts,
teleport and level selection, save backups. Saving with progress cheats can only be allowed in
the app, because it makes the backup.

## Updating

Close Cemu and the app, replace the files of the folder with the new ones and keep your
folders `settings` and `profiles`. Start the app and click **Update** on the General page.
